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

## Ghi chú khác

- Repo này chứa **release assets** (binary phát hành) + CHANGELOG/README — không chứa mã nguồn.
- Mọi phản hồi cho owner bằng tiếng Việt (giữ thuật ngữ kỹ thuật tiếng Anh).
