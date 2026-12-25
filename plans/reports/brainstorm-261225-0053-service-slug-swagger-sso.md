# Spec 1: slug theo service, Swagger qua Kong, Keycloak ở `/sso`

Ngày: 2026-12-25. Làm trước [spec 2: mfe-infra](brainstorm-261225-0053-mfe-infra-repo.md), ngay trên nhánh `feat/keycloak-auth`, trước cutover: issuer chỉ đổi một lần.

## Vấn đề

- Swagger khai báo server `http://127.0.0.1:3000`: "Try it out" bỏ qua Kong nên luôn 401.
- Sắp có nhiều service; mỗi service cần Swagger và vùng URL riêng.
- `/auth/` ở gốc domain đang là Keycloak, dễ nhầm với slug `/api/auth` của backend.

User story: dev mở `/api/auth/docs` hoặc `/api/file/docs`, dán access token Keycloak, gọi thử API; Kong lo xác thực.

## Quyết định

| Điểm | Chọn | Loại bỏ |
|---|---|---|
| Vị trí slug | `/api/{slug}/v{n}`: `/api/auth` (backend hiện tại), `/api/file` (sau này). Mỗi slug một service (sửa 2026-12-25) | Gốc domain; chỉ slug cho docs |
| Keycloak | Dời `/auth` → `/sso` | Giữ `/auth` |
| Token trong Swagger | Dán tay access token | Tự lấy từ phiên; client OAuth2 riêng |
| Docs trên domain công khai | Vẫn mở, không chặn | Chặn ngoài localhost |
| URL cũ `/api/v1/*` | Chạy song song, chuyển dần rồi xoá (plan riêng) | Bắt frontend đổi ngay; giữ vĩnh viễn |

## URL

| Trình duyệt gọi | Kong chuyển tới | JWT |
|---|---|---|
| `/api/auth/docs`, `/api/auth/docs-json`, `/api/auth/docs/*` | backend `/api/docs…` | không |
| `/api/auth/v1/auth/(login\|callback\|refresh\|session\|logout)` | backend `/api/v1/auth/…` | không |
| `/api/auth/v1/public/*` | backend `/api/v1/public/…` | không |
| `/api/auth/*` còn lại | backend `/api/…` | có |
| `/api/v1/*`, `/api/docs` | như hiện tại | như hiện tại |
| `/sso/*` | nginx → Keycloak, không qua Kong | - |

- `/internal/*` không lộ: mọi đường dẫn qua slug đều được gắn `/api` phía trước.
- Route slug dùng cùng rate limit với route cũ tương ứng. Bộ đếm tách theo route: chấp nhận khi hai đường còn song song.
- `/api/auth/docs` khi backend không chạy development: 404 (Swagger chỉ bật ở development, giữ nguyên).

## Luồng Swagger

1. Mở `http://localhost:8080/api/auth/docs`. Đã đăng nhập app thì gọi `POST /v1/auth/refresh` để lấy `accessToken`.
2. Dán vào Authorize. Token do client `mfe-web` cấp, sống 5 phút.
3. Kong: `jwt` xác minh → `identity-headers` gắn `X-User-Id`, `X-User-Scopes`, `X-Gateway-Token`, xoá `Authorization`.
4. Backend: `AuthGuard` tạo `request.user`; `@CurrentUser`, `@RequireScopes`, `@RequirePermissions` không đổi.

## Thay đổi

**mfe-gateway**
- nginx (`nginx.compose.conf`, `nginx.docker.conf`): `/auth/…` của Keycloak → `/sso/…`, gồm cả rule chặn `admin`, `realms/master` và rate limit đăng nhập. Slug không cần route nginx: `/api` đã vào Kong.
- Compose (mesh, hybrid): `KC_HTTP_RELATIVE_PATH`, `KC_HOSTNAME`, `KC_HOSTNAME_ADMIN`, `KEYCLOAK_REALM_URL`, `ISSUER`.
- `keycloak/set-master-url.sh`: đường dẫn `/auth/realms/master` và server của kcadm.
- Kong: thêm route slug. `strip_path` với route regex cắt cả phần khớp, nên dùng regex có capture và `request-transformer` (có sẵn trong bundled) để viết lại URI. Spike đầu tiên của plan.

**mfe-backend**
- `auth.config.ts`: issuer và URL nội bộ mặc định → `/sso`.
- `setup-swagger.ts`: server = `${PUBLIC_GATEWAY_URL}/api/auth`; document bỏ prefix `/api`; bỏ `Api-Key` nếu không route nào dùng.
- Test và docs có URL cũ. `.env` local nếu có đặt `KEYCLOAK_INTERNAL_URL`.

**Frontend:** không đổi.

## Lỗi và trường hợp biên

- Token hết hạn, thiếu hoặc không do `mfe-web` cấp: Kong trả 401.
- Mở docs ở `:3000`: xem được, "Try it out" không dùng được (khác origin, CSP chặn). README chỉ dẫn sang `:8080/api/auth/docs`.
- `redirect_uri` vẫn là `/api/v1/auth/callback`: không phải sửa client trong realm. Cookie luồng đăng nhập có path `/api/v1/auth`, khớp callback, nên bắt đầu đăng nhập từ slug vẫn được.
- Đổi issuer: mọi phiên hiện tại mất hiệu lực, đăng nhập lại. User và mật khẩu giữ nguyên (`user_identity` lưu `sub`, không lưu issuer).
- nginx, Kong, Keycloak, backend phải đổi cùng lúc; lệch issuer thì mọi API cần đăng nhập trả 401.

## Kiểm thử

- Unit: Swagger document có server gateway, path không còn `/api`.
- HTTP qua `:8080`: từng dòng trong bảng URL; client tự gửi `X-User-Id` qua `/api/auth/*` không token → 401; `/api/auth/internal/…` không tới được `/internal`; `/sso/admin` → 404.
- E2E Playwright: chạy cả bộ; thêm một test mở `/api/auth/docs`, dán token, gọi `GET /v1/users/me` → 200.

## Tiêu chí xong

Swagger gọi được API cần đăng nhập qua Kong; toàn bộ e2e qua; không còn tham chiếu Keycloak ở `/auth`.

## Rủi ro

- Viết lại URI trong Kong: xác nhận bằng spike trước khi sửa phần còn lại.
- Docs và danh sách API công khai khi bật tunnel: đã chấp nhận.
