# Spec: thay auth tự viết + Google SSO bằng Keycloak, thêm Kong

Ngày: 2026-12-23. Trạng thái: chờ duyệt.

## 1. Bài toán

- Bỏ Google SSO (Firebase) và luồng auth tự viết; dùng Keycloak như Stantt.
- Kong làm chỗ xác thực token chung, chuẩn bị cho microservice.
- Không chạy song song hai hệ auth.

## 2. Đã chốt

| Chủ đề | Quyết định |
|---|---|
| Đăng nhập | Backend trung gian (authorization code + PKCE, confidential client) |
| Giao diện login/đăng ký | Trang Keycloak; theme làm sau |
| Gateway | nginx edge giữ nguyên, Kong đứng sau, chỉ `/api` |
| Domain | Cùng origin, path `/auth`, `/api` |
| Phân quyền | Scope và permission giữ trong DB của MFE |

Đã cân nhắc và loại: PKCE ở frontend (viết lại SDK), Kong làm edge (chuyển toàn bộ route), tách subdomain (thêm CORS, cấu hình theo môi trường).

## 3. Giả định cần xác nhận

- User trong DB chỉ là dữ liệu demo: **seed lại, không viết script import**. Có user thật thì phải thêm phần import (hash argon2 sang Keycloak).
- Phiên đăng nhập: idle 7 ngày, tối đa 30 ngày (hiện refresh token 365 ngày; mặc định Keycloak ngắn hơn nhiều).
- Helm/Kubernetes **ngoài phạm vi đợt này** (xem mục 11).

## 4. Kiến trúc

```
browser → nginx :8080 ─┬─ /auth/*                → Keycloak
                       ├─ /api/*                 → Kong → backend
                       └─ /, /app, /r/*          → frontend
Kong ── GET /internal/identity/{sub} ──> backend
backend ── token, introspect, logout, admin API ──> Keycloak (mạng nội bộ)
```

| Thành phần | Nhiệm vụ | Repo |
|---|---|---|
| Keycloak (realm `mfe`, client `mfe-web`, `mfe-backend-admin`) | Danh tính, mật khẩu, phiên | `mfe-gateway` |
| Kong `kong:3.9.5-ubuntu` DB-less + plugin `identity-headers` | Verify JWT, rate limit, gắn header định danh | `mfe-gateway` |
| Backend `auth` | Chuyển tiếp OIDC, cookie, ánh xạ `sub` → user | `mfe-backend` |
| SDK | Token trong memory, refresh, logout | `mfe-shared` |

Keycloak dùng database `keycloak` riêng trên `mfe-db`, tạo bằng init container chạy lại được (volume cũ không tự chạy init script).

## 5. Endpoint backend (`/api/v1/auth`)

| Endpoint | Hành vi |
|---|---|
| `GET /login?next=&prompt=` | Sinh `state` + PKCE verifier (cookie HttpOnly ngắn hạn), 302 sang Keycloak |
| `GET /callback` | Kiểm `state`, đổi code, tìm/tạo user, set cookie refresh, 302 về `next` |
| `POST /refresh` | Đổi refresh token; trả `{ userId, accessToken, tokenExpires }` như hiện tại; `userId` là id trong DB |
| `GET /session` | Luôn 200; introspect refresh token, không xoay token |
| `POST /logout` | **Public, dựa vào cookie** (access token hết hạn vẫn logout được); gọi logout Keycloak, xoá cookie |

- Xoá: `email/login`, `email/register`, `firebase`, `forgot-password`, `verify/*`, `reset-password`, `POST /users/me/change-password`.
- Cookie đổi tên `mfe_refresh_token`, `SameSite=Lax`, `Secure` ở production.
- `next` chỉ nhận path nội bộ (cùng luật `safeNext`). `redirect_uri` lấy từ `PUBLIC_GATEWAY_URL`, không lấy từ header `Host`.

### Liên kết user

1. Có `user_identity(provider='keycloak', provider_uid=sub)` → dùng.
2. Chưa có, email trùng user chưa bị xoá và `email_verified=true` → liên kết.
3. Email trùng nhưng chưa xác minh → từ chối.
4. Còn lại → tạo user, gán quyền dashboard mặc định (`assignDefaultDashboardAccess`).

### Admin quản lý user

