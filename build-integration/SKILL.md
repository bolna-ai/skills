---
name: build-integration
description: "Turn an OpenAPI or Swagger spec into a working Bolna integration: pick the operations a voice agent should call, generate one Bolna custom function per operation (definition, tools_params with %(name)s mapping, optional pre-call webhook), and generate a small receiver service (FastAPI or Express) that proxies calls the agent can't make directly and receives Bolna's call webhooks with IP allowlisting and idempotency. Attaches the functions to an agent only after the user agrees. Use when the user has an API spec, a Postman collection or API docs and wants their agent to use that API, or wants a webhook handler generated from a spec."
license: MIT
compatibility: Works best with the Bolna MCP server (mcp.bolna.ai) connected; needs a Bolna API key (BOLNA_API_KEY) to attach functions. The receiver needs Python 3.10+ or Node 18+.
metadata:
  openclaw:
    requires:
      env:
        - BOLNA_API_KEY
    primaryEnv: BOLNA_API_KEY
---

# Build an Integration from an API Spec

Input: an OpenAPI 3 or Swagger 2 spec (file, URL or pasted), and the agent that should use it. Output:

1. One Bolna custom function per chosen operation, ready to add to the agent.
2. A receiver service: a proxy route for each operation Bolna can't call directly, and a webhook route for call results.
3. A test plan: one `curl` per function and one test call.

`setup-tools` explains custom functions in general. This skill generates them from a spec: read `setup-tools` § The non-negotiable rules for how to write descriptions.

## What Bolna can call directly

Bolna's runtime calls a function's URL with:

| Method | How arguments are sent |
|---|---|
| `GET` | `param` becomes the query string |
| `POST` | `param` is the JSON body (form-encoded when `headers` set `Content-Type: application/x-www-form-urlencoded`) |

The URL is sent as written: `{id}` path parameters are not filled in. Auth is the `api_token` string (sent as the `Authorization` header) plus static `headers`. The call times out after 10 seconds.

So an operation is **direct** when it's `GET` or `POST`, has no path parameters, and its auth is a static header. Everything else (`PUT`, `PATCH`, `DELETE`, path parameters, OAuth, signed requests, responses too large or too nested for the LLM to read) goes through a **proxy route** on the receiver, which Bolna calls with `POST`.

## Step 1: Read the spec and choose operations

List every operation as `METHOD path: summary`, grouped by tag. Recommend the few a caller would need during a call (look up an order, check a slot, create a ticket), and leave out admin, bulk and destructive operations unless the user asks for them. A voice agent works best with three to six functions.

Ask, in one message:

