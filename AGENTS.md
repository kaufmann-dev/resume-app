# Repository Instructions

## Build and Verification

- Install dependencies with `npm install` (Node.js 26, npm).
- Run `npm run build` to bundle both Vite entries (`index.html` and `oauth.html` in `vite.config.js`) into `dist/`.
- Run `npm run build` before testing local OAuth/MCP flows against `server.js`; the backend serves `/oauth/sign-in` and `/oauth/consent` from `dist/`.
- Run `npm run server` for the Express backend (`http://localhost:3001`) and `npm run dev` for the Vite dev server (`http://localhost:5173`).
- Run integration tests against a disposable PostgreSQL database:

```bash
TEST_DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/TEST_DATABASE npm test
```

- Tests (`test/*.test.js`) create and drop their own schemas via `test/helpers/database.js` and use a local stub for Pocket ID discovery; they never use `DATABASE_URL`.

## Architecture and Storage

- **PostgreSQL only:** `storage.js` is the sole runtime store (no file fallback). Startup creates tables and runs `app_migrations` under an advisory lock.
- **One-time import:** Migration version 1 in `app_migrations` imports `document.json`, `passcodes.json`, and `resume.pdf` (as the English PDF) from the first existing source in `/data`, `DATA_DIRECTORY`, `data/`, or the project root. Never delete `app_migrations` version 1.
- **Document model and edits:**
  - `document-store.js`: schema validation and atomic revision-checked writes.
  - `document-model.js`: projects `"all"` vs `"full"` visibility (`visibility` and `fieldVisibility`).
  - `document-patch.js`: RFC 6902 JSON Patch and per-operation diffing for MCP granular edits.
- **PDFs:** Résumé PDFs (`en`, `de`) and publication PDFs are stored in PostgreSQL `bytea` (10 MB limit, validated as PDF). Unreferenced publication PDFs older than 24 hours are pruned on content save.

## Frontend

- An element whose CSS class sets `display` ignores the `hidden` attribute. `.editor-overlay [hidden]` handles this inside the editor; elsewhere, add a rule such as `.tbtn-sub[hidden]`.
- Text in `index.html` stays English until `applyChrome` in `main.js` sets it. Localize every new visible string there.

## Auth, Origins, and MCP

- `site-config.js` defines `SITE_ORIGIN` and local hostname checks; `auth.js` (`loadAuthConfig`) rejects startup in `NODE_ENV=production` if `ORIGIN` does not match `SITE_ORIGIN`.
- Viewer sessions use `resume_session` (`express-session` in PostgreSQL, 24h idle / 7d absolute, `rolling: false`). Admin login uses Better Auth (`oauth.js`) with Pocket ID OIDC and `resume.session_token`.
- `mcp.js` serves Streamable HTTP stateless `POST` at `/mcp` (`GET` and `DELETE` return `405`), protected by Better Auth OAuth 2.1 (`@better-auth/mcp`, `@better-auth/oauth-provider`, `@better-auth/cimd`).
- `oauth-scopes.js` defines `resume:read` and `resume:write` and maps every MCP tool to its required scope; keep it in sync with `mcp.js` and `oauth-page.js`.
