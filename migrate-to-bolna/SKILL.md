---
name: migrate-to-bolna
description: "Migrate existing voice AI platforms (ElevenLabs Conversational AI, Vapi, LiveKit Agents, or Pipecat) to Bolna end-to-end: agents, graph agents/workflows, multilingual configs, tools, knowledge bases, post-call dispositions, BYOK provider keys, SIP trunks (/trunk/*), phone numbers, batches, webhooks, and client SDK cutover. Use when a user wants to move from ElevenLabs, Vapi, LiveKit, or Pipecat to Bolna."
license: MIT
compatibility: Requires internet access, a Bolna API key (BOLNA_API_KEY), and either a source API key (ELEVENLABS_API_KEY, VAPI_API_KEY, LIVEKIT_API_KEY/LIVEKIT_API_SECRET) or a local LiveKit/Pipecat codebase.
metadata:
  openclaw:
    requires:
      env:
        - BOLNA_API_KEY
    primaryEnv: BOLNA_API_KEY
---

# Migrate to Bolna (ElevenLabs, Vapi, LiveKit, Pipecat)

Move an entire voice AI setup — not just prompts — from ElevenLabs, Vapi, LiveKit, or Pipecat onto Bolna, with a clear report of what migrated cleanly, what needs review, and what didn't carry over.

## Rules

- Always run a **dry run** first and show the gap report before creating resources on Bolna.
- Never paste or commit API keys into files. Read them from environment variables (`BOLNA_API_KEY`, `ELEVENLABS_API_KEY`, `VAPI_API_KEY`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`).
- Keep the source platform live until test calls on Bolna succeed and carrier SIP / webhook cutover is verified.
- For SIP trunks, always target Bolna's current `/trunk/*` API (`telephony_provider: "trunk"`), not legacy `/sip-trunks`.

## Step 1: Run a dry-run with `@bolna/migrate`

```bash
# ElevenLabs
ELEVENLABS_API_KEY="$ELEVENLABS_API_KEY" BOLNA_API_KEY="$BOLNA_API_KEY" \
  npx -y @bolna/migrate --from elevenlabs --dry-run

# Vapi
VAPI_API_KEY="$VAPI_API_KEY" BOLNA_API_KEY="$BOLNA_API_KEY" \
  npx -y @bolna/migrate --from vapi --dry-run

# LiveKit (local repo + optional LiveKit SIP/Phone API)
LIVEKIT_URL="$LIVEKIT_URL" LIVEKIT_API_KEY="$LIVEKIT_API_KEY" LIVEKIT_API_SECRET="$LIVEKIT_API_SECRET" \
  BOLNA_API_KEY="$BOLNA_API_KEY" \
  npx -y @bolna/migrate --from livekit --path . --dry-run

# Pipecat (local repo + Pipecat Flows YAML/NodeConfig)
BOLNA_API_KEY="$BOLNA_API_KEY" \
  npx -y @bolna/migrate --from pipecat --path . --dry-run
```

If Bolna MCP is connected (`migrate_preview` / `migrate_apply`), you can run API-driven migrations (ElevenLabs, Vapi, LiveKit SIP) directly via MCP tools without installing the CLI.

## Step 2: Review the plan and gap report

Inspect `./bolna-migration-out/migration-report.md` with the user before applying:

| Source feature | Bolna target | Watch-outs |
|---|---|---|
| Prompt & welcome variables `{{var}}` | `{var}` | Auto-converted; pass values in `user_data` on `POST /call`. |
| ElevenLabs Workflows / Vapi Squads / LiveKit handoffs / Pipecat Flows | `graph_agent` | Beta feature — pass `--no-beta` or let the CLI fall back to `simple_llm_agent` if the account lacks access. |
| ElevenLabs `language_presets` | `multilingual_config` | Per-language prompt + STT + TTS carried over. |
| ElevenLabs `data_collection` & `evaluation` / Vapi `analysisPlan` | `POST /dispositions/bulk` (plus built-in Call Summary) | Typed validation (`numeric`, `boolean`, `email`, `regex`, `timestamp`) + categorical `objective_options`. Custom summary prompts map to a disposition; legacy `summarization` tasks are retired. |
| Knowledge bases (URLs, PDFs, text) | `POST /knowledgebase` | Plain text/MD docs are auto-rendered to PDF (<=20 MB) and polled until `processed`. |
| BYOK provider keys | `POST /providers` | Source APIs mask secrets; export missing keys or add them in Bolna Dashboard -> Developers -> Provider Keys. |
| SIP trunks & DIDs | `/trunk/trunks`, `/gateways`, `/ip-acls`, `/numbers` | Transport must be `udp` or `tcp` (`tls` rejected with 422). Pull Bolna edge IPs/domain from `GET /trunk/pop`. |
| MCP servers / client-side tools / local Python-TS handlers | Unsupported natively on Bolna agents | Refactor into HTTP endpoints and attach as `custom_task` tools (see Step 4). |
| Platform-hosted numbers (Vapi Free, LiveKit Numbers) | Manual | Port to a BYOT carrier or buy a replacement via `POST /phone-numbers/buy`. |

## Step 3: Apply the migration

Once the user approves the dry-run report:

```bash
npx -y @bolna/migrate --from <platform> --apply [--path .] [--sub-account "Migrated"]
```

The CLI creates resources in dependency order (sub-account -> provider keys -> knowledge bases -> agents -> dispositions -> SIP trunks & DIDs -> inbound wiring -> batches) and writes `./bolna-migration-out/manifest.json`.

- Re-running with `--manifest ./bolna-migration-out/manifest.json` is idempotent.
- To undo all created Bolna resources: `npx -y @bolna/migrate --rollback ./bolna-migration-out/manifest.json`.

## Step 4: Refactor codebase integrations (LiveKit, Pipecat, or app servers)

When working inside the user's repo:

1. **Local tool handlers (`@function_tool` / `FunctionSchema`)**: Start from `./bolna-migration-out/bolna_tools_server.py` (or add routes to their existing backend), deploy behind HTTPS, and attach each route as a Bolna `custom_task` tool (`setup-tools`).
2. **Outbound call triggers**: Replace ElevenLabs/Vapi/LiveKit/Pipecat dial calls with `POST https://api.bolna.ai/call` (`make-call`).
3. **Webhooks**: Whitelist Bolna's webhook IPs (`13.203.39.153`, `13.126.9.249`, `13.202.133.53`) and wait for `status === "completed"` (not `call-disconnected`) before reading `transcript`, `recording_url`, `total_cost`, and `extracted_data`.
4. **Frontend / mobile embeds**: Swap ElevenLabs widget, Vapi Web SDK, LiveKit Client, or Pipecat RTVI for `@bolna/web-call` (or `@bolna/web-call-react-native`, `bolna_web_call` Flutter, iOS SwiftPM, Android SDK).
5. **SIP carrier cutover**: Follow `./bolna-migration-out/sip-cutover-checklist.md` using the live values from `GET /trunk/pop`.

## Step 5: Verify on the user's own number

1. Place a test call to a number the user owns (`make-call`).
2. Confirm voice, latency, tool calls, and `extracted_data` via `GET /executions/{execution_id}`.
3. Cut over inbound DIDs / SIP origination URI only after the test call succeeds.

## See also

- `create-agent` — Bolna v2 agent config schema and `task_config` tuning.
- `bolna-graph-agents` — multi-step node/edge graph flows.
- `create-disposition` — post-call structured extraction.
- `setup-tools` — HTTP `custom_task`, `transfer_call`, Cal.com, and DTMF.
- `setup-sip-trunk` — BYOT SIP trunking setup and troubleshooting.
