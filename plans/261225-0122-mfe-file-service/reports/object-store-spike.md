# Kết quả thử store (2026-12-25)

R2: `mfe-private` thật, khoá chép từ backend. MinIO: AIStor `RELEASE.2026-09-19T17-05-25Z`, container tạm. Object thử đã xoá hết.

| # | Phép thử | R2 | MinIO |
|---|---|---|---|
| 1 | Copy đúng etag / sai etag | được / 412, không tạo object đích | như R2 |
| 2 | Copy đổi `Cache-Control`, giữ loại | đạt | đạt |
| 3 | Đọc 16 byte với `IfMatch` đúng / sai | 206 / 412 | 206 / 412 |
| 4 | Signed GET, tên tiếng Việt | header đúng | header đúng |
| 5 | PUT lần hai cùng URL | ghi đè được: cần staging | như R2 |
| 6 | GET ẩn danh bucket private | 400 ở endpoint; key không có trên `assets.nhanhungyen.com` (404) | 403 |
| 7 | CORS cho PUT | **403, chưa cấu hình** | được, mọi origin |
| 8 | Copy từ `mfe-assets` sang `mfe-private` | được | được |
| 9 | File `private/` cũ, đọc ẩn danh qua domain public | **200: đang lộ** | 403 |

## Kết luận

- Thiết kế giữ nguyên, không cần phương án thay thế.
- Dòng 9: lỗ hổng trên R2 là có thật, đóng ở phase 7.
- Dòng 7: phải đặt CORS cho `mfe-private` trước khi trình duyệt upload lên R2.
- Chưa kiểm tra được: `r2.dev` và custom domain của `mfe-private` (chỉ xem được trên Cloudflare).
- CI: image MinIO cộng đồng (Docker Hub, quay.io) không tải được; AIStor cần license. Test tích hợp với store chạy local, bật bằng `ASSETS_E2E=1`.
