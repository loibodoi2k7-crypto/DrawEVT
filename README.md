# Bird (trước đây là DrawEVT)

Ứng dụng ghi chép tay vector, vẽ hình học không gian và chú thích PDF nhẹ, nhanh cho Windows 64-bit (Rust + Tauri v2).

## Tải xuống bản mới nhất (v1.2.0 — Có tự động cập nhật)

| Phiên bản | Tệp | Ghi chú |
|---|---|---|
| **Windows Installer (khuyên dùng)** | [Bird_1.2.0_x64-setup.exe](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.2.0/Bird_1.2.0_x64-setup.exe) | Cài đặt nhanh, hỗ trợ tự động cập nhật |
| **Windows Portable** | [Bird-v1.2.0-Portable.zip](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.2.0/Bird-v1.2.0-Portable.zip) | Giải nén và chạy ngay `Bird.exe` |
| **Metadata Auto-Updater** | [latest.json](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/latest/download/latest.json) | Dành cho bộ tự cập nhật trong app |
| **Mã kiểm tra SHA-256** | [SHA256SUMS_v1.2.0.txt](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.2.0/SHA256SUMS_v1.2.0.txt) | Đối soát toàn vẹn tệp |

Xem tất cả phiên bản tại [Releases](https://github.com/loibodoi2k7-crypto/DrawEVT/releases).

## Tự động cập nhật từ v1.2.0 trở đi
- Người dùng chỉ cần cài `Bird_1.2.0_x64-setup.exe` **một lần cuối**.
- Từ các bản sau (`v1.2.1`, `v1.3.0`, ...), mỗi khi mở **Bird**, app tự kiểm tra `latest.json`, hiển thị thông báo khi có bản mới, tự lưu sổ tay, xác thực chữ ký số Ed25519 và cài đè tự động.
- Có thể chủ động kiểm tra qua nút **Kiểm tra cập nhật** ở góc dưới trái màn hình Thư viện.

## Nâng cấp từ v1.0.0 / v1.1.0
Chỉ cần tải và cài đè `Bird_1.2.0_x64-setup.exe`. **Toàn bộ sổ tay, PDF và phím tắt cũ được giữ nguyên tự động** tại `%APPDATA%\com.drawevt.laptop` (hoặc thư mục `workspace-data` cạnh file chạy).

## Tính năng chính
- **Giao diện Apple / Goodnotes:** 1 thanh trên duy nhất (44 px), thanh công cụ pill nổi 1 tầng mặc định ở trên (kính mờ, tự mờ nhẹ khi đang viết), chế độ Tối Graphite / Sáng Paper và Zen Mode (`Alt+Z`).
- **Bút nét liền / nét đứt / nét chấm:** Hỗ trợ trên bút máy, bút bi, bút cọ, hình học và cắt tẩy.
- **Kho 16 hình học không gian 3D vẽ sẵn:** Nét liền/đứt chuẩn SGK, tùy chọn tên đỉnh / góc vuông / theo màu bút, xoay & thu phóng, hoàn tác 1 bước (`Ctrl+Z`).
- **Tùy biến 54 phím tắt & con trỏ viết đục:** Hỗ trợ phím đơn, tổ hợp `Ctrl/Alt/Shift`, `F1–F12` và nút phụ chuột `Mouse 4 / Mouse 5`.

## Lưu ý Windows SmartScreen
Do ứng dụng cá nhân chưa mua chữ ký số EV, Windows có thể hiển thị cảnh báo *"Windows protected your PC"*. Chọn **More info** → **Run anyway** để cài đặt bình thường.
