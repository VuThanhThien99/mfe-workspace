---
title: Thay auth tự viết + Firebase bằng Keycloak, thêm Kong sau nginx
status: in-progress
priority: P1
created: 2026-12-23
mode: hard
repos: [mfe-gateway, mfe-backend, mfe-shared, mfe-landing, mfe-shell, mfe-remote-admin, mfe-remote-product, mfe-remote-vue, mfe-remote-formengine]
---

# Keycloak + Kong

Spec (nguồn yêu cầu): [brainstorm-261223-2215-keycloak-kong-auth.md](../reports/brainstorm-261223-2215-keycloak-kong-auth.md)

## Phase

| # | Phase | Repo | Phụ thuộc | Trạng thái |
|---|---|---|---|---|
| 1 | [Keycloak, Kong và spike](phase-01-keycloak-kong-infra-and-spike.md) | gateway | - | done |
| 2 | [Plugin, routing, rate limit](phase-02-kong-plugin-routing-rate-limit.md) | gateway | 1 | done |
| 3 | [Backend: OIDC, liên kết user, admin](phase-03-backend-oidc-auth.md) | backend | 1 | done |
| 4 | [Backend: guard, dọn dẹp, migration](phase-04-backend-guard-cleanup-migration.md) | backend | 2, 3 | done |
| 5 | [SDK và UI](phase-05-sdk-ui-release.md) | shared | 3 | done, đã publish sdk 0.6.0 và ui 0.7.0 ngày 2026-12-25 |
| 6 | [Landing, shell, remote](phase-06-frontend-apps.md) | 6 repo FE | 5 | done |
| 7 | [E2E, docs, cutover](phase-07-e2e-docs-cutover.md) | gateway, workspace | 4, 6 | còn tunnel, cutover |

## Quy tắc chung

- Mỗi repo làm trên nhánh `feat/keycloak-auth`. **Không merge lẻ**: backend mới không chạy với frontend cũ. Merge cùng lúc ở phase 7.
- Commit, push, publish package chỉ khi chủ repo yêu cầu.
- Plugin Lua viết mới; không copy code từ repo Stantt (code công việc, không đưa sang repo cá nhân).
- Image ghim: `kong:3.9.5-ubuntu`, `quay.io/keycloak/keycloak:26.8.4`.

## Giả định (được chấp nhận khi chuyển sang plan)

- User trong DB là demo: seed lại, không import.
- Phiên idle 7 ngày, tối đa 30 ngày.
- Helm/k8s ngoài phạm vi.

## Rủi ro lớn nhất

1. Issuer/hostname của Keycloak sau nginx (localhost và tunnel): spike ở phase 1.
2. Introspect refresh token cho `/session`: chưa xác nhận trên Keycloak 26, spike ở phase 1.
3. Cutover 9 repo cùng lúc: thứ tự ở phase 7.
