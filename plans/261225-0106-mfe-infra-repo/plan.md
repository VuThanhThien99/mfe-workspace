---
title: mfe-gateway thành mfe-infra, kèm khuôn cho service mới
description: Gom toàn bộ infra về một repo, giữ nguyên dữ liệu, thêm khuôn database và Kong cho service mới.
status: completed
priority: P2
branch: feat/mfe-infra
tags: [infra, refactor, database]
created: 2026-12-25
blockedBy: [261225-0053-service-slug-swagger-sso, 261223-2225-keycloak-kong-auth]
repos: [mfe-gateway, mfe-backend, workspace, docs của các repo khác]
---

# `mfe-infra`

Spec: [brainstorm-261225-0053-mfe-infra-repo.md](../reports/brainstorm-261225-0053-mfe-infra-repo.md)

## Phase

| # | Phase | Repo | Phụ thuộc | Trạng thái |
|---|---|---|---|---|
| 1 | [Chuyển Postgres, Redis, MinIO, tools](phase-01-move-data-services.md) | gateway, backend, workspace | - | completed |
| 2 | [Khuôn cho service mới](phase-02-service-template.md) | gateway | 1 | completed |
| 3 | [Xoá Helm, đổi tên repo](phase-03-remove-helm-rename-repo.md) | gateway, workspace | 2, chủ repo | completed ở local; còn đổi tên trên GitHub |
| 4 | [Tham chiếu, docs, kiểm thử](phase-04-references-docs-tests.md) | tất cả | 3 | completed |

Đổi tên để sau: phase 1 và 2 không phải chờ thao tác trên GitHub.

## Điều kiện bắt đầu

- [Plan slug + `/sso`](../261225-0053-service-slug-swagger-sso/plan.md) xong; đợt Keycloak đã merge vào `main` ở cả 9 repo. Tạo nhánh từ `main`.

## Quy tắc

- Không tạo database hay volume mới thay cho cái đang có.
- `pg_dumpall` trước phase 1, và kiểm tra file dump đọc được.
- Mọi lệnh có thể xoá volume dữ liệu phải hỏi xác nhận.
- Commit, push, đổi tên repo khi chủ repo yêu cầu.

## Đã kiểm chứng (2026-12-25, Postgres 16 tạm)

- Script tạo role và database chạy lại nhiều lần không lỗi, mật khẩu có ký tự `'` vẫn đúng.
- Sau `REVOKE CONNECT … FROM PUBLIC`: role service vào được database của nó, bị từ chối ở `mfe_backend` và `postgres`; tạo bảng và extension `uuid-ossp` được.

## Rủi ro

| Rủi ro | Xử lý |
|---|---|
| Postgres khởi động với volume trống | Volume `external`, đúng tên cũ; so số dòng trước và sau |
| Target `clean`, `reset`, `clean-volumes` của backend xoá volume của infra | Gỡ khỏi backend ngay trong phase 1 |
| `REDIS_PASSWORD` có ở `.env` backend, chưa có ở `.env` gateway | Chép sang trước khi khởi động |
| Lệch bí mật giữa hai `.env` | Kiểm tra trong `make up` của infra, không in giá trị |

## Kế tiếp

[Tách service file](../261225-0122-mfe-file-service/plan.md), dùng khuôn ở phase 2.
