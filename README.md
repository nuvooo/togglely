![Togglely](.github/banner.png)

# 🚩 Togglely - Feature Toggle Management Platform

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/flags-dark.png">
  <img src="docs/images/flags-light.png" alt="The feature flags table of a project with one switch per environment">
</picture>

A complete, self-hosted Feature Toggle Management Platform. Manage feature flags, organizations, projects, and environments with a modern web interface and a powerful API.

🌐 **Website**: [togglely.de](https://togglely.de/)  
📖 **Documentation**: [togglely.de/docs](https://togglely.de/docs)  
💻 **GitHub**: [github.com/nuvooo/togglely](https://github.com/nuvooo/togglely)

## ✨ Features

- 🔐 **User Authentication & Authorization**
  - JWT-based authentication
  - Role-based access control (Owner, Admin, Member, Viewer)
  - Organization-based multi-tenant architecture

- 🏢 **Organizations & Projects**
  - Multiple organizations per user
  - Projects within organizations
  - Team management with invitations

- 🌍 **Environments**
  - Development, Staging, Production
  - Independent flag states per environment

- 🚦 **Feature Toggles**
  - Multiple types: Boolean, String, Number, JSON
  - Targeting rules with conditions
  - Real-time updates

- 📊 **Audit Logs**
  - Traceability of all changes
  - Filtering by user, project, entity

- 🔑 **API Keys**
  - Server, Client, and SDK Keys
  - MCP Keys for AI agents (project-scoped, hashed, shown once)
  - Expiration dates and revocation

- 🤖 **AI Agents (MCP)**
  - Built-in MCP server at `/api/mcp` for Claude Code and other MCP clients
  - Create, update, toggle and clean up flags right from your editor
  - Toggling only in environments you allow per key, enforced server-side
  - Every change is audit-logged "via MCP key"

- 🚀 **SDKs for Various Languages**
  - Official JavaScript/TypeScript SDK
  - Easy integration into applications

## 📸 Screenshots

<table>
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/images/targeting-dark.png">
        <img src="docs/images/targeting-light.png" alt="Two targeting rules on a flag in the production environment">
      </picture>
      <p align="center"><b>Targeting rules</b></p>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/images/experiment-dark.png">
        <img src="docs/images/experiment-light.png" alt="A running experiment with its flag, environment and traffic share">
      </picture>
      <p align="center"><b>Experiments</b></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/images/audit-log-dark.png">
        <img src="docs/images/audit-log-light.png" alt="The audit log of an organization listing recent changes">
      </picture>
      <p align="center"><b>Audit log</b></p>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/images/webhooks-dark.png">
        <img src="docs/images/webhooks-light.png" alt="The webhooks page of a project with two configured webhooks">
      </picture>
      <p align="center"><b>Webhooks</b></p>
    </td>
  </tr>
</table>

## 🚀 Quick Start

### Prerequisites

- Docker Engine 28+ with Docker Compose 2.20.2+ (for health check start intervals)
- OpenSSL for the example below, or another secure random secret generator

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/nuvooo/togglely.git
cd togglely
```

2. **Create a `.env` with a JWT secret** (required, min. 32 chars)

```bash
# In a fresh checkout only. Keep an existing JWT_SECRET across restarts.
(umask 077; set -C; echo "JWT_SECRET=$(openssl rand -hex 32)" > .env)
```

3. **Start Docker Containers**

```bash
docker compose up -d --build
```

4. **Access the application**

- Frontend: http://localhost:3000
- Backend API: http://localhost:4000
- API Health: http://localhost:4000/health

On first start the app opens a setup page where you create the first account and organization.

All published ports default to loopback. For LAN access set `FRONTEND_BIND_ADDRESS`
to the host's LAN IPv4 address in `.env`, then recreate the frontend. Before
exposing a fresh instance, generate a separate `SETUP_TOKEN` with `openssl rand -hex 32`,
set `FRONTEND_URL` and `CORS_ORIGINS` to the exact browser origin and use HTTPS
through a reverse proxy. Keep MongoDB and Redis private. See [SECURITY.md](SECURITY.md).

## 📁 Project Structure

```
togglely/
├── backend/           # NestJS API
│   ├── src/modules/   # Feature modules, controllers, services and tests
│   ├── src/shared/    # Shared infrastructure and startup migrations
│   └── prisma/            # Database Schema
├── frontend/          # React/TypeScript Frontend
│   └── src/
│       ├── components/    # React Components
│       ├── pages/         # Page Components
│       └── store/         # Zustand Stores
├── docs/              # API and architecture notes
└── docker-compose.yml # Docker Compose Configuration
```

## 🔧 Development

Follow [the contributor setup](CONTRIBUTING.md#development-setup) to run NestJS and
Vite against the local MongoDB replica set and Redis. The backend uses Prisma
`db push` for MongoDB schema synchronization. The Docker entrypoint runs it
before startup unless `SKIP_DB_PUSH=true`. Back up existing data before upgrades.

## 🤖 AI Agents (MCP)

Togglely ships an [MCP](https://modelcontextprotocol.io) server, so an AI agent such as Claude Code can create a flag while you plan a feature, toggle it while developing and remove it once the feature is rolled out — without leaving the editor.

### Connect Claude Code

1. In the dashboard go to **Organization → API Keys → Create** and choose **MCP (AI agent)**.
2. Pick the project and the environments the agent may toggle (e.g. only `development`). Without a selection the key can read, create and delete flags, but not toggle them.
3. Copy the command shown once after creation and run it:

```bash
claude mcp add --transport http togglely https://<your-togglely-host>/api/mcp \
  --header "Authorization: Bearer tkm_..."
```

### Tools

| Tool                      | What it does                                                                                                                       |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `get_project`             | Project, environments (incl. whether the key may toggle them), brands                                                              |
| `list_flags` / `get_flag` | Flags with their state per environment and brand override                                                                          |
| `create_flag`             | New flag (Boolean, String, Number, JSON) — starts off in every environment                                                         |
| `update_flag`             | Change name or description                                                                                                         |
| `set_flag_state`          | Turn on/off or set the value — only in environments allowed for the key                                                            |
| `delete_flag`             | Two steps (dry run, then `confirm`) — only if the flag has the same state everywhere and no targeting rules or running experiments |

### Security model

- One MCP key = one project. Keys are stored hashed (`tkm_` prefix) and shown only once.
- Any member can create their own MCP key; the key acts with the creator's current role.
- The environment lock and the delete rule are enforced by the server, not by the agent's prompt.
- Rate limits: 120 requests/min per key, 600 requests/min per IP. SDK endpoints reject MCP keys.

Details: [Connecting AI agents (MCP)](docs/API.md#ki-agenten-anbinden-mcp).

## 📡 API Endpoints

### Authentication

| Method | Endpoint             | Description   |
| ------ | -------------------- | ------------- |
| POST   | `/api/auth/register` | Register user |
| POST   | `/api/auth/login`    | Login         |
| GET    | `/api/auth/me`       | Current user  |

### Organizations

| Method | Endpoint                         | Description          |
| ------ | -------------------------------- | -------------------- |
| GET    | `/api/organizations`             | List organizations   |
| POST   | `/api/organizations`             | Create organization  |
| GET    | `/api/organizations/:id`         | Organization details |
| GET    | `/api/organizations/:id/members` | List members         |

### Projects

| Method | Endpoint                            | Description     |
| ------ | ----------------------------------- | --------------- |
| GET    | `/api/projects/organization/:orgId` | List projects   |
| POST   | `/api/projects/organization/:orgId` | Create project  |
| GET    | `/api/projects/:id`                 | Project details |

### Feature Toggles

| Method | Endpoint                                               | Description              |
| ------ | ------------------------------------------------------ | ------------------------ |
| GET    | `/api/feature-flags/project/:projectId`                | List flags               |
| POST   | `/api/feature-flags/project/:projectId`                | Create flag              |
| POST   | `/api/feature-flags/:id/toggle`                        | Toggle flag              |
| PATCH  | `/api/feature-flags/:flagId/environments/:envId/value` | Change environment value |

Webhook edits return HTTP `409 Conflict` if the stored scope or enabled state
changes during the update. Reload the webhook and review its scope before retrying.

### SDK Endpoints (for client applications)

| Method | Endpoint                                          | Description        |
| ------ | ------------------------------------------------- | ------------------ |
| GET    | `/sdk/flags/:projectKey/:environmentKey`          | All flags          |
| GET    | `/sdk/flags/:projectKey/:environmentKey/:flagKey` | Single flag        |
| GET    | `/sdk/stream/:projectKey/:environmentKey`         | Live changes (SSE) |

## 💻 SDK Integration

See [togglely-sdk](https://github.com/nuvooo/togglely-sdk) for installation and
framework examples. Use a client key in browser code. Keep server keys private.
For a local API check, export `TOGGLELY_API_KEY` and substitute your project
and environment keys:

```bash
curl --fail -H "X-API-Key: ${TOGGLELY_API_KEY}" \
  http://localhost:4000/sdk/flags/my-project/development
```

## 🏗️ Architecture

### Multi-Tenant Architecture

Togglely uses an organization-based multi-tenant architecture:

```
Users
  └── Organizations (Owner, Admin, Member, Viewer)
        └── Projects
              └── Environments (Dev, Staging, Prod)
                    └── Feature Toggles
                          └── Targeting Rules
```

### Database Schema

- **MongoDB**: Document-based database for all data
- **Redis**: Caching for SDK requests (30s TTL)

### Security

- Passwords hashed with bcrypt
- JWT for session management
- API Keys for SDK access
- Hashed, project-scoped MCP keys for AI agents with a server-side environment lock
- Role-based access control

## 📝 Environment Variables

| Variable       | Description | Default     |
| -------------- | ----------- | ----------- |
| `DATABASE_URL` | MongoDB URL | -           |
| `REDIS_URL`    | Redis URL   | -           |
| `JWT_SECRET`   | JWT Secret  | -           |
| `PORT`         | API Port    | 4000        |
| `NODE_ENV`     | Environment | development |

## 🧪 Testing

```bash
npm --prefix backend test
npm --prefix frontend test
```

## 📦 Deployment

### Docker Production

The quick start targets a single local host. For Coolify see
[docker-compose.coolify.yml](docker-compose.coolify.yml). Configure TLS, private
database networking, secrets and backups before allowing traffic.

### Manual Deployment

1. Install MongoDB as a replica set and install Redis
2. Install Node.js 22+
3. Build and start backend
4. Build and serve frontend

### Password Reset Without Email

Without SMTP, users cannot receive reset mails. Two alternatives:

- **Organization owners** can create a one-time reset link for a member
  (`POST /api/organizations/:id/members/:userId/password-reset-link`).
  This only works if the owner owns _every_ organization the user belongs to
  and the user is not an owner of any organization (owners may still reset
  their own account); otherwise the server administrator has to do it.
- **Server administrators** can create a reset link on the server:

```bash
docker exec -it togglely-backend node dist/cli reset-password 'user@example.com'
# without Docker: cd backend && npm run cli -- reset-password 'user@example.com'
```

Always wrap the email in single quotes: valid addresses may contain shell
metacharacters such as `$`, `` ` ``, `|` or `&`. A `'` inside the address is
written as `'\''`, e.g. `'o'\''brien@example.com'`.

The link is printed to the terminal, is valid for 1 hour and replaces any
previously issued reset link. No mail is sent. The command boots the backend's
application context: it needs the same environment (database, secrets) as the
server and runs the startup migrations before creating the link. The audit log
records it as `user.password_reset_link_created_by_operator` (actor: server
operator).

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for local setup, tests and pull requests.
For confidential reports, follow [SECURITY.md](SECURITY.md).

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

## 🙏 Credits

- Built with React, Node.js, MongoDB, Redis
- Icons by Heroicons
