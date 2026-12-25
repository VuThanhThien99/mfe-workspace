# Spec 2: `mfe-gateway` thành `mfe-infra`, kèm khuôn cho service mới

Ngày: 2026-12-25. Làm sau [spec 1](brainstorm-261225-0053-service-slug-swagger-sso.md) và sau khi 9 repo của đợt Keycloak đã merge. Plan kế tiếp: tách service file.

## Vấn đề

- Infra chia hai repo: Postgres, Redis, MinIO, maildev, pgadmin ở `mfe-backend`; nginx, Kong, Keycloak, tunnel ở `mfe-gateway`.
- Phụ thuộc ngược: Keycloak cần Postgres và maildev của backend.
- Có service thứ hai thì service đó phải dựng compose của backend mới có database.

## Quyết định

| Điểm | Chọn | Loại bỏ |
|---|---|---|
| Repo infra | Đổi tên `mfe-gateway` → `mfe-infra` | Repo mới; tách riêng tầng dữ liệu |
| Khuôn service | Khai báo tay theo mẫu | Script sinh cấu hình (chưa đáng với 2 service) |
| Database | Chung một Postgres, mỗi service một database và một role | Mỗi service một container Postgres |
| Helm | Xoá khỏi repo, làm lại sau; git history còn giữ | Di chuyển theo |

## Vai trò

| Repo | Giữ |
|---|---|
| `mfe-infra` | Postgres, Redis, MinIO, maildev, pgadmin, Keycloak, Kong, nginx, tunnel, e2e, docs nền tảng |
| `mfe-backend` | API, migration, seed của nó |
| Service mới | Service đó, migration riêng |
| Workspace | `make up` / `make dev` điều phối |

Thứ tự `make up`: `mfe-infra` → backend, service khác → frontend → kiểm tra toàn mesh. nginx phân giải upstream lúc có request nên lên trước được.

## Giữ dữ liệu

- Volume `mfe-backend_postgres_data`, `mfe-backend_redis_data`, `mfe-backend_minio_data` khai báo `external` với đúng tên cũ. `down -v` không xoá được volume external.
- Máy mới chưa có volume: `make up` tạo trước nếu thiếu.
- `pg_dump` mọi database trước khi chuyển.
- Alias mạng (`db`, `redis`, `minio`, `maildev`), tên container và cổng host giữ nguyên: ứng dụng không phải đổi cấu hình.
- `make reset` / `clean` của backend không còn xoá database; reset database là lệnh riêng ở `mfe-infra`, có hỏi xác nhận.

## Khuôn thêm service (3 chỗ trong `mfe-infra`)

1. **Database:** mở rộng `create-keycloak-db.sh` thành script chung, idempotent: tạo database, role, mật khẩu; thu hồi quyền `CONNECT` của `PUBLIC` trên từng database.
2. **Kong:** khối service mẫu với slug, theo spec 1. `identity-headers` chuyển từ global sang từng service, mỗi service một `gateway_token`.
3. **`.env.example`:** mật khẩu database và token của service.

Service chỉ nhận user id và scope qua header. Permission chi tiết vẫn nằm ở backend; service file không cần: API assets đòi scope `ADMIN`, mà `ADMIN` bỏ qua kiểm tra permission.

Backend hiện tại vẫn dùng role `postgres`; đổi sang role riêng là việc sau.

## Thay đổi

- `mfe-gateway`: đổi tên trên GitHub và thư mục local; nhận 5 service và các target `assets-*`, `infra`; xoá `helm/`, `chart.yml.disabled` và tham chiếu Helm.
- `mfe-backend`: compose chỉ còn API; `make up` báo lỗi rõ nếu infra chưa chạy (mất `depends_on` tới db, redis); `MINIO_*`, `POSTGRES_*` chuyển sang `.env` của infra.
- Workspace: `Makefile`, `bootstrap.sh`, `.gitignore`, `README.md`, `code-workspace`.
- Tham chiếu tên `mfe-gateway` ở các repo khác (khoảng 60 file, chủ yếu docs).
- Container `mfe-gateway` (nginx) giữ tên.

## Lỗi và quay lui

- Hai compose cùng tạo `mfe-db`: Docker báo trùng tên, không chạy hai Postgres trên một volume. Quy trình: dừng backend, rồi mới bật infra.
- Quay lui: dừng infra, checkout commit cũ, `make up`. Volume không đổi tên nên dữ liệu còn nguyên.
- Script tạo database lỗi: dừng `make up`, không bật Keycloak và service.

## Kiểm thử

- Trước và sau khi chuyển: so số dòng `user`, `form`, `user_file` và user Keycloak.
- `make down && make up` từ đầu; `make dev`; clone mới với volume trống.
- Khuôn: khai báo thử một service tạm, kiểm tra role của nó không vào được `mfe_backend`, token của service này không dùng được ở backend; rồi gỡ ra.
- Toàn bộ e2e.

## Tiêu chí xong

`mfe-infra` chạy độc lập không cần `mfe-backend`; dữ liệu còn nguyên; thêm service chỉ sửa 3 chỗ; e2e qua.

## Ngoài phạm vi

Tách service file (plan kế tiếp), Helm/k8s, role riêng cho backend, dời form engine.

## Cần chủ repo

Đổi tên repo trên GitHub.
