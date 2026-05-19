# Example Hermes Card: Discovery Call Follow-Up

```yaml
id: card_demo_discovery_call
type: client_signal
owner: frederik
source:
  system: calendar
  id: demo-calendar-event-001
why_now: "Discovery meeting ended and there is enough context to decide whether to draft Bilag 1."
decision_question: "Should an agent draft a Bilag 1 offer from the meeting notes and confirmed memory?"
allowed_actions:
  - approve_offer_draft
  - reject
  - ask_more_context
safety_level: customer_visible
memory_refs:
  - commercial_learning:licensing_default
  - previous_scope_pattern:ai_readiness_audit
execution_refs: []
receipt:
  status: proposed
```

## Human Decision

Frederik approves or rejects the draft. The agent may prepare an offer artifact,
but it may not send anything to the customer.
