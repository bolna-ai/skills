# Workflow build spec template

The sections a spec needs before it can be built. Ask the user for any required section their document doesn't cover. Section 10 is optional.

````markdown
# <Workflow name>: Bolna Build Spec

## 1. Goal and scope
What the workflow does and for whom, who is called first, when a lead exits (paid, a terminal outcome, a day
limit), the timezone for all time logic (e.g. IST, Asia/Kolkata) and the call window (e.g. 08:10 to 18:45 only).

## 2. Input mapping
| CSV column | Use |
|---|---|
| mobile_number | The number every agent dials |
| user_name | Agent variable |

## 3. State variables (per lead)
| Variable | Notes |
|---|---|
| dials_today | +1 after every call, reset at end of day |

## 4. Start, entry and daily window
1. Start node.
2. Entry steps (an API that prepares the lead, an entry filter) and what happens when each fails.
3. Time gate: when calls are allowed, and what a run outside the window does.

## 5. Pre-call checks (in order)
Check 1: <rule> (e.g. dials_today < 10). If it fails: <what happens>.

## 6. Routing
| Disposition(s) | Action | Agent (id) |
|---|---|---|
| (no prior disposition) | First call | <agent id> |

## 7. Post-call actions (in order)
1. Wait for the call's disposition (with a timeout).
2. APIs to call after the call, and the fields they send.
3. State to update.

## 8. End of day
What resets each day, when the next day starts, and when a lead leaves the loop. Write "None" for a one-day run.

## 9. API notes
Base URLs (test and production), headers and auth, each endpoint with its request and response fields, and how a
failure is retried. Write "None" when no API is called.

## 10. Open items to confirm before building
- <anything still TBD>
````
