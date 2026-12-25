# Phase 3: store hai bucket và API assets

Trạng thái: completed. Phụ thuộc phase 2.

## File tạo (`mfe-file/src`)

- `storage/object-storage.ts`: nơi duy nhất gọi S3. Chuyển từ `s3-storage.provider.ts`, giữ kiểm tra sẵn sàng có cache 30 giây và giới hạn thời gian mỗi lần gọi, nhưng tính riêng cho từng bucket.
- `storage/browser-endpoint.ts`: `resolveBrowserEndpoint` cùng test cũ.
- `storage/content-types.ts`: danh sách loại và đuôi file, một nguồn cho cả assets và file private. Không có SVG, HTML.
- `api/assets/*`: chuyển từ backend.

```ts
type BucketLabel = 'public' | 'private';

presignPut(bucket, key, { contentType, cacheControl, ttlSeconds })
presignGet(bucket, key, { disposition, ttlSeconds })
head(bucket, key): { size, contentType, etag } | null
readHead(bucket, key, etag, bytes)
copy({ from, to, ifMatch, contentType, cacheControl })   // lệch etag → SourceChangedError
delete(bucket, key)                                       // không có object = thành công
list(bucket, prefix, cursor, limit)
```

Hai lỗi riêng: `StorageUnavailableError` (→ 503 E011) và `SourceChangedError`. Chi tiết lỗi của store chỉ ghi log.

## Assets

- `POST assets/presign`, `GET assets`: response, status, phân trang giữ nguyên. Bucket `public`, key `public/{yyyy}/{mm}/{ulid}-{slug}.{ext}`, `Cache-Control` immutable.
- `@RequireScopes(ADMIN)`; không có `@RequirePermissions` vì ADMIN vốn bỏ qua bước đó.

## Test

- Unit: chuyển spec cũ sang.
- Tích hợp với MinIO: viết lại theo PUT. `mfe-backend/test/assets.e2e-spec.ts` còn dùng POST và `fields`, không khớp code hiện tại, đừng chép nguyên.
- Presign, PUT, đọc ẩn danh `mfe-assets/public` được; đọc ẩn danh `mfe-private` bị từ chối.
- DASHBOARD gọi assets: 403. Store tắt: 503; bật lại: tự hồi phục.

## Todo

- [x] ObjectStorage  - [x] Assets  - [x] Unit  - [x] Tích hợp

## Xong khi

Test qua; chỉ `storage/` import `@aws-sdk`.
