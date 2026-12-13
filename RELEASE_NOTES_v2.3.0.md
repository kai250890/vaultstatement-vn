## VaultStatement VN v2.3.0 — Chạy Full Offline Trên Web Bằng Rust WebAssembly, Đối Soát Hóa Đơn .XML/.ZIP >= 5 Triệu & Vé Quyết Toán 49.000đ

- **Ngày phát hành:** 2026-12-13
- **File cài đặt độc lập:** `VaultStatement_VN.exe` (Windows 64-bit thuần Rust Native `x86-64`, `3.2 MB` / `3,361,316 B`)
- **Chạy trực tiếp trên Trình duyệt (Mac / Windows):** `https://vn.vaultstatement.workers.dev` (Lõi Rust `wasm32` WebAssembly — chạy 100% nội bộ trên máy không cần cài `.exe`, `0 Byte` sao kê tải lên mạng)
- **SHA-256:** `29AD4915093E5A5413C8D4D13120092F0E6376535CA1521BCC4D4BE80F6724A9`
- **MD5:** `AB16EAD75F4FB8963BD343851DFC8B4A`

### Điểm Nâng Cấp Lớn Trong v2.3.0
- **Chạy Full 100% Offline Ngay Trên Trình Duyệt (`Rust WebAssembly` cho cả Windows & MacBook):** Kéo thả file PDF sao kê thật, xuất MISA TT99/2025, Excel, CSV, đối soát Hóa đơn `.XML` và đốt phẳng PDF ngay trên web mà không cần tải `.exe` (khóa kiểm định toàn vẹn `SHA-256` chống sửa đổi).
- **Tab 3 — Gộp Hóa Đơn Điện Tử `.XML / .ZIP` Tổng Cục Thuế & Đối Soát Ủy Nhiệm Chi `>= 5.000.000đ`:**
  - Bóc tách hàng trăm file `.xml` hoặc gói `.zip` hóa đơn điện tử (QĐ 1450 / QĐ 78: MISA meInvoice, Viettel SInvoice, VNPT, BKAV...), tách chi tiết từng dòng hàng hóa dịch vụ (`HHDVu`), phát hiện hóa đơn trùng và nhận diện tự động MST chi nhánh 13 số.
  - Tự động đối soát chéo với Sao kê PDF đang mở: bắt chính xác **hóa đơn lẻ `>= 5.000.000đ` thiếu Ủy nhiệm chi**, **bẫy cộng dồn nhiều hóa đơn `< 5 triệu` cùng ngày cùng nhà cung cấp đạt `>= 5.000.000đ`** (kể cả bù trừ hóa đơn điều chỉnh giảm theo Luật Thuế GTGT 2024 / NĐ 181/2025), chặn khớp mù hóa đơn ghi `Tiền mặt`, và xuất sổ 3 Sheet `_BangKe_DoiSoat_HoaDon_XML.xlsx` tách riêng thuế GTGT đầu vào (`TK 1331`) / đầu ra (`TK 33311`).
- **Chính Sách Miễn Phí Rộng Rãi & Gói Vé Quyết Toán 7 Ngày `49.000đ`:**
  - **Miễn phí vĩnh viễn sao kê `<= 30` dòng:** Xuất đủ 100% dòng ra Excel (`.xlsx`) & CSV miễn phí trọn đời (không cắt dòng, không trừ lượt dùng thử).
  - **Tặng 2 lượt Xuất Full Pro miễn phí:** Dùng thử xuất full không giới hạn số dòng cho cả chuẩn nhập khẩu MISA TT99/2025 & Bảng kê đối soát XML 3 Sheet.
  - **Bổ sung gói Vé Quyết Toán 7 Ngày chỉ `49.000đ` (`VS7D`)** bên cạnh Gói 1 Tháng (`129.000đ`), Gói 1 Năm (`399.000đ`) và Team 3 Máy (`899.000đ`) cấp Key VietQR tự động 24/7 trong 3 giây.
- **Giữ nguyên 100% cấu trúc 15/16 cột chuẩn nhập khẩu MISA Thông tư 99/2025 (`_MISA_Import.xlsx`), bắt chuẩn Số dư đầu kỳ kể cả khi đứng cạnh cột `Số dư khả dụng`, hiệu năng máy văn phòng 4GB RAM (`3.000` trang / `75.000` dòng) & Hạ cấp `v2.2.1` an toàn (`Zero Key Loss`).**
