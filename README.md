# elearn

A self-contained teaching-record platform built with Go, PostgreSQL 17+, S3-compatible object storage, and an embedded React 19 web app.

## Overview

`elearn` keeps institutional cohorts, academic structures, teaching sessions, and class materials in one place:

- **Single binary:** One Go server (`chi/v5`, `pgx/v5`, `sqlc`, `oapi-codegen/v2`) serves both the API and the embedded React 19 + Tailwind CSS v4 frontend (`go:embed`).
- **Academic hierarchy & placements:** Configurable multi-tier cohorts (`Academic Group`s), `sub-batches`, cross-cohort `Special Group`s, and PostgreSQL `btree_gist` constraints to prevent overlapping active placements.
- **Role-scoped sessions & materials:** Single active role per session (`ADMIN`, `MANAGEMENT`, `FACULTY`, `GUEST_INSTRUCTOR`, `STUDENT`), session lifecycle (`LIVE` -> `ENDED` -> 24h `LOCKED`), Markdown notes, direct-to-S3 file uploads (`minio-go/v7`), and self-hosted `pdfjs-dist` PDF previews.
- **Bulk imports & audit trail:** Transactional `.csv` and `.xlsx` imports with preview confirmation and an append-only `audit_logs` table.

For design and API details, see [`PRODUCT.md`](PRODUCT.md), [`openapi.yaml`](openapi.yaml), and [`docs/`](docs/) (`DESIGN.md`, `GLOSSARY.md`, `SYSTEM_PATTERNS.md`, `TECH_CONTEXT.md`, `adr/`).

## Quickstart (Docker — Any OS)

Run PostgreSQL 17, SeaweedFS S3, and `elearn` inside containers with no local Go or Bun installation needed (works on macOS Apple Silicon/Intel, Windows, and Linux).

