# Phase 7: E2E, docs, cutover

Ưu tiên P1 · pending · `mfe-gateway`, workspace, backend · spec mục 11, 12

## File
- Sửa: `e2e/lib/{auth.ts,logout.ts}`, spec liên quan, `e2e/README.md`, `Makefile` (gateway `wait-upstreams` thêm keycloak/kong), README + `docs/` của các repo đã đổi, `helm/README.md`
- Tạo: `e2e/auth-flows.spec.ts`

## Bước
1. `authenticate()` điền form Keycloak (`#username`, `#password`, `#kc-login`). E2E chạy với ngưỡng rate limit nới qua env.
2. Test mới: đăng ký → thấy dashboard; logout → `/app` bị đưa về login; admin tạo user → đăng nhập được; admin xoá → hết quyền sau ≤60s; sai 5 lần → khoá tạm.
3. Kiểm qua tunnel: `PUBLIC_GATEWAY_URL` public → issuer, redirect, cookie `Secure`. Đổi mật khẩu demo trước khi bật.
4. Docs: setup local, reset realm, render lại key Kong, biến env mới, Helm **chưa dùng được** với backend mới.
5. Cutover: `pg_dump` → publish SDK/UI → merge shared → backend, gateway → landing, shell, remote (cùng một đợt) → `make up` → `seed` → `make e2e`.
6. Quay lui: revert merge ở mọi repo, khôi phục DB từ dump.

## Todo
- [x] E2E (17/17)  - [ ] Tunnel  - [x] Docs  - [ ] Cutover trên volume trống  - [x] Cutover trên volume đang có (local: backup rồi migrate `mfe_backend`)

Chưa làm: tunnel và cutover cần chủ repo. Full-mesh chỉ smoke test phần backend/gateway; image Docker của frontend chờ publish package.

## Xong khi
`make up` + seed từ volume trống, `make e2e` xanh, docs khớp.

## Sau đó (ngoài phạm vi)
Theme Keycloak, Helm + Gateway API, Google qua Keycloak, verify email cho public.

## Review (2026-12-24)

Đã sửa: H1, H2, M1, M2, M3, M4 (chỉ log), L1, L5, L6. Sau khi sửa: SDK 107, UI 42, backend unit 366, backend e2e 61 (6 skip), Playwright 17/17.

Còn mở: logout không báo cho client khi Keycloak lỗi (M4); user bị xoá đăng ký lại được cùng email (M2); hai tab login đè flow cookie (L2); dải IP tin cậy của nginx rộng (L3); compose đặt `NODE_ENV=development` nên secret mặc định không bị chặn (L4).

`keycloak/assert-tunnel-safe.sh` đã bỏ theo yêu cầu chủ repo: `make tunnel-up` không còn kiểm tra mật khẩu mặc định.
