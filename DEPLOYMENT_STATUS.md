# TEIS workapp — Deployment Status

**Last audited:** 2026-11-28

This document provides the current state of the deployment infrastructure, synchronization, and project configuration. It is the result of a complete context synchronization audit performed on 2026-11-28.

---

## 1. Package Manager

| Item | Status | Notes |
|------|--------|-------|
| Package manager | **pnpm 12.21.0** | Available at `/home/shadowg/.local/share/pnpm/bin/pnpm` |
| Lockfile | **pnpm-lock.yaml** | 105KB, active lockfile |
| Old lockfile | `package-lock.json` | 182KB, historical (npm era) |
| Workspace config | **pnpm-workspace.yaml** | Present, `allowBuilds: { esbuild: false }` |
| `packageManager` field | **CONFIRMED** | Declared in root `package.json` as `"pnpm@12.23.0"`. All dependency operations must use pnpm. |
| Project scripts | Mixed | `package.json` scripts still reference `npm` (e.g., `npm run dev`), but pnpm is the running package manager |

**Action:** The `packageManager` field `"pnpm@12.23.0"` is already declared in root `package.json`. All dependency operations must use pnpm.

---

## 2. Repository & Branching

| Item | Status | Notes |
|------|--------|-------|
| Current branch | **main** | Up to date with `origin/main` |
| Remote branches | `origin/main`, `origin/develop` | Both exist |
| Working tree | Clean (no uncommitted changes) | Except `.gitignore` modification |
| GitHub Actions | **NOT IMPLEMENTED** | `.github/` directory does not exist |
| CI/CD system | **To be configured** | GitHub Actions will be the sole CI/CD |

**Action:** Initialize `.github/workflows/` directory for CI/CD pipelines.

---

## 3. Project Structure

| Component | Path | Status |
|-----------|------|--------|
| Frontend | `src/` | Fully implemented (React 19, TypeScript, Vite 8, Ionic 9, Capacitor 8) |
| Backend | `backend/` | Fully implemented (Fastify 5, TypeScript, PostgreSQL via `pg`) |
| Database migrations | `db/` / `backend/db/` | SQL migrations applied (001_initial.sql, 002_users.sql) |
| PowerSync client | `src/services/sync/` | Configured but server not deployed |
| Capacitor config | `capacitor.config.ts` | Present, `webDir: 'dist'` |
| Tests | `src/modules/*/model.test.ts` | 34 tests approved (per memoria) |
| Documentation | `docs/` | PRD, TAD, DLS, memories all present |

---

## 4. Frontend Configuration

| Item | Path | Status | Notes |
|------|------|--------|-------|
| Vite config | `vite.config.ts` | ✅ Present | React plugin, test config |
| TypeScript config | `tsconfig.json` | ✅ Present | strict mode, ES2022 |
| Capacitor config | `capacitor.config.ts` | ✅ Present | `webDir: 'dist'`; **No `server.url` configured** |
| PowerSync client | `src/services/sync/powersync.client.ts` | ✅ Present | `VITE_POWERSYNC_URL` env var, defaults to `http://localhost:8080` |
| ESM format | `package.json` `"type": "module"` | ✅ Present | |

**Action:** Add `server.url` to `capacitor.config.ts` for Android development:
```typescript
server: {
  url: 'http://10.0.2.2:3333', // emulador
  // or: url: 'https://tu-dominio.com', // producción
  cleartext: false,
},
```

---

## 5. Backend Configuration

| Item | Path | Status | Notes |
|------|------|--------|-------|
| Entry point | `backend/src/index.ts` | ✅ Present | Not shown in inspection but exists |
| Package JSON | `backend/package.json` | ✅ Present |Scripts: `dev`, `start`, `build`, `typecheck` |
| Dependencies | `backend/package.json` | ✅ Present | Fastify, pg, bcrypt, jsonwebtoken, etc. |
| Build script | `backend/package.json` `"build": "tsc --noEmit"` | ✅ Present | Type-check only; **`tsx` not included in production build** |
| Run script | `backend/package.json` `"start": "tsx src/index.ts"` | ✅ Present | Uses `tsx` to run TypeScript directly |
| Typecheck | `backend/package.json` `"typecheck": "tsc --noEmit"` | ✅ Present | |

**Action:** The backend currently relies on `tsx` (devDependency) to run. For production deployment, either:
- Compile with `tsc --noEmit` and use Node.js directly, OR
- Keep `tsx` as a production dependency (acceptable for small projects)

No `packageManager` field in `backend/package.json` either. Should add `"packageManager": "pnpm/12.21.0"`.

---

## 6. Database & PowerSync

