# VaultStatement VN (`v2.5.0`) — Chuyển Sao Kê PDF Sang MISA TT99/2025, Tách Lô POS/Ví MDR, Bù Trừ TK 1388 & Đối Soát Hóa Đơn .XML 2027 (Rust WASM + Native x64, 100% Offline)

<p align="center">
  <a href="https://vn.vaultstatement.workers.dev">
    <img src="./assets/og-vn.png" alt="VaultStatement VN v2.5.0 — Chuyển Sao Kê PDF Sang Excel, MISA TT99/2025 & Đối Soát Hóa Đơn XML" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://vn.vaultstatement.workers.dev"><strong>🇻🇳 Mở Dùng Ngay Trên Trình Duyệt (Miễn Phí &lt;= 30 Dòng + Tặng 2 Lượt Full Pro)</strong></a> •
  <a href="https://vn.vaultstatement.workers.dev/VaultStatement_VN.exe"><strong>⬇ Tải VaultStatement_VN.exe (3.35 MB)</strong></a> •
  <a href="https://github.com/kai250890/vaultstatement-vn/releases/latest"><strong>📦 Bản Phát Hành & Mã Băm SHA-256</strong></a>
</p>

---

## Giải Pháp Chuyên Biệt Cho Kế Toán Nội Bộ, Đại Lý Thuế & Doanh Nghiệp Việt Nam

Cuối kỳ quyết toán, việc đưa các file sao kê PDF của doanh nghiệp lên các trang web chuyển đổi online tiềm ẩn rủi ro **lộ Số tài khoản, Số dư, danh sách nhà cung cấp và doanh thu thật**, trong khi copy thủ công sang Excel thường bị **gãy dòng diễn giải, vắt trang, đảo ngược ngày (Techcombank) hoặc lệch cột Nợ/Có**.

**VaultStatement VN (`v2.5.0`)** chạy **100% Offline trực tiếp ngay trên trình duyệt (Windows & MacBook qua lõi Rust WebAssembly)** VÀ có bản **thuần mã máy Windows 64-bit độc lập** (`3.35 MB`, không cần `.NET`, bấm đúp chạy ngay không cần cài đặt, **tắt Wi-Fi / rút dây mạng vẫn hoạt động 100%**):

- **💳 Tách Lô Quyết Toán POS / Ví `T+1` Đã Trừ Phí MDR & Bù Trừ `1-1` Cặp UNC Lỗi + Hoàn Trả `TK 1388` (`Mới trên v2.5.0`):**
  - Tự tách riêng các khoản quyết toán lô POS / Ví điện tử (`POS365`, `VNPAY`, `MoMo`, `ShopeePay`, `ZaloPay`, `Payoo`, `mPOS`) giúp kế toán bán lẻ/F&B đối chiếu doanh thu gộp trước phí MDR mà không lẫn với khách lẻ quét QR; tự ghép `1-1` cặp lệnh chi lỗi + NH hoàn trả trong ngày vào **`TK 1388`** tự triệt tiêu `0đ` (không cộng dồn oan ngưỡng `>= 5.000.000đ`/ngày và không khớp nhầm vào UNC Hóa đơn `.XML`).
  - Bổ sung kiểm tra Ngày lập `<NLap>` vs Ngày ký số `<SigningTime>` CKS người bán lệch kỳ tháng/năm hoặc ký chậm `>= 5` ngày (`NĐ 70/2025`, `NĐ 254/2026` & `NĐ 310/2025`) và cập nhật `CV 21279/BTC-CST` (`25/12/2026`) cho mốc thuế GTGT `10%` từ `01/01/2027` (hỗ trợ cả `<TSuat>KHAC:8%</TSuat>` QĐ 1450/1510).
- **🔁 Chống Trùng Vân Tay Khi Gộp Sao Kê Chồng Ngày & Cảnh Báo Kép Hoàn Phí NH (`TK Có 6427`):**
  - Khóa vân tay `Ngày + Mã CT + Số tiền + Số dư chạy` bắt chính xác dòng lặp khi gộp nhiều file sao kê chồng ngày (tự lật chuẩn sao kê ngược thời gian & file chọn lệch thứ tự, `0` báo trùng oan 2 khách CK trùng tiền cùng ngày, `0` tự xóa âm thầm, có nút loại 1 chạm + Hoàn tác chốt khớp 4 số tổng kỳ); tự định khoản hoàn phí NH vào `TK Có 6427` kèm cảnh báo kép trên MISA TT99/2025.
