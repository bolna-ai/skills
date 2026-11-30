# One-line asks, built

Each definition below validates with no errors or warnings. Replace `<agent id>` with an id from `list_agents`.

## "Call my new leads and retry twice if they don't pick up"

Defaults used: 2 retries 1 hour apart on busy, no answer and failed; connected ends as success, everything else as failure.

```json
{
  "entry_node_id": "n_start",
  "on_no_match": "n_end_failed",
  "nodes": [
    {
      "id": "n_start",
      "type": "start",
      "config": {
        "trigger": {
          "kind": "manual"
        },
        "fields": [
          {
            "name": "mobile_number",
            "type": "phone",
            "required": true
          }
        ]
      },
      "cases": [
        {
          "when": {
            "always": true
          },
          "then": {
            "to": "n_call"
          }
        }
      ]
    },
    {
      "id": "n_call",
      "type": "agent",
      "config": {
        "agent_id": "<agent id>",
        "variables": {
          "name": {
            "value": {
              "var": "entry.name"
            }
          }
        }
      },
      "cases": [
        {
          "when": {
            "cmp": "in",
            "left": {
              "var": "call.status"
            },
            "right": {
              "const": [
                "completed"
              ]
            }
          },
          "then": {
            "to": "n_end_done"
          }
        },
        {
          "when": {
            "cmp": "in",
            "left": {
              "var": "call.status"
            },
            "right": {
              "const": [
                "busy",
                "no_answer",
                "failed"
              ]
            }
          },
          "then": {
            "to": "n_retry"
          }
        }
      ],
      "on_no_match": "n_end_failed"
    },
    {
      "id": "n_retry",
      "type": "retry",
      "config": {
        "target_node_id": "n_call",
        "attempts": [
          {
            "delay": {
              "hours": 1
            }
          },
          {
            "delay": {
              "hours": 1
            }
          }
        ]
      },
      "cases": [
        {
          "when": {
            "always": true
          },
          "then": {
            "to": "n_end_failed"
          }
        }
      ]
    },
    {
      "id": "n_end_done",
      "type": "end",
      "config": {
        "label": "connected",
        "outcome": "success"
      }
    },
    {
      "id": "n_end_failed",
      "type": "end",
      "config": {
        "label": "not_reached",
        "outcome": "failure"
      }
    }
  ]
}
```

## "Call customers between 10am and 6pm IST, and if they're busy try again after 30 minutes, at most 3 times"

A lead that arrives outside 10:00-18:00 waits until 10:00. The retries are 30 minutes apart and don't re-check the window, so a retry after a 17:50 call lands at 18:20: say so in the review.

```json
{
  "entry_node_id": "n_start",
  "on_no_match": "n_end_failed",
  "defaults": {
    "timezone": "Asia/Kolkata"
  },
  "nodes": [
    {
      "id": "n_start",
      "type": "start",
      "config": {
        "trigger": {
          "kind": "manual"
        },
        "fields": [
          {
            "name": "mobile_number",
            "type": "phone",
            "required": true
          }
        ]
      },
      "cases": [
        {
          "when": {
            "cmp": "<",
            "left": {
              "var": "system.current_hour"
            },
            "right": {
              "const": 10
            }
          },
          "then": {
            "to": "n_wait",
            "effects": [
              {
                "set_value": {
                  "state.next_slot": {
                    "value": {
                      "op": "+",
                      "args": [
                        {
                          "var": "system.current_day_start"
                        },
                        {
                          "const": 36000
                        }
                      ]
                    },
                    "type": "timestamp"
                  }
                }
              }
            ]
          }
        },
        {
          "when": {
            "cmp": ">=",
            "left": {
              "var": "system.current_hour"
            },
            "right": {
              "const": 18
            }
          },
          "then": {
            "to": "n_wait",
            "effects": [
              {
                "set_value": {
                  "state.next_slot": {
                    "value": {
                      "op": "+",
                      "args": [
                        {
                          "var": "system.current_day_start"
                        },
                        {
                          "const": 122400
                        }
                      ]
                    },
                    "type": "timestamp"
                  }
                }
              }
            ]
          }
        },
        {
          "when": {
            "always": true
          },
          "then": {
            "to": "n_call"
          }
        }
      ]
    },
    {
      "id": "n_wait",
      "type": "time",
      "config": {
        "at": {
          "var": "state.next_slot"
        }
      },
      "to": "n_call"
    },
    {
      "id": "n_call",
      "type": "agent",
      "config": {
        "agent_id": "<agent id>",
        "variables": {
          "name": {
            "value": {
              "var": "entry.name"
            }
          }
        }
      },
      "cases": [
        {
          "when": {
            "cmp": "in",
            "left": {
              "var": "call.status"
            },
            "right": {
              "const": [
                "completed"
              ]
            }
          },
          "then": {
            "to": "n_end_done"
          }
        },
        {
          "when": {
            "cmp": "in",
            "left": {
              "var": "call.status"
            },
            "right": {
              "const": [
                "busy"
              ]
            }
          },
          "then": {
            "to": "n_retry"
          }
        }
      ],
      "on_no_match": "n_end_failed"
    },
    {
      "id": "n_retry",
      "type": "retry",
      "config": {
        "target_node_id": "n_call",
        "attempts": [
          {
            "delay": {
              "minutes": 30
            }
          },
          {
            "delay": {
              "minutes": 30
            }
          },
          {
            "delay": {
              "minutes": 30
            }
          }
        ]
      },
      "cases": [
        {
          "when": {
            "always": true
          },
          "then": {
            "to": "n_end_failed"
          }
        }
      ]
    },
    {
      "id": "n_end_done",
      "type": "end",
      "config": {
        "label": "connected",
        "outcome": "success"
      }
    },
    {
      "id": "n_end_failed",
      "type": "end",
      "config": {
        "label": "not_reached",
        "outcome": "failure"
      }
    }
  ]
}
```

