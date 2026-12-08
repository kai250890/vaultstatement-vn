## VaultStatement VN v2.2.1 — Bắt Lệch Số Dư Tới Từng 1đ, Thanh Lọc Nhanh Phí/Lãi/Hoàn & Tách Mã VLOOKUP Chuẩn Xác

- **Ngày phát hành:** 2026-12-08
- **File cài đặt độc lập:** `VaultStatement_VN.exe` (Windows 64-bit thuần Rust Native `x86-64`, `3.0 MB` / `3,167,268 B`)
- **SHA-256:** `59F50859892BEBDC5727533E46B147FC1EBEB07331623428A03E86939FF6B543`
- **MD5:** `FDBF303CEC3F07171456F59ED0A9B9A5`

### Điểm Nâng Cấp Trong v2.2.1
- **Kiểm toán số dư chính xác tới từng `1đ` & Nút thử Bẫy Lệch 1 chạm:** Siết ngưỡng đối soát phát hiện ngay cả lỗi làm tròn `+1đ` lãi tiền gửi hay phí hoàn ẩn, tô đỏ dòng lệch kèm nhãn chênh lệch tiếng Việt rõ ràng (`⚠ Lệch +1 ₫`, `⚠ Lệch -15.000 ₫`) và nút lọc 1 chạm chỉ hiện các dòng lệch.
- **Thanh lọc nhanh đối soát ngay trên bảng (`Quick-Filter Watch Bar`):** Bấm 1 chạm lọc riêng **Lệch số dư**, **Phí NH (`TK 6427`)**, **Lãi tiền gửi (`TK 515`)**, **Hoàn tiền / Đảo GD**, **Có Mã ĐH/QR** và **Chưa có Mã** kèm tổng tiền tức thì.
- **Chuẩn hóa bộ lọc Regex `Mã ĐH / Mã QR` (`Cột D` cho `VLOOKUP` / `XLOOKUP`) & Chống che nhầm PII:** Tách chính xác mã `VietQR / SePay / VNPay`, `Bán lẻ POS (POS365 / KiotViet / Sapo / TT HD 00412)`, `TMĐT (SPXVN / SP99281 / TTS / GHN)` và `Mã tham chiếu NH (MBVCB / Số CT)` không nuốt nhầm SĐT khách; chọn nhóm tự động lọc bảng khớp ngay lập tức (chọn `Tự động` hoặc `Tắt` tự trả lại toàn bộ bảng) và bảo toàn nguyên vẹn mã đơn dài (`HD261208001234`, `SEVQR-...`) trên cả Cột D lẫn cột Diễn giải.
- **Thẻ cấu hình mặc định ngay màn hình đầu (`slot_prefs.dat`):** Chỉnh và lưu sẵn mẫu tách Regex + 3 tùy chọn che STK/SĐT/MST ngay trước khi nạp PDF để mở phần mềm lên kéo file chạy thẳng.
- **Giữ nguyên 100% cấu trúc 15/16 cột chuẩn nhập khẩu MISA Thông tư 99/2025 (`_MISA_Import.xlsx`), hiệu năng máy văn phòng 4GB RAM (`3.000` trang / `75.000` dòng) & Hạ cấp `v2.1.1` an toàn (`Zero Key Loss`).**
