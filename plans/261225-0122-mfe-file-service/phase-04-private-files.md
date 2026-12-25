# Phase 4: file private

Trạng thái: completed. Phụ thuộc phase 3. Phần quan trọng nhất về bảo mật.

## File tạo (`mfe-file/src/api/user-files`)

| File | Việc |
|---|---|
| `file-access.ts` | Hàm thuần: ai được confirm, đọc, xoá, theo chủ file và trạng thái |
| `file-signature.ts` | Hàm thuần: so byte đầu của PNG, JPEG, WebP, GIF, WOFF2, PDF |
| `content-disposition.ts` | Hàm thuần: làm sạch tên, `filename` ASCII và `filename*` UTF-8, chọn inline hay attachment |
| `user-file-upload.service.ts` | Presign, confirm |
| `user-files.service.ts` | List, URL, xoá |
| `file-cleanup.job.ts` | Job dọn |
| `user-files.controller.ts`, `dto/`, `entities/`, `user-file-key.ts` | Chuyển từ backend |

## Quyền

Mọi route: `@RequireAnyScopes(ADMIN, DASHBOARD)`. Sau đó:

| Thao tác | Chủ file | Trạng thái | Sai |
|---|---|---|---|
| Confirm | bắt buộc | `pending`, `active` | 404 E014 |
| URL, xoá | bắt buộc | `active` | 404 E014 |

Câu truy vấn luôn có `user_id`: không tải dòng của người khác rồi mới so. 404 giống hệt nhau cho mọi lý do.

## Presign

Kiểm tên (E010), loại (E008), kích thước (E009) như cũ. Tạo dòng `pending`, ký PUT `staging/{id}` ở bucket private, `Cache-Control: private, no-store`, 15 phút. Kiểm store sẵn sàng trước khi tạo dòng. Response giữ `key`, `path`, `maxBytes`, `expiresAt`, `upload`.

## Confirm

```
trong transaction:
  row = SELECT … WHERE key = :key AND user_id = :user FOR UPDATE
  không có, hoặc deleted            → 404
  active                            → trả metadata
  quá FILE_PENDING_TTL_HOURS        → 409 expired
  body khác row (size, contentType) → 422
  h = head(staging)                 ; null → 409 not_uploaded
  h.size, h.contentType khác row    → reject
  sai chữ ký (readHead theo h.etag) → reject
  copy staging → row.key, ifMatch h.etag ; SourceChangedError → 409 changed
  UPDATE status = active, etag
sau commit: xoá staging, lỗi thì bỏ qua (job lo)

reject: đánh dấu deleted, COMMIT, xoá staging, rồi mới trả 422
```

- `reject` không được ném lỗi bên trong transaction: rollback sẽ làm mất trạng thái `deleted`.
- Copy xong mà commit lỗi: dòng vẫn `pending`, confirm lại được, job dọn nếu bỏ dở.
- Mỗi lần gọi S3 có giới hạn thời gian nên khoá không giữ vô hạn. `lock_timeout` 15 giây, quá thì 503.
- Tên hiển thị lấy từ dòng `pending`; `filename` trong body vẫn nhận nhưng không dùng.

Mã lỗi mới không trùng backend (đã dùng tới E018): E020 `not_uploaded`, E021 `expired`, E022 `changed`, E023 `content_mismatch`; dịch đủ ba ngôn ngữ.

## URL, list, xoá

- `GET :id/url?disposition=`: 5 phút. Mặc định `inline` cho ảnh và PDF, còn lại `attachment`. Giá trị lạ 400; `inline` với loại không xem được 415.
- List: chỉ `active`, giữ dạng cursor cũ.
- Xoá: `UPDATE … SET status='deleted' WHERE id AND user_id AND status='active'`, 0 dòng → 404. Trả 204, rồi xoá object và ghi `purged_at`; lỗi để job.

## Job dọn

Chạy mỗi 15 phút bằng timer của Nest, theo lô 100, `pg_try_advisory_lock` trên một kết nối riêng và mở khoá trong `finally`.

1. `pending` quá hạn → `deleted` (`FOR UPDATE SKIP LOCKED`, không đụng dòng đang confirm).
2. `deleted`, `purged_at IS NULL` → xoá key chính thức, ghi `purged_at`.
3. Liệt kê `staging/`, xoá object có `lastModified` quá 24 giờ. Không dựa vào dòng: URL upload còn hạn có thể ghi lại staging sau khi confirm.

Một object lỗi không làm dừng cả lô. Log số lượng, không log signed URL hay tên file.

## Test

- **Ma trận quyền:** chủ file, user khác, ADMIN khác × 3 trạng thái × confirm, URL, xoá.
- **Unit:** chữ ký đúng, sai, file ngắn hơn chữ ký; tên có dấu, xuống dòng, dấu nháy, `../`.
- **Tích hợp:** sai kích thước; HTML khai là PNG; confirm khi chưa PUT; hai confirm song song; PUT lại sau confirm rồi tải về vẫn là nội dung cũ; ghi đè staging giữa lúc kiểm và copy; 422 xong dòng thật sự là `deleted`; store lỗi lúc xoá rồi job xoá được; job không đụng `active` hay dòng đang khoá; staging mồ côi được dọn.
- **Hợp đồng:** so response presign, confirm, list, URL với kiểu trong `mfe-remote-admin/src/lib/api/userFiles.ts` và `mfe-remote-formengine/src/api/userFiles.ts`.

## Todo

- [x] Hàm thuần và unit  - [x] Presign, confirm  - [x] URL, list, xoá  - [x] Job  - [x] Tích hợp  - [x] Code review

## Xong khi

Toàn bộ test qua. Không đường nào ký URL mà không qua truy vấn có `user_id` và `status`.

## Giới hạn đã biết

Client có thể PUT file lớn hơn khai báo vào staging trong 15 phút: confirm từ chối, job xoá sau 24 giờ. Chưa có quota theo user.

## Sau code review (7/10, đã sửa)

- Nghiêm trọng: `?lang[x]=b` làm sập tiến trình, cả khi chưa đăng nhập qua `/api/file/docs`. Bỏ `QueryResolver`, filter không còn ném lỗi.
- Store treo không còn chiếm hết kết nối database: probe trước transaction, chờ khoá tối đa 3 giây, chờ kết nối tối đa 5 giây.
- URL upload ký cả `Content-Type` và `Content-Length`; MinIO và R2 đều trả 403 khi sai.
- Lỗi body-parser trả 413, 415 thay vì 500. `Content-Disposition` hết lỗi dấu ngoặc full-width. User id lạ trả 401.
- Khác thiết kế ở trên: `purged_at` chỉ do job ghi, sớm nhất 5 phút sau khi xoá.