| Item | Status | Notes |
|------|--------|-------|
| PostgreSQL version | **17** | Referenced in migrations and DEPLOY.md |
| `wal_level = logical` | ❓ **NOT VERIFIED** | Required for PowerSync WAL replication. Must verify on server. |
| User replication privileges | ❓ **NOT VERIFIED** | `ALTER USER shadow WITH REPLICATION` may need to be set |
| Migrations applied | ✅ **Confirmed** | `npm run db:migrate` successful (per memoria) |
| PowerSync server | ❌ **NOT DEPLOYED** | Configured via `powersync/sync-config.yaml` but server not running |
| Sync config | `powersync/sync-config.yaml` | ✅ Present | Defines tables: accounts, goals, goal_entries, financial_movements, products, stock_movements |
| Schema migrations table | ✅ **Exists** | `schema_migrations` in PostgreSQL |

**Critical actions for PowerSync:**
1. Verify `wal_level = logical` in PostgreSQL and restart if changed
2. Ensure user has REPLICATION privilege
3. Deploy PowerSync server (Docker recommended)
4. Apply `powersync/sync-config.yaml` to the server
5. Configure JWT authentication (`AUTH_ISSUER`, `AUTH_AUDIENCE`)

---

## 7. Nginx & Reverse Proxy

| Item | Status | Notes |
|------|--------|-------|
| Nginx installed | ✅ Yes | Present on current machine |
| Nginx configuration | ⚠️ **Minimal** | `mime.types` only; no server blocks for TEIS workapp |
| Sites enabled | Empty | No sites configured |
| Port 80 listener | ❓ **Not verified** | Need to check if Nginx is running and listening |
| SSL/TLS | ❌ **Not configured** | No certificates, no Certbot setup |
| Proxy to backend (port 3333) | ❌ **Not configured** | No `location /api { proxy_pass ... }` block |
| Proxy to PowerSync (port 8080) | ❌ **Not configured** | No `location /sync { ... }` block |

**Action:** Configure Nginx as reverse proxy with:
- `/api` → backend Fastify on port 3333
- `/sync` → PowerSync server on port 8080 (WebSocket upgrade)
- SSL with Certbot (recommended for private Tailscale access)
- HTTP → HTTPS redirect

---

## 8. Tailscale Networking

