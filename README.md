# CSV Sync & Collaboration

A real-time CSV data management application built for the Technical Assessment. It supports CSV upload with validation feedback, paginated data listing, search, and real-time collaboration across multiple browser sessions with conflict detection and a live diff UI.

## Features

### 1. CSV Upload with Progress Feedback
- Drag-and-drop or click-to-browse file selection
- Live upload progress bar with status indicators (transmitting, success, error)
- Strict server-side validation: required header schema (`postId, id, name, email, body`), per-row mandatory-field checks, BOM/quote/whitespace stripping
- Per-row error reporting so partial failures are surfaced clearly

### 2. Paginated Data Listing
- Server-side pagination backed by SQLite
- Page size of 10 records per page with previous/next navigation
- Result count summary ("Showing X to Y of Z results")

### 3. Search
- Debounced search (300ms) across `name`, `email`, and `body` fields
- Server-side `LIKE` query keeps the table responsive for large datasets
- Clears back to the full list instantly

### 4. Real-Time Collaboration (Socket.IO)
- Two browser sessions editing the same dataset stay in sync without page refresh
- A live-connection indicator in the header shows WebSocket status
- When one user uploads a CSV that overlaps existing records (matched by `id`), the app:
  - **Detects duplicates/conflicts** by comparing incoming rows against stored records field-by-field
  - **Broadcasts a `CONFLICT_DETECTED` event** to all connected clients instantly
  - **Displays a real-time diff UI** showing old vs. new values per changed field
- Identical records are auto-accepted; genuinely new records are inserted immediately

### 5. Conflict Resolution (Optional feature — Only BackEnd code implemented)
- Users can choose, per conflicting record, to **KEEP** the existing version or **OVERWRITE** with the incoming version
- Resolutions are applied atomically in a single SQLite transaction
- A `DATA_UPDATED` event is broadcast so every connected session reflects the final state within seconds

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, Socket.IO Client, lucide-react |
| Backend | Node.js, Express 5, TypeScript, Socket.IO, Multer, csv-parser |
| Database | SQLite (via `better-sqlite3`, WAL mode) |
| Testing | Vitest, Supertest, Testing Library |
| DevOps | Docker Compose, GitHub Actions CI |

---

## Project Structure

```
.
├── docker-compose.yml          # Shared service definitions
├── docker-compose.override.yml # Dev overrides (hot reload, bind mounts) — auto-merged
├── docker-compose.prod.yml     # Production overrides (prod stage, restart policies)
├── data.csv                    # Sample CSV used for the assessment
├── test_10_duplicates.csv      # Test fixture: duplicate IDs
├── test_7_conflicts.csv        # Test fixture: conflicting field values
├── .github/workflows/
│   └── backend-ci.yml          # CI pipeline (runs backend unit tests)
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│       ├── app.ts              # Express app + middleware setup
│       ├── server.ts           # HTTP server + Socket.IO init entrypoint
│       ├── config/database.ts  # SQLite connection + schema init
│       ├── controllers/
│       │   └── recordController.ts   # List, upload, resolve handlers
│       ├── routes/recordRoutes.ts    # /api routes + multer config
│       ├── services/
│       │   ├── csvService.ts         # CSV parse, validate, insert
│       │   └── conflictService.ts    # Diff incoming vs. existing records
│       ├── sockets/
│       │   ├── socketHandler.ts      # Socket.IO server singleton
│       │   └── eventEmitter.ts       # Broadcast helpers + event enum
│       └── tests/                    # 7 backend unit-test suites
└── frontend/
    ├── Dockerfile
    ├── package.json
    └── src/
        ├── App.tsx             # Main dashboard layout + state orchestration
        ├── components/
        │   ├── FileUpload.tsx  # Dropzone + progress UI
        │   ├── DataTable.tsx   # Records table with loading/empty/error states
        │   ├── SearchBar.tsx   # Debounced search input
        │   └── Pagination.tsx  # Page navigation controls
        ├── services/
        │   ├── api.ts          # REST calls (fetch, upload, resolve)
        │   └── socket.ts       # Socket.IO client singleton
        ├── types/index.ts      # Shared TypeScript interfaces
        └── services/*.test.ts  # Frontend unit tests
```

---

## Prerequisites

