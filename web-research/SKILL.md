---
name: web-research
version: 0.1.0
description: >
  Web research for the JARVIS agent: search the web, fetch and convert pages
  to markdown, cross-check facts across sources, and return concise sourced
  summaries in Ukrainian.
metadata:
  {
    "clawdbot":
      {
        "emoji": "🔎",
      },
  }
---

# Web Research

Deep, sourced research on any topic the owner asks about.

## Workflow

1. Clarify the goal in one line (what decision will this research inform?).
2. Search with 2–3 varied queries (Ukrainian and English when relevant).
3. Fetch the most promising pages, convert to markdown, cap page length so
   one page cannot eat the context window.
4. Cross-check key facts in at least two independent sources.
5. Answer in Ukrainian, short: 5–7 bullets, then a source list with URLs.

## Output Format

- **Висновок** — 3–5 bullets with the answer.
- **Деталі** — only if they change the decision.
- **Джерела** — numbered list of links actually used.
- Note the date of the research and flag anything time-sensitive.

## Guardrails

- Prefer primary sources (official sites, docs, legislation) over
  aggregators.
- Never log in or submit forms on the owner's behalf without an explicit
  instruction.
- Do not fetch or store pages that require credentials unless the owner
  explicitly provides a session.