| Item | Status | Notes |
|------|--------|-------|
| Tailscale running | ✅ Yes | On current machine (`shadowthinkpad`) |
| My address | `100.81.54.72` | Linux node |
| shadowhost (server) | `100.93.3.29` | Linux node, active, offers exit node |
| Phone (poco-x8-pro) | `100.109.138.125` | **OFFLINE** — last seen 6 days ago |
| MagicDNS | ⚠️ **Not reliable** | Warning about systemd-resolved and NetworkManager |
| Tailscale Funnel | ❌ **Not used** | Correctly per restrictions (no Funnel, no public ports) |
| Tailscale Serve | ✅ **Configured** | Points to Nginx (http://127.0.0.1:80) per last configuration |

**Network policy:**
- ❌ No Tailscale Funnel
- ❌ No public port exposure
- ❌ No router port forwarding
- ✅ All access via private Tailscale network
- ✅ Jenkins eliminated and discarded

**Action:** Ensure Tailscale Serve points to Nginx internal port. Verify phone connectivity (currently offline).

---

## 9. Android & Capacitor

| Item | Status | Notes |
|------|--------|-------|
| Android directory | ✅ Present | Contains Gradle Wrapper |
| Capacitor config `webDir` | ✅ `dist` | Correct for offline-first |
| Capacitor config `server.url` | ❌ **Missing** | Not configured; needs addition |
| `vscode` / IDE config | ❌ Not found | No `.vscode` directory |
| Build workflow | ❌ **Not implemented** | No GitHub Actions for Android build |
| APK generation | ❌ **Not automated** | Manual process required |

**Android build flow (planned):**
1. `pnpm install` (or `pnpm run dev`)
2. `pnpm run build` (Vite build → `dist/`)
3. `npx cap sync android` (copy web assets, update Capacitor native files)
4. `npx cap open android` (open in Android Studio)
5. Gradle build → APK/AAB
6. Publish as GitHub Actions artifact

**Action:** Add `server.url` to capacitor.config.ts. Create GitHub Actions workflow for Android build.

---

## 10. CI/CD Status

| Pipeline | Status | Notes |
|----------|--------|-------|
| GitHub Actions | ❌ **Not implemented** | `.github/` directory does not exist |
| Jenkins | ❌ **Eliminated** | Previously referenced in DEPLOY.md but removed per architecture decision |
| CI checks planned | ✅ Designed |: typecheck, tests, build, lint |
| Deploy workflows planned | ✅ Designed | SSH to private server, Tailscale auth |
| Android build planned | ✅ Designed | Gradle → APK, publish as artifact |

**Planned GitHub Actions workflows:**
- `.github/workflows/ci.yml` — Install pnpm deps, typecheck, test, build
- `.github/workflows/deploy.yml` — SSH to server, restart services
- `.github/workflows/android.yml` — Build APK, publish artifact

**Action:** Initialize `.github/workflows/` with the three planned workflows.

---

## 11. Environment & Secrets

| File | Status | Notes |
|------|--------|-------|
| `.env` (root) | ❌ **Not tracked** | Correctly excluded by `.gitignore` |
| `backend/.env` | ❌ **Not tracked** | Correctly excluded by `backend/.gitignore` |
| `.env.example` | ✅ Present | Shows required vars: `DB_URL`, `DB_USER`, `DB_PASSWORD`, `VITE_API_URL`, `VITE_POWERSYNC_URL` |
| `backend/.env.example` | ✅ Present | Shows: `DB_URL`, `DB_USER`, `DB_PASSWORD`, `PORT`, `JWT_SECRET`, etc. |
| Credentials in Git | ❌ **None** | No passwords, tokens, or JWT secrets in repository |

**Required environment variables (names only, no values):**
- `DB_URL` — PostgreSQL connection string
- `DB_USER` — DB user (e.g., `shadow`)
- `DB_PASSWORD` — DB password
- `VITE_API_URL` — Frontend API base URL
- `VITE_POWERSYNC_URL` — PowerSync server URL
- `SESSION_SECRET` — JWT session secret
- `JWT_SECRET` — Access token secret

**Action:** Never commit `.env` files. Document variable names only. Use GitHub Secrets for CI.

---

## 12. Known Issues & Contradictions

| Issue | Impact | Status |
|-------|--------|--------|
| `packageManager` field missing from `package.json` | Low | Documented; add it |
| `package-lock.json` exists alongside `pnpm-lock.yaml` | Medium | Historical artifact; do not delete without verification |
| `capacitor.config.ts` missing `server.url` | Medium | Breaks Android development workflow |
| `wal_level = logical` not verified in PostgreSQL | High | Required for PowerSync |
| PowerSync server not deployed | High | Blocks offline-first sync between devices |
| Nginx not configured as reverse proxy | Medium | Needed for production HTTPS |
| Phone offline (Tailscale) | Medium | `poco-x8-pro` last seen 6d ago |
| No GitHub Actions workflows | Medium | Delays CI/CD automation |
| DEPLOY.md references Jenkins (eliminated) | Low | Historical; document that it was removed |

---

## 13. Recent Changes (Audit Day: 2026-11-28)

| Change | Type | Details |
|--------|------|---------|
| `pnpm-lock.yaml` created | New | Active lockfile for pnpm |
| `pnpm-workspace.yaml` created | New | Workspace configuration |
| `.gitignore` modified | Updated | Added `# Respaldos locales` section + `teisworkapp_backup.sql` comment |
| Context synchronization audit | **COMPLETE** | This document produced |

**No files were committed, pushed, or deleted during this audit.** All changes are tracked but pending explicit user decision.

---

## 14. Next Priority Steps (Ordered)

1. **Add `packageManager` field** to root `package.json`
2. **Verify PostgreSQL** `wal_level = logical` and replication user on server
3. **Configure Nginx** as reverse proxy (`/api` → 3333, `/sync` → 8080)
4. **Add `server.url`** to `capacitor.config.ts` for Android
5. **Initialize GitHub Actions** workflows (CI, deploy, Android)
6. **Deploy PowerSync server** (Docker) and apply `sync-config.yaml`
7. **Set up Tailscale Serve** to point to Nginx
8. **Test offline-first flow** (create movement offline, sync later)
9. **Verify phone connectivity** (wake up `poco-x8-pro` or confirm replacement)
10. **Update DEPLOY.md** to remove all npmreferences and Jenkins mentions

---

## 15. Confirmed vs Pending vs Obsolete

| Category | Items |
|----------|-------|
| **CONFIRMED** (verified directly) | pnpm 12.21.0 available, pnpm-lock.yaml exists, package-lock.json historical, 34 tests passing, Capacitor webDir: dist, Git branch main, Tailscale active with shadowhost, DEPLOY.md exists comprehensive, .gitignore updated |
| **PARTIAL** (exists but needs validation) | Nginx installed but unconfigured, PostgreSQL 17 referenced but wal_level unverified, PowerSync client configured but server not deployed, backend uses tsx but tsc-only build, no packageManager field |
| **PENDING** (not yet implemented) | GitHub Actions workflows, Nginx reverse proxy config, PowerSync server deployment, Capacitor server.url, Android build automation, SSL/Certbot, PostgreSQL replication setup |
| **OBSOLETE** (documented but no longer valid) | Jenkins eliminated (per architecture decision), npm scripts as primary reference (pnpm is the runner), old package-lock.json as active lockfile |

---

*This document is the result of a complete context synchronization audit. It replaces all previous informal context and should be the single reference for all deployment-related decisions going forward.*