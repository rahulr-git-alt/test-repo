# Architecture Overview

**Date:** 2026-07-14  
**Status:** Current (as analyzed from source)  
**Related:** [IMPROVEMENT_ROADMAP.md](../IMPROVEMENT_ROADMAP.md), [repo-improvement-guide.md](./repo-improvement-guide.md)

---

## 1. System summary

The **Salesforce DevOps Command Center** is a Turborepo monorepo that creates and manages Salesforce orgs and related DevOps workflows. Users authenticate with Firebase; application roles and module grants live in PostgreSQL. Long-running Salesforce work runs on BullMQ workers backed by Redis. Real-time job progress is streamed via SSE.

```text
┌─────────────┐     /api/* proxy      ┌──────────────────────────────┐
│  Next.js    │ ───────────────────► │  NestJS API (:3001)           │
│  apps/web   │                      │  Auth · REST · SSE · Workers* │
└─────────────┘                      └───────────┬──────────────────┘
                                                 │
                    ┌────────────────────────────┼────────────────────────────┐
                    ▼                            ▼                            ▼
             PostgreSQL                    Redis / BullMQ              External systems
             (Prisma)                      (jobs + pub/sub)            SF CLI · SFDMU
                                                                       Firebase · Azure
                                                                       NVIDIA NIM
```

\*Workers are currently co-located with the HTTP API process (see ADR-001 recommendation).

---

## 2. Repository map

| Path | Role |
|------|------|
| `apps/web` | Next.js 15 UI — module workspaces, Firebase client auth |
| `apps/api` | NestJS REST API, SSE stream, BullMQ worker registration |
| `packages/shared` | Zod schemas, auth/module maps, SOQL helpers, shared types |
| `packages/db` | Prisma client + schema |
| `packages/firebase` | Admin SDK / token verification (+ dev fallback) |
| `packages/sf-cli` | Salesforce CLI wrappers |
| `packages/metadata-orchestrator` | Intelligent metadata graph, batching, checkpoint/resume |

---

## 3. Backend modules (`apps/api/src/modules`)

| Module | Responsibility |
|--------|----------------|
| `auth` | Signup/login/register, bootstrap admin, rate limiting |
| `orgs` | Salesforce org OAuth connect, aliases, ownership |
| `environment` | Azure DevOps connection, scratch org pipelines |
| `metadata` | Compare sessions, browse, pipeline deploy |
| `intelligent-deploy` | Orchestrated multi-batch metadata deploy |
| `data` | Org-to-org data, SFDMU, batches, templates, CONA |
| `deployment` | Deployment records, approvals, strategy triggers |
| `jobs` / `queue` / `workers` | Job lifecycle, BullMQ, process registry |
| `stream` | SSE event bus (Redis pub/sub fan-out) |
| `orchestrator` | Automation runs |
| `scratch-templates` | Scratch definition templates |
| `org-setup` / `provisioning` | Org setup & user provision flows |
| `copilot` / `agents` | AI copilot and agent sessions |
| `defects` | Azure DevOps work items (Developer Board) |
| `monitoring` / `health` | Dashboard metrics, health, dead-letter |
| `integrations` | Shared Azure/integration services |
| `plans` | Plan resources |

### Background workers (`apps/api/src/workers`)

- `scratch-org.worker.ts` — scratch org pipeline
- `metadata-deploy.worker.ts` — metadata (incl. intelligent + chain data)
- `sfdmu.worker.ts` / `data-deploy.worker.ts` — data movement
- `cona-seed.worker.ts` — CONA seed
- `org-setup.worker.ts` / `user-provision.worker.ts`
- `account-partner-import.worker.ts`
- `ai-analysis.worker.ts`

---

## 4. Frontend modules (`apps/web/src/modules`)

