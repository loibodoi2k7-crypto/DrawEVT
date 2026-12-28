# DrawEVT (Rust Edition)

Ứng dụng ghi chép tay vector, đọc & chú thích PDF siêu nhẹ trên Windows (Rust + Tauri v2 + WASM).

## Tải xuống nhanh (v1.0.0)

- **Trang phát hành:** [DrawEVT Releases (mới nhất)](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/latest)
- **Bộ cài Windows (khuyên dùng, 2.65 MiB):** [DrawEVT_1.0.0_x64-setup.exe](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.0.0/DrawEVT_1.0.0_x64-setup.exe)
- **Bản Portable giải nén chạy ngay (3.33 MiB):** [DrawEVT-v1.0.0-Portable.zip](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.0.0/DrawEVT-v1.0.0-Portable.zip)
- **Mã kiểm tra toàn vẹn:** [SHA256SUMS.txt](https://github.com/loibodoi2k7-crypto/DrawEVT/releases/download/v1.0.0/SHA256SUMS.txt)

## Yêu cầu hệ thống
- Windows 10 hoặc Windows 11 (64-bit).
- Microsoft Edge WebView2 Runtime (có sẵn trên Windows 11; bộ cài `.exe` tự tải nếu máy Windows 10 thiếu).

## Lưu ý khi mở lần đầu (Windows SmartScreen)
Vì bản phát hành chưa có chứng chỉ ký số (Code Signing), lần chạy đầu Windows có thể hiện cảnh báo xanh **"Windows protected your PC"**:
1. Bấm **More info** (Thông tin thêm)
2. Bấm **Run anyway** (Vẫn chạy)

## Nơi lưu dữ liệu
- Mặc định: `%APPDATA%\com.drawevt.laptop`
- Chế độ Portable: tạo thư mục rỗng tên `workspace-data` cùng cấp với `DrawEVT.exe` trước khi mở app.

## Tính năng nổi bật
- Động cơ Rust + WASM (`drawevt-core`), lưu trữ phân mảnh v2 gọn nhẹ.
- Con trỏ viết SVG đặc tương phản cao (không bị mờ/trong suốt trên giấy trắng hoặc PDF sáng), vòng tròn tâm đỏ riêng cho cục tẩy.
- Tự gán nút tắt cho **48 chức năng**: nhấn `?` (hoặc `Ctrl+/`, `F1`, nút `⌨️ Phím tắt`) để gán phím đơn, tổ hợp `Ctrl`/`Alt`/`Shift`, `F1–F12` và nút phụ chuột **`Mouse 4`/`Mouse 5`**.
