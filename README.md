# SAIBA Agency OS

Agency OS for AI consultancies: live memory, Hermes cards, and human-approved
agents.

This repository is a public product narrative and architecture showcase. The
private implementation lives in SAIBASPACE repositories.

## Product Sentence

> Humans decide. Agents execute. The company remembers.

## What This Proves

- Customer work can be routed through decision cards instead of noisy Slack
  status updates.
- Agents can receive scoped work packets instead of vague prompts.
- Human gates can stay visible without slowing every internal task.
- Memory can be useful before a separate knowledge graph exists.
- Public artifacts can show the system without exposing private client work.

## Why This Exists

AI consultancies can now build faster than their backoffice can coordinate.
Meetings, Slack notes, CRM rows, contracts, files, GitHub issues, and agent runs
scatter the context that decides what should happen next.

SAIBA Agency OS turns that context into one governed operating loop:

1. a client signal appears,
2. Hermes creates one decision card,
3. the right human approves or kills the next action,
4. Claude/Codex execute scoped work,
5. OpenClaw or a human reviews risky artifacts,
6. Supabase and gbrain remember the result,
7. the next client interaction starts smarter.

## System Map

```mermaid
flowchart LR
  A["Client signal"] --> B["Hermes card"]
  B --> C["Human decision"]
  C --> D["Agent work packet"]
  D --> E["GitHub receipt"]
  D --> F["Supabase facts"]
  D --> G["gbrain narrative"]
  D --> H["OpenClaw / human review"]
  F --> I["Confirmed memory"]
  G --> I
  I --> B
```

## Boundaries

SAIBA Agency OS is not:

- a generic Slack bot,
- a CRM replacement,
- a raw agent swarm,
- customer-facing auto-send,
- a knowledge-graph project.

It is a human-approved operating layer for expert-service work.

## Core Objects

### Hermes Card

The team handoff object:

- owner,
- source,
- why now,
- safe actions,
- memory references,
- execution receipt,
- review status.

### Live Memory

Structured facts stay in Supabase. Narrative context stays in gbrain. GitHub is
the execution ledger. Hermes is the decision surface.

### Human Gate

Customer-visible actions stay human-approved. Agent-generated drafts are
artifacts, not sends.

## Current Wedge

Discovery call -> approved offer -> client intake -> delivery memory.

The first visible demo:

1. a meeting ends,
2. Hermes creates a `Client Signal` card,
3. Frederik approves a Bilag 1 draft,
4. the agent drafts from meeting context and confirmed memory,
5. Peter gets a privacy/delivery review card when assets are involved,
6. the team confirms a reusable learning.

## Inspect The Artifacts

- [Hermes card example](examples/hermes-card.discovery-call.md)
- [Bilag 1 work packet](examples/agent-work-packet.bilag-1.md)
- [Execution receipt example](examples/execution-receipt.md)
- [Safety model](docs/safety-model.md)
- [Three-minute demo script](docs/demo-script.md)

## Related Public Specs

- [Customer Event Flywheel](https://github.com/Kisgus/customer-event-flywheel)
- [Kisgus profile](https://github.com/Kisgus)

## Status

Public narrative: active.

Implementation: private/internal until the safety and product surface are stable
enough to open.
