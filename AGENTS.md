# AGENTS.md — sezoy-connector-bin

## Push git bằng token `tekdt` — bắt buộc (`CH-1266`)

Repo này (`sezoy-connector-bin`) **phải** push bằng credential GitHub tài khoản **`tekdt`** qua
Git Credential Manager (cấu hình một lần cho máy, xem `SEZOY/AGENTS.md` mục 23):

```bat
git config --global credential.helper manager
git config --global credential.https://github.com.username tekdt
```

- Không dựa vào prompt tương tác: thiếu helper + `credential.interactive=false` ⇒ push chết
  `unable to get password from user`. Kiểm nhanh bằng `git credential fill` (phải trả
  `username=tekdt`, không in token).
- Token nằm trong Windows Credential Manager, không nằm trong repo; không ghi token vào
  repo/log/commit.

## Tên release — bắt buộc đúng chuẩn `vX.Y.Z` (`CH-1266`)

Nguyên tắc áp dụng cho **mọi release của toàn bộ repo `sezoy*`** (`SEZOY`, `sezoy-creator`,
`sezoy-connector`, `sezoy-connector-bin`): **tên release trùng khít với tag** — dạng
`vX.Y.Z` (chữ `v` thường + semver), không thêm tiền tố/hậu tố mô tả. Ví dụ đúng:
tag `v0.2.0` ⇒ tên release `v0.2.0`. Ví dụ **sai** (đã mắc ở v0.2.0 lần đầu):
`SEZOY Client Connector v0.2.0`.

- Tạo release bằng API: đặt `name` = `tag_name` = `vX.Y.Z`; mô tả dài để ở `body`.
- Binary `--version` báo cùng số không chữ `v` (theo CHANGELOG mục đầu repo).
- Đổi tên release đã tạo chỉ qua API/GitHub UI và giữ nguyên chuẩn này.

## Ghi chú khác

- Repo này chứa **release assets** (binary phát hành) + CHANGELOG/README — không chứa mã nguồn.
- Mọi phản hồi cho owner bằng tiếng Việt (giữ thuật ngữ kỹ thuật tiếng Anh).
