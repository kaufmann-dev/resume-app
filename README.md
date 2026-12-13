# Resume App

[Quick Start](#quick-start) · [Authentication Setup](#authentication-setup) · [MCP Access](#mcp-access) ·
[Coolify Deployment](#coolify-deployment) · [VPS Deployment](#vps-deployment) · [Scripts](#scripts) ·
[Agent Instructions][agents]

A personal CV and résumé web application with a Vite frontend, an Express backend, and PostgreSQL persistence. It serves one shared document in compact and full views (`?view=full`), with passcode-protected viewer access, OIDC-protected admin editing, per-language PDF downloads, and an OAuth-protected MCP endpoint.

## Quick Start

Prerequisites: Node.js 26, npm, a reachable PostgreSQL database, and a confidential OIDC client (Pocket ID).

1. Install dependencies and build the frontend (required so the backend can serve the OAuth consent page from `dist/`):

```bash
npm install
npm run build
```

2. Set the required environment variables from [Authentication Setup](#authentication-setup) (for local admin login, set `ORIGIN=http://localhost:3001`).
3. Start the backend (`http://localhost:3001`) and, optionally, the Vite dev server (`http://localhost:5173`):

```bash
npm run server
npm run dev
```

On first startup against an empty database, the app optionally imports `document.json`, `passcodes.json`, and `resume.pdf` (as the English PDF) from `/data` or the project root. See `document.json.example` and `passcodes.json.example` for formats.

## Authentication Setup

Viewer login uses app-owned passcodes stored in PostgreSQL. Admin login uses Better Auth with Pocket ID as a confidential OIDC client (Authorization Code with PKCE S256).

Configure the Pocket ID client:

- **Public Client:** Off
- **Callback URL:** `https://<your-domain>/auth/callback/pocket-id` (local: `http://localhost:3001/auth/callback/pocket-id`)
- **Logout Callback URL:** `https://<your-domain>/` (local: `http://localhost:3001/`)

| Environment variable | Required | Purpose                                                                |
| -------------------- | -------- | ---------------------------------------------------------------------- |
| `DATABASE_URL`       | Yes      | PostgreSQL connection string for all persistent state.                 |
| `ORIGIN`             | Yes      | Canonical public origin (e.g., `https://<your-domain>`).               |
| `OIDC_ISSUER_URL`    | Yes      | Pocket ID issuer URL used for OIDC discovery.                          |
| `OIDC_CLIENT_ID`     | Yes      | Confidential OIDC client identifier.                                   |
| `OIDC_CLIENT_SECRET` | Yes      | Confidential OIDC client secret.                                       |
| `SESSION_SECRET`     | Yes      | Viewer session cookie signing secret (at least 32 characters).         |
| `BETTER_AUTH_SECRET` | Yes      | Better Auth secret for admin sessions and OAuth keys (32+ characters). |
| `PORT`               | No       | HTTP server port (defaults to `3001`).                                 |
| `NODE_ENV`           | No       | Set to `production` in production deployments.                         |

## MCP Access

The MCP server is exposed at `https://<your-domain>/mcp` (Streamable HTTP, `POST` only). Clients discover OAuth metadata via `/.well-known/oauth-protected-resource/mcp` and `/.well-known/oauth-authorization-server/auth`, register via CIMD or Dynamic Client Registration, and obtain admin consent at `/oauth/consent`.

| Scope          | Allowed tools                                                                                    |
| -------------- | ------------------------------------------------------------------------------------------------ |
| `resume:read`  | `list_sections`, `get_section`, `get_document`, `preview_document`                               |
| `resume:write` | `put_section`, `delete_section`, `put_item`, `delete_item`, `patch_document`, `replace_document` |

Use the editor's **MCP** tab for client setup snippets and to revoke connected apps.

## Coolify Deployment

- **Build Pack:** Railpack (`railpack.json` starts `node server.js`).
- **Base Directory:** `/` (server application, not a static site).
- **Persistent Storage:** PostgreSQL stores all runtime state. Attach `/data` only for an optional initial import, then remove it.
- **Required environment:** all required variables from [Authentication Setup](#authentication-setup) plus `NODE_ENV=production`.
- **Optional environment:** `PORT` (defaults to `3001`).
- **Domains:** `https://<your-domain>`.

## VPS Deployment

1. Build the frontend with `npm run build` and create `/etc/cv-resume-app.env` (mode `600`) with the production environment variables.
2. Install and start `cv-resume-app.service` via `systemd`; use `./deploy.sh` (`SERVICE_NAME=your-service-name ./deploy.sh` if renamed) for subsequent updates.
3. Configure Nginx to serve `dist/` and proxy `/api/`, `/auth/`, `/oauth/`, `/.well-known/`, `/mcp`, and fallback routes to `http://127.0.0.1:3001`, forwarding `Host`, `X-Forwarded-Host`, `X-Forwarded-Proto`, and `X-Forwarded-For`.

## Scripts

| Command                                     | Purpose                                                         |
| ------------------------------------------- | --------------------------------------------------------------- |
| `npm run dev`                               | Start the Vite frontend dev server.                             |
| `npm run server`                            | Start the Express backend server.                               |
| `npm run build`                             | Build the production frontend into `dist/`.                     |
| `npm run preview`                           | Preview the production frontend build locally.                  |
| `TEST_DATABASE_URL=<postgres-url> npm test` | Run integration tests against a disposable PostgreSQL database. |

[agents]: AGENTS.md
