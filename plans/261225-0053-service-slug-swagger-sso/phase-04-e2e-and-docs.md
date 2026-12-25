# Phase 4: E2E và docs

Trạng thái: completed. Phụ thuộc phase 3.

## File

**mfe-gateway**
- Tạo `e2e/swagger-gateway.spec.ts`: lấy token bằng `apiToken()`, mở `/api/auth/docs`, dán vào Authorize, chạy `GET /v1/users/me` → 200; không token → 401; `/sso/admin` → 404. Không in token ra log, không để token lọt vào report (tắt trace và video cho spec này).
- `docs/system-architecture.md`, `docs/local-development-guide.md`, `gateway/README.md`: bảng route, `/sso`, bảng slug (`auth` → `mfe-backend`) và quy ước `/api/{slug}/v{n}`.

**mfe-backend**
- `README.md`, `docs/README.md`, `docs/api.md`, `docs/formengine-api.md`: Swagger ở `http://localhost:8080/api/auth/docs`. `docs/development.md`: `KEYCLOAK_INTERNAL_URL`. `docs/security.md`: luồng qua slug.

**Workspace:** `README.md`: admin console `http://localhost:8180/sso/admin`.

## Kiểm thử

- Backend: lint, type-check, unit, `test:e2e` (database test).
- Gateway: toàn bộ Playwright.

## Todo

- [x] Spec e2e  - [x] Docs  - [x] Chạy đủ bộ test  - [x] Cập nhật trạng thái plan

## Xong khi

Toàn bộ test qua; `git grep` không còn `8180/auth` hay `/auth/realms` ngoài `plans/`.
