---
name: agent-from-brief
description: "Turn a plain-language brief into a live Bolna voice agent in one guided flow: ask only what can't be inferred, write the prompt in the prompt-writing format, pick voice, transcriber and telephony from what the account has, create the agent through the Bolna MCP server after the user agrees, read it back, and offer one test call. Use when the user describes a calling bot or voice agent they want built (\"build me an agent that calls new leads in Hindi and books a demo\") rather than handing over a finished config."
license: MIT
compatibility: Works best with the Bolna MCP server (mcp.bolna.ai) connected; falls back to the REST API with a Bolna API key (BOLNA_API_KEY).
metadata:
  openclaw:
    requires:
      env:
        - BOLNA_API_KEY
    primaryEnv: BOLNA_API_KEY
---

# Agent from a Brief

The end state: an agent in the user's account that matches their brief, whose prompt follows the `prompt-writing` format, whose config the user approved, and which they can test with one call.

This skill drives the flow. `prompt-writing` owns the prompt format and `create-agent` owns the config fields: read them when this file points to them, don't restate them.

## Rules

- Never create the agent before the user has seen the summary in Step 4 and said yes.
- Never invent a phone number, webhook URL, API endpoint or business fact (prices, policies, addresses). Ask, or leave it out.
- Use only providers, voices and numbers the account returns. A provider that isn't connected and isn't a Bolna default needs `add-provider` first.
- A test call is a real call that spends balance. Place it only when the user gives the number and says go.

## Tools

| Step | Bolna MCP tool | REST fallback |
|---|---|---|
| Connected providers | `list_providers` | `GET /providers` |
| Voices | `list_voices`, `list_tts_providers` | `GET /api/v1/voice-config/tts/voices` |
| Numbers | `list_phone_numbers` | `GET /phone-numbers/all` |
| Create | `create_agent` | `POST /v2/agent` |
| Read back | `get_agent`, `list_agent_variables` | `GET /v2/agent/{agent_id}` |
| Test call | `start_outbound_call` | `POST /call` |

REST calls go to `https://api.bolna.ai` with `Authorization: Bearer $BOLNA_API_KEY`.

## Step 1: Read the brief

Pull out what the brief already says. Most briefs answer most of these:

| Item | Infer from | Ask when |
|---|---|---|
| Goal of the call | "book a demo", "confirm the order" | Never clear: ask once |
| Direction | "calls leads" = outbound, "answers support" = inbound | Both are plausible |
| Language(s) | Named languages, the market ("Indian SMB owners" = Hindi + English) | No hint at all |
| Agent name and gender | Brief, else pick one and say so | Never ask; it's a default |
| Caller data the agent gets | "we know their name and plan" = `{customer_name}`, `{plan}` | The prompt needs a fact the brief doesn't say where it comes from |
| What ends the call | Goal reached, caller declines, wrong person | Never ask; use the defaults below |
| Transfer, booking, API lookups | "hand over to sales", "check order status" | A tool is needed: get the number or endpoint, then use `setup-tools` or `build-integration` |
| Post-call data | "mark hot leads", "capture the slot" | Use `bolna-extraction-designer` after creation |

Ask every open question in one message, most blocking first. If nothing blocks, say which defaults you used and go on.

## Step 2: Read the account

Call `list_providers` and `list_phone_numbers`. For voices, call `list_tts_providers` with the call's `language` (`en`, `hi`, ...), then `list_voices` with the provider's `id`, the model's `id` and the same `language`. All three are required, and both IDs are the UUIDs: passing the model slug (`model_id`, e.g. `eleven_turbo_v2_5`) returns no voices. In the agent's `synthesizer`, use the voice's `voice_id` and `name` with the model slug. Pick:

| Choice | Default |
|---|---|
| LLM | `openai` `gpt-4.1-mini`, `temperature` 0.2, `max_tokens` 150 |
| Transcriber | English: `deepgram` `nova-3`. Hindi or another Indian language: `sarvam`. Endpointing 250 ms |
| Voice | A voice from `list_voices` in the call's language and the agent's gender. Indian languages: a Sarvam or ElevenLabs multilingual voice |
| Telephony | The provider of the number the agent will use. Never mix: an agent on `plivo` can't call from a Twilio number |
| Call controls | `hangup_after_silence` 10, `call_terminate` 300, `number_of_words_for_interruption` 2 |
| End of call | `hangup_after_LLMCall` `true`, with a `call_cancellation_prompt` that names the end conditions from Step 1 (goal reached, caller declines, wrong person). It defaults to `false`, and then the agent never ends the call itself: it waits for silence or `call_terminate` |

Multilingual agents (one call switching languages) follow `create-agent` § Multilingual agents.

## Step 3: Write the prompt

Follow `prompt-writing` exactly: numbered sections, static modules copied verbatim, Hindi first then English for Indian-language lines, FAQ in YAML. Every `{variable}` in the prompt or welcome message must be data the user said they have; list them for the user, because they must be passed in `user_data` on each call.

If the Bolna MCP server exposes the `design_voice_prompt` prompt, you may use it for the draft, then check it against `prompt-writing`.

## Step 4: Show the summary and get a yes

Show, in plain words, before any write:

- What the agent does on a call, start to finish, and how the call ends.
- Language, voice, transcriber, LLM and telephony provider, with the number it will use.
- The variables each call must pass.
- When the agent ends the call (the `call_cancellation_prompt` wording).
- Every default you chose, so the user can change it.
- The full prompt, in a collapsible block or a file if it is long.

Change what the user asks and show only the changed parts again.

## Step 5: Create and read back

1. Build the body as `create-agent` § Request shape shows: one `conversation` task, `pipelines: [["transcriber", "llm", "synthesizer"]]` (array of arrays), the prompt under `agent_prompts.task_1.system_prompt`, and `hangup_after_LLMCall` plus `call_cancellation_prompt` in `task_config`.
2. `create_agent`. It returns `agent_id` (REST returns `200` with `status: created`).
3. `get_agent` and check the saved config matches what you showed. `list_agent_variables` must list exactly the variables from Step 3.
4. If a fix is needed, `update_agent` takes the name, welcome message, prompt, webhook URL, voice, telephony provider and calling guardrails. Anything else (`task_config`, transcriber, LLM, tools) needs the full update `PUT /v2/agent/{agent_id}` or the dashboard.

## Step 6: Hand over and test

Give the user the `agent_id`, where to find it in the [dashboard](https://platform.bolna.ai), and the variables to pass. Then offer one test call to their own number with `start_outbound_call` and sample `user_data`. If that request times out, check `list_agent_executions` before retrying so the user isn't called twice. Once it ends, hand the execution ID to `test-agent` to review the call and tune the agent.

## See also

- `prompt-writing`: the prompt format this skill must follow.
- `create-agent`: every config field, multilingual and knowledge-base agents.
- `test-agent`: call, review and improve the agent in a loop.
- `audit-agent`: check a finished agent's config for gaps before go-live.
- `setup-tools`, `build-integration`: give the agent actions (transfer, booking, your APIs).
