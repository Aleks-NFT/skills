---
name: ua-job-monitor
version: 0.1.0
description: >
  Monitor Ukrainian defense-sector and IT vacancies (ЗСУ, ГУР, СБУ, ДПСУ,
  Міноборони, Lobby X, Veteran Hub) on Work.ua, DOU, and mil.gov.ua portals;
  dedupe, rank against the owner's profile, and draft applications/intros.
metadata:
  {
    "clawdbot":
      {
        "emoji": "🎯",
      },
  }
---

# UA Job Monitor (MVP use case)

The first concrete job of JARVIS: find relevant vacancies and prepare
applications.

## Sources

- `lfrecruiting.mil.gov.ua` (вакансії ЗСУ/ГУР), `digitalteam.mod.gov.ua`
  (Цифрова команда Міноборони), `mil.gov.ua`, `armyinform.com.ua`,
  `army.gov.ua/vakansii`, `sbu.gov.ua`, `landforces.mil.gov.ua/df`,
  `recrutvms.mil.gov.ua`
- `work.ua` (incl. industry filters: Збройні сили, IT-спеціалісти),
  `dou.ua` (теми/вакансії), `lobbyx.army` / Veteran Hub
- Owner's resume: Work.ua profile + local CV file.

## Workflow

1. Fetch and parse each source (API when available, `browser-ops` otherwise).
2. Normalize: title, unit/employer, location, format (18/24, "Контакт 18"),
   requirements, link, date seen.
3. Dedupe by URL/title hash across sources and previous runs (SQLite).
4. Score against the owner's profile: hard filters (must-have skills:
   Python/TS, DevOps, cybersecurity, OSINT, analytics) → relevance score.
5. Output: top-5 new relevant vacancies as a Telegram digest; full list in
   the scratch folder.
6. On request: draft an application/intro letter (short, factual, Ukrainian)
   saved as a file — never send anything without explicit approval.

## Guardrails

- Monitoring and drafting only; submitting applications requires an explicit
  per-task instruction.
- Store only public vacancy data + the owner's own resume; no third-party
  personal data.
