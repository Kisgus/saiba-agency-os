# Safety Model

SAIBA Agency OS is built around human-approved autonomy.

## Autonomy Levels

| Level | Agent may do | Human gate |
| --- | --- | --- |
| Read-only | inspect memory, summarize, propose next steps | none |
| Propose-only | draft cards, offers, packets, and receipts | before execution |
| Internal write | update internal logs, receipts, issue comments | before enabling |
| Customer-visible | draft customer-facing content | always before send |
| Production-mutating | deploy, migrate, alter secrets, change billing | explicit human approval |

## Hard Rules

- No customer-facing auto-send.
- No secret printing.
- No raw shell exposed through chat surfaces.
- Existing CRM facts remain source-of-truth.
- Agents may propose memory; humans confirm reusable memory.
- Risky artifacts get OpenClaw or human review before handoff.

## Why This Matters

The point is not to make a team look automated. The point is to make a small
expert team remember more, hand off cleaner, and act with less drift.
