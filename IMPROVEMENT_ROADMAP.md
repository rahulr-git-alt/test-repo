# Improvement Roadmap

**Product:** Salesforce DevOps Command Center  
**Last updated:** 2026-07-14  
**Owner:** Engineering  

This is the **master backlog**. Update status whenever work starts or finishes.  
Do **not** start a feature without checking [docs/](./docs/README.md) for existing designs.

Legend: `PENDING` · `IN_PROGRESS` · `COMPLETED` · `BLOCKED` · `DEFERRED`

---

## Status dashboard

| Priority | Pending | In progress | Completed |
|----------|---------|-------------|-----------|
| High | 18 | 1 | 0 |
| Medium | 16 | 0 | 0 |
| Low | 10 | 0 | 0 |

> Documentation system bootstrap is **IN_PROGRESS** (this roadmap + living docs). Defect fixes remain PENDING until implemented.

---

## High priority

### Documentation & process

| ID | Item | Status | Tasks | Links |
|----|------|--------|-------|-------|
| H-DOC-01 | Living knowledge base (roadmap, changelog, architecture, progress) | IN_PROGRESS | Create docs structure; link from README; keep in sync on every change | [docs/README.md](./docs/README.md) |

### Security & correctness (from code review Issues #1–#19)

| ID | Item | Status | Actionable tasks | Issue |
|----|------|--------|------------------|-------|
| H-SEC-01 | Restrict Azure connect/disconnect to admin | PENDING | Add `@RequireRole('admin')`; update UI permissions; test non-admin 403 | #1 |
| H-SEC-02 | Fail closed on unsigned JWT (dev auth) | PENDING | Require `ALLOW_DEV_AUTH=true`; refuse unsigned tokens otherwise; document local setup | #2 |
| H-SEC-03 | Checkpoint only advances on successful batch | PENDING | Fix `execution-engine` checkpoint write; add unit test for resume-after-fail | #3 |
| H-SEC-04 | Scope SSE events by `ownerId` | PENDING | Pass owner on all `publish`; remove broadcast for user events; update clients | #4 |
| H-SEC-05 | Exact email match for defects access | PENDING | Replace `includes` with parsed email equality; add unit tests | #5 |
| H-BUG-01 | chainDataDeploy waits for chained jobs | PENDING | Keep deployment running; link `deploymentId` on chained jobs; terminal update on last job | #6 |
| H-SEC-06 | Remove intelligent-deploy `system` IDOR | PENDING | Propagate `createdBy`; owner/admin only on getRun | #7 |
| H-SEC-07 | Enforce SOQL identifiers in builders | PENDING | Call `assertSoqlIdentifier` in all builders + Zod refine | #8 |
| H-SEC-08 | Signup password strength in schema | PENDING | Refine with `scorePassword` / `MIN_SIGNUP_PASSWORD_SCORE` | #9 |
| H-BUG-02 | Add `defects` to `updateUserAccessSchema` | PENDING | Sync enum with `APP_MODULES` | #10 |
| H-BUG-03 | Orchestrator retry queue executable or removed | PENDING | Implement retry loop or delete dead code; update docs | #11 |
| H-SEC-09 | Map Copilot route in `ROUTE_MODULE_MAP` | PENDING | Add route → `copilot` module | #12 |
| H-BUG-04 | Dashboard cache hydrate + fetch race | PENDING | Hydrate on cacheKey change; request id / AbortController | #13 #14 |
| H-BUG-05 | Metadata SSE / diff / history job isolation | PENDING | Fix effect deps; diff token; split history vs live job state | #15 #16 #17 |
| H-BUG-06 | Scratch launch error surfacing | PENDING | catch + error state in `launchPipeline` | #18 |
| H-SEC-10 | Sanitize attachment HTML (XSS) | PENDING | DOMPurify before `dangerouslySetInnerHTML` | #19 |

### Operations / architecture

| ID | Item | Status | Actionable tasks | Doc |
|----|------|--------|------------------|-----|
| H-OPS-01 | Split API HTTP from BullMQ workers | PENDING | Env gate or `apps/worker`; update compose/docs | [repo-improvement-guide A1](./docs/repo-improvement-guide.md) |
| H-OPS-02 | Prisma migration baseline | PENDING | Commit migrations; CI `migrate deploy`; stop push in shared envs | A2 |
| H-OPS-03 | OAuth in-progress state in Redis | PENDING | Replace process `Map` with Redis TTL keys | A3 |
| H-QA-01 | CI: build + lint + test | PENDING | GitHub Actions; add web `test` script; expand orchestrator tests | E1 E2 |

---

## Medium priority

