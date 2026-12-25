# Spec 3: tách service file thành `mfe-file`

Ngày: 2026-12-25. Làm sau [spec 1: slug](brainstorm-261225-0053-service-slug-swagger-sso.md) và [spec 2: mfe-infra](brainstorm-261225-0053-mfe-infra-repo.md). Tham khảo quyền lấy file của `stantt-file-api`.

## Vấn đề

- File nằm trong `mfe-backend`, cùng database và vòng đời với auth, form, mfe-config.
- Confirm tin `size`, `contentType` client gửi; không kiểm file có trên store.
- Upload không confirm để lại object mồ côi. Xoá khi store lỗi: dòng dữ liệu mất, object còn.
- Public và private chung bucket `mfe-assets`. R2 không phân quyền theo thư mục: bucket gắn custom domain thì ai biết key đều đọc được `private/`, không cần signed URL.

User story:
- User upload, xem, tải, xoá file của mình; không ai khác lấy được, kể cả ADMIN.
- ADMIN upload và liệt kê asset public như hiện nay.
- Dev mở `/api/file/docs`, dán token, gọi thử API.

## Quyết định

| Điểm | Chọn | Loại bỏ |
|---|---|---|
| Quyền file private | Chỉ chủ file | Người duyệt mở qua hồ sơ (attach, API nội bộ); kho dùng chung theo scope |
| Bucket | Hai bucket, như stantt | Một bucket + rule Cloudflare; giữ nguyên |
| Slug | `/api/file/v1/*` | `/file/*` ở gốc domain |
| URL cũ | Chạy song song, chuyển dần rồi xoá ở plan riêng | Chuyển một lần; giữ vĩnh viễn |
| Kiểm tra upload | Staging, kiểm tra, copy sang key chính thức | Kiểm tại chỗ: URL upload còn hạn nên ghi đè được file đã kiểm |
| Assets | Giữ cách chạy: ADMIN PUT thẳng vào bucket public | Thêm confirm: phải sửa `mfe-remote-admin` |

Lấy từ stantt: `pending → active → deleted`, staging, kiểm chữ ký nội dung, job dọn, 404 không nêu lý do, `disposition`, hai bucket. Không lấy: `/internal`, attach, reference, kho theo địa bàn, audit Kafka, upload theo lô.

## Kiến trúc

Repo mới `mfe-file`, NestJS, cùng phiên bản và quy ước với `mfe-backend`. Prefix nội bộ vẫn là `/api` nên Kong dùng chung phép viết lại của spec 1.

| Trình duyệt gọi | Kong chuyển tới | JWT |
|---|---|---|
| `/api/file/docs`, `/docs-json`, `/docs/*` | `mfe-file` `/api/docs…` | không |
| `/api/file/*` còn lại | `mfe-file` `/api/…` | có |
| `/api/v1/me/files*`, `/api/v1/assets*` (cũ) | `mfe-file`, giữ URI | có |
| `/api/auth/*`, `/api/v1/*` còn lại | `mfe-backend` | theo spec 1 |

Từ lúc đổi route, Kong chặn `/api/auth/v1/me/files*` và `/api/auth/v1/assets*` (404): nếu không, slug của backend vẫn ghi vào bảng cũ.

| Thành phần | Việc | Không biết về |
|---|---|---|
| `UserFilesController`, `AssetsController` | HTTP, DTO, scope | store, SQL |
| `UserFilesService` | Luồng presign, confirm, url, delete | HTTP |
| `file-access` (hàm thuần) | Ai được làm gì với file ở trạng thái nào | mọi thứ khác |
| `file-signature` (hàm thuần) | So vài byte đầu với loại khai báo | store |
| `ObjectStorage` | Nơi duy nhất gọi S3, nhận nhãn `public` hoặc `private` | quyền |
| `CleanupJob` | Dọn pending quá hạn, xoá object của file đã xoá | HTTP |

Xác thực theo khuôn spec 2: kiểm `X-Gateway-Token` riêng của service, lấy user từ `X-User-Id`, `X-User-Scopes`. Kong vẫn lấy danh tính từ backend, nên backend ngừng thì API file cần đăng nhập cũng có thể ngừng theo.

## Dữ liệu

Database `mfe_file`, role riêng, trên cùng Postgres hiện có. Bảng `user_file` giữ mọi cột cũ, thêm:

