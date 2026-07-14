# ADR-001: Separate HTTP API from BullMQ workers

- **Status:** Proposed  
- **Date:** 2026-07-14  
- **Deciders:** Engineering (pending acceptance)  
- **Roadmap:** H-OPS-01  

---

## Context

The NestJS application in `apps/api` currently imports `WorkersModule` and registers multiple BullMQ consumers in the same process that serves HTTP and SSE. `cluster.ts` can fork multiple full app instances, each consuming the same queues.

This couples web scalability to job concurrency, risks duplicate consumers under horizontal scale, and contends for Salesforce CLI / disk resources during metadata and data jobs.

## Decision

**Adopt process separation:**

1. HTTP/SSE API process does **not** register queue workers by default.
2. A dedicated worker process (env-gated in `apps/api` or a future `apps/worker`) registers BullMQ processors.
3. Both share PostgreSQL, Redis, and `@sfcc/*` packages.

Recommended env flag (interim): `ENABLE_QUEUE_WORKERS=true` only on worker deployments.

## Consequences

### Positive

- Scale API replicas without multiplying consumers.
- Isolate SF CLI-heavy workloads.
- Clearer failure domains and resource limits.

### Negative / risks

- Local dev needs two processes (document in README).
- Health checks must distinguish API vs worker readiness.
- Must ensure only one worker group per queue in a given environment (or use BullMQ concurrency deliberately).

## Alternatives considered

| Option | Why not (for now) |
|--------|-------------------|
| Sticky single-process forever | Does not meet production scale goals |
| Separate language worker | Unnecessary; Nest + existing workers are fine |
| Kubernetes Jobs per deploy | Higher ops complexity; revisit later |

## Follow-up tasks

- [ ] Implement env gate in `WorkersModule` / `worker.registry.ts`
- [ ] Update `docker-compose` / run scripts
- [ ] Document in `docs/ARCHITECTURE.md` when Accepted
- [ ] Add worker-specific `/health/ready` (queue connection)

## Change record

| Date | Description | Files | Reason | Impact | Future |
|------|-------------|-------|--------|--------|--------|
| 2026-07-14 | Draft ADR | `docs/adr/ADR-001-*.md` | Align team before coding | Decision pending | Accept after spike |
