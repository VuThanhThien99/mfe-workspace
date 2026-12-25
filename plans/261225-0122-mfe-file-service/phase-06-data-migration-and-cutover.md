# Phase 6: chuyển dữ liệu và đổi route

Trạng thái: completed. Phụ thuộc phase 5. Làm riêng cho từng môi trường.

## Script `mfe-file/src/scripts/import-user-files.ts`

- `IMPORT_SOURCE_DATABASE_URL` chỉ truyền lúc chạy: role `mfe_file` không đọc được `mfe_backend`. Chỉ `SELECT` ở nguồn.
- Mỗi dòng: `HEAD` object cũ trong `mfe-assets`; copy sang `mfe-private` cùng key, `Cache-Control: private, no-store`; chèn dòng `active`, **giữ `id`, `created_at`**, ghi etag.
- Chạy lại được: đã có dòng và object khớp thì bỏ qua. `id` trùng mà nội dung khác thì dừng.
- Object thiếu hoặc lệch kích thước: đưa vào báo cáo, không chèn.
- `--dry-run` mặc định; ghi thật cần `--apply`. `--verify` so số dòng, `id`, kích thước hai bên. Không có chức năng xoá.

## Bước

1. `pg_dump` `mfe_backend`, `mfe_file`; kiểm tra file dump đọc được.
2. Chạy `--dry-run`, xem báo cáo. Object thiếu: hỏi chủ repo.
3. `--apply` lần một, hệ thống vẫn chạy bình thường.
4. Kong: `request-termination` 503 cho `POST` và `DELETE` ở `/api/v1/me/files*` và `/api/auth/v1/me/files*`. Đọc vẫn được.
5. `--apply` lần hai lấy phần mới. File đã xoá ở nguồn sau lần một: script đánh dấu `deleted` ở đích.
6. `--verify`. Lệch thì mở lại ghi ở backend và dừng.
7. Kong: thêm service `file-legacy` (không viết lại URI, có `identity-headers` với token của file) cho `/api/v1/me/files*` và `/api/v1/assets*`, JWT và rate limit như cũ; bỏ chặn ghi ở bước 4.
8. Kong: chặn hẳn `/api/auth/v1/me/files*` và `/api/auth/v1/assets*` bằng 404.
9. Kiểm tra, chạy E2E.

Ai đang upload dở lúc chuyển sẽ nhận 404 khi confirm và phải upload lại.

## E2E mới (`mfe-infra/e2e/files.spec.ts`)

- Admin, tab private: upload PNG, thấy trong danh sách, mở được, xoá.
- Admin, tab published: upload, thấy ảnh.
- Formengine: field upload chọn file, tải lại được.
- Dùng token user khác lấy URL của file vừa tạo: 404, kể cả khi user đó là ADMIN.
- Tắt trace cho phần có signed URL và token.

## Todo

- [x] Script và test  - [x] Backup  - [x] Import, verify  - [x] Đổi route  - [x] E2E  - [x] Ghi số liệu trước và sau

## Xong khi

- `--verify` khớp; file cũ mở được bằng `id` cũ.
- URL cũ và slug trả cùng kết quả; log cho thấy cả hai vào `mfe-file`, không phải catch-all `/api` của backend.
- Toàn bộ E2E qua; frontend không sửa dòng nào.

## Quay lui

Gỡ `file-legacy` và route chặn, `make kong-reload`: backend phục vụ lại từ dữ liệu cũ còn nguyên. File tạo trong `mfe-file` sau cutover phải chép ngược; xoá sau cutover sẽ hiện lại. Vì vậy quyết định quay lui sớm.

## Kết quả cuối (2026-12-25)

- Unit 87, tích hợp 55 trên MinIO thật; Playwright 26 test khác nhau, trong đó 4 test mới ở `mfe-infra/e2e/files.spec.ts`.
- Trên R2 thật: upload, confirm, tải, xoá đạt; file cũ `cover.png` mở lại đúng dung lượng, URL không chữ ký trả 400.
- Chưa đạt trên R2: preflight CORS của `mfe-private` trả 403. Playwright về file chạy trên MinIO.
