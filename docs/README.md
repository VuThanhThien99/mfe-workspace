# Workspace docs index

This repo (`mfe-workspace`) is the **orchestrator shell** only. Docs are split by ownership:

| Layer | Lives in | Contents |
|-------|----------|----------|
| Onboarding + mesh index | **this repo**: `README.md`, `docs/` | Clone/bootstrap, make targets |
| Platform / local mesh runbooks | `mfe-gateway/docs/` (after bootstrap) | Local development, architecture, e2e, Helm, deployment |
| Backend | `mfe-backend/docs/`, `mfe-backend/README.md` | API, DB, security, backend conventions |
| Shared packages | `mfe-shared/README.md`, `mfe-shared/packages/*/README.md` | `sdk`, `ui`, `interfaces`, `eform`; publishing |
| Feature / app plans | `plans/` in the repo that owns the feature | Specs and phase files |

Cross-cutting workspace plans go in `plans/` here while in flight and are removed once finished, so the folder may not exist.

## After bootstrap

| I want to… | Read |
|------------|------|
| Run the platform | [Root README](../README.md), then the [local development guide](../mfe-gateway/docs/local-development-guide.md) |
| Understand how it fits together | [System architecture](../mfe-gateway/docs/system-architecture.md), [codebase summary](../mfe-gateway/docs/codebase-summary.md) |
| Work on the API | [Backend README](../mfe-backend/README.md), [API](../mfe-backend/docs/api.md), [security](../mfe-backend/docs/security.md) |
| Work on forms | [Backend flow](../mfe-backend/docs/formengine-flow.md), [frontend flow](../mfe-remote-formengine/docs/formengine-frontend-flow.md) |
| Share a public demo | [Cloudflare Tunnel](../mfe-gateway/docs/cloudflare-tunnel.md) |

Paths above resolve only once siblings are cloned (`./bootstrap.sh`).

## Writing new docs

- Mesh-wide “how do I run the polyrepo?” → root `README` / `docs/`
- nginx, e2e, Helm, standing platform guide → `mfe-gateway`
- One app or package feature → that app’s repo
