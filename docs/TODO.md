# TODO — Partial work & recommendations

**Last updated:** 2026-07-14

Use this file for **incomplete** initiatives. When work finishes, move the item to COMPLETED in `IMPROVEMENT_ROADMAP.md`, add a changelog entry, and archive notes under `docs/improvements/`.

---

## Active partial work

### Living documentation system (H-DOC-01)

| Field | Detail |
|-------|--------|
| Status | IN_PROGRESS |
| Completed | Docs index, architecture, roadmap, changelog, ADR-001 draft, progress templates, improvement guide |
| Remaining | Keep docs updated on every subsequent code PR; optionally add CI check that roadmap IDs are referenced in PR body |
| Recommendations | Assign doc update to the same PR as code; never merge code-only changes for roadmap items |
| Next tasks | H-SEC-02, H-SEC-01, H-SEC-04 |

---

## Blocked

_None._

---

## Deferred (explicit)

| Item | Why deferred | Wake-up criteria |
|------|--------------|------------------|
| Developer Board email alerts (L-FEAT-01) | Design-only; no notification provider configured | SMTP/SES/SendGrid credentials + product approval — see `docs/developer-board-email-alerts.md` |
| Full multi-tenant `tenantId` model | Current model is per-user ownership | Customer requirement for org-level tenancy |

---

## Recommendations backlog (not tickets yet)

1. Generate OpenAPI from Nest controllers + Zod for contract tests.
2. Playwright e2e: scratch org happy path + metadata compare deploy (mocked SF CLI in CI).
3. Scratch org warm pool for faster developer environments.
4. Deploy approval policy engine for production target orgs.

---

## Template for new partial items

```markdown
### <Title> (<ROADMAP-ID>)

| Field | Detail |
|-------|--------|
| Status | IN_PROGRESS / BLOCKED |
| Completed | … |
| Remaining | … |
| Recommendations | … |
| Files touched so far | … |
| Next tasks | … |
```
