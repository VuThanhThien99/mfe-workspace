# Phase 4: Guard đọc header, dọn auth cũ, migration

Ưu tiên P1 · pending · repo `mfe-backend` · spec mục 6, 10

## File
- Tạo: `src/api/internal/identity.controller.ts` (+module, internal-token guard), migration `drop-session-and-password`
- Sửa: `guards/auth.guard.ts`, `utils/configure-app.ts`, `auth/types/jwt-payload.type.ts` (còn `{id, scopes}`), `user.entity.ts`, `user.service.ts`, `user.controller.ts`, `user.module.ts`, `constants/cache.constant.ts`, `database/seeds/{1722335726360-user,1722335727000-mfe-config}-seeder.ts`, `scripts/create-admin.ts`, `scripts/seed-admin.ts`, `package.json`, `test/**`
- Xoá: `firebase-auth.service*`, `social-auth.service*`, `config/firebase/*`, `session.entity.ts`, DTO login/register/firebase/refresh cũ, `jwt-refresh-payload.type.ts`, `test/auth-firebase.e2e-spec.ts`, `test/jest-firebase-mock.ts`, `me/change-password`, job email verification

## Bước
1. `GET /internal/identity/:sub` → `{userId, scopes}`; ngoài prefix `/api`, version neutral; bảo vệ bằng `X-Internal-Token` (so sánh constant-time); user soft delete → 404.
2. `AuthGuard`: route public → qua; còn lại yêu cầu `X-Gateway-Token` đúng **và** `X-User-Id`; đặt `request.user = {id, scopes}`. Không còn đọc Bearer.
3. Migration: drop bảng `session`, cột `user.password`; `down` tạo lại cấu trúc.
4. Seed: user demo không mật khẩu, giữ email trùng realm. `seed:admin` tạo user qua Keycloak admin client.
5. Gỡ `firebase-admin`, `argon2`, `jose` (pin), `@nestjs/jwt` nếu không còn ai dùng; kiểm bằng grep trước khi gỡ.
6. Test e2e: helper `asUser(userId, scopes)` gắn header gateway thay `login()`; bỏ `session` khỏi `TRUNCATE`; test guard: thiếu/sai token, header user giả không kèm token → 401.

## Todo
- [x] Endpoint nội bộ  - [x] Guard  - [x] Xoá code cũ  - [x] Migration up/down  - [x] Seed  - [x] Test

Xong; e2e backend 61 pass, 6 skip.

## Xong khi
`pnpm build`, `pnpm test`, `pnpm test:e2e` xanh; `git grep -i firebase -- src test` rỗng; migration chạy trên DB đang có và DB trống.

## Rủi ro
Migration xoá dữ liệu (session, hash mật khẩu), không khôi phục được bằng `down`. Chấp nhận vì dữ liệu demo; `pg_dump` trước khi chạy trên volume đang dùng.
