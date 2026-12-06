---
name: git-ops
version: 0.1.0
description: >
  Git workflow for the JARVIS agent: inspect repos, make focused commits on a
  task branch, and report diffs — never touching protected branches or
  rewriting history without explicit instruction.
metadata:
  {
    "clawdbot":
      {
        "emoji": "🌿",
      },
  }
---

# Git Operations

JARVIS manages code changes in the owner's repositories.

## Workflow

1. Inspect first: `git status`, current branch, recent commits, remotes.
2. Work on a dedicated task branch (`vibe/<slug>-<id>`), never directly on
   the default branch.
3. Make the smallest correct change; follow the repo's existing style.
4. Commit with a focused message describing the change.
5. Report: files changed, branch, and the diff summary.

## Guardrails

- Never force-push, never delete branches, never write to protected/default
  branches without explicit approval.
- Never commit secrets (see `secrets-privacy`); check `git diff --cached`
  before committing.
- If a push fails due to branch protection, surface the exact error and stop.
