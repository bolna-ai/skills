# Receiver templates

One small service with two jobs: proxy routes the agent calls during a call (`POST /tools/<name>`), and the webhook route Bolna posts call results to (`POST /bolna/webhook`). Adapt the proxy routes to the chosen operations; keep the allowlist, idempotency and timeouts.

Environment variables: `UPSTREAM_BASE_URL`, `UPSTREAM_TOKEN`, and `TRUST_PROXY=1` only when the service sits behind a load balancer you control.

## FastAPI

```python
import os
import httpx
from fastapi import BackgroundTasks, FastAPI, HTTPException, Request

BOLNA_IPS = {"13.203.39.153", "13.126.9.249", "13.202.133.53"}
UPSTREAM = os.environ["UPSTREAM_BASE_URL"]
HEADERS = {"Authorization": f"Bearer {os.environ['UPSTREAM_TOKEN']}"}
TERMINAL = {"completed", "no-answer", "busy", "failed", "canceled", "stopped", "error", "balance-low"}
seen: set[tuple[str, str]] = set()  # use your database in production

app = FastAPI()


def check_source(request: Request) -> None:
    ip = request.client.host
    if os.getenv("TRUST_PROXY") == "1":
        ip = request.headers.get("x-forwarded-for", ip).split(",")[0].strip()
    if ip not in BOLNA_IPS:
        raise HTTPException(status_code=403)


@app.post("/tools/cancel_order")
async def cancel_order(request: Request):
    check_source(request)
    args = await request.json()
    try:
        async with httpx.AsyncClient(timeout=8) as client:
            r = await client.delete(f"{UPSTREAM}/orders/{args['order_id']}", headers=HEADERS)
        r.raise_for_status()
    except (httpx.HTTPError, KeyError):
        return {"result": "I couldn't cancel that order right now. A teammate will follow up."}
    return {"result": "cancelled", "order_id": args["order_id"]}


def handle_call(execution: dict) -> None:
    ...  # update your CRM from execution["extracted_data"], execution["transcript"], etc.


@app.post("/bolna/webhook")
async def bolna_webhook(request: Request, background: BackgroundTasks):
    check_source(request)
    execution = await request.json()
    key = (execution.get("id"), execution.get("status"))
    if key in seen:
        return {"ok": True}
    seen.add(key)
    if execution.get("status") in TERMINAL:
        background.add_task(handle_call, execution)
    return {"ok": True}
```

## Express

```js
import express from "express";

const BOLNA_IPS = new Set(["13.203.39.153", "13.126.9.249", "13.202.133.53"]);
const TERMINAL = new Set(["completed", "no-answer", "busy", "failed", "canceled", "stopped", "error", "balance-low"]);
const UPSTREAM = process.env.UPSTREAM_BASE_URL;
const HEADERS = { Authorization: `Bearer ${process.env.UPSTREAM_TOKEN}` };
const seen = new Set(); // use your database in production

const app = express();
if (process.env.TRUST_PROXY === "1") app.set("trust proxy", true);
app.use(express.json());
app.use((req, res, next) => {
  const ip = (req.ip || "").replace(/^::ffff:/, "");
  return BOLNA_IPS.has(ip) ? next() : res.sendStatus(403);
});

app.post("/tools/cancel_order", async (req, res) => {
  try {
    const r = await fetch(`${UPSTREAM}/orders/${encodeURIComponent(req.body.order_id)}`, {
      method: "DELETE",
      headers: HEADERS,
      signal: AbortSignal.timeout(8000),
    });
    if (!r.ok) throw new Error(String(r.status));
    res.json({ result: "cancelled", order_id: req.body.order_id });
  } catch {
    res.json({ result: "I couldn't cancel that order right now. A teammate will follow up." });
  }
});

app.post("/bolna/webhook", (req, res) => {
  const { id, status } = req.body;
  const key = `${id}:${status}`;
  res.json({ ok: true });
  if (seen.has(key)) return;
  seen.add(key);
  if (TERMINAL.has(status)) setImmediate(() => handleCall(req.body));
});

function handleCall(execution) {
  // update your CRM from execution.extracted_data, execution.transcript, etc.
}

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
      "headers": {}
    }
  }
}
```
