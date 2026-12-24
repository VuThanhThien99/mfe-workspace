# Phase 1 spike: Keycloak 26.8.4 + Kong 3.9.5

Ngày 2026-12-24. Chạy trên compose local, luồng qua `http://localhost:8080`, backend thay bằng nginx trả 200.

| Kiểm tra | Kết quả |
|---|---|
| Authorization code + PKCE qua `:8080/auth`, đổi code qua `keycloak:8080` | đạt; `iss=http://localhost:8080/auth/realms/mfe` |
| Access token TTL; refresh token | 300s; 668 byte |
| Introspect refresh token trước / sau logout | `active:true` / `active:false` → `/session` làm đúng như spec |
| Refresh qua mạng nội bộ | đạt |
| Kong: token đúng / sai chữ ký / không token / route public | 200 / 401 / 401 / 200 |
| `prompt=create` | mở trang đăng ký (email, password, firstName và lastName không bắt buộc) |
| `/auth/admin`, `/auth/realms/master` qua edge | 404 (console ở `:8180`) |
| Brute force | khoá tạm sau 5 lần sai |
| Service account: list, tạo, disable, xoá user | đạt sau khi thêm scope (xem dưới) |
| RAM | Keycloak ~560 MiB (limit 1g), Kong ~180 MiB (limit 512m) |

## Phát hiện
- Keycloak ≥ 26.8.2 kiểm audience ở Admin API: client gọi Admin API phải có default scope `kc-admin-api`, nếu không `401` (log debug: `Expected audience not available in the token`). Đã thêm cho `mfe-backend-admin`.
- `location /auth/` được thêm vào nginx ngay ở phase 1 (spike cần); rate limit vẫn ở phase 2.

## Còn lại
- Chưa kiểm qua tunnel (phase 7).
- Keycloak cảnh báo `Full scope allowed` sẽ bị bỏ ở bản sau.

## Sau review
- Sửa: thêm `keycloak-reset`, `tunnel-up` kiểm mặc định, restart Kong sau `up`, hybrid đọc `.env`, tên container hybrid, `kong-reload` báo lỗi đúng, tắt password grant `admin-cli`, `passwordPolicy length(8)`, không nhận `?jwt=`, ghi đè `X-Forwarded-Host`, render an toàn.
- Hybrid đã chạy thật: OIDC qua edge 200, Kong tới backend trên host 502 khi chưa bật backend.
- Để lại: Keycloak dùng superuser Postgres; `fullScopeAllowed` còn bật.
