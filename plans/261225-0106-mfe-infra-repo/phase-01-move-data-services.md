# Phase 1: chuyển Postgres, Redis, MinIO, maildev, pgadmin

Trạng thái: completed. Repo vẫn tên `mfe-gateway` trong phase này.

## File sửa

**mfe-gateway**
- `docker-compose.yml`: nhận nguyên khối `db`, `redis`, `minio`, `maildev`, `pgadmin` từ backend. Giữ `container_name`, alias, cổng, healthcheck, profile (`assets`, `tools`). Thêm `depends_on: db healthy` cho `keycloak-db-init`.
- Volume dữ liệu:
  ```yaml
  volumes:
    postgres_data: { external: true, name: mfe-backend_postgres_data }
    redis_data:    { external: true, name: mfe-backend_redis_data }
    minio_data:    { external: true, name: mfe-backend_minio_data }
  ```
  `pgadmin_data` không cần giữ.
- `gateway/docker-compose.yml` (hybrid): `extends` thêm `db`, `redis`, vì `make dev` cần chúng.
- `maildev.Dockerfile`: chuyển từ backend.
- `Makefile`:
  - `ensure-volumes`: `docker volume create` nếu thiếu (máy mới).
  - `infra`: chỉ `db`, `redis`. `up`: toàn bộ, không chờ upstream. `wait-mesh`: tách từ `wait-upstreams`.
  - Nhận `assets-up`, `assets-seed`, `assets-down`, `shell-db`; sửa thông báo `.env`.
  - `db-reset`: xoá và tạo lại riêng database `mfe_backend`, bắt gõ xác nhận.
- `.env.example`: `POSTGRES_*`, `REDIS_PASSWORD`, `MINIO_*`, các cổng host.

**mfe-backend**
- `docker-compose.yml`: chỉ còn `backend`; bỏ `depends_on`, 5 service, volume, secret `minio_license`.
- `Makefile`: `up` kiểm `mfe-db` và `mfe-redis` healthy, thiếu thì dừng và chỉ lệnh cần chạy. **Bỏ** `infra*`, `assets-*`, `shell-db`, `reset`, `clean-volumes`; `clean` bỏ `-v`.
- `.env.example`: bỏ `MINIO_LICENSE` và biến chỉ dùng cho container dữ liệu. `DATABASE_*`, `REDIS_*`, `ASSETS_S3_*` giữ lại.
- Xoá `maildev.Dockerfile`.

**Workspace** `Makefile`: `up` = gateway → backend → frontend → shell → `wait-mesh`; `dev` gọi `gateway-dev`; `assets-local-*` trỏ sang gateway; `down` theo thứ tự ngược, infra tắt sau cùng.

## Bước chuyển trên máy đang có dữ liệu

1. Ghi số dòng: `user`, `form`, `user_file`, `user_identity`, và số user Keycloak.
2. `docker exec mfe-db pg_dumpall` ra thư mục ngoài mọi repo (file chứa hash mật khẩu). Kiểm tra dòng cuối có `database cluster dump complete`.
3. Chép `REDIS_PASSWORD`, `MINIO_LICENSE`, `MINIO_*`, `POSTGRES_*` (nếu có đặt) từ `.env` backend sang `.env` gateway. Không in giá trị.
4. `make down` bằng code cũ, **không** `-v`. Xác nhận `mfe-db` đã dừng hẳn.
5. Đổi sang code mới, `make up`.
6. So lại số dòng ở bước 1.

## Todo

- [x] Compose và volume  - [x] Makefile gateway  - [x] Gọn backend  - [x] Makefile workspace
- [x] Backup  - [x] Chuyển  - [x] So dữ liệu

## Xong khi

- `docker inspect mfe-db` cho thấy volume `mfe-backend_postgres_data`; số dòng khớp.
- Backend tắt: Keycloak, Kong, nginx vẫn lên và healthy.
- `docker compose down -v` ở infra không xoá ba volume dữ liệu (thử bằng volume giả, không thử trên dữ liệu thật).
- `make up`, `make dev` chạy được từ trạng thái tắt hết.

## Quay lui

`make down`, checkout commit cũ, `make up`. Volume không đổi tên nên dữ liệu còn nguyên; bản dump là phương án cuối.
