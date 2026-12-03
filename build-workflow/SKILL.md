---
name: build-workflow
description: "Build a Bolna workflow from anything from a one-line ask or a business process written in plain text to a full spec with an SOP: fill safe defaults, ask only what can't be guessed, write the definition, then save, validate and fix it until it is clean, and publish only after the user agrees. Use when the user wants a Bolna workflow or calling journey built: who to call, retries, call windows, routing on call outcomes or extractions, APIs, WhatsApp, follow-ups, whether they give one line, a process in their own words (\"call new leads, if interested send WhatsApp, else retry tomorrow\"), a PRD or Notion spec."
license: MIT
compatibility: Requires internet access and a Bolna API key (BOLNA_API_KEY). Works with the Bolna MCP server's workflow tools or the equivalent REST endpoints.
metadata:
  openclaw:
    requires:
      env:
        - BOLNA_API_KEY
    primaryEnv: BOLNA_API_KEY
---

# Build a Workflow

The end state:

- A workflow in the user's Bolna account, built from whatever they gave: one line, a description or a full spec, whose draft validates with no errors, and every warning left is one the user accepted.
- The user has read, in plain words, what the workflow does to a lead, and what it does differently from the spec.
- It is published only if the user said so.

## Rules

- Never invent an agent id, a URL, an auth header, a WhatsApp campaign name or a business number. Ask.
- Never put a real secret in an api node's headers or body: everyone with workflow access can read the definition.
- Never build a workaround or drop a requirement silently. Every one goes in the feasibility table in Step 3.
- Publishing makes the workflow live. Ask before publishing, and never run it or start a campaign as part of this skill.
- Do not create or edit agents. If the spec needs an agent that doesn't exist, stop and say so.

## Tools

| Step | Bolna MCP tool | REST |
|---|---|---|
| Node types and their config | `list_workflow_node_types` | `GET https://api.bolna.ai/workflow-node-types` |
| Agents (ids and names, up to 50 a page) | `list_agents` | `GET https://api.bolna.ai/v2/agent/all` |
| An agent's extractions | `list_dispositions` | |
| Create | `create_workflow` | `POST https://api.bolna.ai/workflows` |
| Read the draft and its revision | `get_workflow_draft` | `GET https://api.bolna.ai/workflows/{id}/draft` |
| Save | `save_workflow_draft` | `PUT https://api.bolna.ai/workflows/{id}/draft` |
| Fix a few nodes | `patch_workflow_draft` | |
| Validate | `validate_workflow` | `POST https://api.bolna.ai/workflows/{id}/validate` |
| Publish | `publish_workflow` | `POST https://api.bolna.ai/workflows/{id}/publish` |

Every REST call takes `Authorization: Bearer $BOLNA_API_KEY`.

## Step 1: Take what the user gives

Build from whatever the user brings: a one-line ask ("call my new leads and retry twice if they don't pick up"), a paragraph, or a full spec. Never require a spec or an SOP, and never send the template to someone who asked for something simple.

- **A short ask:** fill every gap with the defaults below and build. Ask only what no default can answer. [references/examples.md](references/examples.md) has three one-line asks built and validated.
- **A business process in plain text** ("call new leads; if they're interested send the brochure on WhatsApp, if not retry tomorrow at 10; stop after three tries"): split it into steps, and give each step a trigger, an action and an outcome. Map each one to a section of [references/spec-template.md](references/spec-template.md): who is called is input mapping, "if interested" is routing on an extraction, "retry tomorrow at 10" is a retry with a daily window, "send WhatsApp" is a post-call action. Then treat it like a spec. Play the steps back to the user in Step 3 as a numbered list in their words, so they can catch a misread branch.
- **A spec:** check it against the sections in [references/spec-template.md](references/spec-template.md) (goal and scope, input mapping, state variables, start and daily window, pre-call checks, routing, post-call actions, end of day, API notes). A missing section gets a default when one is safe, and a question when a guess could break a path.
- **An SOP or code of conduct** (calling hours, attempt caps, gaps between calls, what the agent must never say), when the user has one or mentions one: it binds the workflow as much as the ask does.

Defaults for anything the user didn't say:

| Gap | Default |
|---|---|
| Who gets called | Each entry's `mobile_number`, declared on the start node as `phone`, required |
| Which agent | The only agent in the account, or the one whose name matches the ask. Ask when several fit or none does |
| Retries asked for, no count or gap | 2 retries, 1 hour apart, on `busy`, `no_answer` and `failed` |
| No retries asked for | None: every call outcome goes to an end node |
| Endings | `completed` ends as success, everything else as failure |
| Timezone | Only when the ask needs local time (a calling window, "next morning"). An Indian business is `Asia/Kolkata`; otherwise ask |
| APIs, WhatsApp, callbacks, extractions | None unless asked for |

Never default an agent when it's ambiguous, a URL, an auth header, a WhatsApp campaign name, a phone number or a business value such as a cap or an amount. Ask.

## Step 2: Read the account

Call `list_workflow_node_types` and `list_agents` (page through with `page_size` 50 until a page comes back short). Before routing on an extraction, check the agent has it with `list_dispositions`. If it doesn't, tell the user the agent needs one (the `bolna-extraction-designer` skill designs it) instead of building a branch validation will reject (`unknown_selected_field`). The node-type catalog is the account's live contract: where it differs from [references/grammar.md](references/grammar.md), follow the catalog. Use only agent ids `list_agents` returns.

