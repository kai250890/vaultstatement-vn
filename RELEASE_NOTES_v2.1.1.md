## VaultStatement VN v2.1.1 — Tối Ưu Máy Văn Phòng 4GB/8GB RAM & Vá Sạch Cache

- **Ngày phát hành:** 2026-12-04
- **File cài đặt độc lập:** `VaultStatement_VN.exe` (Windows 64-bit thuần Rust Native `x86-64`, `3.0 MB` / `3,132,964 B`)
- **SHA-256:** `E9D22BB89CC729B47079845F3E50DDF35AE72941C44338DDAB423431AE19BF90`
- **MD5:** `C6CF04B8CCA221B6C123834F7B121A01`

### Điểm Nâng Cấp Trong v2.1.1
- **Bóc tách theo lô 200 trang + Cache xuất MISA/Excel trực tiếp trong RAM Rust:** Cắt giảm mạnh đỉnh RAM lên tới **384 MB** và tăng tốc xuất MISA TT99/2025 nhanh hơn **17–26%**, giúp **máy văn phòng 4GB RAM / CPU 2 nhân đời cũ xử lý trọn vẹn tới 3.000 trang / 75.000 dòng dưới 1.34 GB RAM**.
- **Đốt phẳng PDF 2 pha tiết kiệm RAM:** Tự giải phóng bộ nhớ `pdf.js` trước khi đóng gói `pdf-lib`, cho phép máy 4GB RAM trống `1.0 GB` vẫn Đốt phẳng PDF `1.000` trang mượt mà.
- **Siết cờ Edge nhẹ RAM & Hỗ trợ máy đã gỡ Edge:** Tắt hàng loạt tiến trình nền thừa của Edge và tự động mở cửa sổ app độc lập trên **Chrome / Cốc Cốc / Brave** (hoặc Firefox mặc định) nếu máy đã gỡ Edge.
- **Sửa triệt để lỗi F5 trắng trang khi cập nhật Web:** Tự động xóa cache Service Worker cũ để bấm `F5` bình thường luôn tải bản mới nhất (không cần `Ctrl+Shift+R`).
- **Sạch 100% vết chuỗi nghiệp vụ `.rdata` & Giữ nguyên Rollback `v2.1.0`** (`Zero Key Loss`, tự nhận lại bản quyền đã kích hoạt).
