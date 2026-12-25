# Phase 4: tham chiếu, docs, kiểm thử

Trạng thái: completed. Phụ thuộc phase 3.

## Tham chiếu tên cũ

- Code, cấu hình: `mfe-backend` (`.env.example`, `docker-compose.yml`, `auth.config.ts`), `mfe-shell` (`Makefile`, `.env.example`, `docker-compose.yml`).
- Docs (khoảng 47 file `.md`): README, CLAUDE.md, `.claude/rules/` của các repo.
- Chỉ thay khi nói về **repo**. Tên container `mfe-gateway` và từ "gateway" chỉ nginx/Kong giữ nguyên, nên không thay hàng loạt mà không đọc.
- Không sửa `plans/` cũ: đó là lịch sử.

## Docs nội dung

- `mfe-infra`: README, `system-architecture`, `local-development-guide`, `codebase-summary`, `deployment-guide`.
- `mfe-backend`: README, `development`, `deployment`: cần infra chạy trước, biến môi trường đã chuyển.
- Workspace README: thứ tự chạy, nơi đặt `MINIO_LICENSE`.

## Kiểm thử

- [x] `make down`, `make up`; `make dev`.
- [x] Clone mới với volume trống. Dùng máy khác hoặc bộ tên volume, network, cổng riêng: không chạm dữ liệu thật.
- [x] Backend: lint, type-check, unit, `test:e2e` (database test).
- [x] Toàn bộ Playwright.
- [x] Số dòng dữ liệu khớp với phase 1.
- [x] `git grep mfe-gateway` chỉ còn tên container và `plans/`.

## Xong khi

Toàn bộ mục trên đạt; cập nhật trạng thái plan.

## Kết quả (2026-12-25)

- `down → dev → down → up`: infra và backend healthy. `make up` dừng ở image frontend: `package.json` đòi `sdk ^0.6.0`, `ui ^0.7.0` chưa publish (việc của plan Keycloak). Frontend chạy bằng image dựng sẵn.
- Volume trống (tên, cổng riêng): lên được từ mặc định, tạo đủ 3 database; `down -v` không xoá volume dữ liệu.
- Backend: lint, type-check, 367 unit, 61 e2e (6 bỏ qua). Playwright: 22 test khác nhau qua.
- Dữ liệu không mất; `user` tăng vì e2e tạo user.
- Chưa làm: đổi tên `mfe-gateway` → `mfe-infra` trên GitHub.