- Which operations to include.
- Base URL (the spec's `servers`, or ask) and how to authenticate. Never put a real secret in chat: use a placeholder and tell the user where to set it.
- Which agent, if they want the functions attached (`list_agents`).
- FastAPI or Express for the receiver, if one is needed.

## Step 2: Generate the functions

For each operation:

| Function field | From the spec |
|---|---|
| `name` | `operationId` in snake_case. Must match `^[a-zA-Z][a-zA-Z0-9_]*$`, 64 characters at most |
| `description` | `summary` and `description`, rewritten as when to call it: what the caller says, what must be known first |
| `parameters` | Only what the caller says on the call. Map each OpenAPI type to JSON Schema, keep `enum` and `description` |
| `required` | Only what the API can't run without |
| `pre_call_message` | A short line for anything that can take over half a second |

Leave out of `parameters` anything Bolna already knows, and fill it from context with a `%(name)s` placeholder in `param`: `%(from_number)s`, `%(to_number)s`, `%(agent_id)s`, `%(call_sid)s` and any `user_data` key from the call. A `{name}` in `param` is not replaced: the API would receive the literal text. `from_number` is who placed the call, so pick the customer's side by the agent's direction: `%(to_number)s` when the agent dials out, `%(from_number)s` when it answers (see `references/bolna-core.md` and [Using variables in custom functions](https://www.bolna.ai/docs/tool-calling/custom-function-variables)).

Then the `tools_params` entry, keyed by the same `name`:

```json
{
  "tools": [
    {
      "key": "custom_task",
      "name": "get_order_status",
      "description": "Use when the caller asks where their order is or when it will arrive. Ask for the order ID first.",
      "pre_call_message": "One moment while I check that order.",
      "parameters": {
        "type": "object",
        "properties": {
          "order_id": { "type": "string", "description": "Order ID, e.g. ORD-78234" }
        },
        "required": ["order_id"]
      }
    }
  ],
  "tools_params": {
    "get_order_status": {
      "method": "GET",
      "url": "https://api.example.com/orders/lookup",
      "api_token": "Bearer <ORDERS_API_TOKEN>",
      "param": { "order_id": "%(order_id)s", "phone": "%(to_number)s" },
      "headers": {}
    }
  }
}
```

Every name in `tools` must have a `tools_params` entry, and each entry needs `method`, `url`, `param` and `api_token` (use `null` when there's no token). Parameter names in `properties` and `param` match exactly. Use `%(name)i` or `%(name)f` only when the API needs a number.

For a proxy operation, `method` is `POST`, `url` is the receiver's route (for example `https://<your-receiver>/tools/cancel_order`), `param` carries all arguments, and the receiver holds the real credentials. Put the receiver's secret in `headers` (`X-Receiver-Secret`); `api_token` stays `null`.

Add a pre-call webhook (`pre_call_webhook_param`, optionally `pre_call_webhook_url`) only when the user wants their system told before the API call runs, for example to log a transfer reason. Without `pre_call_webhook_url` it goes to the agent's webhook URL.

## Step 3: Generate the receiver

Generate it only when there is a proxy operation or the user wants call results. Start from [references/receiver.md](references/receiver.md) and keep these behaviours:

- **Source IPs plus a receiver-specific secret on every route.** Check Bolna's source IPs `13.203.39.153`, `13.126.9.249` and `13.202.133.53` (custom-function calls and webhooks both come from them), and also a secret: those IPs aren't unique to your account, so another Bolna account could otherwise call your routes. Send the secret in a `headers` entry of each function, and as `?token=` on the webhook URL. Behind a proxy, count `X-Forwarded-For` from the right by the number of proxies you control; never trust the leftmost entry.
- **Validate arguments** that go into a URL: check the type, allow only the characters your IDs use (never `.`, `/`, `?` or `#`) and reject the rest before calling the real API.
- **Proxy routes** call the real API with credentials from environment variables, fill path parameters, and return a short, flat JSON the LLM can read aloud. Return within 10 seconds; on an upstream error return a 200 with a plain message the agent can say.
- **Webhook route** returns `2xx` at once and processes in the background. It dedupes on `(id, status)`: one call sends several events. It acts only on terminal statuses (`completed`, `no-answer`, `busy`, `failed`, ...) and ignores the rest; at `call-disconnected`, duration, cost, recording and extraction are not filled yet.
- No secret in code: every token comes from the environment.

## Step 4: Attach to the agent (on confirm)

Show the user the functions and where they go: `agent_config.tasks[0].tools_config.api_tools`. Add a line to the prompt for each function telling the agent when to use it (see `prompt-writing`).

`update_agent` can't change tools. To attach them:

1. `get_agent` and keep the whole config.
2. Merge the new `tools` and `tools_params` into the existing `api_tools`. Never drop functions already there; ask on a name clash.
3. Never put the real receiver secret in a config you send, and never ask the user to paste it in chat. Send the functions with `<RECEIVER_SECRET>` as a placeholder in `headers` through `PUT /v2/agent/{agent_id}`, or have the user paste the functions into the agent's Tools tab and type the real value there. The same goes for the `?token=` on the webhook URL: have the user set the final URL in the dashboard.
4. `get_agent` again and confirm every name is in both `tools` and `tools_params`.

If the receiver is also the agent's webhook, the user sets the URL with its `?token=` in the dashboard. Don't echo the secret back: when you read an agent, show `webhook_url` and `tools_params.headers` with query strings and header values redacted.

## Step 5: Test

- `curl` each direct function's URL with sample arguments, and each proxy route with a `POST`, before any call.
- Then a test call that triggers each function: hand over to `test-agent`. In the debug bundle, function calls show the exact request Bolna sent and the response.

## See also

- `setup-tools`: transfers, Cal.com, DTMF and hand-written custom functions.
- `setup-webhook`: the call webhook in depth.
- `test-agent`, `debug-bolna-calls`: check the functions on a real call.
- Docs: [Custom functions](https://www.bolna.ai/docs/tool-calling/custom-function-calls), [Function schema](https://www.bolna.ai/docs/tool-calling/custom-function-schema), [Pre-call webhooks](https://www.bolna.ai/docs/tool-calling/pre-call-webhooks).
