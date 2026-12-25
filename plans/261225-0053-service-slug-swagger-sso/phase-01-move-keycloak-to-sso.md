# Phase 1: dời Keycloak sang `/sso`

Trạng thái: completed. Tránh nhầm Keycloak (`/auth`) với slug của backend (`/api/auth`).

## File sửa

**mfe-gateway**
- `docker-compose.yml`: `KC_HTTP_RELATIVE_PATH: /sso`; đuôi `/auth` → `/sso` trong `KC_HOSTNAME`, `KC_HOSTNAME_ADMIN`; `/auth/realms/mfe` → `/sso/realms/mfe` trong `KEYCLOAK_REALM_URL`, `ISSUER`.
- `gateway/docker-compose.yml` (hybrid): kiểm tra, chỉ sửa nếu có ghi đè các biến trên.
- `gateway/nginx.compose.conf`, `gateway/nginx.docker.conf`: 3 location của Keycloak (chặn `admin` và `realms/master`; rate limit `login-actions`, `token`; prefix) `/auth` → `/sso`, và comment.
- `keycloak/set-master-url.sh`: `GET /auth/realms/master/…` và `--server http://localhost:8080/auth` → `/sso`.
- `kong/render-kong-config.sh`: phép kiểm `*//auth/*` → `*//sso/*`.

**mfe-backend**
- `src/api/auth/config/auth.config.ts`: mặc định `http://localhost:8180/sso`; issuer `${publicUrl}/sso/realms/${realm}`. Comment ở `auth-config.type.ts`.
- `docker-compose.yml`, `.env.example`: `KEYCLOAK_INTERNAL_URL` → `/sso`.
- `test/auth-flow.e2e-spec.ts`: `ISSUER`.

## Bước

1. Ghi lại số user Keycloak và `user_identity` để so sau.
2. Sửa các file trên.
3. `make -C mfe-backend up`, rồi `make -C mfe-gateway up` (render lại Kong, đặt lại URL của master realm).
4. Kiểm tra.

## Todo

- [x] Sửa gateway  - [x] Sửa backend  - [x] Khởi động lại  - [x] Kiểm tra

## Xong khi

- `/sso/realms/mfe/.well-known/openid-configuration` có issuer `…/sso/realms/mfe`.
- `/sso/admin`, `/sso/realms/master` qua `:8080` → 404. Admin console mở được ở `http://localhost:8180/sso/admin`.
- Đăng nhập app bằng `admin@example.com` được; số user không đổi.
- `git grep` không còn Keycloak ở `/auth` trong code và cấu hình (docs ở phase 4).

## Quay lui

Hoàn tác file và chạy lại bước 3. Dữ liệu Keycloak không phụ thuộc đường dẫn; `set-master-url.sh` tự đặt lại master realm.

## Bảo mật

Rule chặn admin console và rate limit đăng nhập nằm theo đường dẫn: sót một rule là mở admin console ra ngoài. Phải kiểm bằng request thật.
