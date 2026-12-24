# Phase 2: Plugin `identity-headers`, routing, rate limit

Ưu tiên P1 · pending · repo `mfe-gateway` · spec mục 6, "Chống dò mật khẩu"

## File
- Tạo: `kong/plugins/identity-headers/{handler.lua,schema.lua,handler_spec.lua}`
- Sửa: `kong/kong.yml.template`, `gateway/nginx.compose.conf`, `gateway/nginx.docker.conf`, `docker-compose.yml`

## Plugin (priority thấp hơn `jwt`, áp toàn cục)
```
access:
  xoá X-User-Id, X-User-Scopes, X-Gateway-Token từ client      # cả route public
  set X-Gateway-Token = conf.gateway_token
  nếu có token đã verify (kong.ctx.shared.authenticated_jwt_token):
     sub = claims.sub
     ctx = cache(sub, ttl=60): GET {backend}/internal/identity/{sub}  (X-Internal-Token)
     404 -> 401 · lỗi mạng/5xx/401 nội bộ -> 503 (không cho qua)
     set X-User-Id, X-User-Scopes (phân cách bằng dấu phẩy); xoá Authorization
```
Env bắt buộc: `INTERNAL_API_TOKEN`, `GATEWAY_TOKEN` (hai giá trị khác nhau). Rỗng thì 503.

## Route Kong
| Route | JWT | Rate limit/phút/IP |
|---|---|---|
| `/api/v1/auth/(login\|callback)` | không | 30 |
| `/api/v1/auth/(refresh\|session\|logout)` | không | 300 |
| `POST /api/v1/public/forms/{slug}/submissions` | không | 30 |
| `/api/v1/public/*`, `/api/docs*` (chỉ dev) | không | - |
| `/api/*` còn lại | có | 600 |

`strip_path: false`, `preserve_host: true`. Ngưỡng lấy từ env.

## nginx (cả hai file)
- `/api` → `kong:8000`; `/auth/` → `keycloak:8080` (giữ prefix).
- Chặn `/auth/admin`, `/auth/realms/master` (404).
- `limit_req` 10/phút, burst 10, cho `/auth/realms/mfe/login-actions/` và `.../protocol/openid-connect/token`; trả 429.
- `proxy_buffer_size 16k; proxy_buffers 8 16k`.
- `real_ip_header CF-Connecting-IP` chỉ tin container tunnel; `X-Forwarded-Proto` giữ giá trị từ tunnel (dùng `map`).
- Kong: `KONG_TRUSTED_IPS` = subnet `mfe-net`, `KONG_REAL_IP_HEADER=X-Forwarded-For`. Kong không publish port ra host.

## Từ review phase 1 (bắt buộc)
- Plugin chỉ nhận token có `azp == mfe-web` (chặn token của client khác trong realm).
- `X-Forwarded-Proto` và `X-Forwarded-For` phải do nginx đặt, không lấy của client: Keycloak đang tin XFF client gửi; qua tunnel, proto `http` làm login bị 400 "HTTPS required".

## Todo
- [x] Plugin + spec Lua  - [x] Route  - [x] nginx  - [x] IP thật  - [x] Script smoke

Plugin, Route, nginx, IP thật, script smoke xong. Lệch: không có spec Lua, thay bằng smoke test.

## Xong khi
Header giả bị xoá; `sub` lạ → 401; backend chết → 503; vượt ngưỡng → 429; hai IP có bộ đếm riêng.

## Rủi ro
`/internal/*` không được có route nào ở nginx hay Kong. Cache 60s nghĩa là xoá user trễ tối đa 60s (đã chấp nhận).
