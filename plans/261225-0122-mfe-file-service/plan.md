---
title: Tách service file thành mfe-file
description: Service NestJS riêng cho file, hai bucket, kiểm tra upload thật, chỉ chủ file lấy được file private.
status: in-progress
priority: P2
branch: feat/mfe-file
tags: [feature, backend, api, database, infra]
created: 2026-12-25
blockedBy: [261225-0053-service-slug-swagger-sso, 261225-0106-mfe-infra-repo]
repos: [mfe-file (mới), mfe-infra, mfe-backend, workspace]
---

# `mfe-file`

Spec: [brainstorm-261225-0113-mfe-file-service.md](../reports/brainstorm-261225-0113-mfe-file-service.md)

## Phase

| # | Phase | Repo | Phụ thuộc | Trạng thái |
|---|---|---|---|---|
| 1 | [Thử store: MinIO và R2](phase-01-object-store-spike.md) | - | - | completed |
| 2 | [Khung service, database, bucket](phase-02-service-scaffold-and-infra.md) | file, infra | 1 | completed |
| 3 | [Store hai bucket và API assets](phase-03-object-storage-and-assets.md) | file | 2 | completed |
| 4 | [File private: quyền, luồng, job dọn](phase-04-private-files.md) | file | 3 | completed |
| 5 | [Kong, Swagger, workspace](phase-05-gateway-and-workspace.md) | infra, workspace | 4 | completed |
| 6 | [Chuyển dữ liệu và đổi route](phase-06-data-migration-and-cutover.md) | file, infra | 5 | completed |
| 7 | [Dọn code và dữ liệu cũ](phase-07-remove-legacy.md) | backend, infra | 6, chủ repo xác nhận | code, bảng xong; chờ file mồ côi và khoá R2 |

Phase 1 làm được ngay, không cần chờ hai plan phụ thuộc.

## Quy tắc

- Không tạo Postgres mới: database `mfe_file` nằm trên Postgres hiện có.
- `pg_dump` trước phase 6 và phase 7, kiểm tra file dump đọc được.
- Không xoá object, bảng hay database khi chủ repo chưa xác nhận.
- URL, body, response và mã lỗi mà admin, formengine đang dùng không đổi.
- Commit, push khi chủ repo yêu cầu.

## Quyết định chính

- Chỉ chủ file lấy được file private; ADMIN không có ngoại lệ.
- `mfe-assets` giữ public, `mfe-private` mới cho staging và file private.
- `/api/file/v1/*` là URL mới; `/api/v1/me/files*`, `/api/v1/assets*` chạy song song.

## Rủi ro

| Rủi ro | Xử lý |
|---|---|
| R2 khác MinIO ở copy theo etag, `response-content-disposition` | Phase 1, trước khi viết code |
| Ghi vào bảng cũ trong lúc chuyển hoặc qua slug backend | Kong chặn ghi và chặn slug cũ ở phase 6 |
| `id` thay đổi làm form mất file | Chép nguyên `id`, đối chiếu trước khi đổi route |
| File `private/` cũ trên R2 vẫn lộ sau cutover | Chỉ hết ở phase 7; không để phase này treo lâu |
| Backend ngừng thì Kong không lấy được danh tính user mới | Chấp nhận; Kong có cache ngắn |

## Cần chủ repo

- ~~Tạo repo GitHub `mfe-file`~~: xong 2026-12-25 (private, `main`), đã clone vào workspace.
- Bucket R2 `mfe-private`: chủ repo đã tạo 2026-12-25. **CORS chưa có** (preflight 403 ngày 2026-12-25), nên upload file private từ trình duyệt lên R2 sẽ hỏng. Cần đặt CORS và xác nhận không gắn domain, tắt `r2.dev`. CORS (PUT, GET từ origin của app; header `Content-Type`, `Cache-Control`), quyền cho key trên cả hai bucket.
- Cho biết môi trường nào ngoài local đang có dữ liệu file.

## Kế tiếp

Plan chuyển `sdk` và frontend sang `/api/{slug}/v{n}`, rồi xoá `/api/v1/*`.
