# Repository workflow instructions

These instructions apply to AI coding assistants working in this repository.

## Branches

- Treat `main` as the integration branch. Do not commit or push project changes directly to `main`.
- Start each task from an up-to-date `origin/main` and use a task branch:
  - `feat/<short-name>` for a feature
  - `fix/<short-name>` for a bug fix
  - `docs/<short-name>` for documentation
  - `chore/<short-name>` for maintenance
- Keep each branch focused on one task.

Example:

```powershell
git fetch origin
git switch main
git pull --ff-only origin main
git switch -c docs/update-workflow
```

## Local changes and approval before push

- Make and review changes locally. Run the checks documented by the project when they exist.
- Before any `git push`, show the user the change summary, changed files, checks run, target branch, and intended PR target.
- Wait for clear approval in the current conversation before pushing. Approval to edit or commit files does not approve a push.
- Get approval before opening a PR or merging it unless the user's approval explicitly includes that action.
- Without approval, leave the work local and report its branch and commit status.

## Pull request cycle

1. Commit the task on its branch with a clear message.
2. After push approval, publish the task branch with `git push -u origin <branch>`.
3. After PR approval, open a PR from that branch into `main`. Include the purpose, key changes, checks run, and any known gaps.
4. Wait for review and required checks. Do not approve your own PR or merge it without explicit user approval.
5. Address review feedback on the same branch. Before pushing follow-up commits, get approval for that push.
6. Once the user approves merging and required reviews/checks pass, merge the PR.
7. After merge, update local `main` with `git pull --ff-only origin main` and remove the task branch when it is no longer needed.

## GitHub enforcement

This file guides AI assistants; it does not enforce repository permissions. To require review before changes reach `main`, configure a GitHub ruleset or branch protection for `main` that requires pull requests and approvals, and blocks direct pushes. The approval-before-push step above is an assistant workflow rule.
