# Build and verification

Initialize records what the generator ran. Maintain this repository-owned file by PR (medium floor under `docs/agents/`). Builder runs and checks these procedures. Planner uses them for ticket Verification.

## Commands

There is no build step or package install: the code and tests use only Python's standard library.

| Purpose | Command |
| --- | --- |
| Test (also the product smoke) | `python3 -m unittest discover -s tests -v` |

Prerequisites: `python3` only; no network, credentials or services.

Observed at Initialize (ticket #353), on `dcbb2079d77d689dff2bd0b4398da394055c90fb`: works, 3 tests OK.

`scripts/release.sh` pushes a tag to `origin` and is habit's release step, never a check or smoke.

## CI

| Workflow | Job (check name) | Triggers | Path filters | Required |
| --- | --- | --- | --- | --- |
| `.github/workflows/ci.yml` | `test` | `pull_request` | none | yes |
| `.github/workflows/governance-gate.yml` | `governance-gate` | `pull_request_target` to `main` (opened, edited, synchronize, reopened) | none | yes (the owner script requires it) |
| `.github/workflows/merge-watch.yml` | `merge-watch` | `push` to `main`, `workflow_run` on `main` | none | no |

- `test` runs `python3 -m unittest discover -s tests -v`. Its `actions/checkout` has no `ref`, so PR CI tests GitHub's synthetic merge commit and covers no exact-head Verification command: run the command on the PR head yourself.
- `governance-gate` and `merge-watch` are governance audits; they run no product command and verify no product.
- No product workflow runs on pushes to `main`, so no default-branch product CI exists. The product smoke on a squash commit is the local test command above.

## Actions secrets

CI uses no Actions secret.

For the owner action follow `AGENTS.md`, Secrets. Use the ticket fields from `planner.md`, Tickets.
