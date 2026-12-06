---
name: memory
version: 0.1.0
description: >
  Session and long-term memory for the JARVIS agent: SQLite-backed history,
  typed memory layers, and local embeddings so context survives restarts
  without any data leaving the owner's machine.
metadata:
  {
    "clawdbot":
      {
        "emoji": "🧠",
      },
  }
---

# Memory

JARVIS must remember the conversation within a session and the important
facts across sessions.

## Layers

1. **Session history** — full message log per chat, stored in SQLite keyed by
   `chat_id`; injected into the prompt (bounded window) on every turn.
2. **Working memory** — the current task state (goal, steps done, open
   questions), kept in-process and flushed to disk at session end.
3. **Long-term memory** — durable facts about the owner: preferences,
   projects, decisions, profile (CV), constraints. Markdown files
   (`MEMORY.md`, `USER.md`) plus a SQLite table with local embeddings.
4. **Procedural memory** — this skills library; JARVIS reuses and extends it.

## Rules

- On each turn, embed the incoming message with a small local multilingual
  embedding model and pull the top-k relevant memories into context
  (cosine similarity). Nothing is sent to any cloud.
- Write memory to disk immediately — in-RAM context is not memory.
- Keep `SKILL.md`-style memory human-readable (markdown), so the owner can
  audit what the agent "knows".
- Summarize old sessions instead of keeping raw logs forever; keep raw logs
  only for the active session.

## Storage

- SQLite single-writer for history and memory rows (FTS5 for full-text).
- One file per owner: `~/.jarvis/memory.db` + `~/.jarvis/MEMORY.md`.
- Backups: plain file copy, no external services.
