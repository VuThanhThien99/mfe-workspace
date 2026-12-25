# Phase 1: thử store trên MinIO và R2

Trạng thái: completed ([kết quả](reports/object-store-spike.md)). Mục đích: xác nhận 6 điều thiết kế dựa vào, trước khi viết service. Code thử bỏ đi, chỉ giữ kết quả.

## Chuẩn bị

- MinIO: `make assets-local-up` (cần `MINIO_LICENSE`). R2: dùng `mfe-private` (đã tạo 2026-12-25, chưa có dữ liệu thật), chỉ ghi dưới prefix `spike/` và xoá đúng prefix đó khi xong. Không ghi vào `mfe-assets`.
- Dùng đúng `S3Client` như `mfe-backend/src/libs/aws/s3-storage.provider.ts` (`requestChecksumCalculation: WHEN_REQUIRED`, `forcePathStyle` theo store).
- Khoá đọc từ env, không in ra và không ghi vào repo.

## Cần thử

| # | Phép thử | Đạt khi | Nếu không đạt |
|---|---|---|---|
| 1 | `CopyObject` giữa hai key, `CopySourceIfMatch` đúng rồi sai etag | Đúng: copy được. Sai: 412 | Tải về rồi `PutObject` từ service (tối đa 5 MB), so etag khi tải bằng `IfMatch` |
| 2 | Copy với `MetadataDirective: REPLACE`, đổi `Cache-Control`, giữ `Content-Type` | `HEAD` thấy giá trị mới | Như trên |
| 3 | `GetObject` với `Range: bytes=0-15` và `IfMatch` | 206, đúng 16 byte | Đọc stream rồi ngắt |
| 4 | Signed GET có `ResponseContentDisposition`, tên tiếng Việt (`filename*=UTF-8''…`) | Trình duyệt lưu đúng tên | Đặt `Content-Disposition` lúc copy |
| 5 | Signed PUT hai lần cùng URL | Lần hai ghi đè được: đúng lý do cần staging | - |
| 6 | GET ẩn danh vào bucket private, qua endpoint và qua domain public | Bị từ chối | Dừng, xem lại cấu hình bucket |

Chọn luôn image MinIO cho CI: AIStor cần license, nên thử một bản MinIO cộng đồng ghim tag. Không có bản dùng được thì test tích hợp chỉ chạy local, bật bằng biến env như hiện nay.

## Todo

- [x] MinIO  - [x] R2 (hoặc ghi rõ chưa thử)  - [x] Image cho CI  - [x] Ghi kết quả vào `reports/object-store-spike.md` của plan

## Xong khi

Mỗi dòng có kết quả thật hoặc phương án thay thế đã chọn. Chưa có R2 để thử thì ghi rõ: không triển khai lên R2 trước khi thử.
