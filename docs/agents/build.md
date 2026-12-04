# Build and verification

Initialize records what the generator ran. Maintain this repository-owned file by PR (medium floor under `docs/agents/`). Builder runs and checks these procedures. Planner uses them for ticket Verification.

## Commands

<!-- For product smoke and the first runnable product, follow [Product smoke](after-merge.md#product-smoke). -->

There is no build step and no dependency to install: the code and tests use Python 3's standard library only, offline, with no services or credentials.

| Purpose | Command |
| --- | --- |
| Test (also the local product smoke) | `python3 -m unittest discover -s tests -v` |

Local product smoke: the test command, with Python 3's standard library only, offline. It passes when every test passes and the command exits 0. It proves that `src/auth.py` imports and that its digest and constant-time check behave on a matching, a non-matching and an empty token; it leaves `scripts/release.sh`, other Python versions and real token storage untested.

Initialize ran the test command at `f23966fbaf35f43356d4deb06c35a49d0624838f` with Python 3.9.6: it worked, 3 tests OK.

`scripts/release.sh <version>` creates an annotated `v<version>` tag on the current commit and pushes it to `origin`. It publishes, so it is habit's step after a release PR merges; no agent runs it, and Initialize did not.

## CI

| Workflow | Job | Triggers | Path filters | Required check |
| --- | --- | --- | --- | --- |
| `ci` (`.github/workflows/ci.yml`) | `test` | `pull_request` | none | yes, `test`, once habit has run the owner script |
| `governance-gate` (generator-owned) | `governance-gate` | `pull_request_target` (opened, edited, synchronize, reopened) to `main` | none | yes, through the Gate ruleset, once habit has run the owner script (Gate is disabled until then) |
| `merge-watch` (generator-owned) | `merge-watch` | `push` to `main`; `workflow_run` completed on `main` | none | no |

The required check `test` runs `python3 -m unittest discover -s tests -v` on the PR's merge ref (its head merged into `main`), not on the head commit itself; the same command in Verification covers it. No product CI runs on the default branch, so product smoke after merge is the local test command on the squash commit.

## Actions secrets

CI uses no Actions secret.

For the owner action follow `AGENTS.md`, Secrets. Use the ticket fields from `planner.md`, Tickets.
