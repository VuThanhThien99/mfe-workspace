# Phase 7: dọn code và dữ liệu cũ

Trạng thái: in-progress (chủ repo đồng ý 2026-12-25). Sau phase này không quay lui bằng Kong được nữa.

Trên R2, file private cũ còn đọc được qua domain public cho tới khi xong bước 2.

## Bước

1. `import-user-files.ts --verify` lần cuối; `pg_dump` mới. Mọi dòng trong bảng cũ phải có ở đích (kể cả đã `deleted`), nếu thiếu thì dừng.
2. Liệt kê object `private/` trong `mfe-assets`, đối chiếu, đưa số lượng và dung lượng cho chủ repo xác nhận, rồi xoá. Object không có trong bảng cũ là file mồ côi: báo riêng. Xoá cache CDN của `private/*`.
3. `mfe-backend`:
   - Xoá `src/api/assets`, `src/api/user-files`, `src/libs/aws`, `config/assets*`, `test/assets.e2e-spec.ts`; bỏ khỏi `api.module.ts`, `config.type.ts`, `modules-set.ts`; bỏ E008–E014 và khoá i18n nếu không còn dùng.
   - Bỏ ba gói `@aws-sdk/*`, biến `ASSETS_*` ở compose và `.env.example`.
   - Migration mới xoá bảng `user_file`; `down` tạo lại cấu trúc, không có dữ liệu. Không sửa migration cũ.
   - Giữ mã quyền `admin.files.*`: UI còn dùng.
4. `mfe-infra`: giữ route chặn `/api/auth/v1/me/files*`, `/api/auth/v1/assets*` cho tới khi backend mới đã chạy, rồi bỏ (backend tự trả 404).
5. Docs: `mfe-backend/docs` (api, architecture, security), `mfe-infra/docs` (codebase-summary, deployment-guide, code-standards), `mfe-remote-formengine/README.md`.
6. Khoá S3 của backend: chủ repo thu hồi, `mfe-file` dùng khoá riêng.

## Todo

- [x] Xác nhận của chủ repo  - [x] Verify, backup  - [ ] Xoá object  - [x] Gọn backend  - [x] Docs  - [ ] Thu hồi khoá

## Xong khi

- GET ẩn danh vào URL `private/` cũ, qua endpoint và domain public: bị từ chối hoặc 404.
- `git grep -iE "aws-sdk|ASSETS_S3|user_file" -- src` ở backend chỉ còn trong migration.
- Unit, e2e backend và toàn bộ Playwright qua.

## Quay lui

Code: hoàn tác commit. Dữ liệu: khôi phục bảng từ dump, chép object ngược từ `mfe-private`.

## Kết quả (2026-12-25)

- Verify `problems: []`; backup `mfe_backend-before-phase7-261225.dump`, `mfe_file-before-phase7-261225.dump` trong `~/mfe-backups`.
- Đã xoá trên R2 `mfe-assets`: `cover.png` (2.353.928 byte, ETag trùng bản ở `mfe-private`). URL công khai cũ trả 404.
- **Chưa xoá:** 4 file `private/` mồ côi (142.427 byte, tháng 10/2026) của user `17ce8d4b…` và `ab552c00…`. Không có trong bảng cũ, hai user không có trong database local. Vẫn mở được công khai.
- Backend: xoá module, cấu hình, ba gói `@aws-sdk/*`, bảng `user_file`. Migration dừng nếu bảng còn dòng, vì môi trường khác có thể chưa import. Unit 316, e2e 61.
- Đã bỏ route chặn tạm `slug-files-moved` ở Kong, bảng `user_file_import`.
- **Chưa thu hồi khoá R2:** `mfe-file` đang dùng chung khoá với backend. Chủ repo tạo khoá mới cho `mfe-file` trước, rồi mới thu hồi khoá cũ.
- Sau khi dọn: Playwright 26 test khác nhau đạt trên frontend build từ `sdk` 0.6.0, `ui` 0.7.0 đã publish.
