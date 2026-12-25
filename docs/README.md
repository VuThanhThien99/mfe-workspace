# Workspace docs index

This repo (`mfe-workspace`) is the **orchestrator shell** only. Docs are split by ownership:

| Layer | Lives in | Contents |
|-------|----------|----------|
| Onboarding + mesh index | **this repo**: `README.md`, `docs/` | Clone/bootstrap, make targets |
| Platform / local mesh runbooks | `mfe-infra/docs/` (after bootstrap) | Local development, architecture, e2e, deployment, adding a service |
| Backend | `mfe-backend/docs/`, `mfe-backend/README.md` | API, DB, security, backend conventions |
| Files | `mfe-file/README.md`, `mfe-file/docs/` | Private user files, public assets, buckets |
| Shared packages | `mfe-shared/README.md`, `mfe-shared/packages/*/README.md` | `sdk`, `ui`, `interfaces`, `eform`; publishing |
| Feature / app plans | `plans/` in the repo that owns the feature | Specs and phase files |

Cross-cutting workspace plans go in `plans/` here while in flight and are removed once finished, so the folder may not exist.

## After bootstrap

| I want to… | Read |
|------------|------|
| Run the platform | [Root README](../README.md), then the [local development guide](../mfe-infra/docs/local-development-guide.md) |
| Understand how it fits together | [System architecture](../mfe-infra/docs/system-architecture.md), [codebase summary](../mfe-infra/docs/codebase-summary.md) |
| Work on the API | [Backend README](../mfe-backend/README.md), [API](../mfe-backend/docs/api.md), [security](../mfe-backend/docs/security.md) |
| Work on files and uploads | [mfe-file README](../mfe-file/README.md), [API](../mfe-file/docs/api.md), [security](../mfe-file/docs/security.md) |
| Work on forms | [Backend flow](../mfe-backend/docs/formengine-flow.md), [frontend flow](../mfe-remote-formengine/docs/formengine-frontend-flow.md) |
| Share a public demo | [Cloudflare Tunnel](../mfe-infra/docs/cloudflare-tunnel.md) |

Paths above resolve only once siblings are cloned (`./bootstrap.sh`).

## Writing new docs

- Mesh-wide “how do I run the polyrepo?” → root `README` / `docs/`
- Postgres, Redis, MinIO, Keycloak, Kong, nginx, e2e, standing platform guide → `mfe-infra`
- One app or package feature → that app’s repo
