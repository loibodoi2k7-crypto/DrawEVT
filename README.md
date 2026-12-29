# Bird (trước đây là DrawEVT)

Ứng dụng ghi chép tay vector, bảng trắng vô hạn (Whiteboard), vẽ hình học không gian và chú thích PDF nhẹ, nhanh cho Windows 64-bit (Rust + Tauri v2).

## Tải xuống bản mới nhất (v1.3.1 — Đồng nhất thanh công cụ trên Whiteboard)

| Phiên bản | Tệp | Ghi chú |
|---|---|---|
| **Windows Installer (khuyên dùng)** | [Bird_1.3.1_x64-setup.exe](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.1/Bird_1.3.1_x64-setup.exe) | Cài đặt nhanh, tự động cập nhật hoạt động đầy đủ |
| **Windows Portable** | [Bird-v1.3.1-Portable.zip](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.1/Bird-v1.3.1-Portable.zip) | Giải nén và chạy ngay `Bird.exe` |
| **Metadata Auto-Updater** | [latest.json](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/latest/download/latest.json) | Dành cho bộ tự cập nhật trong app |
| **Mã kiểm tra SHA-256** | [SHA256SUMS_v1.3.1.txt](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.3.1/SHA256SUMS_v1.3.1.txt) | Đối soát toàn vẹn tệp |

Xem tất cả phiên bản tại [Releases](https://github.com/loibodoi2k7-crypto/DrawEVT/releases).

## Điểm mới trong v1.3.1
- **Dùng chung nguyên thanh công cụ (taskbar) từ Sổ tay sang Whiteboard:** kéo thả, neo 4 cạnh, thu gọn nút tròn, mở lại bằng chuột trái, xoay ngang/dọc, hiện/ẩn nhãn và tự làm mờ khi đang vẽ hoạt động giống hệt nhau giữa Tài liệu và Bảng trắng.
- **Đầy đủ popover & công cụ gốc trên Whiteboard:** Bút máy/bi/cọ, Bút chì, Dạ quang (kẻ thẳng), nét liền/đứt/chấm, Tẩy xóa nét/cắt nét/chỉ dạ quang, Hình 2D (6 chế độ), chèn trực tiếp **Hình học không gian 3D**, Lasso, Băng dính Active Recall, Laser, Sticky Notes, Sticker, Chèn ảnh, Văn bản inline, Zen Mode (`Alt+Z`), xuất PNG và phím tắt đầy đủ.
- **Dọn mã nguồn:** gỡ 5 khối định tuyến 3D bị lặp ngoài ý muốn.

## Nâng cấp
- Nếu đang dùng **`v1.2.2`** hoặc **`v1.3.0`**: mở **Bird**, app sẽ tự báo bản mới, tự lưu sổ tay, tải, xác thực chữ ký số Ed25519 và cài đè lên **`v1.3.1`**.
- Nếu đang dùng bản cũ hơn (`v1.0.0`, `v1.1.0`, `v1.2.0`, `v1.2.1`): tải và cài đè `Bird_1.3.1_x64-setup.exe` **1 lần** để dùng trọn bộ tính năng mới và auto-updater.
- Toàn bộ sổ tay, PDF, bảng trắng và phím tắt cũ được giữ nguyên tự động tại `%APPDATA%\com.drawevt.laptop` (hoặc `workspace-data`).

## Lưu ý Windows SmartScreen
Do ứng dụng cá nhân chưa mua chữ ký số EV, Windows có thể hiển thị cảnh báo *"Windows protected your PC"*. Chọn **More info** → **Run anyway** để cài đặt bình thường.