| Cột | Ý nghĩa |
|---|---|
| `status` | `pending`, `active`, `deleted` |
| `etag` | etag của object chính thức |
| `deleted_at`, `purged_at` | thời điểm xoá; thời điểm object đã bị xoá khỏi store |

Index: `key` duy nhất; `(user_id, created_at, id)` cho `active`; `status` cho job dọn.

| Bucket | Chứa | Đọc |
|---|---|---|
| `mfe-assets` (đang có) | `public/…` | Ẩn danh; URL asset đã lưu không đổi |
| `mfe-private` (mới) | `staging/{id}`, `private/{userId}/{yyyy}/{mm}/…` | Chỉ signed URL; không domain, không đọc ẩn danh |

Service không khởi động nếu hai tên bucket trùng nhau. Bucket không truy cập được thì vẫn khởi động, API liên quan trả 503.

## Quyền

| Thao tác | Điều kiện | Không đạt |
|---|---|---|
| Presign, list của mình | Scope `ADMIN` hoặc `DASHBOARD` | 403 |
| Confirm | Như trên, là chủ file | 404 |
| Lấy URL | Như trên, là chủ file, `active` | 404 |
| Xoá | Như trên, là chủ file, `active` | 404 |
| Assets | Scope `ADMIN` | 403 |

- ADMIN không có ngoại lệ với file private của người khác.
- Bỏ `admin.files.publish`, `admin.files.read` ở API: `ADMIN` vốn bỏ qua kiểm tra permission nên kết quả không đổi. Hai mã này ở UI giữ nguyên.

## Luồng file private

1. **Presign:** kiểm tên, loại, kích thước khai báo; tạo dòng `pending`; ký PUT vào `staging/{id}`. Response giữ dạng cũ: `key`, `path` là key chính thức, `upload` là URL và header phải gửi. URL upload sống 15 phút.
2. **Confirm:** body như cũ, tìm dòng theo `key` và chủ file, khoá dòng (`FOR UPDATE`) tới khi xong.
   - Đã `active`: trả metadata, không làm lại.
   - `HEAD` staging: kích thước và loại phải khớp dòng `pending` và body.
   - Đọc các byte đầu, so chữ ký của PNG, JPEG, WebP, GIF, WOFF2, PDF.
   - Copy sang key chính thức với điều kiện etag chưa đổi từ lúc kiểm; đặt lại `Cache-Control: private, no-store`.
   - Chuyển `pending → active`; xoá staging, lỗi thì để job.
   - Hai confirm song song: bên sau chờ khoá, thấy `active` và trả cùng metadata.
3. **Lấy URL:** link GET sống 5 phút, `Content-Disposition` có tên file gốc đã làm sạch. Ảnh và PDF mặc định `inline`, loại khác `attachment`; `?disposition=attachment` luôn được. `inline` cho loại không xem được: 415. Giá trị khác: 400.
4. **List:** chỉ `active`, phân trang như cũ.
5. **Xoá:** chuyển `deleted` trước, trả 204, rồi xoá object. Store lỗi thì job xoá lại.

**Job dọn** chạy định kỳ trong service, khoá advisory của Postgres để chỉ một bản chạy:
- `pending` quá 24 giờ: chuyển `deleted`.
- Object trong `staging/` cũ hơn 24 giờ: xoá, không cần dòng tương ứng, vì URL upload còn hạn vẫn ghi lại được sau confirm.
- `deleted` chưa có `purged_at`: xoá object, ghi `purged_at`.

Loại file và giới hạn 5 MB giữ như hiện tại.

## Lỗi

Giữ khuôn lỗi và các mã E008–E011, E014 đang được frontend đọc. E012 (key của người khác) thay bằng 404 E014. E013 không còn dùng vì confirm lặp lại được.

| Trường hợp | Trả về |
|---|---|
| Không phải chủ file, không tồn tại, sai trạng thái | 404 |
| Confirm khi chưa upload, hoặc quá 24 giờ | 409 |
| File thật không khớp khai báo | 422; xoá staging, dòng chuyển `deleted` |
| Staging bị ghi đè giữa lúc kiểm và copy | 409; client confirm lại |
| Store không sẵn sàng | 503 |

Signed URL đã cấp vẫn dùng được tới khi hết hạn; sau khi xoá, link chết khi object bị xoá.

## Chuyển dữ liệu

