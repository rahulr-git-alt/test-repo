# Documentation Index (Living Knowledge Base)

> Return here after days or months to understand what exists, what is in progress, and what to do next.

**Last updated:** 2026-07-14

---

## Start here

| Question | Document |
|----------|----------|
| What is the system architecture? | [ARCHITECTURE.md](./ARCHITECTURE.md) |
| What should we improve next? | [../IMPROVEMENT_ROADMAP.md](../IMPROVEMENT_ROADMAP.md) |
| What changed recently? | [../CHANGELOG.md](../CHANGELOG.md) |
| What is unfinished? | [TODO.md](./TODO.md) |
| Why were decisions made? | [adr/README.md](./adr/README.md) |
| Daily / weekly progress? | [progress/](./progress/) |
| Improvements beyond bugs? | [repo-improvement-guide.md](./repo-improvement-guide.md) |
| Planned email alerts feature? | [developer-board-email-alerts.md](./developer-board-email-alerts.md) |

---

## Documentation rules (mandatory)

Whenever a feature, fix, or improvement is completed:

1. **Check this folder first** — avoid duplicate work and conflicting designs.
2. **Update** `IMPROVEMENT_ROADMAP.md` (status: pending → in progress → completed).
3. **Append** an entry to `CHANGELOG.md` (Keep a Changelog format).
4. **Write or update** a feature/improvement doc under `docs/features/` or `docs/improvements/`.
5. **Record** an ADR in `docs/adr/` if an architectural decision was made.
6. **Update** daily/weekly progress under `docs/progress/`.
7. **Commit** with a GitHub-ready message (see template below).

Every change note must include:

- Date
- Description
- Files modified
- Reason for change
- Impact
- Future improvements

---

## Commit message template

```text
<type>(scope): short summary

Why: <reason>
Impact: <user/system impact>
Docs: <paths updated>
```

Types: `feat`, `fix`, `perf`, `refactor`, `docs`, `chore`, `security`, `test`

---

## Folder layout

```text
docs/
  README.md                         ← you are here
  ARCHITECTURE.md                   ← system overview
  TODO.md                           ← partial / remaining work
  repo-improvement-guide.md         ← non-bug improvement catalog
  developer-board-email-alerts.md   ← future feature design
  adr/                              ← architecture decision records
  features/                         ← completed feature docs
  improvements/                     ← completed improvement docs
  progress/                         ← daily & weekly summaries
IMPROVEMENT_ROADMAP.md              ← master backlog (repo root)
CHANGELOG.md                        ← master changelog (repo root)
```

---

## Product context

**Salesforce DevOps Command Center** automates Salesforce org lifecycle:

- Scratch org creation and pipelines
- Metadata compare & deploy (including intelligent orchestrator)
- Org-to-org / SFDMU data movement
- User provisioning, org setup, monitoring
- AI Copilot and Defects Command Centre (Azure DevOps)

Monorepo: Next.js (`apps/web`) + NestJS (`apps/api`) + shared packages (`packages/*`).
