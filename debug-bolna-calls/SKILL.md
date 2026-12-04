---
name: debug-bolna-calls
description: "Diagnose a Bolna call from its execution ID, or from a symptom: robotic or laggy responses, the agent interrupting or talking over the caller, long silences, early hangups, webhook misses, wrong caller context, batch failures, SIP trunk calls with no audio, content-policy restrictions and balance-low queueing. Reads the execution through the Bolna MCP server (get_execution_debug, get_execution, get_agent) or the REST API, follows Bolna's Debugging runbook, and reports the cause, the evidence and the exact agent field to change. Use when the user pastes an execution ID or asks why a call went wrong."
license: MIT
compatibility: Works best with the Bolna MCP server (mcp.bolna.ai) connected; falls back to the REST API with a Bolna API key (BOLNA_API_KEY).
metadata:
  openclaw:
    requires:
      env:
        - BOLNA_API_KEY
    primaryEnv: BOLNA_API_KEY
---

# Debug Bolna Calls

Find out why one call went wrong and what to change. The method is Bolna's [Debugging runbook](https://www.bolna.ai/docs/troubleshooting/debugging-runbook): read the outcome, then the transcript, then latency, then tools, webhooks and data. This skill runs those steps from data instead of the dashboard, then maps the symptom to a fix below.

## From an execution ID

If the user gives an execution ID, start here. If they give only an agent, call `list_agent_executions` and ask which call. If they describe a symptom with no call, ask for one: every diagnosis rests on a real call.

| Need | Bolna MCP tool | REST fallback |
|---|---|---|
| Debug bundle: execution, per-turn latency, transcript, logs, webhook deliveries | `get_execution_debug` | `GET /executions/{id}/debug` |
| `termination_reason` (not in the bundle) | `get_execution` | `GET /executions/{id}` |
| Untrimmed pipeline logs | `get_execution_raw_logs` | `GET /executions/{id}/log` |
| The agent's config | `get_agent` | `GET /v2/agent/{agent_id}` |

REST calls go to `https://api.bolna.ai` with `Authorization: Bearer $BOLNA_API_KEY`. Pass `include` to the bundle (for example `execution,logs`) when you need only some sections. A section that is `null` is named in `unavailable` with the reason.

Then walk the runbook's five-minute triage on the data:

