---
name: file-ops
version: 0.1.0
description: >
  Local file operations for the JARVIS agent: read, write, search, and
  organize files on the owner's machine within an allowed directory scope.
metadata:
  {
    "clawdbot":
      {
        "emoji": "📁",
      },
  }
---

# File Operations

JARVIS reads and writes files on the owner's machine (documents, code,
notes, resumes, drafts).

## Rules

- Scope: operate inside allowed directories (e.g. `~/`, a workspace, a
  scratch folder). Never touch system paths without an explicit request.
- Read before you write: inspect the target file and its directory first.
- Use precise, minimal edits; preserve unrelated content.
- Binary/office files (docx, pdf, xlsx): extract text via scripts in
  `scripts/` or standard tools, never dump raw XML to the chat.
- Report every file created or modified with its path.

## Typical Tasks

- Read a .docx/.pdf and summarize it.
- Create a draft (application letter, intro message, report) in the scratch
  folder.
- Search across files (ripgrep) and report matches with file:line.
- Rename/move/organize files on request.

## Guardrails

- Never read or echo files that look like secrets (`.env`, key files,
  `id_rsa`, wallets) — refuse and say why (see `secrets-privacy`).
- Never delete files without an explicit user instruction.
