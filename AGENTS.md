# AGENTS.md

## Architecture, ADRs & OpenSpec Store

This is a **code repository**. All ADRs, living system diagrams, initiative RFCs,
cross-repo contracts, per-repo living specs, and in-flight OpenSpec changes live in
`adr-spec-architecture`, configured as an OpenSpec Store (G-0006 R1).

Read `../adr-spec-architecture/agents/shared-rules.md` first; shared rules are not
repeated here. Register the store locally (`openspec store register ../adr-spec-architecture`)
and use `openspec workset` (or keep `../adr-spec-architecture` checked out on `main`).
If pinning contract snapshots, read contracts at the tag in `.architecture-version`.

| What | Where |
|------|-------|
| OpenSpec Store pointer | `openspec/config.yaml` (`store: adr-spec-architecture`, config-only) |
| This repo's ADRs (prefix `A`) | `adr-spec-architecture/adr/project1/`: cite `A-NNNN Rn` |
| Global ADRs | `adr-spec-architecture/adr/global/`: cite `G-NNNN Rn` |
| New ADRs | PR in `adr-spec-architecture`, **never** in this repo |
| Living system diagrams | `adr-spec-architecture/architecture/` |
| Living specs (this repo) | `adr-spec-architecture/openspec/specs/project1/` |
| In-flight OpenSpec changes | `adr-spec-architecture/openspec/changes/` |
| Contracts this repo implements | `adr-spec-architecture/openspec/specs/contracts/orders-api/spec.md` (**provider**) |

## Verify

```sh
make check   # placeholder: this example repo has no code
../adr-spec-architecture/scripts/check-adr-refs.sh .
openspec doctor
```

## Repo-specific notes

- Only the order lifecycle module may change an order's status (A-0001 R1).
- As provider of a cross-repo contract, any API change starts in the central store
  (G-0007 R4). Never expose a field or endpoint that is not in the agreed contract spec.
