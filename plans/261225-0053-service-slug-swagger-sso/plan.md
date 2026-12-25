---
title: Slug theo service, Swagger qua Kong, Keycloak ở /sso
description: Backend có vùng URL /api/auth với Swagger dán token Keycloak; Keycloak dời sang /sso.
status: completed
priority: P1
branch: feat/keycloak-auth
tags: [feature, infra, api, auth]
created: 2026-12-25
repos: [mfe-gateway, mfe-backend]
---

# Slug + Swagger + `/sso`

Spec: [brainstorm-261225-0053-service-slug-swagger-sso.md](../reports/brainstorm-261225-0053-service-slug-swagger-sso.md)

## Phase

| # | Phase | Repo | Phụ thuộc | Trạng thái |
|---|---|---|---|---|
| 1 | [Dời Keycloak sang `/sso`](phase-01-move-keycloak-to-sso.md) | gateway, backend | - | completed |
| 2 | [Slug `/api/auth` qua Kong](phase-02-kong-service-slug.md) | gateway | 1 | completed |
| 3 | [Swagger trỏ gateway](phase-03-swagger-through-gateway.md) | backend | 2 | completed |
| 4 | [E2E và docs](phase-04-e2e-and-docs.md) | gateway, backend, workspace | 3 | completed |

## Quy tắc

- Làm trên `feat/keycloak-auth`, trước cutover của [plan Keycloak](../261223-2225-keycloak-kong-auth/plan.md): issuer chỉ đổi một lần.
- Không xoá volume, không `keycloak-reset`: user và mật khẩu giữ nguyên.
- `/api/v1/*` chạy song song; frontend chưa đổi. Chuyển frontend và xoá URL cũ là plan riêng, sau khi tách `mfe-file`.
- Commit khi chủ repo yêu cầu. Không push.

## Đã kiểm chứng (2026-12-25, container Kong 3.9.5 tạm, backend thật)

- Route regex có capture + `request-transformer` `replace.uri: "/api$(uri_captures[1])"` viết lại đúng; query string còn nguyên.
- Swagger tải đủ file tĩnh khi docs nằm sau slug (đường dẫn tương đối `./docs/…`).
- `../`, `%2e%2e`, `..%2f` từ route public: 401 hoặc 404, không tới API cần đăng nhập hay `/internal`.
- Các phép thử trên chạy với slug `/auth` ở gốc, trước khi đổi quy ước. Chưa thử: slug `/api/auth` cạnh route `/api` cũ; chạy cùng `identity-headers`. Kiểm ở phase 2.

## Rủi ro

| Rủi ro | Xử lý |
|---|---|
| Lệch issuer giữa Keycloak, Kong, backend: mọi API cần đăng nhập trả 401 | Phase 1 đổi cùng lúc, kiểm bằng discovery document |
| Mọi phiên hiện tại mất hiệu lực | Chấp nhận; đăng nhập lại |
| Docs công khai khi bật tunnel | Đã chấp nhận trong spec |
