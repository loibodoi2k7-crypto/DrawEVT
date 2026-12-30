# Bird (trước đây là DrawEVT)

Ứng dụng ghi chép tay vector, bảng trắng vô hạn (Whiteboard), vẽ hình học không gian và chú thích PDF nhẹ, nhanh cho Windows 64-bit (Rust + Tauri v2).

## Tải xuống bản mới nhất (v1.3.6 — Mặc định Dây kéo 3 px & sửa lỗi nút gạt)

| Phiên bản | Tệp | Ghi chú |
|---|---|---|
| **Windows Installer (khuyên dùng)** | [Bird_1.3.6_x64-setup.exe](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.6/Bird_1.3.6_x64-setup.exe) | Cài đặt nhanh, tự động cập nhật hoạt động đầy đủ |
| **Windows Portable** | [Bird-v1.3.6-Portable.zip](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.6/Bird-v1.3.6-Portable.zip) | Giải nén và chạy ngay `Bird.exe` |
| **Metadata Auto-Updater** | [latest.json](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/latest/download/latest.json) | Dành cho bộ tự cập nhật trong app |
| **Mã kiểm tra SHA-256** | [SHA256SUMS_v1.3.6.txt](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.6/SHA256SUMS_v1.3.6.txt) | Đối soát toàn vẹn tệp |

Xem tất cả phiên bản tại [Releases](https://github.com/loibodoi2k7-crypto/DrawEVT/releases).

## Điểm mới trong v1.3.6
- **Mặc định bật Dây kéo (Steady Stroke) ở mức `3 px`:** khử rung nhẹ tay ngay từ đầu (dải chỉnh `1–40 px`; cấu hình người dùng đã lưu riêng vẫn được giữ nguyên).
- **Sửa lỗi nút gạt & chấm báo trạng thái:** thêm CSS riêng `.bird-switch` / `.bird-pen-steady-dot` độc lập với Tailwind tĩnh, khắc phục nút tròn trắng kẹt bên trái ở công tắc **Nối đuôi khi nhấc bút** và nền xám rõ khi tắt.
- **Tinh gọn bảng chi tiết bút:** chỉnh padding/spacing và `max-height` để không bị cắt đáy trên cả Dark và Light mode.

## Nâng cấp
- Nếu đang dùng **`v1.2.2`–`v1.3.5`**: mở **Bird**, app sẽ tự báo bản mới, tự lưu sổ tay, tải, xác thực chữ ký số Ed25519 và cài đè lên **`v1.3.6`**.
- Nếu đang dùng bản cũ hơn (`v1.0.0`, `v1.1.0`, `v1.2.0`, `v1.2.1`): tải và cài đè `Bird_1.3.6_x64-setup.exe` **1 lần** để dùng trọn bộ tính năng mới và auto-updater.
- Toàn bộ sổ tay, PDF, bảng trắng và phím tắt cũ được giữ nguyên tự động tại `%APPDATA%\com.drawevt.laptop` (hoặc `workspace-data`).

## Lưu ý Windows SmartScreen
Do ứng dụng cá nhân chưa mua chữ ký số EV, Windows có thể hiển thị cảnh báo *"Windows protected your PC"*. Chọn **More info** → **Run anyway** để cài đặt bình thường.
