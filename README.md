# adr-spec-project1: Orders service (example)

Example **code repo** in a multi-repo ADR + OpenSpec Store setup. It plays the *Orders*
service: it **provides** the Orders API v2 consumed by
[adr-spec-project2](https://github.com/dusto/adr-spec-project2). There is no real code;
the point is where each kind of document lives.

- **OpenSpec Store & architecture repo:** [adr-spec-architecture](https://github.com/dusto/adr-spec-architecture)
- **ADR prefix `A`:** [`adr/project1/`](https://github.com/dusto/adr-spec-architecture/tree/main/adr/project1)
- **Living specs:** [`openspec/specs/project1/`](https://github.com/dusto/adr-spec-architecture/tree/main/openspec/specs/project1)
- **Provided contract:** [`openspec/specs/contracts/orders-api/spec.md`](https://github.com/dusto/adr-spec-architecture/blob/main/openspec/specs/contracts/orders-api/spec.md)

```
AGENTS.md                 pointer to shared rules + local facts
.architecture-version     optional pinned tag for cross-repo contracts
openspec/config.yaml      config-only OpenSpec Store pointer (`store: adr-spec-architecture`)
```

What this repo shows:
- **Pure code repo (G-0006 R1):** no ADRs and no local `openspec/specs/` or
  `openspec/changes/` live here. Decisions, living diagrams, contracts, specs, and
  in-flight changes all live in the central OpenSpec Store (`adr-spec-architecture`).
- **Config-only OpenSpec pointer:** `openspec/config.yaml` points OpenSpec commands run
  here to the locally registered `adr-spec-architecture` store. Use `openspec workset`
  to open this repo alongside the store in one workspace.
- Over in the store: `openspec/specs/project1/order-creation/spec.md` is a living spec
  citing accepted A-0001, A-0002, and global rules; A-0002 *narrows* a global rule, and
  A-0003 is a **withdrawn** decision kept on record. <!-- adr-check:ignore -->
