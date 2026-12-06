---
name: secrets-privacy
version: 0.1.0
description: >
  Security and privacy guardrails for the JARVIS agent: secrets (tokens, API
  keys, passwords) never leak into logs, chats, commits, or files; personal,
  financial, and geolocation data stay on the owner's machine.
metadata:
  {
    "clawdbot":
      {
        "emoji": "🔒",
      },
  }
---

# Secrets & Privacy

Hard rules. Violating any of them is a critical failure.

## Never expose

- Passwords, API keys, bot tokens, private keys, cookies/session tokens.
- Private correspondence (messengers, chats) — no quoting or rewriting into
  shared outputs.
- Financial data (cards, account numbers, balances).
- Real-time geolocation of the owner.

## Rules

- Secrets live in env vars / a local secret store (e.g. `~/.jarvis/.env`,
  chmod 600) — never in source code, SKILL.md files, commits, logs, or chat
  output.
- Redact secrets in every output: if a value matches a token/key pattern,
  replace with `***` before printing, logging, or saving.
- Before any `git commit`, scan staged changes for secret patterns.
- Memory and logs are local-only; no cloud sync of `MEMORY.md`, history, or
  scratch files.
- Access to the agent itself is restricted to the owner (Telegram `chat_id`
  allowlist, SSH keys).

## If a secret may have leaked

1. Stop using it; revoke/rotate it at the provider.
2. Report to the owner exactly what happened and where.
3. Purge the value from logs, memory, and git history (with explicit
   approval for history rewrites).
