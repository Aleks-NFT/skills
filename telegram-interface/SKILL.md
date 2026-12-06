---
name: telegram-interface
version: 0.1.0
description: >
  Telegram as the primary interface of the JARVIS agent: a Bot API bot
  (long polling, no public webhook needed) that receives the owner's
  messages, runs the agent loop, and sends back concise Ukrainian replies.
metadata:
  {
    "clawdbot":
      {
        "emoji": "✈️",
      },
  }
---

# Telegram Interface

The owner talks to JARVIS in Telegram; the bot is the main UI.

## Setup

- Register the bot via BotFather; store the token as a secret (never in code
  or git — see `secrets-privacy`).
- Long polling is enough for a single-user bot: no public HTTPS, domain, or
  webhook required.
- Restrict access to the owner's known `chat_id`(s) only; ignore everyone else.

## Runtime

- Python (aiogram / python-telegram-bot) or TypeScript (Telegraf), run as a
  systemd service on the owner's Ubuntu server, with a watchdog.
- Each message: load session memory (`memory`) → run agent loop with active
  skills → save history → reply.
- Long tasks: send a short "працюю…" status, then the result.

## Reply Style

- Ukrainian, short bullets (5–7), links as markdown.
- Long outputs: split into messages or send as a file.
- Errors: one-line explanation + what was tried, no stack-trace dump unless
  asked.

## Guardrails

- The bot token and any API keys live in env/secret store only.
- FloodWait: respect rate limits, pace outgoing messages.
- Never forward the owner's messages to third parties.
