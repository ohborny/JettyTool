# AGENTS.md

## Cursor Cloud specific instructions

ToolJet is a monorepo with these dev services:

| Service | Path | Dev command | Port |
| --- | --- | --- | --- |
| Frontend (React + webpack) | `frontend/` | `TOOLJET_EDITION=ce npm start` (from `frontend/`) | 8082 |
| Server (NestJS) | `server/` | `npm run start:dev` (from `server/`) | 3000 |
| Plugins watcher | `plugins/` | `npm start` (from `plugins/`) | n/a |
| PostgreSQL 16 | system | `sudo pg_ctlcluster 16 main start` | 5432 |
| Redis | system | `sudo service redis-server start` | 6379 |
| PostgREST 12.2.0 | `/usr/local/bin/postgrest` | reads `PGRST_*` from `.env`; only needed for the ToolJet DB feature | 3001 |

Standard setup/run/test commands live in `docs/docs/contributing-guide/setup/ubuntu.md` and the root/`server`/`frontend` `package.json` scripts — refer to those rather than duplicating.

### Node version (important, non-obvious)
- The repo pins Node `22.15.1` and the root `.npmrc` sets `engine-strict=true`, so `npm install` fails with any other version.
- The VM ships a `node` (v22.14.0) on `PATH` at `/exec-daemon/node` that shadows nvm. Before running any `npm`/`node` command, select the pinned version: `nvm use 22.15.1` (this prepends nvm's bin ahead of `/exec-daemon` and wins). The startup update script already does this for dependency installs.

### Environment files
- `.env` and `.env.test` at the repo root are created during setup (from `.env.example`) and point Postgres/Redis/PostgREST at `localhost` with user/password `postgres`/`postgres`. They are git-ignored; recreate them from `.env.example` if missing.

### Backend requires the private EE submodules (blocker)
- `frontend/ee` and `server/ee` are git submodules pointing at `ToolJet/ee-frontend` and `ToolJet/ee-server`, which are **private** (HTTP 404 with the available token).
- The NestJS server, its unit tests, and the TypeORM data-migrations statically import `@ee/*` / `ee/*` modules (e.g. `@ee/organization-env/services/gitsync.util.service` is constructor-injected into the core `AppsService`; a data-migration imports `ee/app-git/...`). `@ee/*` maps to `server/ee/` with **no CE fallback**, so without the submodule the server fails to compile (`TS2307 Cannot find module '@ee/...'`) and `npm run --prefix server db:migrate` fails.
- The **frontend builds and runs in CE without the submodule**: webpack's `NormalModuleReplacementPlugin` rewrites `@ee/*` to an empty module when `TOOLJET_EDITION=ce`. The frontend compiles and serves on `:8082`, but it stays on a loading spinner until the server on `:3000` is up (it calls `/api/config/1`).
- To run the backend you must initialize the submodules with credentials that can read the private EE repos: `git submodule update --init --recursive` (after configuring access). Only then can you `npm run --prefix server db:migrate` and `npm run --prefix server start:dev`.

### Database
- `npm run --prefix server db:create` creates `tooljet_development` + the ToolJet sample DB tables (this part works without EE). `db:migrate`/`db:reset` need the EE submodule (see above).
