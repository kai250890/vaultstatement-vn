## VaultStatement VN v2.4.0 — Chống Trùng Vân Tay Khi Gộp Sao Kê Chồng Ngày, Cảnh Báo Kép Đảo GD + Phí NH TK 6427 & Cập Nhật Pháp Lý Thuế 2027

- **Ngày phát hành:** 2026-12-25
- **File cài đặt độc lập:** `VaultStatement_VN.exe` (Windows 64-bit thuần Rust Native `x86-64`, `3.28 MB` / `3,440,676 B`)
- **Chạy trực tiếp trên Trình duyệt (Mac / Windows):** `https://vn.vaultstatement.workers.dev` (Lõi Rust `wasm32` WebAssembly — chạy 100% nội bộ trên máy không cần cài `.exe`, `0 Byte` sao kê tải lên mạng)
- **SHA-256:** `59F177A54B61C99FFA35E9F106532C9BFCEB1F4224A598BC0EF9E44076BF1D53`
- **MD5:** `42C40416A3A493D784BAD81079254326`

### Điểm Nâng Cấp Trong v2.4.0
- **Chống Trùng Vân Tay Khi Gộp Sao Kê Chồng Ngày (`0` Báo Trùng Oan, `0` Tự Xóa Âm Thầm):**
  - Khi nạp gộp nhiều file sao kê PDF bị chồng ngày (VD: `01/11–30/11` + `01/11–15/12`), hệ thống tự lật chuẩn chiều thời gian (kể cả sao kê Techcombank ngược ngày hoặc chọn file ngược thứ tự) và khóa vân tay **`Ngày + Mã tham chiếu NH + Số tiền + Số dư sau giao dịch`** để phân biệt chính xác dòng lặp kỳ trước với 2 khách chuyển trùng số tiền cùng ngày hay số chứng từ lặp theo tháng.
  - Giữ nguyên 100% dòng gốc kèm nhãn **`⚠ Trùng kỳ trước`**, hỗ trợ nút **`🧹 Loại N dòng trùng đã gắn cờ`** + **`↩ Hoàn tác`** (bảo toàn cả nội dung kế toán đã sửa trực tiếp trên bảng) để khóa khớp 100% cả 4 số tổng kỳ (`Dư đầu - Tổng Chi + Tổng Thu = Dư cuối`).
- **Cảnh Báo Kép Dòng Giao Dịch Đảo / Hoàn Phí Ngân Hàng Gộp 1 Dòng (`TK Có 6427`):**
  - Giữ nguyên tắc `1 dòng PDF gốc = 1 dòng Excel/MISA`, tự định khoản các dòng hoàn/trả lại phí dịch vụ ngân hàng vào **`TK Có 6427`** kèm cảnh báo kép ở ghi chú kiểm tra thuế để tránh hạch toán trùng phí 2 lần, đồng thời tách biệt chính xác với lãi tiền gửi (`TK 515`) và chi hoàn tiền khách hàng (`TK 131`).
- **Cập Nhật Pháp Lý Kế Toán & Thuế Việt Nam Chuyển Giao Năm 2027:**
  - **Công văn `20931/BTC-CST` (`22/12/2026`):** Tự động gắn cờ cảnh báo **`⚠ GTGT 8% 2027`** trên Tab 3 & Sheet `Rui_Ro_Thue_5Trieu` đối với Hóa đơn điện tử `.XML` lập từ **`01/01/2027`** nhưng vẫn xuất thuế suất `8%` (khi chính sách giảm 2% GTGT theo NQ `204/2025/QH15` & NĐ `174/2025/NĐ-CP` hết hiệu lực `31/12/2026` quay về `10%`, tự miễn trừ hóa đơn điều chỉnh/thay thế kỳ 2025–2026 và hóa đơn đa thuế suất `10%+5%` / `KCT`).
  - **Nghị định `70/2025/NĐ-CP` & Thông tư `32/2025/TT-BTC`:** Hỗ trợ đầy đủ ký hiệu hóa đơn điện tử Mẫu số `7` TMĐT (`7K27X...`) và đối soát UNC 2 pha ưu tiên khớp đích danh Số hóa đơn.
  - **Nghị định `441/2026/NĐ-CP` (`14/12/2026`) sửa đổi NĐ `320/2025/NĐ-CP` & NĐ `181/2025/NĐ-CP`:** Đồng bộ hướng dẫn kiểm tra chứng từ thanh toán không dùng tiền mặt `>= 5.000.000đ` cho cả thuế GTGT và thuế TNDN trên MISA **Thông tư `99/2025/TT-BTC`**.
- **Gia Cố Bảo Mật Lõi Rust/WASM:** Chống tràn 32-bit gói nén `.ZIP`, khóa chẵn/lẻ mã thiết bị trên Web `.WASM`, khóa `pdf_sha256` trên bộ đệm xuất nhanh và bộ lọc chống treo ReDoS Regex tùy chỉnh.
- **Hạ Cấp An Toàn (`Zero Key Loss`):** Giữ sẵn bản `v2.3.1` trong mục `Cập nhật / Hạ cấp` để quay về bất kỳ lúc nào mà không mất Key.
