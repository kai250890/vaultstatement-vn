## VaultStatement VN v2.3.1 — Ghép Cặp Tự Động 1 Key Dùng Chung `[1 .EXE + 1 Trình Duyệt Web]`, Tự Chuyển Trình Duyệt & Chuẩn Hóa Pháp Lý Web Công Khai

- **Ngày phát hành:** 2026-12-18
- **File cài đặt độc lập:** `VaultStatement_VN.exe` (Windows 64-bit thuần Rust Native `x86-64`, `3.2 MB` / `3,370,532 B`)
- **Chạy trực tiếp trên Trình duyệt (Mac / Windows):** `https://vn.vaultstatement.workers.dev` (Lõi Rust `wasm32` WebAssembly — chạy 100% nội bộ trên máy không cần cài `.exe`, `0 Byte` sao kê tải lên mạng)
- **SHA-256:** `EC4ABEF4B81AD581B19360A6C67E5C26E971379265E51D7CFDF001A1FF90DDD7`
- **MD5:** `6286CC975DD094B87BBB8E2EC6A0196A`

### Điểm Nâng Cấp Trong v2.3.1
- **Ghép Cặp Tự Động Đối Xứng `1 Key = 1 Phần Mềm .EXE + 1 Trình Duyệt Web` (`0` Mua 2 Lần):**
  - Dù kích hoạt mã `VSVN2.*` từ `VaultStatement_VN.exe` (mã `Chẵn` cố định theo Mainboard) hay từ trình duyệt Web (mã `Lẻ` lưu trên trình duyệt), khách chỉ cần copy dán cùng 1 chuỗi Key sang bên còn lại (bật mạng ~3 giây ở lần ghép đầu) để hệ thống tự gộp dùng chung **`[1 .exe + 1 Trình duyệt Web]`** giữ nguyên hạn gốc, sau đó rút mạng chạy **100% Offline**.
- **Bảo Vệ Khi Xóa Dữ Liệu / Đổi Trình Duyệt Web (`Tối đa 3 lần chuyển/suất` + Tự Thu Hồi Trình Duyệt Cũ):**
  - Nếu xóa sạch dữ liệu trình duyệt hoặc cài lại trình duyệt làm đổi mã Web, khách chỉ cần dán lại chuỗi `VSVN2.*` đã lưu để tự động chuyển sang trình duyệt mới (tối đa `3` lần/suất — trình duyệt cũ tự động hủy kích hoạt khi có mạng; riêng suất `.exe` khóa cố định theo Mainboard máy tính đầu tiên).
- **Chống Nhảy Mã Web Khi Cắm Màn Hình Rời & Lưu Bền Vững 3 Lớp:**
  - Loại bỏ độ phân giải màn hình và múi giờ khỏi thuật toán định danh Web (cắm/rút màn hình phụ hay đi công tác không bao giờ bị đổi mã), đồng thời đồng bộ hạt giống định danh qua 3 lớp (`localStorage` + `Cookie 400 ngày` + `IndexedDB`).
- **Minh Bạch Rõ Ràng Cho Khách Hàng & Chuẩn Hóa Pháp Lý Tiện Ích Web Công Khai:**
  - Hiển thị tách bạch **Mã Phần Cứng Mainboard (`.EXE` — Cố định vĩnh viễn)** vs **Mã Trình Duyệt Web**, bổ sung hộp giải thích minh bạch cơ chế dùng chung Key + nút **`📋 Copy Mã Key Bản Quyền`**, và chuẩn hóa trang Web công khai `vn.*` thuần tiện ích miễn phí (`<= 30` dòng + `2` lượt Full Pro) & cổng tải `.exe` (không đặt hàng/thanh toán trực tuyến trên website).
- **Hạ Cấp An Toàn (`Zero Key Loss`):** Giữ sẵn bản `v2.3.0` trong mục `Cập nhật / Hạ cấp` để quay về bất kỳ lúc nào mà không mất Key.
