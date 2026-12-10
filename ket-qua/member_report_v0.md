# Báo cáo mục tiêu cá nhân trước Vòng 2 (`member_report_v0`)

- **Nhóm:** Nhom046 · **Lớp:** K5-L2
- **Nguyên tắc đo:** Giữ cùng định nghĩa, đơn vị và cơ sở so sánh giữa Vòng 1 và Vòng 2 để tính tỷ lệ đạt mục tiêu (7 điểm cải thiện).

| Thành viên | Phần việc | Chỉ số theo dõi (đơn vị) | Kết quả Vòng 1 | Mục tiêu Vòng 2 | Hành động áp dụng |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **HieuNM** | L1 (`T`), L4 (`K2`), L5 (`K1`) | Tỷ lệ cờ `checks.py` trên 10 hộp (`r*_L1_T`) | `18 / 83` = `2.17` cờ / 10 hộp | `<= 1.00` cờ / 10 hộp | Chạy `checks.py` làm cổng QC và rà đáy/kích thước trước khi lưu `T` |
| **PhiLV** | L2 (`T`), L1 (`K1`), L5 (`K2`) | Tỷ lệ cờ `checks.py` trên 10 hộp (`r*_L2_T`) | `20 / 66` = `3.03` cờ / 10 hộp | `<= 1.50` cờ / 10 hộp | Áp dụng `CR-02` & `CR-03`, kiểm kỹ `rule_day` và `rule_size` trước khi chuyền |
| **TuongLD** | L3 (`T`), L2 (`K1`), L1 (`K2`) | Tỷ lệ cờ `checks.py` trên 10 hộp (`r*_L3_T`) | `15 / 76` = `1.97` cờ / 10 hộp | `<= 1.00` cờ / 10 hộp | Kiểm lại các hộp ít điểm (`E6`) và kích thước (`E3`) bằng `checks.py` |
| **BinhNT** | L4 (`T`), L3 (`K1`), L2 (`K2`) | Số lỗi `E5` bỏ sót trên 6 frame (`audit_log`) | `9` lỗi `E5` / 6 frame (`L4`) | `<= 2` lỗi `E5` / 6 frame | Quét đủ 4 góc phần tư trong `<= 50 m` theo `CR-01` trước khi lưu `T` |
| **DieuNH** | L5 (`T`), L4 (`K1`), L3 (`K2`) | Tỷ lệ cờ `checks.py` trên 10 hộp (`r*_L5_T`) | `18 / 80` = `2.25` cờ / 10 hộp | `<= 1.00` cờ / 10 hộp | Rà `E1` (`Bus`/`Truck`), `E2`, `E3` trước khi xuất `r2_L5_T.csv` |
