# Phase 1: Keycloak, Kong và spike

Ưu tiên P1 · xong, chờ duyệt · repo `mfe-gateway` · spec mục 4, 7

## Mục tiêu
Keycloak và Kong chạy trong compose, realm tái tạo được từ volume trống, hai điểm chưa chắc được kiểm chứng.

## File
- Sửa: `docker-compose.yml`, `gateway/docker-compose.yml`, `.env.example`, `Makefile`
- Tạo: `keycloak/realm-mfe.json`, `keycloak/create-keycloak-db.sh`, `kong/kong.yml.template`, `kong/render-kong-config.sh`

## Bước
1. `keycloak-db-init` (image postgres, chạy một lần): tạo database `keycloak` trên `db:5432` nếu chưa có. Chạy lại không lỗi.
2. `keycloak`: `start-dev --import-realm`, `KC_DB=postgres`, `KC_HTTP_RELATIVE_PATH=/auth`, `KC_HOSTNAME=${PUBLIC_GATEWAY_URL:-http://localhost:8080}/auth`, `KC_HOSTNAME_BACKCHANNEL_DYNAMIC=true`, `KC_HOSTNAME_ADMIN=http://localhost:8180/auth`, `KC_PROXY_HEADERS=xforwarded`; port `127.0.0.1:8180:8080`; `mem_limit: 1g`; healthcheck.
3. Realm `mfe`:
   - Client `mfe-web`: confidential, standard flow, PKCE S256, redirect `${PUBLIC_GATEWAY_URL}/api/v1/auth/callback`.
   - Client `mfe-backend-admin`: service account, chỉ `manage-users`, `view-users`.
   - Đăng ký bật, email làm username, reset password bật, verify email tắt.
   - Access token 300s; SSO idle 7d, max 30d.
   - Brute force: khoá tạm, 5 lần, từ 60s đến tối đa 900s.
   - User `dashboard@example.com`, `admin@example.com`, mật khẩu `12345678`, `emailVerified: true`.
   - Secret client lấy từ env (placeholder trong JSON import), không commit secret thật.
4. `kong-config` (init): chờ `keycloak:8080/auth/realms/mfe`, lấy `public_key`, render template ra volume chung (PEM, `iss`, upstream backend, ngưỡng rate limit). Thiếu biến thì thoát lỗi.
5. `kong`: DB-less (`KONG_DATABASE=off`, `KONG_DECLARATIVE_CONFIG`), tắt Admin API ra host, `mem_limit: 512m`, alias `kong` trên `mfe-net`.
6. Hybrid compose: cùng bộ service, upstream `host.docker.internal:3000`.
7. **Spike** (ghi kết quả vào `plans/261223-2225-keycloak-kong-auth/reports/`):
   - `iss` của token lấy qua `:8080/auth` đúng `KC_HOSTNAME`; gọi `keycloak:8080/auth/...` từ container đổi code được.
   - Introspect refresh token bằng `mfe-web` trả `active: true`, và `false` sau logout. Nếu không được: `/session` kiểm `exp` + giải pháp khác, cập nhật spec.
   - `?prompt=create` mở trang đăng ký.
   - Đo RAM Keycloak và Kong.

## Todo
- [x] DB init  - [x] Realm import  - [x] Kong render + start  - [x] Hybrid  - [x] Spike

## Xong khi
`docker compose up` từ volume trống; token của user demo đi qua Kong với JWT plugin được 200, token sai chữ ký được 401.

## Rủi ro và bảo mật
Volume Keycloak đã có thì realm không import lại: ghi lệnh reset. Mật khẩu demo chỉ dành cho local; khi bật tunnel phải đổi. Đổi key realm: chạy lại `kong-config` và restart Kong.
