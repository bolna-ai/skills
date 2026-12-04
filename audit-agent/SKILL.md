---
name: audit-agent
description: "Audit a Bolna voice agent's configuration before go-live or after a bad week: a read-only check through the Bolna MCP server that flags missing or extreme hangup and silence timeouts, a telephony provider that doesn't match the agent's number, a trunk agent with no trunk number, no webhook, no dispositions, prompt variables that are never filled, a prompt in a different language from the transcriber, providers that aren't connected, and high failure rates on recent calls. Reports pass, warn or fail per check with the field path, the evidence and the fix. Use when the user asks to review, audit, sanity-check or health-check an agent, not to debug one specific call."
license: MIT
compatibility: Works best with the Bolna MCP server (mcp.bolna.ai) connected; falls back to the REST API with a Bolna API key (BOLNA_API_KEY).
metadata:
  openclaw:
    requires:
      env:
        - BOLNA_API_KEY
    primaryEnv: BOLNA_API_KEY
---

# Audit an Agent

Check one agent's config against what makes calls fail in production, and hand back a short list of findings the user can act on. The audit only reads. A fix is applied only when the user picks it.

For a single call that went wrong, use `debug-bolna-calls` instead: the audit looks at the config and the trend, not one call.

## Read

| Data | Bolna MCP tool | REST fallback |
|---|---|---|
| Agent config | `get_agent` | `GET /v2/agent/{agent_id}` |
| Variables the prompt and welcome message read | `list_agent_variables` | Scan the prompt for `{name}`, then drop the system variables Bolna fills itself (`agent_id`, `execution_id`, `call_sid`, `from_number`, `to_number`, `current_date`, `current_time`, `timezone`; see `references/bolna-core.md`) |
| Numbers and their providers | `list_phone_numbers` | `GET /phone-numbers/all` |
| SIP trunks and their numbers | `list_trunks` | `GET /trunk/trunks` |
| Connected providers | `list_providers` | `GET /providers` |
| Dispositions on the agent | `list_dispositions` with `agent_id` | `GET /dispositions/?agent_id=` |
| Recent calls | `list_agent_executions` | `GET /v2/agent/{agent_id}/executions` |

If the user names the agent instead of giving an ID, find it with `list_agents`. Paths below are relative to `agent_config.tasks[0]`.

## Checks

Run every check. Each one is **pass**, **warn** (works, but risky) or **fail** (calls will break or the business loses data).

| # | Check | Field | Fail | Warn |
|---|---|---|---|---|
| 1 | Silence hangup | `task_config.hangup_after_silence` | `0` on an agent with no other way to end a silent call | Over 30 s, or under 5 s (an unset value is the default, 10 s) |
| 2 | Maximum call length | `task_config.call_terminate` | | Over 900 s, or under 120 s (an unset value is the default, 300 s) |
| 3 | Telephony matches the number | `tools_config.input.provider`, `tools_config.output.provider` | Differs from the `telephony_provider` of the number the agent calls from or answers on. Skip this check when the provider is `trunk`: its numbers live on trunks, not in `list_phone_numbers`, so check 4 covers it | `input` and `output` differ |
| 4 | Trunk agent has a trunk number | provider `trunk` | No number on an active trunk in `list_trunks` | Number exists but the trunk isn't `ready` |
| 5 | Legacy SIP | provider `sip-trunk` | | Uses Legacy SIP trunks: move to `trunk` with `setup-sip-trunk` |
| 6 | Webhook | `agent_config.webhook_url` | | Unset: results only reach the dashboard and polling |
| 7 | Dispositions | `list_dispositions` | | None on the agent: outcomes aren't captured as data. Use `create-disposition` or `bolna-extraction-designer` |
| 8 | Welcome message | `agent_config.agent_welcome_message` | | Empty on an outbound agent: the caller hears silence first |
| 9 | Prompt variables | `list_agent_variables` | A user-defined variable in the welcome message that recent calls never passed (check `user_data` on `list_agent_executions`; with no evidence, warn instead) | Any user-defined variable: list them, since every call must pass them in `user_data` |
| 10 | Prompt language | prompt script vs `tools_config.transcriber.language` | Prompt in Devanagari with an English-only transcriber | Hindi written in Latin script for a Hindi voice, or a Latin-script prompt with a Hindi-only transcriber on an agent that isn't multilingual |
| 11 | Interruption | `task_config.number_of_words_for_interruption` | | `0` or over 6 |
| 12 | Endpointing | `tools_config.transcriber.endpointing` | | Under 100 ms or over 1000 ms |
| 13 | Providers connected | LLM, transcriber and voice providers | A provider that needs the user's own key and is missing from `list_providers` | |
| 14 | Calling hours | `agent_config.calling_guardrails` | | Unset on an outbound agent calling consumers |
| 15 | Voicemail | `task_config.voicemail` | | `false` on an outbound agent: voicemail greetings run full calls |
| 16 | Recent outcomes | Last 50 calls from `list_agent_executions` | Over 20% `failed` or `error` | Over 40% `no-answer` or `busy`, or one `termination_reason` above 30% |

Skip a check that doesn't apply (inbound agents skip 8, 14 and 15; `trunk` agents skip 3) and say so. Don't invent checks for fields the agent doesn't have.

## Report

Lead with one line: counts of fail, warn and pass. Then only the fails and warns, worst first:

| Result | Check | Evidence | Fix |
|---|---|---|---|
| fail | Telephony matches the number | Agent on `plivo`, number `+9180...` is `twilio` | Set `telephony_provider: "twilio"` |
| warn | Silence hangup | `hangup_after_silence` is 45 | Set `task_config.hangup_after_silence: 20` |

Evidence is the value you read, never a guess. For check 16, give the counts. Never print secrets: show `webhook_url` without its query string and tool `headers` without their values.

## Fix on request

Ask which fixes to apply. Then:

- **Through `update_agent`:** prompt, welcome message, webhook URL, voice, telephony provider and calling guardrails.
- **Through the full update** (`PUT /v2/agent/{agent_id}`) or the dashboard: everything in `task_config`, the transcriber and the LLM. Show the exact JSON.

Run `get_agent` after a write and re-run only the checks it touched. Suggest a test call with `test-agent` after any behavioural change.

## See also

- `debug-bolna-calls`: why one call went wrong.
- `test-agent`: call the agent and confirm a fix.
- `create-agent`: what each field does.
- `setup-webhook`, `create-disposition`, `setup-sip-trunk`: fix the gaps the audit finds.
