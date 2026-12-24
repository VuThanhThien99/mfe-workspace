# Phase 5: SDK 0.6.0 và UI 0.7.0

Ưu tiên P1 · pending · repo `mfe-shared` · spec mục 8

## File
- Sửa: `packages/sdk/src/{auth.ts,http.ts,index.ts,types.ts,auth.spec.ts}`, `packages/ui/src/auth/{index.ts,SessionGate.tsx,SessionGate.spec.tsx}`, hai `package.json`, README
- Xoá: `packages/ui/src/auth/{LoginForm.tsx,LoginForm.spec.tsx,loginSchema.ts}`

## Bước
1. Bỏ `login`, `register`, `loginWithFirebase`.
2. Thêm `setApiBaseUrl(url)` cho `http` và `authHttp`, mặc định `''`.
3. `loginUrl(next?, prompt?)` trả `/api/v1/auth/login?...` (ghép base URL).
4. `refresh()`: chỉ `401/403` mới xoá phiên; `429`, `5xx`, lỗi mạng giữ slice và ném lỗi. Sửa cả interceptor trong `http.ts` (hiện mọi lỗi refresh đều `notifySessionExpired`).
5. UI: bỏ `LoginForm`; `SessionGate` giữ `renderLogin`, thêm component mặc định có nút "Đăng nhập" sang `/login`.
6. Test: 429 không đăng xuất; 401 đăng xuất; base URL áp cho cả hai instance.

## Todo
- [x] SDK  - [x] UI (peer `sdk ^0.6.0`)  - [x] Test, build  - [ ] Publish (**hỏi chủ repo trước**)

## Xong khi
Test và build hai package xanh; thử ở app bằng `pnpm pack` trước khi publish.

## Rủi ro
Version đã publish không sửa được: thử tarball trước.
