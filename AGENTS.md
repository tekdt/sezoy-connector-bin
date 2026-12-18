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

## CHANGELOG — chỉ ghi lỗi kỹ thuật người dùng thấy (`CH-1266`)

Mỗi phiên bản **bắt buộc** có mục CHANGELOG, nhưng repo này **chỉ chứa binary** — repo nguồn
(`sezoy-connector`) không public. Vì vậy CHANGELOG chỉ ghi **ngắn gọn vấn đề kỹ thuật người
dùng gặp đã được fix**, ví dụ: "đăng nhập thất bại sau khi cài lại hệ điều hành".

- **Không** mô tả thiết kế, kiến trúc, luồng xử lý nội bộ.
- **Không** nêu tên file/hàm/API/biến mã nguồn, không liệt kê từng fix trong mã nguồn.
- **Không** ghi mã kế hoạch nội bộ (`CH-*`, `GAP-*`, `OD-*`...) hay commit hash của repo nguồn.
- Được phép: bảng SHA-256 của asset (toàn vẹn file), ghi chú tương thích người dùng thấy được
  (Windows/WinPE, Linux), và câu fix ngắn như trên.

## Ghi chú khác

- Repo này chứa **release assets** (binary phát hành) + CHANGELOG/README — không chứa mã nguồn.
- Mọi phản hồi cho owner bằng tiếng Việt (giữ thuật ngữ kỹ thuật tiếng Anh).

## FTP hosting — thông tin đăng nhập ở file chỉ định, cấm thử đăng nhập lặp lại

- Khi làm việc với FTP của hosting, đọc tài khoản đăng nhập FTP ở **cuối file**
  `D:\Github\MoiTruongLaoDongTH\TekDTSimple\hosting_site_info.txt` (file nằm ngoài repo này)
  — không đoán, không dùng thông tin từ phiên trước.
- **Tuyệt đối không thử đăng nhập lặp lại nhiều lần**: hosting đã từng khóa IP của máy này vì
  các phiên trước thử quá nhiều lần (owner đã liên hệ nhà cung cấp mở khóa; hiện FTP trực tiếp từ IP này tới hosting đã thông, không cần đi đường vòng). Sai mật khẩu phải **báo ngay cho owner**, dừng lại, không dò tiếp.
- Không ghi thông tin đăng nhập vào `AGENTS.md`, log, commit hay báo cáo.
