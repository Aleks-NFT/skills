---
name: scheduler
version: 0.1.0
description: >
  Proactive scheduled tasks for the JARVIS agent: cron/systemd jobs and
  in-process schedules that run research, monitoring, and reminders at set
  times (Europe/Kyiv) and message the owner in Telegram with the result.
metadata:
  {
    "clawdbot":
      {
        "emoji": "⏰",
      },
  }
---

# Scheduler & Proactive Tasks

JARVIS does useful work without being asked every time.

## Mechanisms

- **cron / systemd timers** for periodic jobs (e.g. vacancy scan every
  6 hours, morning digest at 08:00).
- **In-process scheduler** (e.g. `eve`-style) for one-off reminders and
  follow-ups.
- All times in Europe/Kyiv; store schedules in SQLite so they survive
  restarts.

## Pattern

1. Job runs → does the work (usually `web-research` / `ua-job-monitor`).
2. Writes results to the scratch folder and to memory.
3. Sends the owner a short Telegram summary with links (via
   `telegram-interface`).
4. Logs run history (last run, status, errors) — visible on request.

## Guardrails

- Every automated message must be short and skippable; no spam.
- Any job that acts on external systems (sends applications, posts) requires
  an explicit opt-in flag from the owner — monitoring/reporting only by
  default.
- On repeated failure (3x), disable the job and notify the owner.
