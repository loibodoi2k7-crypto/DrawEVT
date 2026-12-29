# Bird (trước đây là DrawEVT)

Ứng dụng ghi chép tay vector, vẽ hình học không gian và chú thích PDF nhẹ, nhanh cho Windows 64-bit (Rust + Tauri v2).

## Tải xuống bản mới nhất (v1.2.2 — Có tự động cập nhật)

| Phiên bản | Tệp | Ghi chú |
|---|---|---|
| **Windows Installer (khuyên dùng)** | [Bird_1.2.2_x64-setup.exe](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.2.2/Bird_1.2.2_x64-setup.exe) | Cài đặt nhanh, tự động cập nhật hoạt động đầy đủ |
| **Windows Portable** | [Bird-v1.2.2-Portable.zip](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.2.2/Bird-v1.2.2-Portable.zip) | Giải nén và chạy ngay `Bird.exe` |
| **Metadata Auto-Updater** | [latest.json](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/latest/download/latest.json) | Dành cho bộ tự cập nhật trong app |
| **Mã kiểm tra SHA-256** | [SHA256SUMS_v1.2.2.txt](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.2.2/SHA256SUMS_v1.2.2.txt) | Đối soát toàn vẹn tệp |

Xem tất cả phiên bản tại [Releases](https://github.com/loibodoi2k7-crypto/DrawEVT/releases).

## Nâng cấp
- Nếu đang dùng bản cũ (`v1.0.0`, `v1.1.0`, `v1.2.0` hoặc `v1.2.1`): tải và cài đè `Bird_1.2.2_x64-setup.exe` **1 lần cuối** để nhận bản vá lỗi `dirtyDiskSave is not defined` trong bộ tự cập nhật.
- Toàn bộ sổ tay, PDF và phím tắt cũ được giữ nguyên tự động tại `%APPDATA%\com.drawevt.laptop` (hoặc `workspace-data`).
- Từ **`v1.2.3+`** trở đi, mỗi khi mở **Bird** app sẽ tự kiểm tra `latest.json`, tự lưu sổ tay, tải, xác thực chữ ký số Ed25519 và tự cài đè hoàn toàn.

## Lưu ý Windows SmartScreen
Do ứng dụng cá nhân chưa mua chữ ký số EV, Windows có thể hiển thị cảnh báo *"Windows protected your PC"*. Chọn **More info** → **Run anyway** để cài đặt bình thường.
