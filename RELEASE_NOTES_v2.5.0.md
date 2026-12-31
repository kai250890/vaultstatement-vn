## VaultStatement VN v2.5.0 — Tách Lô Quyết Toán POS/Ví T+1 Đã Trừ Phí MDR, Bù Trừ 1-1 Cặp UNC Lỗi + Hoàn Trả TK 1388 & Đối Soát Ngày Ký Số CKS XML 2027

- **Ngày phát hành:** 2026-12-31
- **File cài đặt độc lập:** `VaultStatement_VN.exe` (Windows 64-bit thuần Rust Native `x86-64`, `3.35 MB` / `3,507,748 B`)
- **Chạy trực tiếp trên Trình duyệt (Mac / Windows):** `https://vn.vaultstatement.workers.dev` (Lõi Rust `wasm32` WebAssembly — chạy 100% nội bộ trên máy không cần cài `.exe`, `0 Byte` sao kê tải lên mạng)
- **SHA-256:** `CE6F2B311A94D579D2451406C10C8D5450ED5F9D3DBBD59E6B89A61CA298561D`
- **MD5:** `45F2C1B0CDC915005E5FC81E42F12478`

### Điểm Nâng Cấp Trong v2.5.0
- **Tách Riêng Dòng Tiền Quyết Toán Lô POS / Ví Điện Tử `T+1` Đã Trừ Phí MDR:**
  - Tự động nhận diện các dòng báo Có quyết toán gộp phiên thẻ/ví (`POS365`, `mPOS`, `NextPay`, `VNPAY`, `MoMo`, `ShopeePay`, `ZaloPay`, `Payoo`, `VietQR Merchant` — loại trừ chuyển khoản P2P khách lẻ & sàn TMĐT) thành nhóm **`Thu lô POS / Ví (T+1 MDR)`** kèm chip lọc nhanh **`💳 Lô POS/Ví MDR`** và dòng kiểm toán riêng trên `Kiem_Toan_HD_MISA` (giữ `TK Có 131` tương thích nhập khẩu MISA 100% và nhắc kế toán ghi nhận đủ doanh thu gộp trước phí + tách phí MDR theo hóa đơn đơn vị trung gian thanh toán).
- **Ghép Cặp `1-1` Lệnh Chi Lỗi + Ngân Hàng Hoàn Trả Cùng Ngày (`TK 1388` Tự Triệt Tiêu `0đ`):**
  - Tự động ghép `1-1` cặp `(Ghi Nợ lệnh chi lỗi + Ghi Có ngân hàng hoàn trả cùng ngày, khớp tuyệt đối số tiền)` vào tài khoản trung gian **`TK 1388`** ở cả 2 chiều `Chi_tien_gui` (`Nợ 1388 / Có 1121`) & `Thu_tien_gui` (`Nợ 1121 / Có 1388`) tự triệt tiêu `0đ`.
  - Tự động **loại khoản chi lỗi đã hoàn khỏi tổng cộng dồn ngày `>= 5.000.000đ`** (NĐ `181/2025`, `320/2025` & `441/2026` — không cảnh báo nhầm khi kế toán chuyển lại lệnh đúng lần 2) và **loại khỏi nguồn khớp UNC ở Tab 3 Hóa đơn `.XML`** (chặn tình trạng lệnh lỗi đã bị trả về nhưng vẫn khớp nhầm vào hóa đơn mua vào).
- **Đối Soát Ngày Lập `<NLap>` vs Ngày Ký Số `<SigningTime>` CKS Người Bán & Cập Nhật Thuế GTGT 2027:**
  - **Tab 3 Hóa đơn `.XML` (`NĐ 70/2025`, `NĐ 254/2026` & `NĐ 310/2025`, XSD `QĐ 1450 & 1510/QĐ-TCT`):** Tách riêng chữ ký số `<NBan>`, quy đổi chuẩn múi giờ Việt Nam `GMT+7` và cảnh báo các hóa đơn có ngày ký số lệch kỳ tháng/năm với ngày lập, ký lùi trước ngày lập hoặc ký chậm `>= 5` ngày (`0` báo nhầm cuối tuần 1–4 ngày cùng tháng).
  - **Công văn `21279/BTC-CST` (`25/12/2026`) & `CV 20931/BTC-CST` (`NQ 204/2025/QH15`):** Cập nhật căn cứ kiểm tra hóa đơn lập từ **`01/01/2027`** xuất nhầm thuế suất GTGT `8%` (hỗ trợ cả định dạng `<TSuat>KHAC:8%</TSuat>` trên VNPT/BKAV/FAST/SAP).
- **Hạ Cấp An Toàn (`Zero Key Loss`):** Giữ sẵn bản `v2.4.0` trong mục `Cập nhật / Hạ cấp` để quay về bất kỳ lúc nào mà không mất Key.
