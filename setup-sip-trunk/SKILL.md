---
name: setup-sip-trunk
description: "Connect your own SIP carrier to Bolna with the current SIP trunks API (/trunk): create the trunk, add the carrier's signalling IPs for inbound and gateways for outbound, add numbers with their destination keys, configure Bolna's edge values at the carrier, assign agents, switch agents to the trunk telephony provider, and verify with echo test calls that need no agent. Works through the Bolna MCP server's trunk tools or the REST API. Use for Twilio Elastic SIP, Plivo Zentrunk, Telnyx, Vobiz, Airtel, Acefone or any SIP carrier, and when moving off Legacy SIP trunks (/sip-trunks)."
license: MIT
compatibility: Works best with the Bolna MCP server (mcp.bolna.ai) connected; falls back to the REST API with a Bolna API key (BOLNA_API_KEY).
metadata:
  openclaw:
    requires:
      env:
        - BOLNA_API_KEY
    primaryEnv: BOLNA_API_KEY
---

# Connect a SIP Trunk

A SIP trunk lets Bolna agents make and take calls on the user's own carrier and numbers. The end state: a trunk whose health is `ready`, numbers that ring the right agent inbound, and agents that call out with a trunk number as caller ID.

Use only the `/trunk` API and the `trunk` telephony provider. The `/sip-trunks` endpoints and the `sip-trunk` provider are Legacy SIP trunks: don't use them for new setups. To move an existing legacy trunk, follow [Migrate to SIP trunks](https://www.bolna.ai/docs/migrating-to-sip-trunks/overview).

## Rules

- Read Bolna's edge values (SIP domain, IPs, port, transports, RTP range) from `get_trunk_connection_details` every time. Never hard-code them.
- Never ask for the carrier password in chat or accept it there. The user sets it themselves in the dashboard or at the carrier.
- `delete_trunk` and `remove_number_from_trunk` stop live calls on those numbers: run them only when the user asks by name.
- Place a test call (`start_trunk_test_call`, `start_outbound_call`) only to a number the user gives you for testing, and only after they say go. Never call customer numbers from this skill.
- Switching an agent to `telephony_provider: "trunk"` changes how its live calls are placed: say which agent it is and get a yes first.

## Tools

| Step | Bolna MCP tool | REST |
|---|---|---|
| Bolna's edge values | `get_trunk_connection_details` | `GET /trunk/pop` |
| Create, read, change | `create_trunk`, `get_trunk`, `list_trunks`, `update_trunk` | `POST`, `GET`, `PATCH /trunk/trunks[/{id}]` |
| Inbound: carrier IPs | `add_trunk_carrier_ip`, `remove_trunk_carrier_ip` | `/trunk/trunks/{id}/ip-acls` |
| Outbound: gateways | `add_trunk_gateway`, `remove_trunk_gateway` | `/trunk/trunks/{id}/gateways` |
| Numbers | `add_number_to_trunk`, `remove_number_from_trunk` | `/trunk/trunks/{id}/numbers` |
| Inbound agent per number | `assign_trunk_number_agent` | `PATCH /trunk/numbers/{number_id}` |
| Agent on the trunk | `update_agent` with `telephony_provider: "trunk"` | `PATCH /v2/agent/{agent_id}` |
| Echo tests, no agent | `start_trunk_test_call`, `get_trunk_test_call`, `arm_trunk_inbound_test`, `get_trunk_inbound_test`, `disarm_trunk_inbound_test` | |
| Recent calls with SIP codes | `list_trunk_calls` | `GET /trunk/trunks/{id}/calls` |

Every `/trunk` write returns `200`, including creates. Unknown fields in a body return `422`.

## Step 1: Gather

Ask in one message:

- Carrier, and whether the trunk is for inbound, outbound or both.
- Inbound: the carrier's signalling IPs (public IPv4 or CIDR no broader than `/16`, up to 32).
- Outbound: the carrier's SIP host (IPv4 or DNS name) and port, and whether it authenticates by IP or with a username and password.
- The numbers, in E.164, and how the carrier sends the called number (with `+`, digits only, or a national format).
- Which agent answers each number, and which agents call out.

