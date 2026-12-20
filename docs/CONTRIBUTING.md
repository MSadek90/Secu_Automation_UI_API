# Contributing

How a change reaches `main`. The rules are enforced by GitHub (ADR-0012), so a step that is skipped is refused, not forgotten.

## Roles

| Account | Role |
|---|---|
| `mhmood22` | Writes the change: branch, commits, pull request. |
| `MSadek90` | Repository owner and code owner: reviews, approves and merges. |

## Branch names

One branch per task, cut from the latest `main`:

| Prefix | For | Example |
|---|---|---|
| `feature/` | A new test or framework capability | `feature/project-create-api` |
| `fix/` | A broken test or framework bug | `fix/headless-window-size` |
| `docs/` | Documentation, rules, test cases | `docs/test-cases-project` |

## Commit messages

`<type>: <what changed>` in the imperative, one task per commit. Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.

Example: `feat: add ProjectsApi create request`

## Flow

1. **Check where you are.** `git status` shows the branch and whether it is ahead of or behind GitHub. `git branch` lists local branches; the current one has `*`.
2. **Start from the latest `main`.** `git switch main`, then `git pull`.
3. **Create the task branch.** `git switch -c feature/<name>`, then `git status` to confirm you are on it.
4. **Work and commit.** Stage only files of this task: `git add <paths>`, then `git commit -m "<type>: <message>"`.
5. **Push the branch.** `git push -u origin feature/<name>`.
6. **Open a pull request** to `main`. The template asks what changed, why, and how it was checked.
7. **Checks run.** The `tests` job in `.github/workflows/ci.yml` must pass. A failure is fixed on the same branch; the checks run again on every push.
8. **Review.** `MSadek90` is requested automatically (`.github/CODEOWNERS`), reviews the diff and approves.
9. **Merge and clean up.** Merge, then delete the branch on GitHub. Locally: `git switch main`, `git pull`, `git branch -d feature/<name>`.

## What `main` refuses

- Direct pushes: every change comes through a pull request.
- Merging before one approval and a passing `tests` check.
- Force pushes and deleting the branch.

## Common mistakes

**Committed on `main` by mistake.** The commit is fine, only its place is wrong. While still on `main`:

1. `git switch -c <task-branch>`: the new branch starts at your commit and keeps it.
2. `git push -u origin <task-branch>`.
3. `git fetch origin`, then `git branch -f main origin/main`: moves local `main` back to GitHub's `main`. You are on the task branch, so your files are not touched.
4. `git log --oneline --decorate -5` to confirm.

**A new branch started from the wrong place.** A branch starts from wherever you stand. If `git log --oneline --decorate` shows commits that do not belong to the task, recreate the branch from `main`.

## Line endings

`.gitattributes` stores text files with LF in the repository and lets each machine check them out in its own style, so Windows and Linux machines do not show false changes.
