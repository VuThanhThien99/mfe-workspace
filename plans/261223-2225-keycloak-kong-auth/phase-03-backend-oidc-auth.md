# Phase 3: Backend OIDC, liên kết user, admin

Ưu tiên P1 · pending · repo `mfe-backend` · spec mục 5

## File
- Tạo: `src/config/keycloak/{keycloak.config.ts,keycloak-config.type.ts}`, `src/api/auth/keycloak-oidc.client.ts`, `src/api/auth/identity-linking.service.ts`, `src/api/auth/keycloak-admin.client.ts`, spec tương ứng
- Sửa: `auth.controller.ts`, `auth.service.ts`, `auth.module.ts`, `config/config.type.ts`, `app.module.ts`, `utils/modules-set.ts`, `api/user/user.service.ts`, `.env.example`, `.env.test.example`, `docker-compose.yml`

## Bước
1. Config: `KEYCLOAK_ISSUER` (public), `KEYCLOAK_INTERNAL_URL` (`http://keycloak:8080/auth`), `KEYCLOAK_REALM`, client id/secret của hai client, `PUBLIC_GATEWAY_URL`, `INTERNAL_API_TOKEN`, `GATEWAY_TOKEN`. Thiếu thì fail lúc boot; boot **không** gọi Keycloak.
2. OIDC client dùng `fetch` sẵn có: authorization URL, đổi code, refresh, introspect, logout. Timeout 5s; Keycloak chết → 503, không phải 401.
3. `GET /login`: `state`, `nonce`, verifier trong cookie HttpOnly 5 phút; `prompt` chỉ nhận `create`; `next` qua luật `safeNext`.
4. `GET /callback`: kiểm `state`; đổi code; kiểm `iss`, `aud`, `exp`, `nonce` của ID token; liên kết user; set `mfe_refresh_token`. Mọi lỗi → 302 `/login?error=<mã>` (không tự chuyển lại Keycloak, tránh vòng lặp).
5. Liên kết: identity → email đã xác minh → từ chối email chưa xác minh → tạo mới + `assignDefaultDashboardAccess`. Giữ cách xử lý đua unique như `social-auth.service.ts` hiện tại.
6. `POST /refresh`: giữ shape `{userId, accessToken, tokenExpires}`; `userId` tra theo `sub`; user đã xoá → 401 và xoá cookie.
7. `GET /session`: luôn 200. `POST /logout`: public, gọi logout Keycloak, xoá cookie, lỗi Keycloak vẫn xoá cookie.
8. Admin: tạo user → Keycloak trước, DB sau, DB lỗi thì xoá user Keycloak. Xoá user → disable Keycloak trước; lỗi thì dừng. Username/email trùng ở Keycloak → cùng mã lỗi `E001`.

## Todo
- [x] Config  - [x] OIDC client  - [x] 5 endpoint  - [x] Liên kết  - [x] Admin  - [x] Unit test (4 nhánh liên kết, state sai, open redirect, rollback)

Xong; unit 365/365.

## Xong khi
`pnpm build`, `pnpm test`, lint xanh; đăng nhập bằng trình duyệt ra cookie và `/refresh` trả token.

## Bảo mật
Không log code, token, secret. `redirect_uri` từ config, không từ header `Host`. Cookie `Secure` ở production.
