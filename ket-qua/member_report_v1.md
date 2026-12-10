# Báo cáo kết quả cải thiện cá nhân sau Vòng 2 (`member_report_v1`)

- **Nhóm:** Nhom046 · **Lớp:** K5-L2
- **Công thức tính tỷ lệ đạt mục tiêu:** `(số vòng 2 - số vòng 1) / (mục tiêu - số vòng 1)`, giới hạn `[0, 1]`.

| Thành viên | Chỉ số theo dõi (đơn vị) | Vòng 1 | Mục tiêu | Vòng 2 *(cập nhật)* | Tỷ lệ đạt | Giải thích |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HieuNM** | Tỷ lệ cờ `checks.py` / 10 hộp (`L1_T`) | `2.17` | `<= 1.00` | *Chờ `r2_L1_T.csv` mới* | - | Đổi `K1`/`K2` theo `schedule_r2.csv` |
| **PhiLV** | Tỷ lệ cờ `checks.py` / 10 hộp (`L2_T`) | `3.03` | `<= 1.50` | *Chờ `r2_L2_T.csv` đúng frame `L2`* | - | Áp dụng `CR-02` & `CR-03` |
| **TuongLD** | Tỷ lệ cờ `checks.py` / 10 hộp (`L3_T`) | `1.97` | `<= 1.00` | *Chờ `r2_L3_T.csv`* | - | Rà cờ `E3`/`E6` |
| **BinhNT** | Số lỗi `E5` / 6 frame (`L4`) | `9` | `<= 2` | *Chờ `audit_log_r2.csv`* | - | Quét 4 góc phần tư `<= 50 m` (`CR-01`) |
| **DieuNH** | Tỷ lệ cờ `checks.py` / 10 hộp (`L5_T`) | `2.25` | `<= 1.00` | *Chờ `r2_L5_T.csv`* | - | Rà `E1`/`E2`/`E3` |
