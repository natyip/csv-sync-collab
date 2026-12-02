# Project memory

## Product intent & audience

- Full-stack monorepo with at least two services: a frontend and a backend, orchestrated via Docker Compose.
- Audience: developers who need reproducible local dev (hot-reload) and production builds from the same codebase.

## Brand personality & voice

- Technical, direct, concise. Flags limitations honestly (e.g., couldn't run real image builds in the sandbox).

## Visual design & UX direction

- Frontend dev server is Vite; production ships a static bundle served via nginx (no Node server in prod).
- No UI-specific styling/layout facts inferred yet.

## Decisions, constraints & rationale

- Package manager: **npm** (`npm ci`, `npm ci --omit=dev`).
- Backend is Node/TypeScript: `tsx watch` for dev; production compiles with `tsc` to `dist/` and runs plain Node because the `start` script depends on `tsx` (a dev dependency), which is unsuitable for the slim production stage.
- Per-service multi-stage Dockerfiles with stages: shared `base`, `dev` (full deps + hot reload), `build` (compiles source to `dist/`), slim `production` (`NODE_ENV=production`, prod deps only, copies build artifacts only).
- `.dockerignore` per service excludes `node_modules`, `.git`, local `.env`, test/coverage, and build artifacts.
- Compose split into three files:
  - `docker-compose.yml`: shared service definitions, no source bind mounts, no hardcoded secrets; ports/API URL use `${VAR}` references with defaults.
  - `docker-compose.override.yml`: auto-merged by plain `docker compose up`; sets `build.target: dev`, dev env vars, source bind mounts with anonymous `node_modules` volumes.
  - `docker-compose.prod.yml`: opt-in via `-f`; sets `build.target: production`, `NODE_ENV=production`, `restart: unless-stopped`, no bind mounts.
- Dev workflow: `docker compose up -d --build`.
- Production workflow: `docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build`.
- Cleanup documented: `docker compose down`, `down -v`, `down --rmi all`.
- Existing application features, routes, and tests preserved.
- **`VITE_API_URL` is currently dead configuration.** It is defined in Compose files but never read by frontend code. `api.ts` hardcodes `http://localhost:5000/api`; `socket.ts` hardcodes `http://localhost:5000`. No file references `import.meta.env.VITE_API_URL`. It only works today because the hardcoded value happens to match the variable's default. Setting `VITE_API_URL` in `.env` or Compose has no effect.
- Proposed fix (not yet applied): read `import.meta.env.VITE_API_URL` with the current localhost value as fallback in both service files; update tests that assert the hardcoded URL.
- Validation constraint: Docker not available in the working sandbox; Compose files parsed as YAML only, real image builds not executed.

## Open questions & assumptions

- Actual image builds unverified; the backend `tsc` compile in the production stage is the most likely failure point.
- Port values and env var defaults assumed consistent with existing scripts — confirm against `package.json`/service config on next build.
- Whether additional services (e.g., database) beyond frontend/backend exist is not yet confirmed.
- Whether to wire up `VITE_API_URL` in frontend code is pending user decision; production configurability depends on it.