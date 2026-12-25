# Phase 3: xoá Helm, đổi tên repo

Trạng thái: completed. Phụ thuộc phase 2. **Bước 2 cần chủ repo đồng ý.**

## Bước

1. Xoá `helm/` và `.github/workflows/chart.yml.disabled`; gỡ nhắc Helm trong `Makefile`, `package.json`, comment nginx và compose. Ghi SHA cuối có chart vào `docs/project-roadmap.md` để làm lại sau.
2. Merge nhánh, rồi đổi tên repo GitHub `mfe-gateway` → `mfe-infra` (`gh repo rename`). GitHub tự chuyển hướng URL cũ, miễn là không tạo repo mới tên `mfe-gateway`.
3. `make down` trước khi đổi thư mục: container đang mount file theo đường dẫn cũ.
4. Đổi thư mục local thành `mfe-infra`, `git remote set-url origin`.
5. Compose `name: mfe-infra`; `package.json` `name`. Container nginx vẫn là `mfe-gateway`. Volume `kong_config` được render lại, không cần giữ.
6. Workspace: `Makefile` (`INFRA := $(ROOT)/mfe-infra`), `bootstrap.sh`, `.gitignore`, `.cursor/rules/polyrepo-push.mdc`, `mfe-workspace.code-workspace` nếu có. `bootstrap.sh`: thấy thư mục `mfe-gateway` cũ thì báo cách đổi tên, không clone thêm bản thứ hai.

## Xong khi

- `git fetch` chạy với remote mới; `make up` từ workspace lên đủ mesh.
- Không còn container thuộc compose project `mfe-gateway`.

## Quay lui

Đổi tên ngược lại trên GitHub và local; các bước đều đảo được.
