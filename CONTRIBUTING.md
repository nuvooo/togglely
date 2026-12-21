# Contributing to Togglely

Thank you for your interest in contributing to Togglely! This guide will help you get started.

## Project Structure

Togglely is split across multiple repositories:

| Repository                                                     | Description                                      | Visibility   |
| -------------------------------------------------------------- | ------------------------------------------------ | ------------ |
| [togglely](https://github.com/nuvooo/togglely)                 | Backend (NestJS) + Frontend (React)              | Public (MIT) |
| [togglely-sdk](https://github.com/nuvooo/togglely-sdk)         | SDK packages (Core, React, Vue, Svelte, Vanilla) | Public (MIT) |
| [togglely-website](https://github.com/nuvooo/togglely-website) | Landing page + Documentation                     | Private      |

For SDK contributions, please head to the [togglely-sdk](https://github.com/nuvooo/togglely-sdk) repository.

## Development Setup

### Prerequisites

- Node.js 22.12+ (CI uses Node 22) and npm
- Docker Engine 28+, Docker Compose 2.20.2+ and OpenSSL
- Git

### Getting Started

1. Fork and clone the repository:

   ```bash
   git clone https://github.com/<your-username>/togglely.git
   cd togglely
   ```

2. From a fresh checkout, prepare the environment. The commands below use a
   POSIX shell and run from the repository root. Preserve any existing `.env`
   files. Generate independent secrets for sessions and first-run setup.

   ```bash
   (umask 077; set -C; sed -e "s/^JWT_SECRET=.*/JWT_SECRET=$(openssl rand -hex 32)/" \
     -e "s/^SETUP_TOKEN=.*/SETUP_TOKEN=$(openssl rand -hex 32)/" .env.example > .env)
   (umask 077; set -C; cat .env > backend/.env)
   docker compose up -d --wait mongodb redis
   npm ci --ignore-scripts
   ```

   Compose reads the root `.env`; NestJS and Prisma read `backend/.env`.
   The local database URL connects directly to the replica set member via
   loopback. Stop any Compose frontend and backend before using the same ports.

3. Install backend dependencies, sync the **local** schema and start NestJS:

   ```bash
   npm --prefix backend ci
   npm --prefix backend run db:generate
   npm --prefix backend run db:push
   npm --prefix backend run start:dev
   ```

4. In a second terminal at the repository root, start Vite:

   ```bash
   npm --prefix frontend ci
   npm --prefix frontend run dev
   ```

   NestJS listens on all interfaces. Keep port 4000 behind your firewall.
   Open http://localhost:3000 and use `SETUP_TOKEN` from `backend/.env`
   to complete setup. Vite proxies `/api` and
   `/sdk` to port 4000. Check http://localhost:4000/health for `status: ok`.

5. Verify everything works:

   ```bash
   npm --prefix backend run typecheck
   npm --prefix backend test
   npm --prefix backend run build
   npm --prefix frontend test
   npm --prefix frontend run build
   npm run biome:lint
   ```

## Code Style

- **Linter/Formatter:** [Biome](https://biomejs.dev/). CI runs `npm run biome:lint`.
  `npm run biome:check` also checks formatting and import order across the
  repository. Existing files have outstanding formatting differences.
  Run `npx biome check path/to/changed-file` before submitting a change.
- **TypeScript:** Strict mode, no `any`, no `@ts-ignore`
- **Backend:** Do NOT use `import type` for DI-injected classes (breaks NestJS dependency injection)
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) format:
  - `feat(scope):` New feature
  - `fix(scope):` Bug fix
  - `refactor(scope):` Code restructuring
  - `test(scope):` Adding/updating tests
  - `docs(scope):` Documentation changes
  - `chore(scope):` Maintenance/tooling

## Pull Request Process

1. Create a feature branch from `main`:

   ```bash
   git checkout -b feat/my-feature
   ```

2. Make your changes and ensure:
   - All tests pass (`npm test` in backend and frontend)
   - Build succeeds (`npm run build` in both backend and frontend)
   - Linting passes (`npm run biome:lint` from root)
   - No `console.log` in production code

3. Commit using Conventional Commits format

4. Push and open a Pull Request against `main`

5. Fill out the PR template and wait for review

## Reporting Issues

- Report security issues privately using [SECURITY.md](SECURITY.md).
- Use the [issue tracker](https://github.com/nuvooo/togglely/issues)
- Check existing issues before creating a new one
- Use the provided issue templates (bug report or feature request)

## Architecture Overview

- **Backend:** NestJS 11 with modular architecture (one module per feature)
- **Database:** MongoDB via Prisma 5
- **Caching:** Redis with 30s TTL for SDK endpoints
- **Frontend:** React 19 + Vite + Tailwind CSS + Zustand
- **Auth:** JWT-based with role-based access control

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