1. `pg_dump` database `mfe_backend`.
2. Tạo `mfe-private`; triển khai `mfe-file`, chưa có route.
3. Tạm chặn ghi vào `me/files`. Script chép `user_file` sang `mfe_file`, **giữ nguyên `id`** (form lưu `id`), trạng thái `active`; copy object sang `mfe-private`. Chạy lại nhiều lần được.
4. Đối chiếu số dòng, số object, kích thước. Lệch thì dừng. Dòng có object bị thiếu được liệt kê để chủ repo quyết định.
5. Đổi route Kong, kiểm tra, mở ghi.
6. Khi chủ repo xác nhận: xoá object `private/` trong `mfe-assets`, code file ở backend, bảng `user_file` cũ. Với R2, lỗ hổng chỉ đóng sau bước này; xoá thêm cache CDN nếu có.

Quay lui trước bước 6: trỏ route về backend. File upload vào `mfe-file` trong lúc đó phải chép ngược.

Ngày 2026-12-25, database local có 1 file và 0 submission. Môi trường khác chưa kiểm tra.

## Thay đổi theo repo

- **`mfe-file`:** toàn bộ service, migration, Dockerfile, compose, Makefile, CI, docs, script chuyển dữ liệu.
- **`mfe-infra`:** khai báo database, token, route Kong; tạo `mfe-private` cùng `mfe-assets` trong lệnh seed MinIO; thêm slug `file` vào bảng slug.
- **`mfe-backend`:** ở bước 6, xoá `api/assets`, `api/user-files`, `libs/aws`, cấu hình `ASSETS_*`; migration xoá bảng `user_file`.
- **Workspace:** thêm repo vào `bootstrap.sh`, `Makefile`, `README.md`, `code-workspace` (`.gitignore` đã có `mfe-*/`).
- **Frontend:** không đổi.

## Kiểm thử

- **Unit:** ma trận quyền (chủ file, user khác, ADMIN khác × `pending`, `active`, `deleted`); chữ ký từng loại file; `disposition`; làm sạch tên file.
- **Tích hợp, Postgres và MinIO thật:** sai kích thước, sai loại, nội dung giả loại; PUT lại sau confirm không đổi được file; confirm song song; store lỗi khi xoá rồi job xoá lại; job dọn không đụng file `active`.
- **Bucket:** GET ẩn danh vào `mfe-private` bị từ chối; vào `mfe-assets/public` vẫn được.
- **Qua Kong:** URL cũ và slug trả cùng kết quả; không token, hoặc tự gửi `X-User-Id`: 401; token của backend gọi thẳng `mfe-file`: 401.
- **E2E:** upload, xem, tải, xoá ở admin; upload, tải ở formengine (hai nơi duy nhất gọi API này); toàn bộ bộ test hiện có.

## Tiêu chí xong

- `mfe-file` chạy, test qua; URL cũ và slug đều dùng được; frontend không sửa.
- File cũ mở được bằng `id` cũ.
- Không ai ngoài chủ file lấy được URL; đọc ẩn danh file private bị từ chối ở MinIO và R2 (nếu dùng).
- Backend không còn code, bảng hay khoá truy cập store.

## Rủi ro

| Rủi ro | Xử lý |
|---|---|
| R2 xử lý khác MinIO ở copy có điều kiện etag, `response-content-disposition` | Thử trên R2 thật ở phase đầu |
| Link GET 5 phút quá ngắn với màn hình đang giữ link | Admin và formengine đều xin link rồi mở ngay; thời gian là biến cấu hình |
| Route cũ không thắng `/api` trong Kong | Kiểm bằng request, đặt `regex_priority` nếu cần |

## Ngoài phạm vi

- **Plan kế tiếp:** chuyển `sdk` và frontend sang `/api/{slug}/v{n}`, đổi callback Keycloak và cookie path, rồi xoá `/api/v1/*`.
- Người duyệt form mở file đính kèm; chặn xoá file đã nộp. Đây là hạn chế đã chấp nhận khi chọn quyền chỉ chủ file.
- Quota theo user, quét virus, ảnh thu nhỏ.

## Cần chủ repo

- Tạo repo `mfe-file` trên GitHub.
- Nếu dùng R2: tạo bucket private không gắn domain, CORS cho PUT và GET từ origin của app, quyền cho key trên cả hai bucket.
- Xác nhận trước bước 6.