You only need [Docker](https://docs.docker.com/get-docker/) with Compose v2 (`docker compose`).

1. Create your environment file:

   ```bash
   cp .env.example .env
   ```

   Edit `BOOTSTRAP_ADMIN_PASSWORD` in `.env` (at least 12 characters) if you want your own admin password.

2. Start the database and S3 storage:

   ```bash
   docker compose up -d --wait
   ```

3. Set up your database (pick one option; whichever you pick will print your login details in the terminal):

   - **Option 1 — Admin account only (fresh empty system):**

     ```bash
     docker compose --profile app run --rm --build --entrypoint /app/bootstrap-admin app
     ```

   - **Option 2 — Full demo data (sample users for every role, groups, subjects, and sessions):**

     ```bash
     docker compose --profile app run --rm --build --entrypoint /app/seed app
     ```

   If you already ran one option or changed records in the database and want to switch or start over, wipe the containers first:

   ```bash
   docker compose down -v && docker compose up -d --wait
   ```

4. Start the app and open `http://127.0.0.1:8080/login`:

   ```bash
   docker compose --profile app up -d app
   ```

   Sign in using **Sign in with password** and the credentials printed in step 3. (The **Continue with Google** button only works if you replace the placeholder `GOOGLE_CLIENT_ID` in `.env` with a real Google OAuth client ID.)

## Local Development (Go + Bun)

### Prerequisites

- **Docker** with Compose v2 (for local PostgreSQL 17, SeaweedFS S3, and `testcontainers-go` tests)
  - **macOS (Docker Desktop):** Turn on **Settings -> Advanced -> Allow the default Docker socket to be used** so Go tests can reach `/var/run/docker.sock`.
  - **macOS (Colima):** Run `docker context use colima` and export `DOCKER_HOST="unix://${HOME}/.colima/default/docker.sock"` and `TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE="/var/run/docker.sock"`.
- **Go** `1.26.12+` (or `1.26+` with the default `GOTOOLCHAIN=auto`)
- **Bun** `1.4+`
- **golangci-lint** `v2+` (needed for `just check`)
- **just** (optional; plain commands are listed below)

### Setup

1. Create your environment file:

   ```bash
   cp .env.example .env
   ```

   Set `BOOTSTRAP_ADMIN_PASSWORD` (at least 12 characters) if desired. Only change `GOOGLE_CLIENT_ID` if you are setting up real Google sign-in.

2. Start local PostgreSQL 17 and SeaweedFS:

   ```bash
   just dev-deps
   # without just: docker compose up -d --wait
   ```

3. Set up your database (pick one option; both print login credentials in the terminal):

   - **Option 1 — Admin account only (fresh empty system):**

     ```bash
     just bootstrap-admin
     # without just: go run ./cmd/bootstrap-admin
     ```

   - **Option 2 — Full demo data (sample users for every role, groups, subjects, and sessions; safe to re-run):**

     ```bash
     just seed
     # without just: go run ./cmd/seed
     ```

   To wipe the local database and start over from scratch:

   ```bash
   just dev-deps-reset && just dev-deps
   # without just: docker compose down -v && docker compose up -d --wait
   ```

4. Build the frontend, compile the server, and run it:

   ```bash
   just build
   ./bin/server
   ```

   Without `just`:

   ```bash
   bun install --frozen-lockfile --cwd web
   bun run --cwd web build
   go build -o bin/server ./cmd/server
   ./bin/server
   ```

   Open `http://127.0.0.1:8080/login` and sign in with the email and password printed in step 3.

   If you want live frontend hot reload (`http://127.0.0.1:5173`), build `web/dist` once first (`web/embed.go` embeds `web/dist` when Go compiles), then run `bun run --cwd web dev` alongside `go run ./cmd/server`.

## Verification & Quality Gates

Run all codegen checks, linters, type checks, frontend unit tests, and Go + PostgreSQL 17 / S3 integration tests:

```bash
just check
```

Without `just`:

```bash
bun install --frozen-lockfile --cwd web
bun run --cwd web openapi:check
bun run --cwd web lint
bun run --cwd web typecheck
bun run --cwd web test -- --maxWorkers=4
bun run --cwd web build
go tool sqlc diff
tmp_oapi=$(mktemp) && trap 'rm -f "$tmp_oapi"' EXIT && go tool oapi-codegen -config internal/api/oapi-codegen.yaml -o "$tmp_oapi" openapi.yaml && cmp -s "$tmp_oapi" internal/api/openapi.gen.go
go vet ./...
golangci-lint run ./...
go build ./...
go test -race -count=1 ./...
```

Playwright end-to-end tests (spins up temporary Docker PostgreSQL 17, SeaweedFS, and server instances automatically):

```bash
just e2e-install   # first time only: downloads Chromium for Playwright
just e2e-all
```

## Standalone Container Build

If you build and run the server container manually outside `compose.yml`, point `DATABASE_URL` and `S3_ENDPOINT` at `host.docker.internal` so the container can reach your host-mapped services, and keep `S3_PUBLIC_ENDPOINT` on `127.0.0.1:8333` for browser uploads:

```bash
docker build -t elearn:local .
docker run --rm --env-file .env \
  --add-host=host.docker.internal:host-gateway \
  -e DATABASE_URL=postgres://elearn:elearn_dev_password@host.docker.internal:5435/elearn?sslmode=disable \
  -e S3_ENDPOINT=host.docker.internal:8333 \
  -e S3_PUBLIC_ENDPOINT=127.0.0.1:8333 \
  -p 8080:8080 elearn:local
```

## Repository Layout

- [`cmd/server/`](cmd/server/) — Web server entrypoint, migrations, background cleanup, and graceful shutdown
- [`cmd/bootstrap-admin/`](cmd/bootstrap-admin/) — Creates the first admin account on an empty database
- [`cmd/seed/`](cmd/seed/) — Populates sample demo data and accounts for all roles
- [`internal/`](internal/) — Backend packages (`academic`, `audit`, `auth`, `config`, `csvimport`, `db`, `person`, `session`, `storage`, `api`)
- [`migrations/`](migrations/) — Embedded PostgreSQL 17+ SQL migrations
- [`web/`](web/) — React 19 + TypeScript + Tailwind CSS v4 frontend, Vitest tests, and Playwright E2E specs
- [`openapi.yaml`](openapi.yaml) & [`sqlc.yaml`](sqlc.yaml) — API and SQL codegen definitions
