# Repository Improvement Guide

> Improvements you can make in this repo **apart from** the filed defect/bug issues.
> This document focuses on architecture, reliability, developer experience, observability, and maintainability.

**Scope:** `apps/api`, `apps/web`, `packages/*`  
**Out of scope:** The 53 GitHub issues already filed for functional bugs, security holes, races, and UI defects — fix those separately (see Issues #1–#53).

**Master tracking:** Status of these items lives in [`IMPROVEMENT_ROADMAP.md`](../IMPROVEMENT_ROADMAP.md) (IDs like `H-OPS-01`, `M-API-01`).  
**Before starting work:** Read [`docs/README.md`](./README.md) and check for an existing ADR or feature doc.

---

## How to use this guide

1. Pick one track (Reliability, Contracts, Quality, Observability, or UX).
2. Find the matching roadmap ID and set it to `IN_PROGRESS`.
3. Implement behind clear acceptance criteria (listed per item).
4. Add or extend tests so the improvement does not regress.
5. Update `CHANGELOG.md` + add `docs/improvements/YYYY-MM-DD-….md`.
6. Prefer small PRs: one improvement theme per PR.

---

## Track A — Reliability & operations

### A1. Split HTTP API from BullMQ workers

**Why:** Today `WorkersModule` loads with the Nest HTTP app. Clustering (`apps/api/src/cluster.ts`) forks full processes that each consume queues. Scaling API replicas also scales job consumers and can duplicate work (SF CLI, SFDMU, git clones).

**Files to start:**
- `apps/api/src/app.module.ts`
- `apps/api/src/modules/workers/workers.module.ts`
- `apps/api/src/modules/queue/worker.registry.ts`
- `apps/api/src/cluster.ts`

**Suggested change:**
- Gate worker registration with `ENABLE_QUEUE_WORKERS=true`, **or**
- Extract `apps/worker` that imports only queue + worker modules.
- Deploy API and worker as separate processes/services.

**Acceptance criteria:**
- [ ] HTTP-only process does not register BullMQ consumers.
- [ ] Worker-only process does not expose public HTTP routes (or exposes health only).
- [ ] Docs updated for local `api` + `worker` startup.

---

### A2. Commit Prisma migrations (stop `db push` for shared environments)

**Why:** `packages/db/prisma/schema.prisma` exists, but there is no reliable migration history. `db push` is unsafe across environments and blocks rollback.

**Files to start:**
- `packages/db/prisma/schema.prisma`
- `packages/db/package.json` (db scripts)

**Suggested change:**
- Baseline current schema into `prisma/migrations/`.
- Use `prisma migrate deploy` in deploy/CI.
- Keep `db push` for local prototyping only.

**Acceptance criteria:**
- [ ] At least one committed migration matching current schema.
- [ ] Deploy docs use `migrate deploy`.
- [ ] CI fails if schema drifts from migrations.

---

### A3. Move Salesforce OAuth “in progress” state to Redis

**Why:** `orgs.service.ts` keeps active authorizations in a process-local `Map`. Under clustering, authorize/cancel can hit a different worker and fail or get stuck.

**Files to start:**
- `apps/api/src/modules/orgs/orgs.service.ts`
- `apps/api/src/modules/queue/queue.service.ts` (Redis connection)

**Suggested change:**
- Store active OAuth sessions in Redis with TTL (alias/userId → state).
- Cancel/authorize always read/write Redis.

**Acceptance criteria:**
- [ ] OAuth connect works with `cluster` / multi-replica API.
- [ ] Cancel works regardless of which process handled authorize.
- [ ] Entries expire automatically (TTL).

---

### A4. Real health probes

**Why:** Current health returns uptime-style “ok”. Monitoring also treats Redis as “env var present,” not a live ping. Load balancers can send traffic to broken pods.

**Files to start:**
- `apps/api/src/modules/health/health.controller.ts`
- `apps/api/src/modules/monitoring/monitoring.service.ts`

**Suggested change:**
- `GET /health/live` — process up.
- `GET /health/ready` — Postgres `SELECT 1` + Redis `PING` (+ optional queue connectivity).
- Surface real probe results in dashboard health payload.

**Acceptance criteria:**
- [ ] Ready returns non-200 when DB or Redis is down.
- [ ] Live stays 200 for process-only liveness.
- [ ] Dashboard health reflects real Redis connectivity.

---

### A5. Stop silent worker audit / terminal-state swallows

**Why:** Worker completion paths often `.catch(() => undefined)` on audit and status persistence. UI can show success while forensic data is missing.

**Files to start:**
- `apps/api/src/modules/queue/worker.registry.ts`
- Related workers under `apps/api/src/workers/`

**Suggested change:**
- Structured log on every failed audit write.
- Retry once; if terminal status cannot be persisted, mark job failed or raise an alert metric.

**Acceptance criteria:**
- [ ] Failed audit writes are visible in logs/metrics.
- [ ] No silent `.catch(() => undefined)` on terminal status updates.

---

### A6. Implement or honestly stub Azure / Jenkins pipeline triggers

**Why:** Some trigger methods return `{ triggered: true }` without calling external APIs. Operators believe a pipeline ran when it did not.

**Files to start:**
- `apps/api/src/integrations/azure/azure.service.ts`
- `apps/api/src/integrations/jenkins/jenkins.service.ts`
- `apps/api/src/modules/deployment/deployment.service.ts`

**Suggested change:**
- Call real Azure Pipelines / Jenkins APIs, **or**
- Return `501 Not Implemented` / clear `stubbed: true` so the UI cannot treat it as success.

**Acceptance criteria:**
- [ ] UI never shows “triggered” unless an external run was created or the stub is explicitly labeled.

---

## Track B — API contracts & validation

### B1. Global Zod error → HTTP 400 filter

**Why:** Most services use `schema.parse(body)`. Unhandled Zod errors become 500s. Auth/copilot use `safeParse`; others do not.

**Files to start:**
- Controllers/services that call `.parse(body)`
- Nest exception filter location under `apps/api/src/common/`

**Suggested change:**
- Add `ZodExceptionFilter` mapping `ZodError` → `{ statusCode: 400, issues: [...] }`.
- Optional helper: `parseBody(schema, body)`.
- Remove unused `class-validator` or adopt DTOs consistently (don’t mix both).

**Acceptance criteria:**
- [ ] Invalid body on major POST routes returns 400 with field issues.
- [ ] No Zod validation failure returns 500.

---

### B2. Share response DTOs via `@sfcc/shared`

**Why:** Web redefines types that the API already conceptually owns (dashboard, metadata compare, orgs, movements). Backend shape changes won’t fail at compile time in the UI.

**Files to start:**
- `apps/web/src/modules/dashboard/types.ts`
- `apps/web/src/modules/metadata-deployment/types.ts`
- `apps/web/src/hooks/use-orgs.ts`
- `packages/shared/src/**`

**Suggested change:**
- Export Zod schemas + inferred types from `@sfcc/shared`.
- Web imports those types; delete duplicates where possible.

**Acceptance criteria:**
- [ ] Dashboard / org / metadata compare response types live in shared package.
- [ ] Web builds against shared types (no divergent local copies for those APIs).

---

### B3. Cap unbounded payloads and caches

**Why (beyond filed schema bugs):** Large JSON caches and payloads hurt Postgres and memory even after validation fixes.

**Files to start:**
- `MetadataComparison.diffCache` usage in `metadata-compare.service.ts`
- Partner/excel base64 schema fields in `packages/shared/src/schemas/index.ts`

**Suggested change:**
- Per-item diff storage or size-capped cache with eviction.
- Explicit max sizes on large body fields (if not already fixed via issues).

**Acceptance criteria:**
- [ ] Diff cache cannot grow without bound for a single comparison.
- [ ] Documented max payload sizes for Excel imports.

---

### B4. Org alias uniqueness per user (tenancy)

**Why:** `OrgConnection.alias` is globally `@unique`. Multi-user deployments collide on common aliases (`DevHub`, `UAT`).

**Files to start:**
- `packages/db/prisma/schema.prisma`
- `apps/api/src/modules/orgs/orgs.service.ts`

**Suggested change:**
- `@@unique([createdBy, alias])` (or tenant + alias).
- Update `findByAlias` paths to be user-scoped.

**Acceptance criteria:**
- [ ] Two users can own the same alias string.
- [ ] Lookups never return another user’s org by alias alone.

---

## Track C — Frontend architecture & UX consistency

### C1. One job tracking hook for all deploy UIs

**Why:** `useJobEventStream` exists for scratch org, but most modules hand-roll `EventSource` and sometimes poll in parallel.

**Files to start:**
- `apps/web/src/hooks/use-job-event-stream.ts`
- Call sites: metadata compare, generic deploy, azure deploy, execution console, data-center panels

**Suggested change:**
- Extend to a `useJobTracker({ jobId, onTerminal, onLog })`.
- Replace hand-rolled SSE + dual polling.

**Acceptance criteria:**
- [ ] Metadata / data-center / azure deploy use the shared hook.
- [ ] No panel both polls HTTP and opens SSE for the same job without a documented reason.

---

### C2. Centralize API error parsing + user feedback

**Why:** `parseApiError` is duplicated; many paths only `console.error`. Long-running flows fail silently.

**Files to start:**
- `apps/web/src/services/api.ts`
- `auth-context.tsx`, `use-integrations-workspace.ts`
- Deploy/scratch panels with bare catch blocks

**Suggested change:**
- Single `@/lib/errors` helper.
- Toast or `InlineAlert` for recoverable async failures.
- Optional: add a toast library if the design system expects one.

**Acceptance criteria:**
- [ ] One shared error parser.
- [ ] Primary async actions (deploy, scratch launch, org connect) always show user-visible errors.

---

### C3. Lazy-mount Data Center tabs

**Why:** All tab panels mount at once (`hidden`), triggering redundant API calls on first visit.

**Files to start:**
- `apps/web/src/modules/data-center/data-center-workspace.tsx`

**Suggested change:**
- Mount a tab the first time it is selected (keep mounted after if state must be preserved).

**Acceptance criteria:**
- [ ] Opening Data Center on CONA does not fetch unrelated tab data until those tabs open.

---

### C4. Org list cache invalidation bus

**Why:** Disconnect invalidates cache, but mounted `useOrgs` consumers do not refetch (related to filed issue #40 — also an architecture pattern to standardize).

**Files to start:**
- `apps/web/src/hooks/use-orgs.ts`
- Integrations disconnect flow

**Suggested change:**
- Small event/subscription: `invalidateOrgsCache()` notifies listeners to refetch.
- Or refetch on focus/route enter.

**Acceptance criteria:**
- [ ] After disconnect, open deploy forms no longer list the removed org without full page reload.

---

## Track D — Observability

### D1. Request correlation IDs + structured logging

**Why:** `@opentelemetry/api` is in dependencies but unused. Integrations and workers mostly use `console.*`. Hard to tie UI action → API → job → SF CLI.

**Files to start:**
- `apps/api/src/main.ts` / `start-api.ts`
- Nest interceptor under `apps/api/src/common/`
- Workers publishing logs

**Suggested change:**
- Middleware/interceptor: accept or generate `x-request-id`.
- JSON logs with `requestId`, `userId`, `jobId`.
- Propagate ID into job payloads and worker logs.
- Optionally enable OTel HTTP + BullMQ spans.

**Acceptance criteria:**
- [ ] Every HTTP response includes `x-request-id`.
- [ ] Worker logs for a job include the originating request/job id.
- [ ] No new `console.log` in integration services (use Nest `Logger` or structured logger).

---

### D2. Metrics for queue depth and failed jobs

**Why:** Operators lack a first-class view of backlog and failure rate beyond ad-hoc monitoring pages.

**Files to start:**
- `apps/api/src/modules/queue/queue.service.ts`
- `apps/api/src/modules/monitoring/*`

**Suggested change:**
- Expose queue waiting/active/failed counts.
- Alert thresholds (docs + optional webhook later).

**Acceptance criteria:**
- [ ] Monitoring API returns live queue counts from Redis/BullMQ.
- [ ] Documented how to interpret dead-letter / failed job replay.

---

### D3. Align BullMQ retention with Postgres job table

**Why:** `removeOnFail` / `removeOnComplete` limits can drop Bull jobs before operators replay from monitoring.

**Files to start:**
- `apps/api/src/modules/queue/queue.service.ts`
- Monitoring dead-letter / replay flows

**Suggested change:**
- Treat Prisma `job` as source of truth for replay.
- Raise or disable aggressive Bull eviction; add reconciler if both stores are required.

**Acceptance criteria:**
- [ ] Failed jobs remain replayable from the UI for a documented retention window.

---

## Track E — Quality gates & developer experience

### E1. CI pipeline

**Why:** No in-repo workflow was found enforcing build/lint/test. Web has no `test` script; API has few specs; smoke test only checks shared exports.

**Suggested change:**
```text
on: pull_request / push main
steps:
  - npm ci
  - turbo run build
  - turbo run lint
  - turbo run test
  - optional: smoke against health endpoint
```

**Acceptance criteria:**
- [ ] PRs cannot merge red on build/lint/test.
- [ ] `apps/web` has a `test` script (even if initially small).

---

### E2. Expand automated tests (highest value targets)

| Area | Package / app | What to cover |
|------|---------------|---------------|
| Checkpoint + planner | `packages/metadata-orchestrator` | Resume after failed batch, batch plan sizing |
| Authz helpers | `apps/api` | Org ownership, module guards |
| Shared SOQL builders | `packages/shared` | Identifier validation, SELECT-only |
| Critical hooks | `apps/web` | Dashboard days switch, job tracker reconnect |

**Acceptance criteria:**
- [ ] Orchestrator execution/checkpoint have unit tests with fixtures.
- [ ] At least one web hook test suite runs in CI.

---

### E3. Enable full TypeScript `strict` on API

**Why:** Web uses `"strict": true`; API enables some flags but not full strict. JSON/`unknown` bodies hide null bugs.

**Files to start:**
- `apps/api/tsconfig.json`

**Suggested change:**
- Enable `"strict": true`.
- Fix resulting errors in small batches.
- Parse Prisma JSON columns with Zod at boundaries.

**Acceptance criteria:**
- [ ] API `tsc` passes with `strict: true`.

---

### E4. Shared ESLint config

**Why:** ESLint is referenced inconsistently; unused vars and floating promises slip through.

**Suggested change:**
- Root ESLint flat config for `apps/*` and `packages/*`.
- Rules: `no-floating-promises`, unused imports, consistent import order.

**Acceptance criteria:**
- [ ] `turbo run lint` is meaningful and fails CI on violations.

---

### E5. Improve local smoke testing

**Why:** `scripts/smoke-test.js` only asserts a few `@sfcc/shared` exports.

**Suggested change:**
- Smoke: boot API → `GET /health/live` → optional authenticated ping.
- Document required env vars in `.env.example` (already present — keep in sync).

**Acceptance criteria:**
- [ ] One command verifies API process + health after local start.

---

## Track F — Product / feature docs already planned

Existing future-phase doc (do not duplicate work blindly):

| Doc | Path |
|-----|------|
| Developer Board email alerts | `docs/developer-board-email-alerts.md` |

When implementing new product features, add a short design doc under `docs/` first (problem, flow, acceptance criteria), same style as the email-alerts note.

---

## Recommended roadmap (apart from bug fixes)

| Phase | Focus | Outcomes |
|-------|--------|----------|
| **1** | A1 worker split, A2 migrations, A4 health | Safe deploys and scale |
| **2** | B1 Zod filter, E1 CI, E2 orchestrator tests | Fewer regressions |
| **3** | A3 OAuth Redis, D1 request IDs | Multi-instance correctness + debuggability |
| **4** | B2 shared types, C1 job tracker, C2 errors | Consistent API/UI contracts |
| **5** | A5–A6 stubs/audits, D2–D3 queue ops, E3–E4 strict/lint | Hardening |

---

## Definition of done for “improved repo” (non-bug track)

- [ ] API and workers can run as separate processes
- [ ] Schema changes ship via Prisma migrations
- [ ] CI runs build + lint + tests on every PR
- [ ] Invalid API input returns 400 with structured issues
- [ ] Health ready reflects DB/Redis
- [ ] Request IDs appear in API and worker logs
- [ ] Web consumes shared DTO types for core modules
- [ ] Job UIs share one streaming/tracking hook
- [ ] Pipeline triggers are real or explicitly stubbed

---

## Related references

- Filed defects (fix separately): GitHub Issues #1–#53 in this repository
- Auth / modules map: `packages/shared/src/auth.ts`
- Queue workers: `apps/api/src/modules/queue/worker.registry.ts`
- Orchestrator core: `packages/metadata-orchestrator/src/`
- Web API client: `apps/web/src/services/api.ts`