1. **Outcome.** `status`, then `termination_reason`, `hangup_by` and `hangup_reason`. They say whether the call connected, who ended it and why. A non-null `error_message` usually is the answer.
2. **Transcript.** Read `progression` turn by turn. Look for the caller repeating themselves, interrupted agent turns, failed function calls and the turn where the call went off course.
3. **Latency.** Find the slowest turns in `progression` and which part dominates: transcriber, LLM time to first token, or voice. Thresholds are in `references/latency-metrics.md`.
4. **Tools, webhooks and data.** Function-call rows in `logs`, the `webhook` entry (check each delivery's `http_status_code` and `error`: `status: success` only means deliveries were recorded), and `extracted_data`.
5. **Agent config.** Compare what happened with the field that controls it in `get_agent`, using the symptom list below.

While the call is still running, `call-disconnected` is not final. Wait for `completed` before you judge duration, cost, recording or extraction.

## Report the diagnosis

Keep it to four parts:

- **What happened**, in one line.
- **Evidence**: the turn, log line or value that proves it (for example `llm time_to_first_token: 2400 ms on turns 3-6`).
- **Fix**: the exact field and value, for example `task_config.hangup_after_silence: 10 → 20`.
- **Check**: what to look for on the next test call.

Change one thing at a time. Apply a fix only when the user says so:

- `update_agent` changes the prompt, welcome message, webhook URL, voice, telephony provider and calling guardrails.
- `task_config`, transcriber, LLM and tool changes need the full update `PUT /v2/agent/{agent_id}` or the dashboard. Show the exact JSON to change.

After a fix, hand over to `test-agent` to place a test call and confirm it.

## Symptom → fix

### "Agent goes silent for ages before responding"

Look at `latency_data` in `GET /executions/{id}`:

| Slow component | Fix |
|---|---|
| `transcriber.turns[].turn_latency[].audio_to_text_latency > 100ms` per sequence | Switch transcriber provider; check audio quality; rule out network issues to Deepgram/Sarvam. |
| `llm.turns[].time_to_first_token > 1000ms` | Switch LLM (Azure GPT-4.1-mini for low latency); shorten prompt; check provider health. |
| `synthesizer.turns[].time_to_first_token > 500ms` | Switch TTS (ElevenLabs turbo_v2_5, Cartesia); pick a lighter voice; check provider load. |
| `transcriber.time_to_connect`, `llm.time_to_connect`, `synthesizer.time_to_connect` high | Cold start. First turn of every call is slower; if it's chronic across turns, escalate to provider. |

Also tune on the agent side:

- `task_config.incremental_delay` — buffer time before agent commits to speaking. Default `400ms`. Lower this for faster response (but you may interrupt yourself on partial transcripts). Higher for noisier audio.
- `transcriber.endpointing` — how long the STT waits in silence before "finalising" the user's turn. Default `250ms`. Lower for quick conversational turns, higher for thoughtful users / long pauses.

### "Agent interrupts me when I'm still talking"

`task_config.number_of_words_for_interruption` is too low (default `2`).

- Bump to `4` or `5` for "let the user finish their sentence."
- Combine with `transcriber.endpointing: 500-700` for users who pause mid-sentence.

### "Agent never interrupts — keeps talking over me"

Opposite of above. Lower `number_of_words_for_interruption` (try `1` for very responsive agents). Also check that the transcriber is actually capturing the user — `latency_data.transcriber.turns[]` should grow with each user utterance. If transcripts are missing, the agent literally can't hear the interruption.

### "Call hangs up after a silence on the user's side"

`task_config.hangup_after_silence` (default `10` seconds). Increase for callers who think before speaking, decrease for IVR-style flows.

For graph agents, prefer `repeat_after_silence_seconds` on individual nodes plus an expression edge on `_silence_repeats` — gracefully escalates instead of hanging up.

### "Call ends too soon after the agent speaks"

Three likely causes:

- `task_config.hangup_after_LLMCall` with `call_cancellation_prompt` — when `true`, an LLM check after each agent turn ends the call once the prompt's condition is met. `false` means the agent never hangs up on its own (silence and max-duration limits still apply).
- `task_config.call_terminate` — hard duration cap in seconds. Default `300` (5 min). Bump for longer use cases.
- LLM-prompted hangup in the system prompt ("if the user says goodbye, hang up"). Loosen the trigger if it's firing too eagerly.

### "Agent sounds robotic / awkward / over-narrating"

- Cap response length in the system prompt: `"Never speak more than two sentences per turn."`
- Pick a higher-quality voice: ElevenLabs turbo_v2_5 / multilingual_v2; Sarvam for Indian languages.
- Enable backchanneling **only if it fits** (`task_config.backchanneling: true`) — "mhm" between user phrases. Excellent for support calls, weird in IVR-style flows.
- Lower `temperature` to `0.2-0.3` — long-tail creativity isn't worth the inconsistency.
- For Indian languages: write the prompt in **native script** (Devanagari), not phonetic English. See `https://raw.githubusercontent.com/bolna-ai/skills/main/references/prompting-tips.md`.

### "Call stays in `queued` forever"

| Check | Reason |
|---|---|
| Agent concurrency limit (`GET /user/me`) | You're at cap; queued calls wait for one to finish. |
| `calling_guardrails.call_start_hour` / `call_end_hour` | Call placed outside the allowed window — Bolna reschedules. |
| `scheduled_at` in the future | The call is waiting for the scheduled time. |
| Wallet balance | If `status` becomes `balance-low`, you ran out of credits. |
| Retry config | Failed calls may be queued for retry intervals — check `retry_intervals_minutes`. |

### Status: `balance-low`

Top up the account wallet. Until then, every `POST /call` will land here. Verify with:

```bash
curl https://api.bolna.ai/user/me -H "Authorization: Bearer $BOLNA_API_KEY"
```

Look at `wallet`.

### Status: `failed` / `error`

Check `error_message` on the execution. Common causes:

| `error_message` clue | Fix |
|---|---|
| `from_phone_number not owned by account` | Use a number you actually own; check via `GET /phone-numbers/all`. |
| `invalid phone number format` | E.164 only. `+91...`, not `91...` or `091...`. |
| `agent restricted due to disallowed content` | Bolna's content checker flagged the prompt. Review and re-save the agent. |
| `concurrency limit reached` | Wait, or upgrade the account. |
| `provider auth failed` | Re-add the provider's credentials (Twilio/Plivo/etc.). |

### "No answer / busy"

These are normal outcomes, not agent failures. Use `retry_config` on `POST /call` to retry automatically:

```json
{
  "retry_config": {
    "enabled": true,
    "max_retries": 2,
    "retry_on_statuses": ["no-answer", "busy"],
    "retry_intervals_minutes": [30, 60]
  }
}
```

Don't add `failed` / `error` to `retry_on_statuses` unless you've confirmed the cause is transient.

### "Webhook never fires" / "Webhook fires but my server doesn't receive it"

Walk these in order:

1. `agent_config.webhook_url` set on the agent? (`get_agent`.) The bundle's `webhook` entry shows each delivery for calls from the last 14 days.
2. URL publicly reachable on HTTPS? Test with `curl -X POST https://your-server/webhook -d '{}'`.
3. Server returns `2xx` to Bolna's POST? Non-2xx triggers Bolna's retry, but eventually stops.
4. Firewall allows Bolna's source IPs `13.203.39.153`, `13.126.9.249` and `13.202.133.53`?
5. Deduping by `execution_id` + `status`? Bolna POSTs on every status transition — multiple events per call is normal.
6. Receiver doesn't timeout (~10s)? If it does, return `2xx` immediately and process async.

See `https://raw.githubusercontent.com/bolna-ai/skills/main/references/execution-payload.md` for the shape.

### "Caller context (`{customer_name}` etc.) is wrong"

| Source | Check |
|---|---|
| Outbound `POST /call` | `user_data` keys match prompt variables exactly (case-sensitive). |
| Batch CSV | Column name = variable name. `customer_name` not `Customer Name` or `customer-name`. |
| Inbound `ingest_source_config` (API) | Endpoint returns matching JSON keys. Test with the exact `contact_number` Bolna sends. |
| Inbound CSV / Google Sheet | `contact_number` column present and in E.164 format. |

### "Transcript looks wrong / has half-formed agent sentences"

Enable **Precise Transcript Generation** in the agent's Analytics Tab (beta). When the user interrupts the agent, Bolna trims the agent's unsaid words from the transcript so it reflects what was actually heard.

Without it, transcripts show what the LLM *intended* to say; with it, they show what the caller *heard*.

### SIP trunk: "call connects but no audio"

RTP is blocked between the carrier and Bolna. Allow the RTP port range from `get_trunk_connection_details` (`GET /trunk/pop`) to and from Bolna's media address, and turn off silence suppression at the carrier: Bolna hangs up after 60 seconds with no RTP. See [SIP trunk troubleshooting](https://www.bolna.ai/docs/sip-trunking/troubleshooting).

### SIP trunk: "outbound call fails" or "inbound call refused"

Outbound: the agent's `telephony_provider` must be `trunk` and `from_phone_number` must be a number on an active, outbound-enabled trunk. Inbound: the carrier's signalling IP must be on the trunk's carrier IPs, or Bolna answers SIP `403`. Read the SIP code with `list_trunk_calls`, and test the trunk without an agent using `start_trunk_test_call` or `arm_trunk_inbound_test`. See `setup-sip-trunk`.

### Batch: "lots of calls failed / weren't placed"

| Issue | Where to look |
|---|---|
| CSV column name wrong | Must be `contact_number` for the recipient. Other columns become variables. |
| `valid_contacts < total_contacts` | Some rows had bad phone numbers — check `GET /batches/{id}` summary. |
| Per-call retry config blows concurrency | Each retry takes a concurrency slot. If batch + retry overlap, you can stall yourself. |
| Provider-level rejection | `GET /batches/{id}/executions` → look at `status` + `error_message` per call. |

### Indian numbers: 140 / 160-series rejected

Compliance: the DLT registration, header registration, or template registration is incomplete. See `https://raw.githubusercontent.com/bolna-ai/skills/main/references/india-compliance.md`. **Not a Bolna API failure** — the carrier rejects before Bolna can dial.

## Inspecting raw logs

`get_execution_raw_logs` (`GET /executions/{id}/log`) returns every prompt, request, and response in order. Each entry has:

| Field | What it tells you |
|---|---|
| `component` | `transcriber`, `llm`, `synthesizer`, `tool`, `system` |
| `type` | `request`, `response`, `event` |
| `data` | The actual payload (for LLM responses, this is the assistant text) |
| `reasoning_content` | LLM reasoning summary if the model exposes it (GPT-5 class, Claude with extended thinking) |
| `timestamp` | When this fired |

Useful patterns:

- Find a wrong agent response → search for `component: "llm"` + `type: "response"` near the timestamp.
- Tool not called → grep for the tool name in `component: "llm"` entries; if absent, the LLM never picked it.
- Tool called with wrong params → `component: "tool"` + `type: "request"` shows the exact substituted payload.

The raw logs are the most powerful debugging tool Bolna provides. Use them before assuming there's a platform bug.

## Going deeper

| File | Contents |
|---|---|
| `references/latency-metrics.md` | `latency_data` fields explained with thresholds. |
| `references/symptoms.md` | Extended symptom → cause → fix matrix (covers ~30 patterns). |
| `references/raw-logs.md` | Reading `/executions/{id}/log`: what each component logs, and reasoning_content. |
| `scripts/diagnose_execution.py` | Pulls `GET /executions/{id}` + raw logs, prints a one-page diagnosis. |

## See also

- [Debugging runbook](https://www.bolna.ai/docs/troubleshooting/debugging-runbook) — the dashboard version of this method, with playbooks by symptom.
- `test-agent` — test call, review, fix, call again.
- `audit-agent` — check an agent's config before problems reach calls.
- `get-executions` — full `/executions/{id}` and `/executions/{id}/log` reference.
- `https://raw.githubusercontent.com/bolna-ai/skills/main/references/call-statuses.md` — what each status means.
- `https://raw.githubusercontent.com/bolna-ai/skills/main/references/hangup-codes.md` — interpreting `hangup_by` + `hangup_code` + `hangup_reason`.
- `setup-tools/references/tool-schemas.md` — debugging tool-trigger problems.
- `bolna-graph-agents/references/debugging.md` — routing-log debugging for graph agents specifically.
