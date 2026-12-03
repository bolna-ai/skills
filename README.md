# Bolna Skills

Official Agent Skills for [Bolna Voice AI](https://bolna.ai). Teach your AI coding assistant — Claude Code, Cursor, Codex, or any tool that supports the Agent Skills format — to build, deploy, and operate production voice agents in one command.

## Install

```bash
npx skills add bolna-ai/skills
```

For a specific tool:

```bash
npx skills add bolna-ai/skills -a claude-code
npx skills add bolna-ai/skills -a cursor
npx skills add bolna-ai/skills -a codex
```

Just one skill:

```bash
npx skills add bolna-ai/skills --skill create-agent
```

## Setup

Get your API key from the [Bolna Dashboard → Developers](https://platform.bolna.ai) and export it:

```bash
export BOLNA_API_KEY="..."
```

That's it. Your AI assistant now knows how to use Bolna.

### Use with the Bolna MCP server

Skills tell your assistant *what to do*; the [Bolna MCP server](https://www.bolna.ai/docs/mcp-server) lets it *do it* in your account: read calls, create agents, edit workflows. With both, skills call MCP tools such as `get_execution_debug`, `create_agent` and `patch_workflow_draft`, and fall back to the REST API without it.

Connect the server with the [MCP quickstart](https://www.bolna.ai/docs/mcp-quickstart). [`.mcp.example.json`](.mcp.example.json) is a ready config for clients that launch local servers.

## What you can do

Once installed, ask your AI assistant things like:

- *"Create a Hindi voice agent for appointment booking using Plivo and Sarvam."*
- *"Place a test call to +91… and pass `customer_name: Priya` as user_data."*
- *"Upload `leads.csv` as a Bolna batch campaign and monitor it until done."*
- *"My Bolna call has a long silence before each response — debug it."*
- *"Build me an agent that calls new leads in Hindi and books a demo."*
- *"Why did execution `e7c1…` hang up after 20 seconds?"*
- *"Audit my collections agent before we go live."*
- *"Here's our OpenAPI spec: let the agent look up orders and cancel them."*
- *"Call new leads; if interested send WhatsApp, else retry tomorrow at 10. Build it as a workflow and run it over `leads.csv`."*
- *"Build a graph agent for payment confirmation with real-time event injection."*
- *"Add post-call dispositions for lead quality and customer sentiment to my agent."*
- *"Set up an inbound IVR that routes sales / support / billing to three different agents."*
- *"Bring my Twilio Elastic SIP trunk to Bolna for outbound calling on my own numbers."*

The right skill loads automatically based on what you ask.

## Skills

### Build agents

| Skill | What it does |
|---|---|
| `setup-api-key` | Generate, store, and verify your `BOLNA_API_KEY`. |
| `add-provider` | Bring your own OpenAI, Anthropic, Azure, ElevenLabs, Cartesia, Sarvam, Deepgram, Twilio, Plivo, Vobiz, or Exotel credentials. |
| `create-agent` | Create a voice agent end-to-end: LLM + voice + transcriber + telephony, with knowledge bases, function tools, and semantic routes. |
| `manage-agents` | List, update, delete, or stop queued calls for an agent. |
| `agent-from-brief` | Describe the agent in plain words: it asks only what's missing, writes the prompt, picks voice and telephony from your account, creates the agent after you agree, and offers a test call. |
| `prompt-writing` | Author production voice prompts — sectioned structure, Hindi-first/English-second scripted lines, FAQ in YAML, multilingual entries with per-language STT/TTS. |

### Make calls

| Skill | What it does |
|---|---|
| `make-call` | Place a single outbound call — immediate or scheduled, with dynamic variables, voice overrides, and auto-retry. |
| `create-batch` | Run CSV-driven outbound campaigns at scale. Schedule, monitor, stop. |
| `migrate-call-to-workflow` | Move an existing `/call` integration onto a workflow: retries, routing and scheduling move into Bolna, and the code switches to the run endpoint. |
| `build-workflow` | Build a workflow from a one-line ask, a process described in plain text, or a full spec and SOP: fill safe defaults, ask what's left open, then save, validate, fix and publish once you agree. |
| `launch-workflow-campaign` | Run a published workflow over a contact list: entries template, upload and fix rejected rows, start or schedule, then monitor, pause and report. |
| `setup-inbound` | Wire phone numbers to agents. Includes IVR menus, caller identification, and multilingual auto-switching. |
| `manage-phone-numbers` | Search and buy US (Twilio) or India (Plivo, Vobiz) numbers. |
| `setup-sip-trunk` | Connect your own carrier with SIP trunks (`/trunk`): carrier IPs, gateways, numbers, agents, and echo test calls. Twilio, Plivo, Telnyx, Vobiz, Airtel and any SIP carrier. |

### Monitor and improve

| Skill | What it does |
|---|---|
| `get-executions` | Pull transcripts, recordings, costs, hangup codes, and raw logs from any call. |
| `setup-webhook` | Stream call updates to your backend in real time for CRM sync and dashboards. |
| `create-disposition` | Extract structured data from every transcript: lead quality, appointment times, sentiment, consent captured. |
| `bolna-extraction-designer` | Design the actual extraction prompt and condition text for a disposition — categories, a 7-part prompt skeleton, naming conventions, archetypes, and anti-patterns. Pairs with `create-disposition`, which covers the API/field mechanics. |
| `manage-violations` | List compliance flags and submit evidence files for review. |
| `debug-bolna-calls` | Give it an execution ID: it reads the call's debug bundle, follows the Debugging runbook, and names the cause, the evidence and the field to change. |
| `test-agent` | Call, read, fix, call again: test calls to your phone, a fixed list of awkward cases, one change per round. |
| `audit-agent` | Read-only config check with pass, warn or fail per item: timeouts, telephony mismatch, webhook, dispositions, prompt variables, recent failure rates. |

### Advanced

| Skill | What it does |
|---|---|
| `bolna-graph-agents` | Build deterministic, node-based call flows with LLM, expression, and event-driven transitions. Push real-time events into live calls. |
| `build-integration` | OpenAPI spec in: custom functions for the agent and a webhook receiver (FastAPI or Express) out. |
| `setup-tools` | Give agents function-calling tools: live transfer, Cal.com booking, any HTTP API, and DTMF keypad input. |
| `create-knowledgebase` | Add RAG over PDFs or URLs, including multilingual document support. |
| `manage-subaccounts` | Multi-tenant workspaces for agencies and enterprise teams (auto-provisioned API keys). |
| `migrate-to-bolna` | Migrate full voice platforms from ElevenLabs, Vapi, LiveKit, or Pipecat to Bolna (agents, graph flows, tools, KBs, dispositions, SIP trunks, batches, SDK cutover). |

## Resources

- [Bolna docs](https://docs.bolna.ai)
- [Dashboard](https://platform.bolna.ai)
- [API reference](https://docs.bolna.ai/api-reference/introduction)
- Issues and questions → [github.com/bolna-ai/skills/issues](https://github.com/bolna-ai/skills/issues)

## License

MIT
