# VaultStatement VN (`v2.0.2`) — Chuyển Sao Kê PDF Sang Excel & MISA Thông Tư 99/2025 (100% Offline)

<p align="center">
  <a href="https://vn.vaultstatement.workers.dev">
    <img src="./assets/og-vn.png" alt="VaultStatement VN v2.0.2 — Chuyển Sao Kê PDF Sang Excel & MISA Thông Tư 99/2025" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://vn.vaultstatement.workers.dev"><strong>🇻🇳 Dùng Thử Ngay Trên Trình Duyệt (15 Dòng Đầu)</strong></a> •
  <a href="https://vn.vaultstatement.workers.dev/VaultStatement_VN.exe"><strong>⬇ Tải VaultStatement_VN.exe (902.5 KB)</strong></a> •
  <a href="https://github.com/kai250890/vaultstatement-vn/releases/latest"><strong>📦 Bản Phát Hành & Mã Băm SHA-256</strong></a>
</p>

---

## Giải Pháp Chuyên Biệt Cho Kế Toán Nội Bộ, Đại Lý Thuế & Doanh Nghiệp Việt Nam

Cuối kỳ quyết toán, việc đưa các file sao kê PDF của doanh nghiệp lên các trang web chuyển đổi online tiềm ẩn rủi ro **lộ Số tài khoản, Số dư, danh sách nhà cung cấp và doanh thu thật**, trong khi copy thủ công sang Excel thường bị **gãy dòng diễn giải, vắt trang, đảo ngược ngày (Techcombank) hoặc lệch cột Nợ/Có**.

**VaultStatement VN (`v2.0.2`)** là phần mềm Windows 64-bit độc lập gọn nhẹ (`902.5 KB`, bấm đúp chạy ngay không cần cài đặt, **tắt Wi-Fi / rút dây mạng vẫn hoạt động 100%**):

- **🇻🇳 Xuất thẳng chuẩn nhập khẩu MISA (`_MISA_Import.xlsx`):**
  - Tự động tách sẵn 2 Sheet **`Thu_tien_gui`** & **`Chi_tien_gui`** + bảng **`Kiem_Toan_HD_MISA`**.
  - Định khoản gợi ý chuẩn **Thông tư 99/2025/TT-BTC** (TK tiền gửi `1121/1122`, lương `334`, phí ngân hàng `6427`, thuế `333`).
  - Tự động gắn cờ rà soát các khoản chi **`>= 5.000.000đ`** và cộng dồn cùng nhà cung cấp trong ngày theo **Luật Thuế GTGT 2024 (`NĐ 181/2025 & 320/2025`)**.
- **⚡ Cân mượt Sao kê Siêu Lớn (`1.000+ Trang / 30.000+ Dòng`):**
  - Bóc tách 1.000 trang sao kê doanh nghiệp trong **chưa đầy 5 giây**, gộp nối tiếp nhiều file PDF tháng/quý thành sổ cái cả năm.
  - Toán học số nguyên `BigInt` kiểm toán công thức `Số dư đầu - Ghi Nợ + Ghi Có = Số dư cuối` chính xác tuyệt đối tới từng đồng (sai lệch 1 đồng báo đỏ ngay!).
- **🛡️ Đốt Phẳng PDF Bảo Mật (`Zero-Trace`):**
  - Khoanh đen che STK, SĐT, Email, CCCD/MST hoặc số dư rồi **đốt phẳng (rasterize)** thành ảnh pixel, triệt tiêu 100% lớp văn bản ẩn bên dưới.

---

## Tải Bộ Cài Độc Lập & Kiểm Tra Mã Băm (`v2.0.2`)

> **Lưu ý:** Kho lưu trữ này là cổng phân phối file thực thi chính thức, đối chiếu mã băm an toàn và tiếp nhận yêu cầu mẫu sao kê ngân hàng mới cho **VaultStatement VN**. Phần mềm có sẵn chế độ dùng thử miễn phí không giới hạn thời gian (15 dòng / 1 trang đốt PDF).

| File thực thi | Hệ điều hành | Dung lượng | Mã băm `MD5` | Mã băm `SHA-256` |
| :--- | :--- | :--- | :--- | :--- |
| [`VaultStatement_VN.exe`](https://vn.vaultstatement.workers.dev/VaultStatement_VN.exe) | Windows 10/11 (64-bit, Chạy ngay) | `902.5 KB` (`924,196 B`) | `06ACD36DE8E4FF511EA07AB0DE4935F8` | `9228BB1EE2232623AA3D47808AA683B2CEEF277A2EECD5CB52959BEFE559A198` |

Kiểm tra nhanh trên Windows PowerShell:
```powershell
Get-FileHash .\VaultStatement_VN.exe -Algorithm SHA256
Get-FileHash .\VaultStatement_VN.exe -Algorithm MD5
```

### Hướng dẫn giữ file khi tải trên Microsoft Edge (Lần đầu)
Do `VaultStatement_VN.exe` là file thực thi độc lập siêu gọn nhẹ (`902 KB`, không kèm trình cài đặt rác bên thứ ba):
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

