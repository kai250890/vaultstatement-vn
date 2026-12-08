## VaultStatement VN v2.2.0 — Tách Mã Đơn Hàng / Mã QR Bằng Regex (VLOOKUP) & Gia Cố Kiểm Toán Phí/Lãi/Hoàn Tiền

- **Ngày phát hành:** 2026-12-08
- **File cài đặt độc lập:** `VaultStatement_VN.exe` (Windows 64-bit thuần Rust Native `x86-64`, `3.0 MB` / `3,157,028 B`)
- **SHA-256:** `4E252049E2DB94B2141E244BEBF70A9F0795F766EA544597E8D093E4F7702FB3`
- **MD5:** `7A90C3BF0FCBC7740A75533175781F37`

### Điểm Nâng Cấp Trong v2.2.0 (Từ Góp Ý Thực Tế Của Cộng Đồng Kế Toán VN)
- **Tách riêng Mã giao dịch / Mã đơn QR bằng Regex ra Cột D (`Mã ĐH / Mã GD`) cho `VLOOKUP` & `XLOOKUP`:** Tích hợp sẵn bộ mẫu 1 chạm cho kế toán bán lẻ, F&B và TMĐT (**VietQR / SePay / VNPay / MoMo**, **Bán lẻ POS KiotViet / Sapo / POS365 / HD / DH**, **TMĐT Shopee / TikTok Shop / GHN**, **Mã FT / Trace ngân hàng**) kèm ô nhập **Biểu thức Regex riêng** chạy trực tiếp trong mã máy Rust. Cột `Mã ĐH / Mã GD` nằm ngay **Cột D** trên Excel đối soát (`.xlsx`) & CSV (bên trái cột Diễn giải và Số tiền) để kéo `VLOOKUP` / `XLOOKUP` khớp sổ bán hàng tức thì, đồng thời giữ nguyên 100% cấu trúc cột chuẩn nhập khẩu của file MISA (`_MISA_Import.xlsx`).
- **Tự động lưu cấu hình mở lên chạy ngay (`slot_prefs.dat`):** Mẫu Regex đang chọn được lưu cứng tại `%LOCALAPPDATA%\VaultStatementVN\`, giữ nguyên qua các lần bấm `Xóa Tất Cả` hoặc tắt/mở lại phần mềm.
- **Gia cố rà soát Phí NH (`TK 6427`) / Lãi tiền gửi (`TK 515`) / Hoàn tiền:** Bổ sung bảng thống kê riêng các nhóm giao dịch nhạy cảm dễ gây lệch bước khớp số dư cuối kỳ trên cả `Bien_Ban_Kiem_Toan` và `Kiem_Toan_HD_MISA`.
- **Giữ vững hiệu năng máy văn phòng 4GB RAM (`3.000` trang / `75.000` dòng) & Rollback `v2.1.1` an toàn (`Zero Key Loss`).**
