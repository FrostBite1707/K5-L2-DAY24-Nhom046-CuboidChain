# Quyết định nghiệm thu QC 5 (`decision`)

- **Nhóm:** Nhom046 · **Lớp:** K5-L2
- **Bộ snapshot nghiệm thu (v1):** `ket-qua/snapshots/r2_L1..L5_K2.csv` (`329` cuboid trong `<= 50 m`)
- **Quyết định lô:** **Rework**
- **Căn cứ số liệu:**
  - Tổng cuboid lấy mẫu trong `qc5.csv`: **60 cuboid** (`12` cuboid/phần việc `L1`–`L5`, trong bán kính `<= 50 m`).
  - Kết quả kiểm mẫu cuboid: **48/60** đạt chuẩn (`80.0%`), **12/60** không đạt (`20.0%`, mức `chinh`, do cờ `E2`/`E3` từ `checks.py` vẫn còn trên `L1`, `L3`, `L4`, `L5`; riêng `L2` đạt `0` cờ).
  - Kết quả quét frame (`qc5-frames.csv`): Đã quét **30/30 frame** (`L1`–`L5`), **0** ca `E5` nặng mới.
  - Số ca chờ phân xử (`ambiguous_pending`): **0**.
- **Hành động tiếp theo:** Mở lại `L1`, `L3`, `L4`, `L5` để hạ đáy / chỉnh kích thước các hộp bị cờ `E2`/`E3` về `<= 0.20 m` và `<= 15%` trước khi giao lô.
