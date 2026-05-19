# Live Memory Fabric

SAIBA starts graph-lite:

- Supabase stores structured facts.
- gbrain stores narrative context.
- GitHub stores execution evidence.
- Hermes stores decisions and action state.

## Why Not A Separate Knowledge Graph First?

The first adoption problem is handoff quality, not ontology completeness.
Postgres tables, source references, and lightweight edges are enough until real
retrieval pain proves otherwise.

## Memory Rule

Agents may propose memory. Humans confirm memory. Confirmed memory can be reused.

Every reusable memory record needs:

- source,
- privacy classification,
- confirmation status,
- owner,
- where it may be reused.
