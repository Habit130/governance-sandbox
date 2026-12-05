# Build and verification

Initialize records what the generator ran. Maintain this repository-owned file by PR (medium floor under `docs/agents/`). Builder runs and checks these procedures. Planner uses them for ticket Verification.

## Commands

Run from the repository root. Prerequisite: `python3` (standard library only; nothing to install, no network, no credentials).

| Purpose | Command |
| --- | --- |
| Test (the `ci` workflow's command; the product smoke chosen at Initialize) | `python3 -m unittest discover -s tests -v` |

Observed at Initialize (issue #285), in a temporary worktree at `f23966fbaf35f43356d4deb06c35a49d0624838f` on macOS with Python 3.9.6: working, 3 tests passed, exit 0.

There is no build step. `scripts/release.sh <version>` tags the current commit and pushes the tag to `origin`; it is a release (a one-way door), run by habit after a release PR merges, and never run as Verification or smoke.

## CI

| Workflow | Job (check name) | Triggers | Path filters | Required |
| --- | --- | --- | --- | --- |
| `ci` (`.github/workflows/ci.yml`) | `test` | `pull_request` | none | yes |

- `test` runs `python3 -m unittest discover -s tests -v` on the PR's merge ref, the PR head merged into its base branch (on `ubuntu-24.04`), covering the Test command above.
- No workflow builds or tests the default branch after merge, so there is no default-branch product CI; product smoke on a squash commit is the Test command run locally.
- The governance workflows (`governance-gate`, `merge-watch`) are governance audits, not product checks.

## Actions secrets

CI uses no Actions secret.

For the owner action follow `AGENTS.md`, Secrets. Use the ticket fields from `planner.md`, Tickets.