| Module | UI surface |
|--------|------------|
| `dashboard` | KPI / monitoring overview |
| `environment-center` | Orgs, Azure, scratch org wizard |
| `metadata-deployment` | Compare → analyze → deploy → history |
| `data-center` | Generic deploy, CONA, replication, org-to-org, templates |
| `deployment-center` | Azure/Jenkins-oriented deploys |
| `org-setup` / `provisioning` / `scratch-templates` | Setup & templates |
| `ai-copilot` | Copilot chat |
| `defects-command-centre` | Azure work items |
| `monitoring` / `admin` / `auth` | Ops & access |

Pattern: route under `app/(app)/…` → workspace component → hooks (`use-*-workspace.ts`) → `api()` / SSE.

---

## 5. Cross-cutting concerns

### Authentication & authorization

1. Firebase ID token → `AuthGuard` (`apps/api/src/common/auth.guard.ts`)
2. `AppUser` profile: role (`admin` / `user`), status, `grantedModules`
3. `RequireModule` / `RequireRole` guards
4. Resource ownership via `assertOrgOwned` / `userOwnedWhere` (`user-tenancy.util.ts`)
5. Route ↔ module map in `packages/shared/src/auth.ts` (`ROUTE_MODULE_MAP`)

### Real-time

- `StreamService` publishes typed events; Redis channel `sfcc:events` for multi-process fan-out
- Clients use `EventSource` (often `?token=` query — known improvement area)

### Data layer

- Prisma models: users, org connections, jobs, deployments, comparisons, intelligent deploy runs, Azure connection, etc.
- Migrations: **not yet committed as a baseline** (roadmap item)

### Shared validation

- Zod schemas in `packages/shared` — should be the single contract for API + web

---

## 6. Critical execution flows

### A. Scratch org pipeline

```text
UI wizard → POST /environment/scratch-org/pipeline
  → Automation run + jobs enqueued
  → scratch-org.worker (SF CLI)
  → SSE job_log / status
  → Credentials hydration in UI
```

### B. Metadata org-to-org deploy

```text
Compare session → select members → deploy
  → metadata-deploy.worker
  → optional intelligent orchestrator (graph → batches → checkpoint)
  → optional chainDataDeploy → SFDMU jobs
  → SSE + history
```

### C. Data center deploy

```text
Select orgs / SOQL / objects → preview → enqueue
  → sfdmu / data-deploy / cona-seed workers
  → batch progress polling / SSE
```

### D. Defects

```text
Azure PAT (global connection) → work items API
  → assignment checks → investigate / attachments preview
```

---

## 7. Known architectural risks (summary)

| Risk | Severity | Tracked in |
|------|----------|------------|
| Workers co-located with HTTP API | High | Roadmap H-OPS-01 |
| Unsigned JWT in non-prod without Admin SDK | Critical | Issue #2 |
| SSE events without `ownerId` broadcast | High | Issue #4 |
| Global Azure PAT mutable by any environment user | Critical | Issue #1 |
| Checkpoint advances on failed batch | Critical | Issue #3 |
| In-memory OAuth state under cluster | High | Roadmap H-OPS-03 |
| No Prisma migration history | High | Roadmap H-OPS-02 |
| Thin automated test / CI coverage | High | Roadmap H-QA-01 |

Full defect list: GitHub Issues #1–#53.  
Non-bug improvements: [repo-improvement-guide.md](./repo-improvement-guide.md).

---

## 8. Design principles going forward

1. **Clean boundaries** — web → shared contracts → API → packages (`sf-cli`, orchestrator); no business rules only in UI.
2. **SOLID** — one reason to change per service; depend on abstractions (queue, stream, org authz).
3. **Fail closed** on authz and secrets.
4. **Idempotent jobs** with explicit terminal states.
5. **Document every change** in changelog + roadmap + feature/improvement notes.

---

## 9. Files modified (this doc)

| Field | Value |
|-------|--------|
| Date | 2026-07-14 |
| Description | Initial architecture analysis documentation |
| Files modified | `docs/ARCHITECTURE.md` (created) |
| Reason | Establish living knowledge base baseline |
| Impact | Team can onboard and plan without reading entire codebase |
| Future improvements | Sequence diagrams per module; C4 diagrams; OpenAPI export |