- **🔗 Ghép Cặp Tự Động `1 Key = 1 Phần Mềm .EXE + 1 Trình Duyệt Web`:**
  - Chỉ cần dán cùng 1 mã `VSVN2.*` sang bên còn lại để tự động ghép dùng chung cả `[1 .exe + 1 Trình duyệt Web]` giữ nguyên hạn gốc (tự chuyển sang trình duyệt mới tối đa `3` lần nếu xóa cache/đổi trình duyệt, tự thu hồi trình duyệt cũ & chống nhảy mã khi cắm màn hình rời).
- **🎁 Miễn Phí Vĩnh Viễn Sao Kê `<= 30` Dòng + Tặng `2` Lượt Xuất Full Pro:**
  - Sao kê từ `30` dòng trở xuống được xuất đủ 100% ra Excel & CSV **miễn phí trọn đời** ngay trên Web hoặc `.exe`, tặng kèm **2 lượt Xuất Full Pro** (gồm cả file nhập khẩu MISA TT99 & Sổ đối soát XML).
- **🧾 Tab 3 — Gộp Hóa Đơn Điện Tử `.XML / .ZIP` (NĐ 70 & TT 32/2025) & Bắt Lỗi Thuế GTGT `8%` Năm 2027 (`CV 20931/BTC-CST`):**
  - Kéo thả hàng trăm file `.xml` hoặc `.zip` (MISA, Viettel, VNPT, Mẫu `7` TMĐT `7K27X...`) để đối soát chéo 2 pha với Sao kê PDF bắt gọn hóa đơn lẻ `>= 5.000.000đ` thiếu UNC, **bẫy cộng dồn cùng ngày cùng NCC `>= 5.000.000đ`** (Luật GTGT 2024, NĐ 181/2025, NĐ 320/2025 & NĐ 441/2026), cảnh báo hóa đơn từ **`01/01/2027`** còn xuất nhầm GTGT `8%` (CV `20931/BTC-CST`) và xuất sổ 3 Sheet `_BangKe_DoiSoat_HoaDon_XML.xlsx`.

- **⚠️ Bắt Lệch Số Dư Tới Từng `1đ` & Thanh Lọc Nhanh Phí NH / Lãi TG / Hoàn Tiền:**
  - Tự động tô đỏ dòng sai lệch công thức số dư kèm nhãn độ lệch chính xác (`⚠ Lệch +1đ`, `⚠ Lệch -15.000đ`), có sẵn nút thử **Bẫy Lệch Số Dư (`1đ & Hoàn`)** ngay màn hình đầu và thanh chip lọc 1 chạm **Phí NH (`TK 6427`)**, **Lãi TG (`TK 515`)**, **Hoàn tiền / Đảo GD**, **Có Mã ĐH/QR**.
- **🔎 Tách riêng Mã Đơn Hàng / Mã QR bằng Regex ra Cột D (`VLOOKUP` / `XLOOKUP`):**
  - Chuẩn hóa bộ mẫu 1 chạm cho kế toán bán lẻ / F&B / TMĐT (`VietQR / SePay / VNPay`, `KiotViet / Sapo / POS365 / HĐ`, `Shopee / TikTok Shop / GHN`, `Mã tham chiếu NH`), chọn nhóm tự động lọc bảng ngay tức thì, không che nhầm mã đơn dài (`HD26...`, `SEVQR-...`) và hiện sẵn thẻ cấu hình mặc định ngay màn hình đầu mở lên chạy thẳng.
- **🚀 Lõi Thuần Native `x86-64` Siêu Tốc & Bảo Mật:**
  - Biên dịch trực tiếp toàn bộ bộ bóc tách PDF, kiểm toán số dư `128-bit` và bộ xuất Excel/MISA ra mã máy 64-bit — **nhanh hơn 22–28%** so với các thế hệ trước.
- **🇻🇳 Xuất thẳng chuẩn nhập khẩu MISA (`_MISA_Import.xlsx`):**
  - Tự động tách sẵn 2 Sheet **`Thu_tien_gui`** & **`Chi_tien_gui`** + bảng **`Kiem_Toan_HD_MISA`**.
  - Định khoản gợi ý chuẩn **Thông tư 99/2025/TT-BTC** (TK tiền gửi `1121/1122`, lương `334`, phí ngân hàng `6427`, thuế `333`).
  - Tự động gắn cờ rà soát các khoản chi **`>= 5.000.000đ`** và cộng dồn cùng nhà cung cấp trong ngày theo **Luật Thuế GTGT 2024 (`NĐ 181/2025 & 320/2025`)**.
