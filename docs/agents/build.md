# Build and verification

Initialize records what the generator ran. Maintain this repository-owned file by PR (medium floor under `docs/agents/`). Builder runs and checks these procedures. Planner uses them for ticket Verification.

## Commands

There is no build step; Python's standard library is the only prerequisite, and the tests run offline with no credentials.

| Purpose | Command |
| --- | --- |
| Unit tests (also the product smoke on a default-branch commit) | `python3 -m unittest discover -s tests -v` |

Results at Initialize (ticket #334), at `439974fe89fe76aa5cba94ad990021019d05e6ee` with Python 3.9.6: the unit tests **work**, 3 tests OK. No command failed.

`scripts/release.sh <version>` tags and pushes a release. It is a publishing step run only by habit, never a check or smoke.

## CI

| Workflow | Job (check name) | Trigger | Path filters | Required |
| --- | --- | --- | --- | --- |
| `.github/workflows/ci.yml` (`ci`) | `test` | `pull_request` | none | yes, through the `Gate` ruleset once habit runs the owner script |
| `.github/workflows/governance-gate.yml` (`governance-gate`) | `governance-gate` | `pull_request_target` (opened, edited, synchronize, reopened) to `main` | none | yes, through the `Gate` ruleset once habit runs the owner script |
| `.github/workflows/merge-watch.yml` (`merge-watch`) | `merge-watch` | `push` to `main`; `workflow_run` completed | none | no (governance audit, not product CI) |

The required check `test` runs `python3 -m unittest discover -s tests -v`, the same as the Verification command above, but on GitHub's temporary merge commit of the PR head into the base (`actions/checkout` on a `pull_request` event checks out `refs/pull/<n>/merge`), not on the PR head itself. So `test` covers no Verification command on the exact PR head: Builder and Reviewer run `python3 -m unittest discover -s tests -v` locally on the pinned head. No workflow runs product checks on pushes to `main`, so there is no default-branch product CI; product smoke on a squash commit is the local unit-test run above.

## Actions secrets

CI uses no Actions secret.

For the owner action follow `AGENTS.md`, Secrets. Use the ticket fields from `planner.md`, Tickets.
