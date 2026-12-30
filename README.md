# Bird (trước đây là DrawEVT)

Ứng dụng ghi chép tay vector, bảng trắng vô hạn (Whiteboard), vẽ hình học không gian và chú thích PDF nhẹ, nhanh cho Windows 64-bit (Rust + Tauri v2).

## Tải xuống bản mới nhất (v1.3.4 — Chế độ Dây kéo / Steady Stroke)

| Phiên bản | Tệp | Ghi chú |
|---|---|---|
| **Windows Installer (khuyên dùng)** | [Bird_1.3.4_x64-setup.exe](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.4/Bird_1.3.4_x64-setup.exe) | Cài đặt nhanh, tự động cập nhật hoạt động đầy đủ |
| **Windows Portable** | [Bird-v1.3.4-Portable.zip](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.4/Bird-v1.3.4-Portable.zip) | Giải nén và chạy ngay `Bird.exe` |
| **Metadata Auto-Updater** | [latest.json](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/latest/download/latest.json) | Dành cho bộ tự cập nhật trong app |
| **Mã kiểm tra SHA-256** | [SHA256SUMS_v1.3.4.txt](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.4/SHA256SUMS_v1.3.4.txt) | Đối soát toàn vẹn tệp |

Xem tất cả phiên bản tại [Releases](https://github.com/loibodoi2k7-crypto/DrawEVT/releases).

## Điểm mới trong v1.3.4
- **Chế độ Dây kéo (Steady Stroke / Pulled-String / Lazy Mouse):** tùy chọn chống rung tuyệt đối cho cả **Tài liệu** và **Whiteboard** (mặc định **TẮT**, bật trong bảng chi tiết bút, menu mở rộng `...` hoặc phím tắt nhanh **`Shift+S`**).
- **Tùy chỉnh trực quan:** thanh trượt độ dài dây **`6–40 px`** (tự quy đổi theo zoom), công tắc nối đuôi khi nhấc bút (**Catch-up**), vòng dây dẫn nét đứt, bảo toàn dấu chấm (**Tap/Dot**) và chấm xanh báo trạng thái trên nút **Bút**.
- **Lưu cấu hình & giao diện Dark/Light:** lưu bền vững `steadyStroke`, `steadyStrokeRadius`, `steadyStrokeCatchUp` vào `manifest.json`; thêm cuộn `max-h-[82vh]` cho bảng chi tiết bút và màu chữ theo theme token.

## Nâng cấp
- Nếu đang dùng **`v1.2.2`**, **`v1.3.0`**, **`v1.3.1`**, **`v1.3.2`** hoặc **`v1.3.3`**: mở **Bird**, app sẽ tự báo bản mới, tự lưu sổ tay, tải, xác thực chữ ký số Ed25519 và cài đè lên **`v1.3.4`**.
- Nếu đang dùng bản cũ hơn (`v1.0.0`, `v1.1.0`, `v1.2.0`, `v1.2.1`): tải và cài đè `Bird_1.3.4_x64-setup.exe` **1 lần** để dùng trọn bộ tính năng mới và auto-updater.
- Toàn bộ sổ tay, PDF, bảng trắng và phím tắt cũ được giữ nguyên tự động tại `%APPDATA%\com.drawevt.laptop` (hoặc `workspace-data`).

## Lưu ý Windows SmartScreen
Do ứng dụng cá nhân chưa mua chữ ký số EV, Windows có thể hiển thị cảnh báo *"Windows protected your PC"*. Chọn **More info** → **Run anyway** để cài đặt bình thường.
