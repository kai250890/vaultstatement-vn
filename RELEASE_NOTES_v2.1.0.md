# VaultStatement VN v2.1.0 — Lõi Thuần Native x64

- **Ngày phát hành:** 2026-12-04
- **Tệp thực thi:** `VaultStatement_VN.exe` (Windows 64-bit thuần mã máy độc lập, `3.0 MB` / `3,088,932 B`)
- **SHA-256:** `BF108F93D8F8BB4E174726CC3F62BC03A007B96F129EB950C12217AF70831B26`
- **MD5:** `2A61DFBB850A5969DEDD45B3674EF8FD`

## Nâng cấp nổi bật ở v2.1.0
- **Kiến trúc Thuần Native `x86-64`:** Toàn bộ bộ bóc tách PDF, kiểm toán số dư số nguyên `128-bit`, xuất Excel đối soát, xuất chuẩn MISA Thông tư 99/2025/TT-BTC (`Thu_tien_gui` & `Chi_tien_gui` + rà ngưỡng 5 triệu NĐ 181/320) và kiểm định bản quyền ECDSA P-256 được biên dịch trực tiếp thành 1 tệp mã máy 64-bit độc lập (không cần `.NET`, `0%` logic lõi trong kịch bản trình duyệt).
- **Tốc độ xử lý nhanh hơn 22–28%:** Bóc tách & kiểm toán 1.000 trang / 25.000 dòng chỉ trong `3.60s`, xuất 25.000 dòng MISA TT99 `.xlsx` chỉ `0.91s`.
- **Nâng cấp giữ nguyên 100% Bản quyền cũ (`Zero Key Loss`):** Tự động nhận lại mã `VSVN2.*` đã kích hoạt trên máy ngay khi mở lên.
- **Thu hồi bản cũ:** Toàn bộ tệp nhị phân `v2.0.0`, `v2.0.1` và `v2.0.2` đã được thu hồi khỏi kệ công khai (chỉ giữ lại nhật ký thay đổi).