## "Call people who signed up and send them a WhatsApp if they're interested"

Asked first: the AiSensy campaign name (here `welcome_offer`) and that the agent has an `interested` extraction. Not reached ends as failure, not interested as neutral.

```json
{
  "entry_node_id": "n_start",
  "on_no_match": "n_end_failed",
  "nodes": [
    {
      "id": "n_start",
      "type": "start",
      "config": {
        "trigger": {
          "kind": "manual"
        },
        "fields": [
          {
            "name": "mobile_number",
            "type": "phone",
            "required": true
          }
        ]
      },
      "cases": [
        {
          "when": {
            "always": true
          },
          "then": {
            "to": "n_call"
          }
        }
      ]
    },
    {
      "id": "n_call",
      "type": "agent",
      "config": {
        "agent_id": "<agent id>",
        "variables": {
          "name": {
            "value": {
              "var": "entry.name"
            }
          }
        }
      },
      "cases": [
        {
          "when": {
            "cmp": "in",
            "left": {
              "var": "call.status"
            },
            "right": {
              "const": [
                "completed"
              ]
            }
          },
          "then": {
            "to": "n_extract"
          }
        }
      ],
      "on_no_match": "n_end_failed"
    },
    {
      "id": "n_extract",
      "type": "extraction",
      "config": {
        "agent_node_id": "n_call",
        "selected": [
          "interested"
        ]
      },
      "cases": [
        {
          "when": {
            "all": [
              {
                "exists": {
                  "var": "extraction.interested"
                }
              },
              {
                "cmp": "==",
                "left": {
                  "var": "extraction.interested"
                },
                "right": {
                  "const": true
                }
              }
            ]
          },
          "then": {
            "to": "n_wa"
          }
        }
      ],
      "on_no_match": "n_end_not_interested"
    },
    {
      "id": "n_wa",
      "type": "aisensy_whatsapp",
      "config": {
        "campaign_name": "welcome_offer",
        "recipient": {
          "var": "entry.mobile_number"
        }
      },
      "cases": [
        {
          "when": {
            "cmp": "==",
            "left": {
              "var": "whatsapp.status"
            },
            "right": {
              "const": "sent"
            }
          },
          "then": {
            "to": "n_end_done"
          }
        }
      ],
      "on_no_match": "n_end_failed"
    },
    {
      "id": "n_end_done",
      "type": "end",
      "config": {
        "label": "interested_whatsapp_sent",
        "outcome": "success"
      }
    },
    {
      "id": "n_end_not_interested",
      "type": "end",
      "config": {
        "label": "not_interested",
        "outcome": "neutral"
      }
    },
    {
      "id": "n_end_failed",
      "type": "end",
      "config": {
        "label": "not_reached",
        "outcome": "failure"
      }
    }
  ]
}
```
