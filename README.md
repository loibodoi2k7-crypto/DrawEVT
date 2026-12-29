# Bird (trước đây là DrawEVT)

Ứng dụng ghi chép tay vector, vẽ hình học không gian và chú thích PDF nhẹ, nhanh cho Windows 64-bit (Rust + Tauri v2).

## Tải xuống bản mới nhất (v1.2.1 — Có tự động cập nhật)

| Phiên bản | Tệp | Ghi chú |
|---|---|---|
| **Windows Installer (khuyên dùng)** | [Bird_1.2.1_x64-setup.exe](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.2.1/Bird_1.2.1_x64-setup.exe) | Cài đặt nhanh, hỗ trợ tự động cập nhật |
| **Windows Portable** | [Bird-v1.2.1-Portable.zip](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.2.1/Bird-v1.2.1-Portable.zip) | Giải nén và chạy ngay `Bird.exe` |
| **Metadata Auto-Updater** | [latest.json](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/latest/download/latest.json) | Dành cho bộ tự cập nhật trong app |
| **Mã kiểm tra SHA-256** | [SHA256SUMS_v1.2.1.txt](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.2.1/SHA256SUMS_v1.2.1.txt) | Đối soát toàn vẹn tệp |

Xem tất cả phiên bản tại [Releases](https://github.com/loibodoi2k7-crypto/DrawEVT/releases).

## Thay đổi mới nhất (v1.2.1)
- Sửa lỗi bấm chuột không mở lại được thanh công cụ sau khi thu gọn (nhấn chuột trái mở ngay, giữ kéo để di chuyển tự do).
- Dọn sạch emoji con cua ở trạng thái lưu (`Đã lưu`).

## Tự động cập nhật từ v1.2.0 trở đi
- Người dùng đang cài **Bird v1.2.0**: mở app (hoặc bấm **Kiểm tra cập nhật** ở góc dưới trái Thư viện) để tự tải, xác thực chữ ký số Ed25519 và cài đè lên `v1.2.1`.
- Người dùng đang cài bản cũ hơn (`v1.0.0` / `v1.1.0`): cài đè `Bird_1.2.1_x64-setup.exe` **một lần duy nhất** (toàn bộ sổ tay cũ được giữ nguyên tại `%APPDATA%\com.drawevt.laptop` hoặc `workspace-data`).

## Lưu ý Windows SmartScreen
Do ứng dụng cá nhân chưa mua chữ ký số EV, Windows có thể hiển thị cảnh báo *"Windows protected your PC"*. Chọn **More info** → **Run anyway** để cài đặt bình thường.
