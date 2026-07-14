# Changelog

All notable changes to this project are documented in this file.

Format based on [Keep a Changelog](https://keepachangelog.com/).  
Types: **Added**, **Changed**, **Fixed**, **Security**, **Deprecated**, **Removed**, **Documentation**.

The changelog must stay in sync with code. Every merged task updates this file.

---

## [Unreleased]

### Documentation

- **2026-07-14** — Bootstrap living knowledge base for continuous production readiness.
  - **Description:** Added architecture overview, improvement roadmap, changelog, ADR index, TODO tracker, daily/weekly progress templates, docs index, and cross-links to existing improvement guides.
  - **Files modified:**
    - `docs/README.md`
    - `docs/ARCHITECTURE.md`
    - `docs/TODO.md`
    - `docs/adr/README.md`
    - `docs/adr/ADR-001-api-worker-separation.md`
    - `docs/progress/DAILY_SUMMARY.md`
    - `docs/progress/WEEKLY_SUMMARY.md`
    - `docs/features/.gitkeep`
    - `docs/improvements/.gitkeep`
    - `docs/improvements/2026-07-14-living-docs-bootstrap.md`
    - `IMPROVEMENT_ROADMAP.md`
    - `CHANGELOG.md`
    - `README.md` (Documentation section)
    - `docs/repo-improvement-guide.md` (existing; cross-linked)
  - **Reason for change:** Enable long-term continuity — completed / in-progress / pending work, decisions, and next steps must be discoverable after weeks or months.
  - **Impact:** Engineers can plan and resume work without tribal knowledge; every future change has a required documentation path.
  - **Future improvements:** Automate changelog reminders in CI; add OpenAPI and C4 diagrams under `docs/`.

### Added

- Repository improvement guide (non-bug track): `docs/repo-improvement-guide.md`.

---

## [Previous]

Historical product behavior prior to this documentation bootstrap is described in the root `README.md`. Defect findings from the 2026-07-14 code review are tracked as GitHub Issues #1–#53 and in `IMPROVEMENT_ROADMAP.md` (not yet fixed in code).
