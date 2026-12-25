# mfe-workspace

Thin orchestrator for the VuThanhThien99 MFE polyrepo. **This repo versions only the shell** (`Makefile`, `bootstrap.sh`, docs index). Sibling apps are separate git repos cloned beside it.

| Path | Owns |
|------|------|
| `mfe-infra` | Postgres, Redis, optional MinIO, Keycloak, Kong, nginx edge, platform docs, Playwright e2e |
| `mfe-backend` | NestJS API |
| `mfe-file` | File service: private user files, public assets |
| `mfe-shell` | Authenticated Vite host app (`/app*`) |
| `mfe-landing` | Public Next.js static site: `/`, `/login`, `/register` |
| `mfe-remote-product` / `-admin` / `-vue` / `-formengine` | Federated remotes, each with its own image and `pnpm dev` |
| `mfe-shared` | Published packages only: `sdk`, `ui`, `interfaces`, `eform` (no compose) |

You can skip this repo and clone any `mfe-*` alone; each still runs per its own README.

## Prerequisites

- Docker with Compose, running. `make up` builds seven images on the first run.
- [`gh`](https://cli.github.com/) logged in with `read:packages`: the images install private `@vuthanhthien99/*` packages. Check with `gh auth status`; add the scope with `gh auth refresh -h github.com -s read:packages`.
- Free ports: `8080`, `3000`, `25432`, `6379`.
- Only for host development (`pnpm dev`): Node `20.18.0` and pnpm `9.12.3`.

## Quick start

```bash
git clone https://github.com/VuThanhThien99/mfe-workspace.git
cd mfe-workspace
./bootstrap.sh                                # or: make bootstrap
cp mfe-backend/.env.example mfe-backend/.env  # required once: compose fails without it
cp mfe-file/.env.example mfe-file/.env        # required once
make up                                       # full Docker mesh → http://localhost:8080
make -C mfe-backend seed                      # empty DB only: demo users, remotes, nav, forms
```

Log in at <http://localhost:8080/login>:

| Email | Password | Sees |
|-------|----------|------|
| `dashboard@example.com` | `12345678` | Products, Articles, Vue Dashboard, Form Submission |
| `admin@example.com` | `12345678` | Admin, Form Engine |

Optional pin: `MFE_REF=v0.2.0 ./bootstrap.sh` (tag or sha). Default branch: `main`.

## Everyday commands

| Command | What it does |
|---------|--------------|
| `make up` | Build and start everything. Migrations run when the backend container starts |
| `make ps` | Status of every compose project |
| `make -C mfe-<repo> logs` | Follow one repo's logs |
| `make -C mfe-<repo> up` | Rebuild and restart one app after a code change |
| `make down` | Stop everything. Keeps all data and `mfe-net` |
| `make dev` | Postgres, Redis and the hybrid gateway only; you run the apps on the host |

Backend code hot-reloads under `make up` (`src/` is bind-mounted). Frontends are production builds there: no HMR. For HMR and the hybrid rules, see the [local development guide](./mfe-infra/docs/local-development-guide.md).

If old `mfe-platform-*` containers still hold ports, `make up` stops and names a `make legacy-down` target that **does not exist** in this Makefile. Remove them by hand:

```bash
docker rm -f $(docker ps -aq --filter name=mfe-platform-)
```

## Optional pieces

- **Assets.** Storage is whatever `ASSETS_S3_*` in `mfe-file/.env` points to (MinIO or R2). Login and remotes work without it; only upload endpoints answer 503. Local MinIO is opt-in: set `MINIO_LICENSE` in `mfe-infra/.env`, then `make assets-local-up` (`:9000`, console `:9001`, buckets `mfe-assets` and `mfe-private`); stop with `make assets-local-down`.
- **Admin image previews** use build-time `VITE_ASSET_BASE_URL` from `mfe-remote-admin/.env.production`. One-off override: `VITE_ASSET_BASE_URL=http://localhost:9000/mfe-assets make -C mfe-remote-admin up`.
- **Sign-in** is Keycloak, run by `mfe-infra`; Kong verifies access tokens before they reach the backend. Admin console: `http://localhost:8180/sso/admin` (`admin` / `admin` locally). The secrets in `mfe-backend/.env`, `mfe-file/.env` and `mfe-infra/.env` must match; the dev defaults already do, and `make up` stops when they differ. See the [gateway README](./mfe-infra/gateway/README.md).
- **E2e** (mesh up and seeded): `make -C mfe-infra e2e`.
- **Public demo:** `make tunnel-up`. See the [Cloudflare Tunnel runbook](./mfe-infra/docs/cloudflare-tunnel.md).

## Docs

- Doc ownership index: [`docs/README.md`](./docs/README.md)
- Local guide (after bootstrap): [`mfe-infra/docs/local-development-guide.md`](./mfe-infra/docs/local-development-guide.md)
- Backend: [`mfe-backend/README.md`](./mfe-backend/README.md)
- Files: [`mfe-file/README.md`](./mfe-file/README.md)

## Network

Shared Docker network **`mfe-net`** (aliases `backend`, `shell`, `gateway`, `landing`, …).  
`make clean-network` only when no containers are attached.
