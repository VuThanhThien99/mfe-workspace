# Phase 5: Kong, Swagger, workspace

Trạng thái: completed. Phụ thuộc phase 4. Phase này chỉ mở `/api/file/*`; URL cũ vẫn vào backend.

## `mfe-infra`

`kong/kong.yml.template`, theo mẫu slug của [phase 2 plan slug](../261225-0053-service-slug-swagger-sso/phase-02-kong-service-slug.md):

```yaml
  # Slug: /api/file/* → /api/* on mfe-file
  - name: file-slug
    url: "__FILE_URL__"
    plugins:
      - name: request-transformer
        config: { replace: { uri: "/api$(uri_captures[1])" } }
      - name: identity-headers     # gateway_token: __FILE_GATEWAY_TOKEN__
    routes:
      - name: file-docs
        paths: ["~/api/file(/docs(?:-json|-yaml|/.*)?)$"]
      - name: file-protected       # jwt + rate limit như backend-protected
        paths: ["~/api/file(/.*)$"]
```

- `render-kong-config.sh`, compose (mesh và hybrid): `FILE_URL`, `FILE_GATEWAY_TOKEN`. Hybrid trỏ cổng host 3001.
- Bảng slug trong `docs/add-a-service.md`: thêm `file` → `mfe-file`.
- `make up` kiểm hai `.env` có token khớp nhau, không in giá trị.

## Workspace

- `bootstrap.sh`, `Makefile` (`up` sau backend, `down`, `ps`, `check-repos`, `dev`), `README.md`, `code-workspace`, `docs/README.md`.

## Docs `mfe-file`

`README.md`, `docs/api.md`, `docs/security.md` (quyền, hai bucket, staging), `docs/deployment.md` (bucket R2, CORS, quyền key tối thiểu).

## Todo

- [x] Kong  - [x] Workspace  - [x] Docs  - [x] Kiểm bảng dưới

## Xong khi (qua `:8080`)

| Request | Kết quả |
|---|---|
| `/api/file/docs`, `/api/file/docs-json` | 200; server là `…/api/file` |
| `/api/file/v1/me/files` không token | 401 |
| như trên, tự gửi `X-User-Id`, `X-User-Scopes: ADMIN` | 401 |
| như trên, token thật | 200 |
| `/api/file/v1/assets` với DASHBOARD | 403 |
| `/api/file/health`, `/api/file/../v1/…`, dạng `%2e%2e` | 401 hoặc 404, không vượt quyền |
| `/api/v1/me/files` | vẫn do backend trả |

Upload, confirm, lấy URL, tải, xoá từ Swagger và trình duyệt chạy được với MinIO.

## Quay lui

Bỏ service `file-slug` khỏi Kong, `make kong-reload`.
