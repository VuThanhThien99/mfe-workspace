# Phase 3: Swagger trỏ gateway

Trạng thái: completed. Phụ thuộc phase 2.

## File sửa (mfe-backend)

- `src/utils/setup-swagger.ts`
  - `addServer(`${auth.publicUrl}/api/auth`)` thay cho `app.url`; slug là hằng số `SERVICE_SLUG = 'auth'`.
  - `createDocument(app, config, { ignoreGlobalPrefix: true })`: path thành `/v1/users`, vì server URL đã gồm `/api/auth`.
  - Bỏ `addApiKey`: không route nào dùng. Giữ `addBearerAuth`.
  - Mô tả ngắn cách lấy token: đăng nhập app, gọi `POST /v1/auth/refresh`, dán `accessToken` vào Authorize (sống 5 phút).
- `src/utils/setup-swagger.spec.ts`: thay kiểm `app.url`; thêm kiểm server và path không có `/api`.
- Controller `home`, `health`, `internal` nằm ngoài prefix `/api`, không gọi được qua slug: ẩn bằng `@ApiExcludeController()` nếu đang hiện trong docs.

`SwaggerModule.setup('api/docs', …)` giữ nguyên: Kong đổi `/api/auth/docs` thành `/api/docs`.

## Todo

- [x] Sửa setup và spec  - [x] Ẩn route ngoài slug  - [x] Lint, type-check, unit test

## Xong khi

- `/api/auth/docs-json`: `servers` là `http://localhost:8080/api/auth`, không path nào bắt đầu bằng `/api` hay `/internal`.
- Trên trình duyệt: dán token, `GET /v1/users/me` trả 200; xoá token thì 401.
- `AuthGuard`, `CurrentUser` và controller nghiệp vụ không đổi.
