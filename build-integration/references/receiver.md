# Receiver templates

One small service with two jobs: proxy routes the agent calls during a call (`POST /tools/<name>`), and the webhook route Bolna posts call results to (`POST /bolna/webhook`). Adapt the proxy routes to the chosen operations; keep the secret check, the webhook IP allowlist, webhook dedupe and the timeouts.

Environment variables:

- `UPSTREAM_BASE_URL`, `UPSTREAM_TOKEN`: the system the tools act on.
- `RECEIVER_SECRET`: a long random string (at least 16 characters; the service refuses to start otherwise) that only you and your Bolna function know. Every route requires it. Bolna's source IPs are shared by every Bolna customer, so an IP check alone can't tell your agent from someone else's.
- `TRUSTED_PROXY_HOPS`: how many proxies *you control* sit in front of the service (`0` if none, the default). It only matters for the webhook's IP check. Set it above `0` only when the service can't be reached except through them.

The three IPs are Bolna's documented **webhook** sources, so only the webhook route checks them. Bolna doesn't document the addresses custom-function calls leave from, so the tool routes rely on the secret. If you confirm those addresses with Bolna, add the same IP check there.

The webhook route can't send custom headers, so the secret goes in the webhook URL you give Bolna: `https://<your-receiver>/bolna/webhook?token=<RECEIVER_SECRET>`. A URL secret shows up in access logs and in `get_agent` output: strip query strings from your logs, and rotate the secret if it leaks.

## FastAPI

```python
import asyncio
import hmac
import os
import re
import httpx
from fastapi import BackgroundTasks, FastAPI, HTTPException, Request

BOLNA_IPS = {"13.203.39.153", "13.126.9.249", "13.202.133.53"}
UPSTREAM = os.environ["UPSTREAM_BASE_URL"]
HEADERS = {"Authorization": f"Bearer {os.environ['UPSTREAM_TOKEN']}"}
SECRET = os.environ["RECEIVER_SECRET"]
if len(SECRET) < 16:  # an empty or short secret would defeat the check
    raise SystemExit("RECEIVER_SECRET must be at least 16 characters")
HOPS = int(os.getenv("TRUSTED_PROXY_HOPS", "0"))
ORDER_ID = re.compile(r"[A-Za-z0-9_-]{1,64}")  # adapt to your ID format; never allow "." or "/"
TERMINAL = {"completed", "no-answer", "busy", "failed", "canceled", "stopped", "error", "balance-low"}
seen: set[tuple[str, str]] = set()  # use your database in production

app = FastAPI()


def client_ip(request: Request) -> str:
    # Each trusted proxy appends the address it saw, so count from the right.
    # The leftmost entries are whatever the caller sent and can't be trusted.
    hops = [h.strip() for h in request.headers.get("x-forwarded-for", "").split(",") if h.strip()]
    if HOPS and len(hops) >= HOPS:
        return hops[-HOPS]
    return request.client.host


async def read_json(request: Request, strict: bool = False) -> dict:
    try:
        body = await request.json()
    except ValueError:
        body = None
    if isinstance(body, dict):
        return body
    if strict:
        raise HTTPException(status_code=400)  # not 2xx: Bolna retries non-2xx
    return {}


def check_secret(secret: str | None) -> None:
    # Compare bytes: str comparison raises on non-ASCII input.
    if not secret or not hmac.compare_digest(secret.encode(), SECRET.encode()):
        raise HTTPException(status_code=403)


def check_ip(request: Request) -> None:
    if client_ip(request) not in BOLNA_IPS:
        raise HTTPException(status_code=403)


@app.post("/tools/cancel_order")
async def cancel_order(request: Request):
    check_secret(request.headers.get("x-receiver-secret"))
    args = await read_json(request)
    order_id = args.get("order_id")
    if not isinstance(order_id, str) or not ORDER_ID.fullmatch(order_id):
        return {"result": "That order ID doesn't look right. Could you read it out again?"}
    try:
        async with httpx.AsyncClient() as client:
            # One 8 s budget for the whole call (httpx timeouts apply per phase).
            r = await asyncio.wait_for(client.delete(f"{UPSTREAM}/orders/{order_id}", headers=HEADERS), 8)
        r.raise_for_status()
    except (httpx.HTTPError, asyncio.TimeoutError):
        return {"result": "I couldn't cancel that order right now. A teammate will follow up."}
    return {"result": "cancelled", "order_id": order_id}


def handle_call(execution: dict) -> None:
    ...  # update your CRM from execution["extracted_data"], execution["transcript"], etc.


def handle_call_safely(execution: dict, key: tuple) -> None:
    try:
        handle_call(execution)
    except Exception:
        seen.discard(key)  # let a redelivery try again; queue durably in production
        raise


@app.post("/bolna/webhook")
async def bolna_webhook(request: Request, background: BackgroundTasks, token: str | None = None):
    check_ip(request)
    check_secret(token)
    execution = await read_json(request, strict=True)
    if not isinstance(execution.get("id"), str) or not isinstance(execution.get("status"), str):
        raise HTTPException(status_code=400)  # reject before recording it as seen
    key = (execution["id"], execution["status"])
    if key in seen:
        return {"ok": True}
    seen.add(key)
    if execution.get("status") in TERMINAL:
        background.add_task(handle_call_safely, execution, key)
    return {"ok": True}
```

