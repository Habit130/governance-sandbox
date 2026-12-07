# Build and verification

Initialize records what the generator ran. Maintain this repository-owned file by PR (medium floor under `docs/agents/`). Builder runs and checks these procedures. Planner uses them for ticket Verification.

## Commands

Run from the repository root. Prerequisite: Python 3 only; no dependency install, network or credentials.

| Purpose | Command |
| --- | --- |
| Unit tests (also the local product smoke on a squash commit) | `python3 -m unittest discover -s tests -v` |

Observed at Initialize on `4abf45a`: works, 3 tests OK. There is no build step and no package manifest.

## CI

- `ci` (`.github/workflows/ci.yml`): job `test`, triggered on every `pull_request` with no path filter; runs `python3 -m unittest discover -s tests -v`. It is the required check `test`. Its checkout is GitHub's merge ref, the PR head merged into the current base, not the PR head itself; its log names that merge commit. So it does not cover the Verification command on the pinned head: run `python3 -m unittest discover -s tests -v` locally on the exact head. It does not run on default-branch pushes, so there is no default-branch product CI.
- `governance-gate` and `merge-watch` are generator-written governance workflows, not product checks.

## Actions secrets

CI uses no Actions secret.

For the owner action follow `AGENTS.md`, Secrets. Use the ticket fields from `planner.md`, Tickets.
