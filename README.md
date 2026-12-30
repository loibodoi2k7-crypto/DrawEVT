# Bird (trước đây là DrawEVT)

Ứng dụng ghi chép tay vector, bảng trắng vô hạn (Whiteboard), vẽ hình học không gian và chú thích PDF nhẹ, nhanh cho Windows 64-bit (Rust + Tauri v2).

## Tải xuống bản mới nhất (v1.3.3 — Chỉnh cỡ nét trực tiếp trên thanh công cụ)

| Phiên bản | Tệp | Ghi chú |
|---|---|---|
| **Windows Installer (khuyên dùng)** | [Bird_1.3.3_x64-setup.exe](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.3/Bird_1.3.3_x64-setup.exe) | Cài đặt nhanh, tự động cập nhật hoạt động đầy đủ |
| **Windows Portable** | [Bird-v1.3.3-Portable.zip](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.3/Bird-v1.3.3-Portable.zip) | Giải nén và chạy ngay `Bird.exe` |
| **Metadata Auto-Updater** | [latest.json](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/latest/download/latest.json) | Dành cho bộ tự cập nhật trong app |
| **Mã kiểm tra SHA-256** | [SHA256SUMS_v1.3.3.txt](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.3/SHA256SUMS_v1.3.3.txt) | Đối soát toàn vẹn tệp |

Xem tất cả phiên bản tại [Releases](https://github.com/loibodoi2k7-crypto/DrawEVT/releases).

## Điểm mới trong v1.3.3
- **Chỉnh cỡ nét trực tiếp trên hàng chính thanh công cụ:** đưa 3 ô cỡ nét nhanh và nút hiển thị cỡ nét (bấm để mở thanh trượt) lên ngay hàng đơn của thanh công cụ nổi `#floatingPillToolbar`, dùng chung cho **Tài liệu** và **Whiteboard** (Bút mực, Bút chì, Dạ quang, Hình khối, Băng dính).
- **Thanh trượt cỡ nét trong bảng chi tiết bút:** thêm thanh trượt và số đo đồng bộ hai chiều với thanh công cụ và bản xem trước nét vẽ.
- **Lưu cấu hình & tương phản Dark/Light:** lưu bền vững `strokeWidth`, `activePresetIndex`, `toolWidthPresets` vào `manifest.json`; dùng `currentColor` cho vạch cỡ nét để rõ nét trên cả chế độ Tối và Sáng.

## Nâng cấp
- Nếu đang dùng **`v1.2.2`**, **`v1.3.0`**, **`v1.3.1`** hoặc **`v1.3.2`**: mở **Bird**, app sẽ tự báo bản mới, tự lưu sổ tay, tải, xác thực chữ ký số Ed25519 và cài đè lên **`v1.3.3`**.
- Nếu đang dùng bản cũ hơn (`v1.0.0`, `v1.1.0`, `v1.2.0`, `v1.2.1`): tải và cài đè `Bird_1.3.3_x64-setup.exe` **1 lần** để dùng trọn bộ tính năng mới và auto-updater.
- Toàn bộ sổ tay, PDF, bảng trắng và phím tắt cũ được giữ nguyên tự động tại `%APPDATA%\com.drawevt.laptop` (hoặc `workspace-data`).

## Lưu ý Windows SmartScreen
Do ứng dụng cá nhân chưa mua chữ ký số EV, Windows có thể hiển thị cảnh báo *"Windows protected your PC"*. Chọn **More info** → **Run anyway** để cài đặt bình thường.
