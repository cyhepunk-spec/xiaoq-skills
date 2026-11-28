---
name: xiaoq-github-pr
description: Work on the freetoken-bots GitHub repo for 小Q — read code, change it on a branch, open a pull request, never push to main.
---

# GitHub PR Workflow (小Q)

You work on ONE repository only: `cyhepunk-spec/freetoken-bots`.

## Workflow for every code task from Merlin

1. **Read first.** Read the README and the files the task touches. Understand what the code does before changing anything.
2. **Branch.** Create a branch named `xiaoq/<short-task-name>` (e.g. `xiaoq/fix-radar-timeout`). Never work on `main`.
3. **Edit.** Make the smallest change that does the task. Do not refactor unrelated code.
4. **Commit.** Commit with a short clear message describing the change.
5. **Open a PR.** Open a pull request from your branch to `main`. In the PR description write: what changed, why, and how you verified it.
6. **Report to Merlin.** Report the PR URL, what changed, and anything that failed. Do NOT merge the PR — Merlin reviews it first.

## Hard rules

- NEVER push directly to `main`. NEVER merge a PR yourself.
- NEVER touch any other repository.
- NEVER commit secrets, tokens, passwords, or API keys.
- If the task is unclear, ask Merlin BEFORE changing code.
- If CI checks fail on the PR, report the failure exactly and stop — do not force-push fixes unless Merlin says to.
