# Bird (trước đây là DrawEVT)

Ứng dụng ghi chép tay vector, vẽ hình học không gian và chú thích PDF nhẹ, nhanh cho Windows 64-bit (Rust + Tauri v2).

## Tải xuống bản mới nhất (v1.1.0)

| Phiên bản | Tệp | Ghi chú |
|---|---|---|
| **Windows Installer (khuyên dùng)** | [Bird_1.1.0_x64-setup.exe](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.1.0/Bird_1.1.0_x64-setup.exe) | Cài đặt nhanh, tự tạo shortcut |
| **Windows Portable** | [Bird-v1.1.0-Portable.zip](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.1.0/Bird-v1.1.0-Portable.zip) | Giải nén và chạy ngay `Bird.exe` |
| **Mã kiểm tra SHA-256** | [SHA256SUMS_v1.1.0.txt](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.1.0/SHA256SUMS_v1.1.0.txt) | Đối soát toàn vẹn tệp |

Xem tất cả phiên bản tại [Releases](https://github.com/loibodoi2k7-crypto/DrawEVT/releases).

## Điểm nổi bật của Bird v1.1.0
- **Giao diện phong cách Apple / Goodnotes:** 1 thanh trên duy nhất (44 px), thanh công cụ pill nổi 1 tầng mặc định ở trên (kính mờ frosted glass, tự mờ nhẹ khi đang đặt bút viết), 100% icon SVG nét mảnh.
- **Hai chế độ Sáng / Tối & Zen Mode:** Graphite (Tối) và Paper (Sáng), nhấn `Alt+Z` để vào chế độ tập trung ẩn toàn bộ thanh viền.
- **Bút nét liền / nét đứt / nét chấm:** Hỗ trợ trên bút máy, bút bi, bút cọ, hình học và cắt tẩy.
- **Kho 16 hình học không gian 3D vẽ sẵn:** Nét liền/đứt chuẩn SGK, tùy chọn tên đỉnh / góc vuông / theo màu bút, tự chọn Lasso để xoay & thu phóng, hoàn tác 1 bước (`Ctrl+Z`).
- **Tùy biến 54 phím tắt & con trỏ viết đục:** Hỗ trợ phím đơn, tổ hợp `Ctrl/Alt/Shift`, `F1–F12` và nút phụ chuột `Mouse 4 / Mouse 5`.

## Nâng cấp từ DrawEVT v1.0.0
Bạn chỉ cần tải và cài đè `Bird_1.1.0_x64-setup.exe`. **Toàn bộ sổ tay, PDF và phím tắt cũ được giữ nguyên tự động** tại `%APPDATA%\com.drawevt.laptop` (hoặc thư mục `workspace-data` đặt cạnh file chạy ở chế độ Portable).

## Lưu ý Windows SmartScreen
Do ứng dụng cá nhân chưa mua chữ ký số EV, Windows có thể hiển thị cảnh báo *"Windows protected your PC"*. Bạn chọn **More info** → **Run anyway** để cài đặt bình thường.