## Step 3: Review with the user before building

Tell the user, in plain words, what the workflow will do to a lead or a call: never node ids, JSON or grammar words. Name every default you used so they can change it.

For a short ask, a few lines are enough: who gets called by which agent, what happens on each outcome, the defaults, and any question. If nothing needs an answer, say you are building it with those defaults and go on.

For a spec, show four short lists:

| List | One row per | Status |
|---|---|---|
| **Coverage** | Template section | given, missing, defaulted (name the default), not needed |
| **Feasibility** | Requirement the spec states: each check, rule, branch, wait, API, limit and state update | supported, workaround (say what is different and what it means for a lead), unsupported (say what to do instead) |
| **Compliance** | SOP rule (skip without an SOP) | built (where), needs an answer, agent prompt (only the agent's prompt can enforce what is said on the call; name which agents), not possible, conflict |
| **Questions** | Decision left open, TBD or placeholder | required or safe to guess, with your suggested answer |

Ask the questions, most blocking first, one decision each. Typical required ones: which agent makes each call when several fit (offer agents by name and id), real API URLs and auth, response fields, WhatsApp campaign names, caps. Where the spec and the SOP disagree, plan the stricter rule and ask which wins.

Typical workarounds and limits to flag:

- One retry node loops at most 10 times per contact, for the whole run. Its count never resets per day.
- A data formatter, CSV intake or recording upload job is not a workflow step. It runs outside the workflow.

Build only after the required questions are answered.

## Step 4: Write the definition

Follow [references/grammar.md](references/grammar.md). The points that most often break a real build:

- Keep the spec's own variable names. Node ids are short snake_case (`n_start`, `n_end_paid`), and `entry_node_id` is the start node's id.
- Declare every `entry.<name>` the graph reads in the start node's `fields`. Declare `mobile_number` as `phone`, required, when an agent dials the default recipient.
- Guard any value that can be missing (an optional entry field, a mapped API response or callback value) with `exists` before comparing it, or the case silently never fires.
- Type numbers as `number`, never `string`. `>`, `<` compare numbers only, so compare epoch seconds, never ISO date strings.
- Set `defaults.timezone` whenever the ask names a zone. Outside a calling window, set `state.next_slot` (typed `timestamp`) to `system.current_day_start` plus the opening time in seconds (plus 86400 for tomorrow) and wait on it with a time node `{"at": {"var": "state.next_slot"}}`, as example 2 does.
- Route every `call.status` the spec cares about, and every other outcome to an `end` node. A callback node must route `callback.status == "timeout"`.
- An extraction node's only predecessor is its agent node.
- A loop goes through a `retry` node and never back to the start node.
- Map every agent prompt variable in the agent node's `config.variables`, from data the spec gives.

## Step 5: Save, validate, fix

1. `create_workflow` with the workflow's name. If the user names an existing workflow, use that id instead.
2. `get_workflow_draft` for its `revision`. A published workflow has no draft until the next save (`404`): save with `expected_revision: 0`.
3. `save_workflow_draft` with the definition and `expected_revision`, then `validate_workflow`.
4. Fix every error and save again with the new revision. Change only what each error needs, and never fix an error by dropping a behaviour the spec or SOP asked for.
5. For `unmapped_agent_variable`, map the variable from data the spec gives (declare an entry field if needed, not required unless the spec says every entry has it). If the spec gives nothing, ask, or leave the warning after the user accepts it.

After two fix rounds with errors left, stop and show the user the remaining issues in plain words instead of guessing.

A `409 revision_conflict` on save means someone else saved: read the draft again and reapply the change. The most common issue codes:

| Code | Fix |
|---|---|
| `dangling_target` | A `to` or `on_no_match` points at a node that doesn't exist |
| `unreachable_node` | Nothing routes to the node: wire it in or remove it |
| `unbounded_cycle` | A loop that isn't through a retry node |
| `extraction_position` | Put the extraction node directly after its agent node |
| `unknown_agent` | The agent id isn't in this account |
| `unknown_entry_field` | Declare the `entry.*` field on the start node |
| `system_timezone_missing` | Set `defaults.timezone` |

## Step 6: Hand over

Tell the user, in plain words:

- Who gets called, by which agent, when, how often it retries, and every way a lead ends.
- Every workaround and unsupported item from Step 3, and every warning still on the draft.
- Which SOP rules only the agents' prompts can enforce, and which agents.
- The workflow id.

Publish with `publish_workflow` only after the user agrees. The response carries the new `version`. Publishing an unchanged draft returns `409 already_published`. Runs use the latest published version. To call a list of contacts through it, hand over to `launch-workflow-campaign`.

## See also

- `launch-workflow-campaign`: run the published workflow over a contact list.
- `agent-from-brief`: build the agent a workflow node calls, when none fits.
- `migrate-call-to-workflow`: move code that calls `POST /call` onto a workflow.
- `bolna-extraction-designer`: design the extractions a workflow branches on.
- `bolna-graph-agents`: when the routing belongs inside the call, not between calls.
- Workflow docs: https://www.bolna.ai/docs/workflows/introduction
