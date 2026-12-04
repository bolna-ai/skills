---
name: test-agent
description: "Test and improve a Bolna voice agent in a loop through the Bolna MCP server: place a test call to the user's own phone, wait until it completes, read the debug bundle, find what went wrong, propose one fix, apply it on confirm, and call again until the agent passes. Includes a fixed list of awkward cases (interruptions, silence, voicemail, language switches, off-script questions) and checks extraction without a call. Use when the user wants to test, try out, QA, tune or improve an agent before calling customers, or after changing its prompt or config."
license: MIT
compatibility: Works best with the Bolna MCP server (mcp.bolna.ai) connected; falls back to the REST API with a Bolna API key (BOLNA_API_KEY). Test calls are real calls and use account balance.
metadata:
  openclaw:
    requires:
      env:
        - BOLNA_API_KEY
    primaryEnv: BOLNA_API_KEY
---

# Test an Agent

Call, read, fix one thing, call again. Each round is one real call to the user's phone, so keep rounds few and each change small. The method follows Bolna's [Test before calling customers](https://www.bolna.ai/docs/production/test-before-calling-customers) guide.

## Rules

- Call only a number the user gives you for testing, and only after they say go. Never call customer numbers from this skill.
- One change per round, so the next call shows whether it worked.
- Apply a change only after the user agrees to it.

## Tools

| Step | Bolna MCP tool | REST fallback |
|---|---|---|
| Balance and concurrency | `get_user_info` | `GET /user/me` |
| Agent and its variables | `get_agent`, `list_agent_variables` | `GET /v2/agent/{agent_id}` |
| Place the call | `start_outbound_call` | `POST /call` |
| Wait for the result | `get_execution` | `GET /executions/{id}` |
| Read the call | `get_execution_debug` | `GET /executions/{id}/debug` |
| Stop a call | `stop_call` | `POST /call/{execution_id}/stop` |
| Fix | `update_agent`; full update for the rest | `PATCH` or `PUT /v2/agent/{agent_id}` |
| Extraction without a call | `test_dispositions` | |

## Step 1: Plan the round

1. `get_agent`. Note the telephony provider and the number it calls from. A `trunk` agent needs `from_phone_number` set to one of its trunk numbers.
2. `list_agent_variables`. Build `user_data` with realistic sample values for every variable.
3. `get_user_info`: stop if the wallet is empty.
4. Agree with the user which case this call covers: the happy path first, then the awkward cases below.

## Step 2: Call and wait

`start_outbound_call` with `agent_id`, the user's `recipient_phone_number` and `user_data`, plus `from_phone_number` set to the trunk number chosen in Step 1 when the agent's `telephony_provider` is `trunk`. Tell the user what to say or do on the call for the chosen case. If the call request errors or times out (e.g. HTTP 504), do not retry: the call may already be queued. Check `list_agent_executions` for the agent first, and retry only if no new execution appeared.

Poll `get_execution` every few seconds until `status` is terminal: `completed`, `no-answer`, `busy`, `failed`, `canceled`, `stopped`, `error` or `balance-low`. `call-disconnected` is not the end: duration, cost, recording and extraction arrive with `completed`. The final status can take a minute or two to land on `get_execution`; `get_execution_debug` may show it sooner.

## Step 3: Read the call

Read `get_execution_debug` the way `debug-bolna-calls` § From an execution ID does: outcome, transcript, latency, tools, webhook and extraction. Mark the round pass or fail against the case, and list each problem with the turn it happened on.

## Step 4: Fix one thing

Pick the problem that matters most and propose one change, in the format of `debug-bolna-calls` § Report the diagnosis:

- Wording, flow or missing facts: edit the prompt with `prompt-writing`, and send it with `update_agent` (`agent_prompts.task_1.system_prompt`).
- Welcome message, voice, webhook, telephony provider or calling guardrails: `update_agent`.
- Silence, interruption, endpointing, call length, voicemail, transcriber or LLM: the full update `PUT /v2/agent/{agent_id}`, or the dashboard. Show the exact JSON.
- Wrong or missing extracted data: change the disposition with `bolna-extraction-designer`, then run `test_dispositions` on this call's transcript before calling again.

After a write, `get_agent` to confirm it saved, then go back to Step 2 with the same case.

## Awkward cases

Run them after the happy path passes. Each needs the user to act it out on the call.

| Case | Pass when |
|---|---|
| Interrupt the agent mid-sentence | It stops within a second and answers what was said |
| Stay silent for about half of the agent's `hangup_after_silence` (5 s at the default 10 s) | It checks you're still there and doesn't hang up early |
| Read out a 10-digit number | The transcript has the number right |
| Switch language mid-call | It follows, if the agent is multilingual |
| Ask for a human | The transfer fires, if the agent has one |
| Let it go to voicemail | The call ends cleanly |
| Ask something the prompt doesn't cover | It says it will check instead of inventing an answer |
| Say "hold on" | It waits |

## Finish

Stop when the happy path and the cases the user cares about pass, or after five rounds: then show what still fails and ask how to go on. Hand over:

- Each round: case, pass or fail, change made.
- The agent's final state, and anything still open.
- Next: a dry run of 20 to 50 calls to internal numbers with `create-batch` or `launch-workflow-campaign` before real customers.

## See also

- `debug-bolna-calls`: how to read one call.
- `audit-agent`: check the config for gaps before the first test call.
- `prompt-writing`: how to change the prompt.
- `agent-from-brief`: build the agent this skill tests.
