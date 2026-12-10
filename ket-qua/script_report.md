# Báo cáo đánh giá Script kiểm lỗi (`script_report`)

- **Script:** [checks.py](checks.py) (7 luật: `R_DAY`, `R_SIZE`, `R_PTS`, `R_OVERLAP`, `R_ASPECT`, `R_Z_RANGE`, `R_OCCLUDED_PTS`)

## 1. Kết quả chạy `checks.py` trên snapshot T Vòng 1 (đã có)

| Phần việc | Snapshot | Số cuboid (`<= 50 m`) | Số cờ phát hiện |
| :--- | :--- | ---: | ---: |
| L1 | `r1_L1_T.csv` | 83 | 18 |
| L2 | `r1_L2_T.csv` | 66 | 20 |
| L3 | `r1_L3_T.csv` | 76 | 15 |
| L4 | `r1_L4_T.csv` | 29 | 6 |
| L5 | `r1_L5_T.csv` | 80 | 18 |
| **Tổng** | **5 phần việc** | **334** | **77** |

## 2. Recall / Precision Vòng 1 (`script_eval.py --round 1`)
- *[CẬP NHẬT SAU KHI ĐỦ `r1_L*_K1.csv`, `r1_L*_K2.csv` và `audit_log_r1.csv`]*
- Ghi rõ `recall = tử số / mẫu số`, `precision = tử số / mẫu số`, giải thích nếu có giá trị `null` (mẫu số = 0) và phân tích ca cờ nhầm (`khop_audit=0`).

## 3. Recall / Precision Vòng 2 (`script_eval.py --round 2`)
- *[CẬP NHẬT SAU KHI XONG VÒNG 2]*
