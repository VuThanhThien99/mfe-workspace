# Phase 7: dọn code và dữ liệu cũ

Trạng thái: pending. **Chỉ bắt đầu khi chủ repo xác nhận.** Sau phase này không quay lui bằng Kong được nữa.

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

- [ ] Xác nhận của chủ repo  - [ ] Verify, backup  - [ ] Xoá object  - [ ] Gọn backend  - [ ] Docs  - [ ] Thu hồi khoá

## Xong khi

- GET ẩn danh vào URL `private/` cũ, qua endpoint và domain public: bị từ chối hoặc 404.
- `git grep -iE "aws-sdk|ASSETS_S3|user_file" -- src` ở backend chỉ còn trong migration.
- Unit, e2e backend và toàn bộ Playwright qua.

## Quay lui

Code: hoàn tác commit. Dữ liệu: khôi phục bảng từ dump, chép object ngược từ `mfe-private`.
