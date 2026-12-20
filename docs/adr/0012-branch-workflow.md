# ADR-0012: Pull request workflow with a protected main branch

- **Status:** Accepted
- **Date:** 2026-11-14

## Context
One person works on this repository, but the work has to follow the process of a team: no change reaches `main` without review and passing tests. Relying on memory to run the tests and to avoid pushing to `main` is the weak point.

## Decision
- `main` is protected by a GitHub ruleset (`protect-main`), with no bypass for anyone: deletions blocked, force pushes blocked, a pull request required with 1 approval, and the `tests` status check required.
- Every task is a branch (`feature/`, `fix/`, `docs/`) and a pull request (`docs/CONTRIBUTING.md`).
- The author account `mhmood22` opens pull requests; the owner account `MSadek90` is the code owner (`.github/CODEOWNERS`), is requested automatically, approves and merges.
- Each pull request follows `.github/pull_request_template.md`.

## Alternatives Considered
| Option | Pros | Cons |
|---|---|---|
| Push directly to `main` | Fastest | Nothing stops an untested or unreviewed change |
| Pull request without approval | No second account needed | The diff is never reviewed by someone else |
| Copilot code review | Automatic review | Paid plan required |
| Claude review in GitHub Actions + auto-merge | Automatic review and merge | Planned next (ROADMAP); not yet set up |

## Consequences
- A failing test or a missing review blocks the merge, enforced by GitHub.
- Every change has a written reason in its pull request.
- Small extra steps for each task: branch, pull request, approval.
