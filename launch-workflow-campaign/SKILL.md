---
name: launch-workflow-campaign
description: "Run a published Bolna workflow over a contact list through the Bolna MCP server: create the campaign pinned to a version, get the entries template, turn the user's CSV or sheet into entries, upload and fix rejected rows, start or schedule it only after the user confirms, then monitor progress, pause, resume or abort, and report results by node and outcome. Use when the user wants to launch, run, schedule or monitor a workflow campaign, or call a list of contacts through a workflow, not a single agent batch."
license: MIT
compatibility: Works best with the Bolna MCP server (mcp.bolna.ai) connected; falls back to the REST API with a Bolna API key (BOLNA_API_KEY). Starting a campaign places real calls.
metadata:
  openclaw:
    requires:
      env:
        - BOLNA_API_KEY
    primaryEnv: BOLNA_API_KEY
---

# Launch a Workflow Campaign

A campaign runs one published workflow version over many contacts. Each accepted contact becomes one execution when the campaign starts. The lifecycle is `draft` → `scheduled` → `running` → (`paused` ↔ `running`) → `completed` or `aborted`.

To run one agent over a CSV with no workflow, use `create-batch` instead. To build the workflow first, use `build-workflow`.

## Rules

- Start or schedule only after the user confirms the count of contacts and the time. Always build the campaign as a `draft` first: a campaign created with `scheduled_at` starts by itself and would call contacts before anyone confirmed the count. A running or scheduled campaign places real calls.
- Abort only when the user asks for it by name: it is permanent, and an aborted campaign can't be resumed.
- Never invent contact data or fill a missing phone number.

## Tools

| Step | Bolna MCP tool | REST (`/workflow-campaigns`) |
|---|---|---|
| Find the workflow | `list_workflows`, `get_workflow` | |
| Create | `create_workflow_campaign` | `POST /workflow-campaigns` |
| Entries template | `get_workflow_campaign_entries_template` | `GET /{id}/entries/template` |
| Upload | `upload_workflow_campaign_entries` | `POST /{id}/entries` (CSV or JSON) |
| Check entries | `get_workflow_campaign`, `list_workflow_campaign_entries` | `GET /{id}`, `GET /{id}/entries` |
| Start, pause, resume, abort | `start_workflow_campaign`, `pause_workflow_campaign`, `resume_workflow_campaign`, `abort_workflow_campaign` | `POST /{id}:start`, `:pause`, `:resume`, `:abort` |
| Monitor | `list_workflow_campaign_executions`, `get_workflow_campaign_report`, `get_workflow_campaign_ab_tests` | `GET /{id}/executions`, `/report`, `/ab-tests` |
| One contact's path | `get_workflow_execution` (`view: "summary"`) | |
| Remove a draft | `delete_workflow_campaign` | `DELETE /{id}` |

## Step 1: Pick the workflow and create the campaign

Find the workflow and check it has a published version. If it only has a draft, stop and hand over to `build-workflow` to publish it.

`create_workflow_campaign` with `workflow_id` and a `name`. Leave `version` out to pin the latest published version; publishing later never changes this campaign. Leave `scheduled_at` out: the campaign starts as an empty `draft` that never calls anyone until Step 4.

## Step 2: Shape the entries

`get_workflow_campaign_entries_template` returns the header row the pinned version expects: the system fields `reference_id`, `mobile_number`, `name` and `email`, then every field the workflow's start node declares.

Map the user's columns onto it and show the mapping. Then:

- `mobile_number` in E.164 (`+919876543210`). Ask about numbers without a country code; don't guess one.
- `reference_id`: the user's own contact ID if they have one. It is the contact's identity, so re-uploading a row with the same ID replaces it instead of adding a duplicate.
- Every declared field goes in `custom_fields` on a JSON row, or as its own column in a CSV.
- A column the template doesn't list rejects the whole upload: drop it or ask.

## Step 3: Upload and fix

`upload_workflow_campaign_entries` with the rows (in chunks of a few thousand for big lists; REST takes up to 150,000 rows and 32 MB per upload). Two things can come back:

- **Whole upload rejected** with `unknown_field` or `missing_required_field`: nothing was saved. Fix the columns and upload again.
- **Per-row failures** such as `invalid_phone`, `invalid_field_type` or `missing_required_value`: the good rows were accepted. Show the failed rows with their reason, fix them with the user, and re-upload only those; corrected rows replace the failed ones.

Then `get_workflow_campaign` and confirm the count of pending entries.

## Step 4: Start

Show the user: workflow and version, number of pending entries, and when it starts. On a yes:

- **Now:** `start_workflow_campaign`.
- **Later:** don't start the draft by hand at that time (that depends on this session still running). Create a new campaign with `scheduled_at` (a timestamp with a timezone offset, at least 15 minutes ahead so the re-upload finishes first) and the same pinned `version`, re-upload the exact rows the user approved, and check `get_workflow_campaign` shows the same count. The schedule exists only after the user's yes. Then delete the old draft, only after the user agrees.

Entries can still be added while the campaign is `scheduled` or `running`.

## Step 5: Monitor and control

- **Progress:** `get_workflow_campaign` for totals by state.
- **Results:** `get_workflow_campaign_report`: executions by status, `termination_reasons` keyed by the workflow's end-node labels, and a per-node funnel of attempts.
- **A/B tests:** `get_workflow_campaign_ab_tests` compares agent versions on every agent node with a version split.
- **One contact:** `list_workflow_campaign_executions` filtered by `status` or `outcome`, then `get_workflow_execution` with `view: "summary"`. For the call itself, take the call's execution ID to `debug-bolna-calls`.
- **Pause** stops new dispatches; waits already running hold. **Resume** continues. **Abort** stops every execution before its next action, permanently.

If many contacts fail at the same node, pause, find the cause on one execution, fix the workflow or agent, and resume. A fixed workflow needs a new campaign, because this one stays on its pinned version.

## See also

- `build-workflow`: build and publish the workflow.
- `create-batch`: one agent over a CSV, no workflow.
- `debug-bolna-calls`: why a call inside the campaign went wrong.
- Docs: [Workflow campaigns](https://www.bolna.ai/docs/workflows/campaigns).
