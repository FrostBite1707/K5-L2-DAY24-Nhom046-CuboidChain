# Guideline v1 · Gán nhãn Cuboid 3D (Nhom046)

- **Phạm vi:** Áp dụng cho mọi vật thể thuộc 5 lớp (`Car`, `Truck`, `Bus`, `Pedestrian`, `Cyclist`) trong bán kính `<= 50 m` quanh cảm biến LiDAR.
- **Công cụ:** Dùng cuboid **Shape** trên CVAT 3D; luôn đối chiếu cả 3 góc nhìn LiDAR (Top, Side, Front) và ảnh camera.

## Quy tắc đo được (Rule ID)

| Rule ID | Tiêu chí | Ngưỡng / Điều kiện đạt | Mã lỗi |
| :--- | :--- | :--- | :--- |
| **R01 · Lớp & Occluded** | Gán đúng lớp và thuộc tính che khuất | Đúng 1 trong 5 lớp; vật dài `>= 10 m` và cao `>= 3 m` bắt buộc đối chiếu `Bus`/`Truck` trước khi giữ `Car`. Đặt `occluded=1` khi bị che `>= 50%`. | `E1` |
| **R02 · Đáy hộp** | Đáy cuboid chạm mặt đường | Sai số cao độ đáy `|z - h/2 - z_ground| <= 0.20 m` ở góc nhìn Side; không lơ lửng hoặc lún sâu xuống nền. | `E2` |
| **R03 · Kích thước & Tâm** | Khung ôm sát thân vật thể | Sai số từng chiều `(l, w, h) <= 15%` so với cụm điểm thực tế; xe bị che ước lượng đủ kích thước chuẩn lớp. | `E3` |
| **R04 · Hướng đầu (Yaw)** | Mũi tên hướng đầu hộp | Độ lệch `yaw <= 30°` so với hướng đầu vật thể (đối chiếu đèn pha/kính lái/đèn hậu); không ngược đầu `> 90°`. | `E4` |
| **R05 · Số điểm & Sót vật** | Đủ điểm và không bỏ sót vật trong `<= 50 m` | Tối thiểu `>= 5` điểm (`Pedestrian`/`Cyclist`) hoặc `>= 10` điểm (`Car`/`Truck`/`Bus`). Bắt buộc quét theo 4 góc phần tư trong `<= 50 m` để không sót `Car`/`Pedestrian`. | `E5` |
| **R06 · Trùng lặp** | Không đặt hai cuboid cho cùng vật thể | Không tồn tại 2 hộp cùng lớp chồng lấn `BEV-IoU >= 0.50` trên cùng frame. | `E6` |

## Cổng QC Vòng 2
- Trước khi chuyền lượt (`T → K1` và `K1 → K2`), chạy `python ket-qua/checks.py <snapshot> --data-vf data` và xử lý toàn bộ cờ lỗi thật (hoặc ghi lý do giữ lại nếu là cờ nhầm).

## Changelog (v0 → v1)
- **CR-01 (`R05`):** Bổ sung quy trình quét bắt buộc theo 4 góc phần tư trong `<= 50 m` trước khi lưu `T` để giảm lỗi sót vật `E5`.
- **CR-02 (`R01`):** Bổ sung ngưỡng kiểm tra chéo kích thước `l >= 10 m, h >= 3 m` cho `Bus`/`Truck` để tránh giữ nhầm nhãn `Car` từ pre-label.
- **CR-03 (`R02`/`R03`/`R06`):** Áp dụng cổng QC tự động bằng `ket-qua/checks.py` trước mỗi lần chuyền lượt ở Vòng 2.