- Tạo: tạo ở Keycloak qua service account trước, rồi ghi DB; ghi DB lỗi thì xoá user Keycloak vừa tạo.
- Xoá: soft delete trong DB và disable ở Keycloak.
- Keycloak không gọi được → trả lỗi, không ghi nửa vời.

## 6. Kong và backend guard

Route không cần JWT: `/api/v1/auth/*`, `/api/v1/public/*`, Swagger (chỉ dev). Còn lại bắt buộc JWT (`iss`, `exp`, RS256).

Plugin `identity-headers`:
1. Luôn xoá `X-User-Id`, `X-User-Scopes`, `X-Gateway-Token` do client gửi.
2. Lấy `sub` từ token đã verify, gọi `/internal/identity/{sub}` kèm token nội bộ; cache 60 giây.
3. Gắn ba header trên; bỏ `Authorization`.
4. Không tìm thấy user → 401. Không gọi được backend → 503 (không cho qua).

Backend: `AuthGuard` đọc header và **chỉ tin khi `X-Gateway-Token` đúng** (backend vẫn truy cập được trên `mfe-net` và `:3000`). `/internal/*` nằm ngoài prefix `/api`, nginx và Kong không route tới. `PermissionsGuard`, `ScopesGuard` giữ nguyên.

Public key: script lấy từ Keycloak sau khi healthy rồi render `kong.yml` từ template. Đổi key realm → chạy lại script.

Kong khai `trusted_ips` là mạng Docker để rate limit theo IP client thật.

## 7. Cấu hình Keycloak và nginx

- `KC_HTTP_RELATIVE_PATH=/auth`, `KC_HOSTNAME=${PUBLIC_GATEWAY_URL}/auth`, backchannel dynamic để gọi qua `keycloak:8080`.
- Admin console: `127.0.0.1:8180`; nginx chặn `/auth/admin` và `/auth/realms/master`.
- Realm import: đăng ký bật, email làm username, access token 5 phút, hai user demo (`dashboard@`, `admin@example.com`, `emailVerified=true`).
- Quên mật khẩu dùng SMTP maildev ở local. Verify email tắt ở local; **bật trước khi cho người ngoài đăng ký**.
- nginx (cả `nginx.compose.conf` và `nginx.docker.conf`): thêm `/auth`, `/api` trỏ Kong, tăng `proxy_buffer_size`, giữ `X-Forwarded-Proto` từ tunnel.
- Tunnel: đổi `PUBLIC_GATEWAY_URL` rồi restart. Một thời điểm chỉ một public URL (localhost **hoặc** tunnel).

### Chống dò mật khẩu và rate limit

`/auth/*` đi thẳng nginx → Keycloak nên không qua Kong; phải chặn ở cả hai nơi.

| Nơi | Áp dụng | Ngưỡng mặc định (theo IP) |
|---|---|---|
| Realm Keycloak | `bruteForceProtected`, khoá **tạm** theo tài khoản | Sai 5 lần → chờ 1 phút, tăng dần, tối đa 15 phút |
| nginx `limit_req` | `POST /auth/realms/mfe/login-actions/*` (đăng nhập, đăng ký, quên mật khẩu) và `/auth/realms/mfe/protocol/openid-connect/token` | 10 request/phút, burst 10 |
| Kong `rate-limiting` | `/api/v1/auth/login`, `/callback` | 30/phút |
| Kong `rate-limiting` | `/api/v1/auth/refresh`, `/session`, `/logout` | 300/phút (frontend gọi thường xuyên) |
| Kong `rate-limiting` | `POST /api/v1/public/forms/{slug}/submissions` | 30/phút |

- Vượt ngưỡng trả `429`; SDK không coi `429` ở `/refresh` là hết phiên (không xoá token, không đá về login).
- IP client thật: nginx lấy từ `CF-Connecting-IP` khi qua tunnel (chỉ tin từ container `tunnel`), Kong lấy `X-Forwarded-For` từ nginx qua `trusted_ips`. Sai chỗ này thì mọi người dùng chung một bộ đếm.
- Ngưỡng cấu hình được qua env, để e2e đăng nhập liên tục không bị chặn.
- Kong dùng `policy: local` (một instance). Nhiều replica thì chuyển sang Redis.
- Khoá theo tài khoản cho phép kẻ xấu cố tình khoá email người khác; chấp nhận vì khoá tạm thời.

### Phiên bản Kong

