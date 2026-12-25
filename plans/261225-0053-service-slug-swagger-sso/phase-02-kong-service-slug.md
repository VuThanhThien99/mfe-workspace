# Phase 2: slug `/api/auth` qua Kong

Trạng thái: completed. Phụ thuộc phase 1.

## File sửa (mfe-gateway)

- nginx: không sửa, `location /api` đã chuyển vào Kong.
- `kong/kong.yml.template`: thêm service dưới đây, trỏ cùng `__BACKEND_URL__`.

```yaml
  # Slug of this service: /api/auth/* → /api/* on the backend. Copy for a new service.
  - name: backend-slug
    url: "__BACKEND_URL__"
    plugins:
      - name: request-transformer
        config: { replace: { uri: "/api$(uri_captures[1])" } }
    routes:
      - name: slug-auth-login      # rate limit __RL_LOGIN__
        paths: ["~/api/auth(/v1/auth/(?:login|callback))$"]
      - name: slug-auth-session    # rate limit __RL_SESSION__
        paths: ["~/api/auth(/v1/auth/(?:refresh|session|logout))$"]
      - name: slug-form-submit     # POST, rate limit __RL_FORM__
        paths: ["~/api/auth(/v1/public/forms/[^/]+/submissions)$"]
      - name: slug-public
        paths: ["~/api/auth(/v1/public/.*)$", "~/api/auth(/docs(?:-json|-yaml|/.*)?)$"]
      - name: slug-protected       # jwt + rate limit __RL_API__, như backend-protected
        paths: ["~/api/auth(/.*)$"]
```

Mọi route: `strip_path: false`, `preserve_host: true`. Plugin `jwt` chép đúng cấu hình của `backend-protected`.

## Lưu ý

- Slug là regex nên phải thắng route prefix `/api` cũ; `/api/authx` không được khớp slug.
- Slug không được đặt là `v1`, `v2`, `docs`, `internal`: trùng URL cũ hoặc gây nhầm.
- Kong ưu tiên regex dài hơn: kiểm bằng request, không giả định. Nếu sai thứ tự thì đặt `regex_priority`.
- `identity-headers` đang là plugin global nên áp dụng cho cả service mới. `/internal` không lộ vì URI luôn được gắn `/api`.

## Bước

1. Sửa file, `make kong-reload`.
2. Kiểm bằng curl theo bảng dưới.

## Todo

- [x] Kong  - [x] Kiểm bảng dưới

## Xong khi (qua `:8080`)

| Request | Kết quả |
|---|---|
| `/api/auth/docs`, `/api/auth/docs-json`, `/api/auth/v1/auth/session` | 200 |
| `/api/auth/v1/auth/login?next=/app` | 302 tới `/sso/…` |
| `/api/auth/v1/users/me` không token | 401 |
| như trên, tự gửi `X-User-Id`, `X-User-Scopes: ADMIN` | 401 |
| `/api/auth/v1/users/me` với token thật | 200, đúng user |
| `/api/auth/v1/public/forms/x/submissions` POST | tới backend, có header rate limit |
| `/api/auth/internal/identity/x`, các dạng `../`, `%2e%2e` | 401 hoặc 404 |
| `/api/v1/users/me` với token thật | 200 như cũ |

## Quay lui

Bỏ service mới, `make kong-reload`.