- **⚡ Cân mượt Sao kê Siêu Lớn (`1.000+ Trang / 30.000+ Dòng`):**
  - Bóc tách 1.000 trang sao kê doanh nghiệp trong **3.6 giây**, xuất 25.000 dòng MISA TT99 trong **0.91 giây**, gộp nối tiếp 1.200 trang / 30.000 dòng thành sổ cái cả năm.
  - Toán học số nguyên `128-bit` kiểm toán công thức `Số dư đầu - Ghi Nợ + Ghi Có = Số dư cuối` chính xác tuyệt đối tới từng đồng (sai lệch 1 đồng báo đỏ ngay!).
- **🛡️ Đốt Phẳng PDF Bảo Mật (`Zero-Trace`):**
  - Khoanh đen che STK, SĐT, Email, CCCD/MST hoặc số dư rồi **đốt phẳng (rasterize)** thành ảnh pixel, triệt tiêu 100% lớp văn bản ẩn bên dưới.

---

## Tải Bộ Cài Độc Lập & Kiểm Tra Mã Băm (`v2.5.0`)

> **Lưu ý:** Kho lưu trữ này là cổng phân phối file thực thi chính thức, đối chiếu mã băm an toàn và tiếp nhận yêu cầu mẫu sao kê ngân hàng mới cho **VaultStatement VN**. Tiện ích Web & bản `.exe` miễn phí vĩnh viễn cho sao kê `<= 30` dòng + tặng `2` lượt Xuất Full Pro.

| File thực thi | Hệ điều hành | Dung lượng | Mã băm `MD5` | Mã băm `SHA-256` |
| :--- | :--- | :--- | :--- | :--- |
| [`VaultStatement_VN.exe`](https://vn.vaultstatement.workers.dev/VaultStatement_VN.exe) | Windows 10/11 (64-bit, Thuần Native) | `3.35 MB` (`3,507,748 B`) | `45F2C1B0CDC915005E5FC81E42F12478` | `CE6F2B311A94D579D2451406C10C8D5450ED5F9D3DBBD59E6B89A61CA298561D` |

Kiểm tra nhanh trên Windows PowerShell:
```powershell
Get-FileHash .\VaultStatement_VN.exe -Algorithm SHA256
Get-FileHash .\VaultStatement_VN.exe -Algorithm MD5
```

### Hướng dẫn giữ file khi tải trên Microsoft Edge (Lần đầu)
Do `VaultStatement_VN.exe` là file thực thi thuần 64-bit độc lập gọn nhẹ (`3.2 MB`, không kèm trình cài đặt rác bên thứ ba):
1. Nếu trình duyệt Edge báo *"VaultStatement_VN.exe thường không được tải xuống"*, bấm biểu tượng **`•••` ➔ Giữ (Keep) ➔ Hiển thị thêm ➔ Giữ lại bằng mọi giá (Keep anyway)**.
2. Lần đầu mở trên Windows, nếu SmartScreen hỏi xác nhận, bấm **More info (Thông tin thêm) ➔ Run anyway** sau khi đối chiếu đúng mã `MD5 / SHA-256` ở bảng trên.

---

## Chuyên Đề Hướng Dẫn Kế Toán
- [Chuyển Sao Kê Ngân Hàng PDF Sang MISA Thông Tư 99/2025](https://vn.vaultstatement.workers.dev/chuyen-sao-ke-pdf-sang-misa)
- [Chuyển Sao Kê Vietcombank, Techcombank, MB, BIDV, ACB Sang Excel](https://vn.vaultstatement.workers.dev/chuyen-sao-ke-ngan-hang-sang-excel)
- [Cách Che Số Tài Khoản & Đốt Phẳng Sao Kê PDF Bảo Mật](https://vn.vaultstatement.workers.dev/che-thong-tin-sao-ke-pdf)

## Hỗ Trợ Kỹ Thuật & Góp Ý Mẫu Sao Kê Mới (24/7)
- **GitHub Issues:** Mở Issue tại kho này nếu gặp biểu mẫu sao kê ngân hàng đặc thù cần bổ sung (lưu ý chỉ đính kèm file mẫu giả lập hoặc đã đốt che thông tin nhạy cảm).
- **Email:** `vaultstatement.help@gmail.com` • **Telegram Bot 24/7:** [`@vault_statement_support_bot`](https://t.me/vault_statement_support_bot)
