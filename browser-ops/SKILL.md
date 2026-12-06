---
name: browser-ops
version: 0.1.0
description: >
  Browser automation for the JARVIS agent: drive a real browser to navigate,
  read, and interact with sites that have no API (job boards, government
  portals, forms), with snapshots instead of raw HTML.
metadata:
  {
    "clawdbot":
      {
        "emoji": "🌐",
      },
  }
---

# Browser Operations

Use a real browser (Playwright/Puppeteer or an MCP browser server) when a
site has no API.

## Workflow

1. Take a snapshot (accessibility tree / markdown) instead of raw HTML.
2. Act in small steps: navigate → snapshot → click/type → snapshot.
3. Verify the result of every action (page changed, element present) before
   the next step.
4. Report what was done on which site, in bullets.

## Typical Tasks

- Read a vacancy page on Work.ua / DOU / mil.gov.ua portals.
- Fill a form (e.g. an application on digitalteam.mod.gov.ua) — only with
  an explicit owner instruction, and always show the draft before sending.
- Monitor a page for changes (see `scheduler` for periodic runs).

## Guardrails

- Never enter credentials, submit applications, or make payments without an
  explicit, per-task instruction from the owner.
- Never solve CAPTCHAs or bypass access controls.
- Keep screenshots/snapshots out of logs; store only the extracted text.
