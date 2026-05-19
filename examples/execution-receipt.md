# Example Execution Receipt

```yaml
run_id: run_demo_bilag1_001
card_id: card_demo_discovery_call
status: draft_ready
agent: codex
started_at: "2026-05-19T08:15:00Z"
completed_at: "2026-05-19T08:22:00Z"
source_refs:
  - crm_deal: demo
  - meeting: demo-discovery
  - commercial_learning: licensing_default
outputs:
  - bilag1_draft.md
  - bilag1_draft.pdf
caveats:
  - "Pricing assumes standard implementation fee; needs Frederik review."
  - "No customer-facing send performed."
review_required:
  - frederik
```

Receipts are the audit trail. They let the team inspect what the agent used,
what it produced, and what still needs a human decision.
