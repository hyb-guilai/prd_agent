# AGENTS.md

## Cursor Cloud specific instructions

### Architecture

Monorepo with 3 sub-projects:

| Sub-project | Path | Stack | Dev Port |
|---|---|---|---|
| prd-api | `prd-api/` | .NET 8 / ASP.NET Core / MongoDB / Redis | 5000 |
| prd-admin | `prd-admin/` | React 18 / TypeScript / Vite | 8000 |
| prd-desktop | `prd-desktop/` | Tauri 2.0 / Rust / React 18 | 1420 (requires GUI) |

Infrastructure dependencies: MongoDB (port 18081) and Redis (port 18082) via `docker-compose.dev.yml`.

### Starting infrastructure (Docker required)

```bash
# Start MongoDB + Redis (dev ports: 18081, 18082)
docker compose -f docker-compose.dev.yml up mongodb redis -d
```

Docker must be running first. In Cloud Agent VMs, the dockerd may need to be started manually:
```bash
sudo dockerd &>/tmp/dockerd.log &
sleep 3
sudo chmod 666 /var/run/docker.sock
```

### Starting services

**prd-api** (backend):
```bash
cd prd-api/src/PrdAgent.Api
export MongoDB__ConnectionString="mongodb://localhost:18081"
export Redis__ConnectionString="localhost:18082"
export ASPNETCORE_ENVIRONMENT=Development
dotnet run
```
The backend auto-seeds an admin user (`admin` / `admin`) and an initial invite code `PRD-INIT-2024` on first run.

**prd-admin** (web admin dashboard):
```bash
cd prd-admin
pnpm dev
```
Vite dev server runs on port 8000 by default. The `vite.config.ts` proxies `/api` to `http://localhost:5000`, so no separate CORS config is needed for local dev.

### Build / lint / test commands

See `README.md` and `doc/4.dev.md` for full details. Quick reference:

| Action | prd-api | prd-admin | prd-desktop |
|---|---|---|---|
| Build | `dotnet build prd-api` | `pnpm -C prd-admin build` | `pnpm -C prd-desktop build` (frontend only) |
| Lint | N/A | `pnpm -C prd-admin lint` | `pnpm -C prd-desktop lint` (no eslint config for ESLint v9) |
| Test | `dotnet test prd-api` | `pnpm -C prd-admin test -- --run` | `pnpm -C prd-desktop test -- --run` |
| Type check | N/A | `pnpm -C prd-admin tsc --noEmit` | N/A |

### Known issues / caveats

- `prd-desktop` lint fails because there is no `eslint.config.js` for ESLint v9. This is a pre-existing issue.
- `prd-admin` has no test files; `pnpm test -- --run` exits with code 1 (no tests found).
- `prd-desktop` requires a GUI environment and Rust toolchain for Tauri dev mode; it cannot be tested in headless Cloud Agent VMs.
- The backend `appsettings.json` defaults to `localhost:27017` / `localhost:6379` but `docker-compose.dev.yml` maps to host ports 18081/18082. Override via env vars as shown above.
- LLM features (AI chat, document understanding) require a valid Claude API key set via `LLM__ClaudeApiKey` env var. The app starts and serves admin/auth endpoints without it.
