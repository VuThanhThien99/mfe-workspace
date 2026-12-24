# Phase 6: Landing, shell, remote

Ưu tiên P1 · pending · 6 repo FE · spec mục 8

## File theo repo
| Repo | Việc |
|---|---|
| landing | `/login`, `/register` thành redirect; xoá `lib/firebase.ts`, `lib/schemas/auth.ts`, dep `firebase`, env `NEXT_PUBLIC_FIREBASE_*`, build arg trong `Dockerfile`/compose |
| shell | nâng SDK/UI; `src/auth/Gate.tsx` không coi 429/5xx là chưa đăng nhập |
| remote-admin | `SoftGate.tsx` đọc scope từ `authStore`; xoá `lib/jwt-scopes*`; form login trong `main.tsx` → nút đăng nhập |
| remote-product | `main.tsx`: bỏ `LoginForm` |
| remote-vue | xoá `auth/{LoginForm.vue,loginSchema.ts,resolveLoginError.ts}`; sửa `StandaloneRoot.vue` |
| remote-formengine | xoá `auth/LoginForm.tsx`; sửa `SessionGate.tsx` + test |

## Bước
1. Mọi repo: `package.json` và `requiredVersion` trong `vite.config.ts` lên `^0.6.0` (chạy `assert-sdk-range.mjs` nếu có).
2. Mỗi app gọi `setApiBaseUrl(env ?? '')` trước lời gọi API đầu tiên.
3. Landing `/login`: có session → `safeNext`; có `?error=` → hiện thông báo + nút thử lại (**không** tự redirect); còn lại → `location.replace(loginUrl(next))`. `/register` thêm `prompt=create`.
4. Remote standalone: đăng nhập ở `http://localhost:8080`; proxy `/api` của dev/preview đổi mặc định sang `:8080` (`.env.*`, `vite.config.ts`).

## Todo
- [x] landing  - [x] shell  - [x] admin  - [x] product  - [x] vue  - [x] formengine

Xong 6 app; build đạt. Lockfile còn cũ cho đến khi publish.

## Xong khi
Mỗi repo build + test xanh; `git grep -iE "firebase|loginWithFirebase|LoginForm"` rỗng (trừ plans/docs); chỉ một bản SDK trong shared scope khi chạy trong shell.

## Rủi ro
Cổng khác nhau dùng chung cookie, nhưng POST `/refresh` qua dev proxy gửi `Origin` khác: kiểm thử từng remote standalone.
