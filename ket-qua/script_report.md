# Báo cáo đánh giá Script kiểm lỗi (`script_report`)

- **Script:** [checks.py](checks.py) (7 luật: `R_DAY`, `R_SIZE`, `R_PTS`, `R_OVERLAP`, `R_ASPECT`, `R_Z_RANGE`, `R_OCCLUDED_PTS`)

## 1. Kết quả chạy `checks.py` trên snapshot T (Vòng 1 → Vòng 2)

| Phần việc | Vòng 1 (`r1_*_T`) | Vòng 2 (`r2_*_T`) | Ghi chú |
| :--- | :---: | :---: | :--- |
| L1 | `18 / 83` cuboid | `18 / 83` cuboid | Chưa xử lý hết cờ `E2`/`E3` |
| L2 | `20 / 66` cuboid | **`0 / 66` cuboid** | Đã xử lý sạch toàn bộ cờ qua cổng QC |
| L3 | `15 / 76` cuboid | `15 / 76` cuboid | Giữ nguyên số cờ |
| L4 | `6 / 29` cuboid | `8 / 34` cuboid | Thêm 5 hộp mới sau `CR-01`, phát sinh thêm 2 cờ |
| L5 | `18 / 80` cuboid | `18 / 70` cuboid | Xóa 10 hộp dư/nhiễu |
| **Tổng** | **77 / 334** | **59 / 329** | Giảm `18` cờ (`-23.4%`) |

## 2. Recall / Precision Vòng 1 (`script_eval_r1.json`)
Chạy trên 10 snapshot `_T` và `_K1` (`L1`–`L5`) đối chiếu [audit_log_r1.csv](audit_log_r1.csv):
- **Tổng hợp:** `khop = 1`, `audit_so_duoc = 22`, `co = 145`, `recall = 1/22 = 0.045` (4.5%), `precision_toi_thieu = 1/145 = 0.007` (0.7%).
- **Ngoài mẫu:** `audit_ngoai_mau = {"E5": 14}` (14 dòng `E5` thêm hộp mới không có `box_id` cũ ở bản trước để nối).
- **Theo mã lỗi:**
  - `E1`: `audit = 3`, `co = 0`, `khop = 0`, `recall = 0/3 = 0.0`, `precision = null` (mẫu số `co = 0` do `R_OCCLUDED_PTS` không gắn cờ ca `Bus`).
  - `E2`: `audit = 1`, `co = 103`, `khop = 1`, `recall = 1/1 = 1.0`, `precision = 1/103 = 0.01`.
  - `E3`: `audit = 3`, `co = 37`, `khop = 0`, `recall = 0/3 = 0.0`, `precision = 0/37 = 0.0`.
  - `E4`: `audit = 1`, `co = 5`, `khop = 0`, `recall = 0/1 = 0.0`, `precision = 0/5 = 0.0`.
  - `E5`: `audit = 14`, `co = 0`, `khop = 0`, `recall = 0/14 = 0.0`, `precision = null` (script chỉ kiểm hộp đã có, không tự phát hiện vật bị bỏ sót).

## 3. Recall / Precision Vòng 2 (`script_eval_r2.json`)
Chạy trên 10 snapshot `r2_*_T` và `r2_*_K1` (`L1`–`L5`) đối chiếu [audit_log_r2.csv](audit_log_r2.csv):
- **Tổng hợp:** `khop = 0`, `audit_so_duoc = 3`, `co = 118`, `recall = 0/3 = 0.0`, `precision_toi_thieu = 0/118 = 0.0`.
- **Theo mã lỗi:**
  - `E2` (`R_DAY`): `audit = 3`, `co = 82`, `khop = 0`, `recall = 0/3 = 0.0`, `precision = 0/82 = 0.0`.
  - `E3` (`R_SIZE`): `audit = 0`, `co = 36`, `khop = 0`, `recall = null` (mẫu số `audit = 0`), `precision = 0/36 = 0.0`.
- **Giải thích ca bỏ sót & cờ nhầm:**
  - 3 ca `E2` trong `audit_log_r2.csv` (`L2`: `744`, `745`, `759`) lệch `0.23–0.26 m` (> `0.20 m` của `guideline_v1.md`) nhưng `< 0.30 m` (ngưỡng `rule_day` trong `checks.py`), nên script không gắn cờ.
  - 82 cờ `R_DAY` và 36 cờ `R_SIZE` còn lại trên `L1, L3, L4, L5` chủ yếu do độ dốc mặt đường cục bộ hoặc xe đặc thù/bị che khiến ước lượng `ground_z` và kích thước chuẩn lớp gắn cờ rộng tay.