- [Docker](https://www.docker.com/) and [Docker Compose](https://docs.docker.com/compose/) (recommended)
- Or, for local development: **Node.js 20+** and **npm**

---

## Getting Started

### Local Development (without Docker)

**Backend** (runs on port 5000):

```bash
cd backend
npm install
npm run dev          # starts with tsx watch (auto-reload)
```

**Frontend** (runs on port 5173):

```bash
cd frontend
npm install
npm run dev
```

Then open `http://localhost:5173`.

> The frontend expects the backend at `http://localhost:5000/api` and the WebSocket server at `http://localhost:5000`. These are configured in `frontend/src/services/api.ts` and `frontend/src/services/socket.ts`.

---

## Running with Docker

Both services use a single multi-stage `Dockerfile` (base → deps → dev / build → production). The Compose setup has three files:

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Shared service definitions (ports, networks, env references). No bind mounts, no hardcoded values. |
| `docker-compose.override.yml` | Development overrides. Auto-merged when you run plain `docker compose up`. Uses the `dev` Docker stage with source bind mounts and hot reload. |
| `docker-compose.prod.yml` | Production overrides. Uses the `production` Docker stage: compiled build output only, `NODE_ENV=production`, `restart: unless-stopped`, no bind mounts. |

### Development workflow

Runs the Vite dev server (hot reload) and the backend with `tsx watch` (auto-restart on change). Source code is bind-mounted, so edits on your host appear in the container instantly.

```bash
# Build and start (override file is merged automatically)
docker compose up -d --build

# Frontend: http://localhost:5173
# Backend API: http://localhost:5000/api
# Health check: http://localhost:5000/api/health
```

Stop and clean up:

```bash
docker compose down               # stop containers (data persists)
docker compose down -v            # stop and remove the node_modules volumes
docker compose down --rmi all     # also remove built images
```

> Logs: `docker compose logs -f backend` (or `frontend`).

### Production workflow

Builds lean runtime images. The backend stage compiles TypeScript to `dist/`, installs production dependencies only (`npm ci --omit=dev`), and runs plain Node against the compiled output. The frontend stage compiles the static bundle and serves it with nginx.

```bash
# Build and start with production overrides
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build

# Frontend: http://localhost:5173
# Backend API: http://localhost:5000/api
```

Stop and clean up:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml down
docker compose -f docker-compose.yml -f docker-compose.prod.yml down --rmi all   # also remove images
```

### Environment variables

No secrets are hardcoded in any Compose file — shared values use `${VAR:-default}` references. Create a `.env` file next to `docker-compose.yml` to override the defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `BACKEND_PORT` | `5000` | Host port for the backend API |
| `FRONTEND_PORT` | `5173` | Host port for the frontend |
| `VITE_API_URL` | `http://localhost:5000/api` | API base URL used by the frontend |
| `NODE_ENV` | `development` (dev) / `production` (prod) | Runtime mode |

> Port mapping details: the frontend is reachable at `http://localhost:5173` in **both** workflows. Dev maps host `5173` → Vite's port `5173` inside the container; production maps host `5173` → nginx's port `80` inside the container. The mapping lives in each workflow's override file because dev and prod use different container ports.

> The production frontend is a static bundle: `VITE_API_URL` is baked in at build time by Vite. If you deploy the backend behind a different origin, set `VITE_API_URL` before `up --build`.

## Usage Guide

1. **Upload data** — Click the dropzone or drag `data.csv` onto it. The progress bar tracks the upload; a success banner confirms how many records were imported.
2. **Browse records** — The table paginates 10 records at a time. Use Previous/Next to navigate.
3. **Search** — Type into the search box. Results filter across name, email, and body fields after a short debounce.
4. **Test collaboration** — Open the app in two browser windows side by side. Upload `data.csv` in one. The other window updates automatically.
5. **Test conflicts** — Upload `test_7_conflicts.csv` (or `test_10_duplicates.csv`) in one window. A conflict diff panel appears in both sessions. Choose KEEP or OVERWRITE per row and submit — both windows reflect the resolved state within seconds.

---

## API Reference

Base URL: `http://localhost:5000/api`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET`  | `/health` | Health check — returns `{ status: "ok" }` |
| `GET`  | `/records?page=1&limit=10&search=` | List records with pagination + search |
| `POST` | `/upload` | Upload a CSV file (multipart form field `file`) |
| `POST` | `/resolve` | Submit conflict resolutions (KEEP / OVERWRITE per record) |

### Socket.IO Events

| Event | Direction | Payload | Purpose |
|-------|-----------|---------|---------|
| `CONFLICT_DETECTED` | Server → Client | `{ conflicts: ConflictItem[], message, timestamp }` | Notifies all clients of overlapping records requiring resolution |
| `DATA_UPDATED` | Server → Client | `{ message, timestamp }` | Triggers all clients to refresh their current view |

---

## CSV Format

The uploaded file must match this exact header schema (order-insensitive, but no missing or extra columns):

```
postId,id,name,email,body
```

- **All five fields are mandatory** for every row; rows with empty fields are skipped and reported as errors.
- The `id` column is the unique identifier used for duplicate/conflict detection.
- BOM characters, surrounding quotes, and whitespace in headers are stripped automatically.

A valid sample (`data.csv`) is included in the repository root.

---

## Testing

The project includes unit tests covering core logic and edge cases.

### Backend Tests

```bash
cd backend
npm test
```

Test suites:

| File | Coverage |
|------|----------|
| `csvParser.test.ts` | Valid CSV, missing headers, extra headers, empty fields |
| `conflictService.test.ts` | New inserts, identical records, field-level diff detection |
| `database.test.ts` | Schema initialization, connection factory |
| `recordController.test.ts` | List/upload/resolve handler responses |
| `recordRoutes.test.ts` | Route wiring + multer file filtering |
| `socketHandler.test.ts` | Socket.IO server init + singleton getter |
| `eventEmitter.test.ts` | Event broadcast helpers |

### Frontend Tests

```bash
cd frontend
npm test
```

Test suites: `api.test.ts` (REST client) and `socket.test.ts` (Socket.IO client).

---

## Continuous Integration

Automated building and testing runs on every **push** and **pull request** to `main`/`master` via GitHub Actions.

### Workflow: Backend CI (`.github/workflows/backend-ci.yml`)

**Triggers:**
- `push` to `main` or `master`
- `pull_request` targeting `main` or `master`

**Pipeline steps:**

| Step | Action | Detail |
|------|--------|--------|
| 1 | Checkout Code | `actions/checkout@v4` |
| 2 | Setup Node.js | `actions/setup-node@v4`, Node 20, npm cache enabled |
| 3 | Install Dependencies | `npm install` in `./backend` |
| 4 | Run Unit Tests | `npm run test_github` (Vitest, excludes `database.test.ts`) |

**Workflow file:**

```yaml
name: Backend CI

on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]

