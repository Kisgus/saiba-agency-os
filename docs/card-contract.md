# Hermes Card Contract

A Hermes card is the human-facing handoff unit.

## Required Fields

```yaml
id: card_...
type: client_signal | sales_opportunity | delivery_risk | system_issue | learning_candidate
owner: frederik | peter | kai | jens
source:
  system: slack | calendar | supabase | github | gbrain | manual
  id: source-id
why_now: "Why this needs attention now"
decision_question: "What should the human decide?"
allowed_actions:
  - approve
  - reject
  - ask_more_context
safety_level: internal | client_confidential | customer_visible | prod_mutating
memory_refs: []
execution_refs: []
receipt:
  status: proposed
```

## Rules

1. One owner.
2. One reason it matters now.
3. No raw health logs.
4. No customer-visible action without human approval.
5. Every action writes a receipt.