Ghim `kong:3.9.5-ubuntu` (tag chính thức mới nhất trên Docker Hub ngày 2026-12-23; không có tag 3.10+). Không dùng `latest`. Plugin `identity-headers` giữ mỏng (không chứa logic nghiệp vụ) để đổi gateway được nếu Kong OSS không còn được cập nhật.

## 8. Frontend

| Nơi | Thay đổi |
|---|---|
| SDK `0.6.0` | Bỏ `login`, `register`, `loginWithFirebase`; thêm `setApiBaseUrl(url)` mặc định `''`; giữ `refresh`, `getSession`, `logout` |
| `mfe-shared/ui` | Bỏ `LoginForm`; `SessionGate` hiện nút sang `/login` |
| Landing | `/login`, `/register` thành redirect sang `/api/v1/auth/login` (`prompt=create`); xoá `lib/firebase.ts` |
| Shell | Giữ redirect `/login?next=`; nâng SDK |
| Remote admin | **`SoftGate` đang đọc `scopes` từ JWT**, token Keycloak không có: chuyển sang `authStore` |
| Remote standalone (product, admin, vue, formengine) | Bỏ form riêng. Đăng nhập ở `localhost:8080`, cookie dùng chung giữa các port; dev proxy `/api` trỏ `:8080` thay vì `:3000` |

`0.6.0` không khớp `^0.5.x`: mọi app phải sửa `package.json` và `requiredVersion` trong `vite.config.ts`.

## 9. Thu hồi quyền

| Sự kiện | Có hiệu lực |
|---|---|
| Logout | Refresh chết ngay; access token còn tối đa 5 phút |
| Xoá user | Tối đa 60 giây (cache của Kong) |
| Đổi permission | Ngay (đọc DB mỗi request) |
| Đổi scope | Tối đa 60 giây |

## 10. Dọn dẹp và thứ tự làm

Xoá: Firebase (backend, landing, env, mock test), ký/xác thực JWT, bảng `session`, blacklist Redis, cột `password`, job email verification.

1. Keycloak + Kong + plugin chạy được, lấy token thử qua Kong.
2. Backend: auth mới, guard đọc header, admin API, migration, seed.
3. SDK + ui, publish.
4. Landing, shell, remote.
5. E2e, docs.

Bước 2 đến 4 phải merge cùng đợt, vì backend mới không tương thích frontend cũ.

## 11. Rủi ro

| Rủi ro | Xử lý |
|---|---|
| Helm chưa có Kong/Keycloak, backend mới sẽ không chạy trên k8s | Không deploy chart đến khi có đợt riêng; ghi vào README |
| Issuer lệch giữa browser và container | `KC_HOSTNAME` cố định, key lấy qua mạng nội bộ |
| Đổi key realm làm mọi request 401 | Script render lại; ghi vào troubleshooting |
| Thêm RAM (Keycloak, Kong) | Đặt `mem_limit`, đo sau bước 1 |
| Kong OSS dừng ở 3.9, có thể thiếu bản vá sau này | Ghim version, theo dõi CVE; phương án thay: Envoy Gateway, APISIX |
| ingress-nginx đã ngừng bảo trì (chart đang dùng `className: nginx`) | Xử lý trong đợt k8s: chuyển sang Gateway API |
| `mfe-backend` không còn đăng nhập được khi chạy một mình | README: cần stack từ `mfe-gateway` |

## 12. Test và tiêu chí xong

- Backend unit: liên kết user (4 nhánh), guard từ chối header thiếu `X-Gateway-Token`, rollback khi tạo user lỗi.
- Backend e2e: giả header gateway thay cho đăng nhập email.
- Plugin: header giả bị xoá, user không tồn tại → 401, backend chết → 503.
- Rate limit và brute force: vượt ngưỡng nhận `429`; sai mật khẩu 5 lần thì tài khoản bị khoá tạm; hai IP khác nhau có bộ đếm riêng.
- Playwright: `e2e/lib/auth.ts` điền form Keycloak; đăng ký mới thấy dashboard; logout rồi vào `/app` bị đưa về login.
- Xong khi: `make up` + seed từ volume trống chạy được, e2e xanh, không còn tham chiếu `firebase` trong code.

## Câu hỏi còn mở

1. Có user thật cần giữ không?
2. Thời hạn phiên 7/30 ngày ổn chưa?
3. Chấp nhận để Helm sang đợt sau?