## Express

```js
import crypto from "node:crypto";
import express from "express";

const BOLNA_IPS = new Set(["13.203.39.153", "13.126.9.249", "13.202.133.53"]);
const TERMINAL = new Set(["completed", "no-answer", "busy", "failed", "canceled", "stopped", "error", "balance-low"]);
const UPSTREAM = process.env.UPSTREAM_BASE_URL;
const HEADERS = { Authorization: `Bearer ${process.env.UPSTREAM_TOKEN}` };
const SECRET = Buffer.from(process.env.RECEIVER_SECRET ?? "");
if (SECRET.length < 16) throw new Error("RECEIVER_SECRET must be at least 16 characters"); // empty or short would defeat the check
const HOPS = Number(process.env.TRUSTED_PROXY_HOPS || 0);
const ORDER_ID = /^[A-Za-z0-9_-]{1,64}$/; // adapt to your ID format; never allow "." or "/"
const seen = new Set(); // use your database in production

const app = express();
// A hop count, never `true`: with `true` Express trusts the leftmost
// X-Forwarded-For entry, which the caller controls.
if (HOPS > 0) app.set("trust proxy", HOPS);
const json = express.json({ limit: "100kb" }); // runs after the guard, never before it

function sameSecret(value) {
  if (typeof value !== "string") return false;
  const given = Buffer.from(value);
  return given.length === SECRET.length && crypto.timingSafeEqual(given, SECRET);
}

// Tool routes: secret only (Bolna doesn't document the IPs function calls use).
// Webhook: secret plus Bolna's documented webhook IPs.
function guard(getSecret, { checkIp = false } = {}) {
  return (req, res, next) => {
    const ip = (req.ip || "").replace(/^::ffff:/, "");
    const ipOk = !checkIp || BOLNA_IPS.has(ip);
    return ipOk && sameSecret(getSecret(req)) ? next() : res.sendStatus(403);
  };
}

app.post("/tools/cancel_order", guard((req) => req.get("x-receiver-secret")), json, async (req, res) => {
  const orderId = req.body?.order_id;
  if (typeof orderId !== "string" || !ORDER_ID.test(orderId)) {
    return res.json({ result: "That order ID doesn't look right. Could you read it out again?" });
  }
  try {
    const r = await fetch(`${UPSTREAM}/orders/${orderId}`, {
      method: "DELETE",
      headers: HEADERS,
      signal: AbortSignal.timeout(8000),
    });
    if (!r.ok) throw new Error(String(r.status));
    res.json({ result: "cancelled", order_id: orderId });
  } catch {
    res.json({ result: "I couldn't cancel that order right now. A teammate will follow up." });
  }
});

app.post("/bolna/webhook", guard((req) => req.query.token, { checkIp: true }), json, (req, res) => {
  const { id, status } = req.body ?? {};
  if (typeof id !== "string" || typeof status !== "string") return res.sendStatus(400); // Bolna retries non-2xx
  const key = `${id}:${status}`;
  res.json({ ok: true });
  if (seen.has(key)) return;
  seen.add(key);
  if (TERMINAL.has(status)) {
    setImmediate(() => {
      try {
        handleCall(req.body);
      } catch (err) {
        seen.delete(key); // a thrown error here would otherwise crash the process
        console.error("handleCall failed", err.message);
      }
    });
  }
});

function handleCall(execution) {
  // update your CRM from execution.extracted_data, execution.transcript, etc.
}

// Bad JSON or an oversized body: a short answer, never a stack trace.
app.use((err, req, res, next) => {
  res.status(err.status === 413 ? 413 : 400).json({ error: "bad request" });
});

app.listen(process.env.PORT || 8000);
```

## Matching function

```json
{
  "tools": [{
    "key": "custom_task",
    "name": "cancel_order",
    "description": "Use when the caller clearly asks to cancel an order and has confirmed the order ID.",
    "pre_call_message": "Okay, cancelling that for you.",
    "parameters": {
      "type": "object",
      "properties": { "order_id": { "type": "string", "description": "Order ID, e.g. ORD-78234" } },
      "required": ["order_id"]
    }
  }],
  "tools_params": {
    "cancel_order": {
      "method": "POST",
      "url": "https://<your-receiver>/tools/cancel_order",
      "api_token": null,
      "param": { "order_id": "%(order_id)s" },
      "headers": { "X-Receiver-Secret": "<RECEIVER_SECRET>" }
    }
  }
}
```

The secret in `headers` is stored with the agent: set it through the dashboard or your own secrets flow, and never ask for it in chat or commit it. Rotate it by changing both sides.
