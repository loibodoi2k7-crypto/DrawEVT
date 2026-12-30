# Bird (trước đây là DrawEVT)

Ứng dụng ghi chép tay vector, bảng trắng vô hạn (Whiteboard), vẽ hình học không gian và chú thích PDF nhẹ, nhanh cho Windows 64-bit (Rust + Tauri v2).

## Tải xuống bản mới nhất (v1.3.2 — Sửa lỗi toàn diện & đóng hết tab về trang chủ)

| Phiên bản | Tệp | Ghi chú |
|---|---|---|
| **Windows Installer (khuyên dùng)** | [Bird_1.3.2_x64-setup.exe](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.2/Bird_1.3.2_x64-setup.exe) | Cài đặt nhanh, tự động cập nhật hoạt động đầy đủ |
| **Windows Portable** | [Bird-v1.3.2-Portable.zip](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.2/Bird-v1.3.2-Portable.zip) | Giải nén và chạy ngay `Bird.exe` |
| **Metadata Auto-Updater** | [latest.json](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/latest/download/latest.json) | Dành cho bộ tự cập nhật trong app |
| **Mã kiểm tra SHA-256** | [SHA256SUMS_v1.3.2.txt](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.2/SHA256SUMS_v1.3.2.txt) | Đối soát toàn vẹn tệp |

Xem tất cả phiên bản tại [Releases](https://github.com/loibodoi2k7-crypto/DrawEVT/releases).

## Điểm mới trong v1.3.2
- **Đóng hết tab tài liệu về Trang chủ:** đóng tab tài liệu cuối cùng tự chuyển thẳng về Thư viện (`library`), mở lại chỉ mở đúng sổ vừa chọn.
- **Sửa lỗi toàn diện (8 nhóm):**
  - Tự động tách ảnh `data:image/...` trong Whiteboard/Thùng rác khỏi `manifest.json`, sửa lỗi khởi động khi `notebookIndex` rỗng.
  - Thoát ký tự HTML (`escapeShortcutHtml`) chống lỗi/XSS cho tiêu đề sổ tay, PDF, thư mục, tab; tự lọc tab đã xóa; reset cờ gesture khi chuyển view; gỡ 6 ID ẩn bị trùng và dọn nhãn cũ.
  - Hoàn thiện **Lasso đa giác**, kéo nhóm, `Copy/Cut/Paste` + dán ảnh clipboard, **Eyedropper**, CORS/preload ảnh xuất PNG, sửa double-undo `Ctrl+Z` và hỗ trợ `Mouse4`/`Mouse5` trên Whiteboard.

## Nâng cấp
- Nếu đang dùng **`v1.2.2`**, **`v1.3.0`** hoặc **`v1.3.1`**: mở **Bird**, app sẽ tự báo bản mới, tự lưu sổ tay, tải, xác thực chữ ký số Ed25519 và cài đè lên **`v1.3.2`**.
- Nếu đang dùng bản cũ hơn (`v1.0.0`, `v1.1.0`, `v1.2.0`, `v1.2.1`): tải và cài đè `Bird_1.3.2_x64-setup.exe` **1 lần** để dùng trọn bộ tính năng mới và auto-updater.
- Toàn bộ sổ tay, PDF, bảng trắng và phím tắt cũ được giữ nguyên tự động tại `%APPDATA%\com.drawevt.laptop` (hoặc `workspace-data`).

## Lưu ý Windows SmartScreen
Do ứng dụng cá nhân chưa mua chữ ký số EV, Windows có thể hiển thị cảnh báo *"Windows protected your PC"*. Chọn **More info** → **Run anyway** để cài đặt bình thường.
