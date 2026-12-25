# Phase 2: khung service, database, bucket

Trạng thái: completed. Phụ thuộc phase 1 và khuôn ở [phase 2 của plan infra](../261225-0106-mfe-infra-repo/phase-02-service-template.md).

## `mfe-file`: chép từ `mfe-backend`, chỉ lấy phần cần

| Lấy | Ghi chú |
|---|---|
| `Dockerfile`, `.npmrc`, eslint, prettier, tsconfig, jest, husky, commitlint, `ci.yml` | Entrypoint bỏ chờ Redis và seed |
| `src/main.ts`, `utils/configure-app.ts` | Bỏ cookie, `PermissionsGuard`, route `internal`; giới hạn JSON về mặc định |
| `guards/auth.guard.ts`, `guards/scopes.guard.ts`, decorators liên quan | Giữ nguyên hành vi |
| `filters/global-exception.filter.ts`, `exceptions/`, `common/dto`, i18n `en`, `vi`, `jp` | Khuôn lỗi phải giống backend; chỉ giữ khoá cần |
| `database/` (data-source, config, typeorm service), `utils/setup-swagger.ts` | Swagger server = `${PUBLIC_GATEWAY_URL}/api/file` |
| `api/health` | Kiểm database; store hỏng không làm service unhealthy |

Không mang theo: Redis, BullMQ, mail, Keycloak, form, seed, vuepress. Prefix `/api`, version `v1`.

`docker-compose.yml`: project `mfe-file`, container `mfe-file`, alias `file` trên `mfe-net`, cổng `127.0.0.1:3001:3000`, `RUN_MIGRATIONS`. `make up` báo lỗi rõ nếu infra chưa chạy.

`.env.example`: `DATABASE_*`, `GATEWAY_TOKEN`, `PUBLIC_GATEWAY_URL`, `ASSETS_S3_ENDPOINT`, `ASSETS_S3_PUBLIC_ENDPOINT`, `ASSETS_S3_REGION`, `ASSETS_S3_ACCESS_KEY`, `ASSETS_S3_SECRET_KEY`, `ASSETS_S3_FORCE_PATH_STYLE`, `ASSETS_S3_BUCKET` (public), `ASSETS_S3_PRIVATE_BUCKET`, `ASSETS_MAX_BYTES`, `FILE_UPLOAD_URL_TTL_SECONDS=900`, `FILE_DOWNLOAD_URL_TTL_SECONDS=300`, `FILE_PENDING_TTL_HOURS=24`.

Kiểm cấu hình lúc khởi động: hai tên bucket trùng nhau thì dừng; thời hạn pending phải dài hơn URL upload.

## Migration đầu tiên: `user_file`

```sql
CREATE TABLE user_file (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id varchar(36) NOT NULL,
  key varchar(512) NOT NULL,
  path varchar(520) NOT NULL,
  filename varchar(255) NOT NULL,
  content_type varchar(127) NOT NULL,
  size int NOT NULL,
  status varchar(16) NOT NULL CHECK (status IN ('pending','active','deleted')),
  etag varchar(128),
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  deleted_at timestamptz,
  purged_at timestamptz
);
CREATE UNIQUE INDEX "UQ_user_file_key" ON user_file (key);
CREATE INDEX "IDX_user_file_owner_active" ON user_file (user_id, created_at DESC, id DESC) WHERE status = 'active';
CREATE INDEX "IDX_user_file_cleanup" ON user_file (status, created_at) WHERE status <> 'active' AND purged_at IS NULL;
```

## `mfe-infra`

- `SERVICE_DATABASES` thêm `mfe_file`; `.env.example` thêm `MFE_FILE_DB_PASSWORD`, `FILE_GATEWAY_TOKEN`.
- `assets-seed`: tạo thêm `mfe-private`, đặt `mc anonymous set none`. Không đổi policy của `mfe-assets`.

## Todo

- [x] Khung và cấu hình  - [x] Migration  - [x] Compose, Makefile  - [x] CI  - [x] Database, token, bucket ở infra

## Xong khi

- Lint, type-check, unit, build qua. Container healthy khi MinIO tắt.
- Role `mfe_file` không vào được `mfe_backend`.
- Gọi thẳng không có token, hoặc dùng `GATEWAY_TOKEN` của backend: 401.
- Trùng tên bucket: service dừng với lỗi rõ.
