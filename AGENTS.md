# AGENTS.md

## Cursor Cloud specific instructions

### Services overview

| Service | Dev command | Port | Notes |
|---------|-----------|------|-------|
| prd-api (.NET 8) | `dotnet run --project prd-api/src/PrdAgent.Api` | 5000 | Requires MongoDB + Redis running |
| prd-admin (Vite + React) | `pnpm -C prd-admin dev` | 8000 | Set `VITE_API_BASE_URL=http://localhost:5000` |
| prd-desktop (Tauri + React) | `pnpm -C prd-desktop tauri dev` | 1420 (Vite) | Requires Tauri system deps; see below |
| MongoDB | `docker compose -f docker-compose.dev.yml up mongodb -d` | 18081 | Mapped from container 27017 |
| Redis | `docker compose -f docker-compose.dev.yml up redis -d` | 18082 | Mapped from container 6379 |

### Starting infrastructure (MongoDB + Redis)

```bash
docker compose -f docker-compose.dev.yml up mongodb redis -d
```

The dev compose file maps MongoDB to port **18081** and Redis to port **18082** on the host. When running `prd-api` locally (outside Docker), set env vars accordingly:

```bash
export MongoDB__ConnectionString="mongodb://localhost:18081"
export Redis__ConnectionString="localhost:18082"
export ASPNETCORE_ENVIRONMENT=Development
```

### prd-api

- Build: `dotnet build prd-api/PrdAgent.sln`
- Test: `dotnet test prd-api/PrdAgent.sln`
- Run: `dotnet run --project prd-api/src/PrdAgent.Api`
- Swagger UI: `http://localhost:5000/swagger`
- Health check: `GET http://localhost:5000/health`
- On first startup, the DB initializer seeds an admin account (`admin`/`admin`) and invite code `PRD-INIT-2024`.

### prd-admin

- Standard commands documented in `prd-admin/package.json` (`pnpm dev`, `pnpm build`, `pnpm lint`, `pnpm test`).
- Lint / type check: `pnpm -C prd-admin lint` and `pnpm -C prd-admin tsc --noEmit`.
- Login at `http://localhost:8000` with `admin`/`admin`.

### prd-desktop

- `pnpm -C prd-desktop tsc --noEmit` has pre-existing strict-mode TS errors in `messageStore.ts` and a few components. **Vite build succeeds** when run directly (`npx vite build`); `pnpm build` fails because the npm script chains `tsc && vite build`.
- Before `cargo check` or `cargo build`, Tauri icons must be regenerated: `pnpm -C prd-desktop tauri:icons`. Without this, the proc macro panics with "icon ... is not RGBA".
- Rust check: `cd prd-desktop/src-tauri && cargo check`.
- Tauri system deps on Linux: `libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf build-essential libssl-dev libgtk-3-dev`.

### Gotchas

- `docker-compose.dev.yml` uses `version: '3.8'` which Docker Compose V2 treats as obsolete (warning only, not an error).
- The API's `clientType` field is required for login and must be `"admin"` or `"desktop"`.
- User registration requires an invite code. The seeded code `PRD-INIT-2024` is single-use and expires 30 days after first API startup.
- Rust toolchain must be recent enough to support `edition2024` crates (Rust >= 1.85). Run `rustup update stable` if cargo errors on downloading `pxfm`.
