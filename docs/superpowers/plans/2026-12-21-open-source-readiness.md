# Open source readiness implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make a fresh checkout usable and protect existing configuration during deletion.

**Architecture:** Use Prisma interactive transactions for dependent writes and exact scope matching for deferred webhook updates. Keep the existing Compose and Actions structure.

**Tech Stack:** NestJS, Prisma MongoDB, Jest, Vite, Vitest, Docker Compose.

**Spec:** [Approved design](../specs/2026-12-21-open-source-readiness-design.md)

## Global Constraints

Keep MIT, public APIs, schema and Coolify routing. No publication or deployment.

## Review Focus

Failed transaction commits must suppress notifications. Concurrent webhook edits must survive. Both example files must parse. LAN exposure must be intentional. First-use lazy loading must work during a full test run.

### 1. Deletion consistency

- [x] In `backend/src/modules/{environments,brands}` service specs simulate commit failure: `await expect(service.delete(id)).rejects.toThrow('conflict')` and `expect(changes.recordChange).not.toHaveBeenCalled()`. Assert webhook `environmentIds: { equals: ['env-1', 'env-2'] }`.
- [x] Run `npm test -- environments brands` in backend and confirm failures.
- [x] Wrap dependent writes in `delete(id: string)` in each service in one transaction. Update controller mocks and guard webhook writes with exact scope. Repeat tests and expect zero failures.

### 2. Local startup and CI

- [x] Reproduce SMTP parsing failures with `docker compose --env-file FILE config -q` for `.env.example` and `.env.staging.example`.
- [x] Quote whole sender values, fix local database URL and set `FRONTEND_BIND_ADDRESS` default to `127.0.0.1` in `docker-compose.yml`. Check default and override via `config --format json` with temporary JWT secret.
- [x] Exercise `frontend/src/components/shell/CommandPaletteLauncher.test.tsx` in isolation and full suite. Bound first-load wait. Run both examples and frontend tests in `.github/workflows/ci.yml`.

### 3. Contributor experience and verification

- [x] Reconcile `README.md` and `CONTRIBUTING.md` commands with package scripts and routes. Add `SECURITY.md` covering GitHub private reports and contact-only fallback.
- [x] Run both builds and test suites, Biome, Compose validation and `git diff --check`. Report results and residual risks.
