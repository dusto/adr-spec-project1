# adr-spec-project1 — Orders service (example)

Example **project repo** in a multi-repo ADR/spec setup. It plays the *Orders*
service: it **provides** the Orders API v2 consumed by
[adr-spec-project2](https://github.com/dusto/adr-spec-project2). There is no real code;
the point is where each kind of document lives.

- ADR prefix: **`A`** (registered in the architecture repo's `REGISTRY.md`)
- Process, global rules, templates: [adr-spec-architecture](https://github.com/dusto/adr-spec-architecture)

```
AGENTS.md                         pointer to shared rules + local facts
.architecture-version             pinned tag of the architecture repo
docs/adr/                         LOCAL ADRs (A-NNNN) + generated index
openspec/specs/order-creation/    living spec: what order creation does now
openspec/changes/                 in-flight changes (empty: nothing in flight)
```

What this repo shows:
- **A-0001** a purely local rule (only Orders cares).
- **A-0002** a local rule that *narrows* a global one (G-0002 R3) without contradicting it.
- **openspec/specs/order-creation** a living spec after a change was archived into it.
