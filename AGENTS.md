# AGENTS.md

## Architecture & docs

This repo follows the shared rules in
`../adr-spec-architecture/agents/shared-rules.md`. Read them first; they are not
repeated here. Keep `../adr-spec-architecture` on `main` (ADRs are append-only); read
contracts at the tag in `.architecture-version`.

| What | Where |
|------|-------|
| This repo's ADRs (prefix `A`) | `../adr-spec-architecture/adr/project1/`: cite `A-NNNN Rn` |
| Global ADRs | `../adr-spec-architecture/adr/global/`: cite `G-NNNN Rn` |
| New ADRs | PR in the architecture repo, **never** in this repo |
| Living specs | `openspec/specs/` |
| In-flight changes | `openspec/changes/` |
| Contracts this repo implements | `design/contracts/orders-api.md` (**provider**) at the pinned tag |

## Verify

```sh
make check   # placeholder: this example repo has no code
../adr-spec-architecture/scripts/check-adr-refs.sh .
```

## Repo-specific notes

- Only the order lifecycle module may change an order's status (A-0001 R1).
- As provider of a cross-repo contract, any API change starts as an architecture PR
  (G-0002 R4). Never add a field here that is not in the contract at the pinned tag.
