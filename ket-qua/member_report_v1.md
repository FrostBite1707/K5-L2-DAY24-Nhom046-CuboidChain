# Báo cáo kết quả cải thiện cá nhân sau Vòng 2 (`member_report_v1`)

- **Nhóm:** Nhom046 · **Lớp:** K5-L2
- **Công thức tính tỷ lệ đạt mục tiêu:** `(số vòng 2 - số vòng 1) / (mục tiêu - số vòng 1)`, giới hạn `[0, 1]`.

| Thành viên | Chỉ số theo dõi (đơn vị) | Vòng 1 | Mục tiêu | Vòng 2 | Tỷ lệ đạt | Giải thích |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **HieuNM** | Tỷ lệ cờ `checks.py` / 10 hộp (`L1_T`) | `2.17` (`18/83`) | `<= 1.00` | `2.17` (`18/83`) | **0.00** | Đổi `K1`/`K2` (`TuongLD`↔`PhiLV`), chưa hạ thêm cờ `E2`/`E3` trên `L1_T` |
| **PhiLV** | Tỷ lệ cờ `checks.py` / 10 hộp (`L2_T`) | `3.03` (`20/66`) | `<= 1.50` | `0.00` (`0/66`) | **1.00** | Áp dụng cổng QC `checks.py`, xử lý sạch 20 cờ trước khi chuyền |
| **TuongLD** | Tỷ lệ cờ `checks.py` / 10 hộp (`L3_T`) | `1.97` (`15/76`) | `<= 1.00` | `1.97` (`15/76`) | **0.00** | Số hộp và số cờ `E2`/`E3` giữ nguyên |
| **BinhNT** | Số lỗi `E5` / 6 frame (`L4`) | `9` | `<= 2` | `0` | **1.00** | Áp dụng `CR-01` quét 4 góc phần tư, tăng từ 29 lên 34 hộp, hết sót `E5` |
| **DieuNH** | Tỷ lệ cờ `checks.py` / 10 hộp (`L5_T`) | `2.25` (`18/80`) | `<= 1.00` | `2.57` (`18/70`) | **0.00** | Xóa 10 hộp dư (80→70), số cờ giữ nguyên 18 nên tỷ lệ trên 10 hộp tăng |

- **Trung bình toàn nhóm:** `(0.00 + 1.00 + 0.00 + 1.00 + 0.00) / 5 = 0.40` (`40%`, tương ứng `2.80 / 7.00` điểm cải thiện).