| ID | Item | Status | Actionable tasks | Ref |
|----|------|--------|------------------|-----|
| M-SEC-01 | Remove automation-run `system` bypass | PENDING | Owner/admin only | #20 |
| M-SEC-02 | Validate `sourceOrgId` ownership on deploy create/list | PENDING | `assertOrgOwned` + scoped list | #21 |
| M-SEC-03 | Replace query-string tokens for SSE | PENDING | Short-TTL SSE ticket or cookie session | #22 |
| M-SEC-04 | Trust proxy / X-Forwarded-For hardening | PENDING | Config-gated forwarded IP | #23 |
| M-SEC-05 | Pass client IP on `/auth/register` | PENDING | Match login/signup rate limit | #24 |
| M-BUG-01 | Atomic cancel vs complete | PENDING | Conditional DB update | #25 |
| M-BUG-02 | LRU cancel set (no global clear) | PENDING | Bounded map eviction | #26 |
| M-SEC-06 | Fail-closed job_log owner resolution | PENDING | Drop event if no owner | #27 |
| M-BUG-03 | In-memory Firestore `where()` filtering | PENDING | Implement or error clearly | #28 |
| M-SEC-07 | Cap base64 Excel payloads | PENDING | Zod `.max` | #29 |
| M-PERF-01 | PermissionSet known-rules without cartesian explosion | PENDING | Reference-scoped edges | #30 |
| M-PERF-02 | O(V+E) topological sort | PENDING | Reverse adjacency | #31 |
| M-PERF-03 | Cap compare `pageSize` | PENDING | Separate preview max | #32 |
| M-BUG-04 | Atomic copilot message append | PENDING | Transaction / arrayUnion | #33 |
| M-SEC-08 | Validate copilot action `href` | PENDING | Allowlist schemes/paths | #34 |
| M-SEC-09 | SELECT-only SOQL at schema layer | PENDING | Wire parse/validate helpers | #35 |
| M-UX-01 | Same-org validation + preview errors (Data Center) | PENDING | Shared guard; error UI | #36 #37 #38 |
| M-BUG-05 | Scratch credentials / org cache / search debounce / polling / preview race | PENDING | See issues | #39–#43 |
| M-API-01 | Global Zod → 400 filter | PENDING | Nest exception filter | B1 |
| M-API-02 | Shared DTO types in `@sfcc/shared` | PENDING | Export + adopt in web | B2 |
| M-OPS-01 | Real `/health/ready` probes | PENDING | DB + Redis ping | A4 |
| M-FE-01 | Unified `useJobTracker` | PENDING | Replace hand-rolled SSE | C1 |

---

## Low priority

| ID | Item | Status | Actionable tasks | Ref |
|----|------|--------|------------------|-----|
| L-SEC-01 | Derive `approvedBy` from auth user | PENDING | Ignore body field | #44 |
| L-SEC-02 | Harden / audit `ADMIN_EMAILS` auto-admin | PENDING | Prod policy + logging | #45 |
| L-BUG-01 | Auth Redis fallback when not ready | PENDING | Check connection status | #46 |
| L-PERF-01 | Lazy-mount Data Center tabs | PENDING | Mount on first select | #47 |
| L-BUG-02 | Reset CustomObject children loading | PENDING | finally / on selection change | #48 |
| L-A11Y-01 | Credentials drawer + diff fullscreen a11y | PENDING | dialog role, Escape, focus | #49 #50 |
| L-QA-01 | Remove or wire deployment state machine | PENDING | Use or delete | #51 |
| L-QA-02 | Remove dead onboarding constant | PENDING | Single API name | #52 |
| L-BUG-03 | Controlled error on malformed JWT in dev | PENDING | try/catch → Invalid token | #53 |
| L-OBS-01 | Request IDs + structured logging | PENDING | Interceptor + OTel | D1 |
| L-FE-01 | Centralize parseApiError + toasts | PENDING | `@/lib/errors` | C2 |
| L-FEAT-01 | Developer Board email alerts | DEFERRED | Design only today | [email alerts doc](./docs/developer-board-email-alerts.md) |

---

## Suggested next 5 tasks (execute in order)

1. **H-DOC-01** — Finish linking living docs from README (this PR).
2. **H-SEC-02** — Unsigned JWT fail-closed (highest auth risk).
3. **H-SEC-01** — Admin-only Azure connection mutations.
4. **H-SEC-04** — SSE `ownerId` scoping.
5. **H-SEC-03** — Checkpoint resume correctness.

After each: update this file, `CHANGELOG.md`, and add `docs/improvements/YYYY-MM-DD-<id>.md`.

---

## Feature ideas (backlog — not yet scheduled)

| Idea | Value | Notes |
|------|-------|-------|
| Multi-tenant org isolation (tenantId) | High | Beyond per-user ownership |
| Scratch org pool / warm standby | High | Faster developer onboarding |
| Policy-as-code for deploy approvals | Medium | Gate prod targets |
| OpenAPI generation from Nest + Zod | Medium | Contract testing |
| Playwright e2e for scratch + metadata happy paths | High | Production confidence |
| Cost/usage metering per org job | Low | FinOps |
| Email alerts for ADO work items | Medium | See existing design doc |

---

## Change log for this roadmap file

| Date | Change |
|------|--------|
| 2026-07-14 | Initial roadmap from architecture analysis + Issues #1–#53 + improvement guide |