jobs:
  test:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: ./backend

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: backend/package-lock.json

      - name: Install Dependencies
        run: npm install

      - name: Run Unit Tests
        run: npm run test_github
```

> **Note:** The CI uses `npm run test_github`, which excludes the `database.test.ts` suite because it requires a writable filesystem path that is not available in the CI sandbox. All other backend test suites run in CI.

### Running CI checks locally

To replicate what CI runs before pushing:

```bash
# Backend (same command CI uses)
cd backend
npm run test_github

# Frontend
cd frontend
npm test
```

---

## Design Decisions

- **SQLite over a heavier DB** — the assessment data is single-table and read-heavy; `better-sqlite3` with WAL mode gives synchronous, transactional access with zero external dependencies, ideal for a Dockerized demo.
- **Memory-storage Multer** — uploaded CSVs are processed from an in-memory buffer via streams, avoiding disk I/O and simplifying cleanup.
- **Strict header validation** — rejecting missing or extra columns up front prevents silent data corruption downstream.
- **Field-level diffing** — conflicts are detected by comparing each comparable field (`postId, name, email, body`) rather than treating any overlap as a conflict, so identical re-uploads are no-ops.
- **Atomic resolution** — conflict resolutions are wrapped in a single SQLite transaction so a partial failure cannot leave the dataset half-updated.

---

## Environment Variables

| Variable | Default | Where |
|----------|---------|-------|
| `PORT` | `5000` | Backend |
| `NODE_ENV` | `development` (dev) / `production` (prod) | Backend |
| `VITE_API_URL` | `http://localhost:5000/api` | Frontend |
| `BACKEND_PORT` | `5000` | Docker Compose (host port mapping) |
| `FRONTEND_PORT` | `5173` | Docker Compose (host port mapping, dev and prod) |

No external API keys or secrets are required.

---

## License

ISC
