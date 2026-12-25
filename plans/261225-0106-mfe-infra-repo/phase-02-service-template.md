# Phase 2: khuôn cho service mới

Trạng thái: completed. Phụ thuộc phase 1. Service đầu tiên dùng: file.

## 1. Database

- `keycloak/create-keycloak-db.sh` → `postgres/create-databases.sh`; service compose `keycloak-db-init` → `db-init`.
- Luôn tạo `keycloak` (role `postgres`, như hiện tại). Với mỗi service khai báo: role đăng nhập, mật khẩu, database cùng tên, chủ sở hữu là role đó; cuối cùng thu hồi `CONNECT`, `TEMPORARY` của `PUBLIC` trên mọi database.
- Khai báo trong compose: `SERVICE_DATABASES: ""` (danh sách tên, ví dụ `mfe_file`), mật khẩu ở biến `<TÊN HOA>_DB_PASSWORD`. Thiếu mật khẩu thì dừng với lỗi rõ.
- SQL dùng `format('%I', '%L')` và `\gexec` với biến psql, không ghép chuỗi trong shell:

```sql
SELECT format('CREATE ROLE %I LOGIN', :'n') WHERE NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = :'n') \gexec
SELECT format('ALTER ROLE %I PASSWORD %L', :'n', :'p') \gexec
SELECT format('CREATE DATABASE %I OWNER %I', :'n', :'n') WHERE NOT EXISTS (SELECT 1 FROM pg_database WHERE datname = :'n') \gexec
SELECT format('REVOKE CONNECT, TEMPORARY ON DATABASE %I FROM PUBLIC', datname) FROM pg_database WHERE NOT datistemplate \gexec
```

## 2. Kong

- `identity-headers`: bỏ khối global, gắn vào từng service (`backend`, `backend-slug`), mỗi service một `gateway_token`. Backend giữ `GATEWAY_TOKEN`.
- Service quên gắn plugin: request không có token đúng nên service trả 401, không lọt.
- Mẫu nằm trong comment của `kong.yml.template`: slug, route docs, route có JWT, plugin. Slug có dạng `/api/<slug>`; service mới giữ prefix `/api` bên trong nên dùng chung phép viết lại `/api$(uri_captures[1])`.
- `render-kong-config.sh`: service mới thêm URL và token của nó.

## 3. `.env.example`

Khối mẫu: `<SERVICE>_DB_PASSWORD`, `<SERVICE>_GATEWAY_TOKEN`.

## Docs

`docs/add-a-service.md`: bảng slug đã dùng (mỗi slug một service; cấm `v1`, `v2`, `docs`, `internal`), 3 chỗ sửa ở infra, và phần service phải có: guard kiểm `X-Gateway-Token`, `request.user` từ `X-User-Id`, `X-User-Scopes`, Swagger server theo slug.

## Kiểm bằng service tạm (gỡ sau khi thử)

- [x] Role của service tạm vào được database của nó, không vào được `mfe_backend`, `keycloak`.
- [x] Container echo sau slug `/api/tmpsvc`: nhận `X-User-Id`, `X-User-Scopes`, token riêng; không nhận `Authorization`.
- [x] Token của service tạm gọi thẳng backend → 401.
- [x] Chạy `db-init` hai lần không lỗi.
- [x] Gỡ service, role và database tạm (chỉ đúng tên đã tạo ở bước này).

## Xong khi

Toàn bộ mục trên đạt; `/api/v1/*` và `/api/auth/*` chạy như trước.
