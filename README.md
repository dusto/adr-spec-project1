# adr-spec-project1: Orders service (example)

Example **code repo** in a multi-repo ADR/spec setup. It plays the *Orders* service:
it **provides** the Orders API v2 consumed by
[adr-spec-project2](https://github.com/dusto/adr-spec-project2). There is no real code;
the point is where each kind of document lives.

- ADR prefix **`A`**. Its ADRs live in the architecture repo:
  [`adr/project1/`](https://github.com/dusto/adr-spec-architecture/tree/main/adr/project1)
- Process, global rules, templates: [adr-spec-architecture](https://github.com/dusto/adr-spec-architecture)

```
AGENTS.md                         pointer to shared rules + local facts
.architecture-version             pinned tag for design/contracts
openspec/specs/order-creation/    living spec: what order creation does now
openspec/changes/                 in-flight changes (empty: nothing in flight)
```

What this repo shows:
- **No ADRs here.** Decisions are made first, in the architecture repo. This repo
  keeps only what must change together with the code: the living spec.
- **openspec/specs/order-creation**: a living spec after a change was archived into
  it. It cites A-0001, A-0002 (local, accepted) and global rules.
- In `adr/project1/` over there: A-0002 *narrows* a global rule (G-0002 R3), and
  A-0003 is a **withdrawn** decision, kept on record. <!-- adr-check:ignore -->
