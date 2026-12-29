# Bird (trước đây là DrawEVT)

Ứng dụng ghi chép tay vector, bảng trắng vô hạn (Whiteboard), vẽ hình học không gian và chú thích PDF nhẹ, nhanh cho Windows 64-bit (Rust + Tauri v2).

## Tải xuống bản mới nhất (v1.3.0 — Bảng trắng vô hạn)

| Phiên bản | Tệp | Ghi chú |
|---|---|---|
| **Windows Installer (khuyên dùng)** | [Bird_1.3.0_x64-setup.exe](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.0/Bird_1.3.0_x64-setup.exe) | Cài đặt nhanh, tự động cập nhật hoạt động đầy đủ |
| **Windows Portable** | [Bird-v1.3.0-Portable.zip](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.0/Bird-v1.3.0-Portable.zip) | Giải nén và chạy ngay `Bird.exe` |
| **Metadata Auto-Updater** | [latest.json](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/latest/download/latest.json) | Dành cho bộ tự cập nhật trong app |
| **Mã kiểm tra SHA-256** | [SHA256SUMS_v1.3.0.txt](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.0/SHA256SUMS_v1.3.0.txt) | Đối soát toàn vẹn tệp |

Xem tất cả phiên bản tại [Releases](https://github.com/loibodoi2k7-crypto/DrawEVT/releases).

## Điểm mới trong v1.3.0
- **Bảng trắng vô hạn (Infinite-Canvas Whiteboard)** theo phong cách Apple / Goodnotes: nhiều bảng trắng theo tab, thanh công cụ nổi phủ kính mờ tự làm mờ khi vẽ, Zen Mode (`Alt+Z`).
- **Đầy đủ công cụ vẽ:** Chọn (`V`), Bút (`P`: 5 màu, 3 độ dày, nét liền/đứt/chấm), Dạ quang (`H`), Tẩy (`E`), Hình 2D (`S`), chèn trực tiếp **Hình học không gian 3D**, Sticky Notes (`N`), Văn bản inline (`T`), Kéo bảng (`Space`), Zoom/Vừa (`Ctrl+0`), Undo/Redo và xuất ảnh PNG.
- **Tùy biến nền:** Chấm bi / Ô vuông / Trơn cùng 3 tông Kem / Trắng / Tối; tự động lưu bền vững chung vào workspace.

## Nâng cấp
- Nếu đang dùng **`v1.2.2`**: mở **Bird**, app sẽ tự báo bản mới, tự lưu sổ tay, tải, xác thực chữ ký số Ed25519 và cài đè lên **`v1.3.0`**.
- Nếu đang dùng bản cũ hơn (`v1.0.0`, `v1.1.0`, `v1.2.0`, `v1.2.1`): tải và cài đè `Bird_1.3.0_x64-setup.exe` **1 lần** để dùng trọn bộ tính năng mới và auto-updater.
- Toàn bộ sổ tay, PDF, bảng trắng và phím tắt cũ được giữ nguyên tự động tại `%APPDATA%\com.drawevt.laptop` (hoặc `workspace-data`).

## Lưu ý Windows SmartScreen
Do ứng dụng cá nhân chưa mua chữ ký số EV, Windows có thể hiển thị cảnh báo *"Windows protected your PC"*. Chọn **More info** → **Run anyway** để cài đặt bình thường.
