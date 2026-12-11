# AGENTS.md

## Architecture & docs

This repo follows the shared rules in
`../adr-spec-architecture/agents/shared-rules.md`. Read them first; they are not
repeated here. CI checks out the architecture repo at the tag in
`.architecture-version`; locally, keep `../adr-spec-architecture` at that tag.

| What | Where |
|------|-------|
| This repo's ADR prefix | `A` |
| Global ADRs | `../adr-spec-architecture/adr/` — cite `G-NNNN Rn` |
| Local ADRs | `docs/adr/` — cite `A-NNNN Rn` |
| Living specs | `openspec/specs/` |
| In-flight changes | `openspec/changes/` |
| Contracts this repo implements | `../adr-spec-architecture/design/contracts/orders-api.md` (**provider**) |

## Verify

```sh
make check   # placeholder: this example repo has no code
../adr-spec-architecture/scripts/gen-adr-index.sh docs/adr --check
../adr-spec-architecture/scripts/check-adr-refs.sh .
```

## Repo-specific notes

- Only the order lifecycle module may change an order's status (A-0001 R1).
- As provider of a cross-repo contract, any API change starts as an architecture PR
  (G-0002 R4). Never add a field here that is not in the contract at the pinned tag.