Carrier-specific steps are in the [carrier guides](https://www.bolna.ai/docs/sip-trunking/carriers).

## Step 2: Create the trunk

`create_trunk` with a `name`. Defaults: transport `udp`, codecs `PCMU,PCMA`, 10 channels. Transport is `udp` or `tcp` only; `tls` is rejected. Codecs are a subset of `PCMU` and `PCMA`. Set `auth_username` and `auth_password` only if the carrier challenges outbound calls, and set both together.

Then add, as needed:

- **Inbound:** each carrier IP with `add_trunk_carrier_ip`. With no carrier IPs, Bolna refuses every inbound call with SIP `403`.
- **Outbound:** each gateway with `add_trunk_gateway` (`host`, `port` default `5060`, `priority`, lowest tried first; up to 8). Set `outbound_leading_plus_enabled` on the trunk if the carrier expects `+` on dialled numbers.

## Step 3: Add numbers

`add_number_to_trunk` with `e164` (`^\+[1-9]\d{6,14}$`) and `destination_key`: the called number as the carrier puts it in the Request-URI, without the `+`. It is required on the REST API (a missing or empty value returns `422`), so send the number's digits explicitly, or the carrier's national format if that is what it sends. Only the MCP tool fills it in, with the number's digits, when you leave it out. A number can be live on only one trunk: a duplicate returns `409 number_taken`.

## Step 4: Configure the carrier

Call `get_trunk_connection_details` and give the user the values to set at the carrier:

- **Inbound (origination):** send calls to Bolna's SIP domain and port, over a transport the edge lists; E.164 numbers; `PCMU`/`PCMA`; DTMF as RFC 2833. Assign the numbers to this origination trunk at the carrier.
- **Outbound (termination):** allowlist every Bolna signalling IP returned, and allow RTP on the returned port range in both directions.

## Step 5: Wire agents

- **Inbound:** `assign_trunk_number_agent` per number, or set `default_inbound_agent_id` on the trunk. A call goes to the number's agent, else the trunk's default, else it is refused with SIP `404`.
- **Outbound:** `update_agent` with `agent_config.telephony_provider: "trunk"`. Every `start_outbound_call` from that agent must pass a trunk number as `from_phone_number`. A number that isn't on an active, outbound-enabled trunk fails the call with `Calling from_number is not on an outbound-enabled trunk.`

## Step 6: Verify

1. **Echo tests, no agent and no Bolna charge:** `start_trunk_test_call` to the user's phone, then `get_trunk_test_call`; for inbound, `arm_trunk_inbound_test`, have the user dial a trunk number within 5 minutes, then `get_trunk_inbound_test`. Up to 5 tests per trunk every 10 minutes.
2. **Agent calls:** one inbound call to each number and one `start_outbound_call`. Read them with `list_trunk_calls` and `debug-bolna-calls`.
3. `get_trunk`: health moves from `waiting_for_carrier` to `ready` after real traffic.

## Troubleshooting

| Symptom | Check |
|---|---|
| Inbound refused with `403` | The carrier's source IP isn't on the trunk's carrier IPs, or the trunk is inactive or inbound is off |
| Inbound refused with `404` | No agent on the number and no `default_inbound_agent_id`, or the called number matches neither `e164` nor `destination_key` |
| Outbound fails at once | Agent not on `trunk`, or `from_phone_number` isn't on an outbound-enabled trunk |
| Outbound `401`/`407` | Carrier wants credentials: set `auth_username` and `auth_password` together |
| Connects, no audio | RTP blocked: allow the RTP range from `get_trunk_connection_details` both ways; turn off carrier silence suppression (Bolna hangs up after 60 s without RTP) |
| Keypad ignored | Carrier must send DTMF as RFC 2833 |

The SIP codes and causes are in [SIP trunk troubleshooting](https://www.bolna.ai/docs/sip-trunking/troubleshooting).

## See also

- `debug-bolna-calls`: a trunk call that connected but went wrong.
- `audit-agent`: checks a `trunk` agent has a trunk number.
- `manage-phone-numbers`, `setup-inbound`: numbers bought through Bolna instead.
- Docs: [SIP trunks](https://www.bolna.ai/docs/sip-trunking/overview), [SIP trunks API](https://www.bolna.ai/docs/api-reference/trunks/overview).
