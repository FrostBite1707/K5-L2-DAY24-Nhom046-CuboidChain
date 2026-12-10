# Guideline v0 · Gán nhãn Cuboid 3D (Nhom046)

- **Phạm vi:** Áp dụng cho mọi vật thể thuộc 5 lớp (`Car`, `Truck`, `Bus`, `Pedestrian`, `Cyclist`) trong bán kính `<= 50 m` quanh cảm biến LiDAR.
- **Công cụ:** Dùng cuboid **Shape** trên CVAT 3D; luôn đối chiếu cả 3 góc nhìn LiDAR (Top, Side, Front) và ảnh camera.

## Quy tắc đo được (Rule ID)

| Rule ID | Tiêu chí | Ngưỡng / Điều kiện đạt | Mã lỗi |
| :--- | :--- | :--- | :--- |
| **R01 · Lớp & Occluded** | Gán đúng lớp đối tượng và thuộc tính che khuất | Đúng 1 trong 5 lớp chuẩn; đặt `occluded=1` khi vật bị che khuất `>= 50%` trên ảnh camera, ngược lại `0`. | `E1` |
| **R02 · Đáy hộp** | Đáy cuboid chạm mặt đường tại vị trí vật thể | Sai số cao độ đáy `|z - h/2 - z_ground| <= 0.20 m` ở góc nhìn Side; không lơ lửng hoặc lún sâu xuống nền. | `E2` |
| **R03 · Kích thước & Tâm** | Khung ôm sát thân vật thể, không cắt thân hay dư rỗng | Sai số từng chiều `(l, w, h) <= 15%` so với cụm điểm thực tế; với xe bị che, ước lượng đủ chiều dài/rộng chuẩn lớp, không co hộp quanh phần nhìn thấy. | `E3` |
| **R04 · Hướng đầu (Yaw)** | Mũi tên hướng đầu hộp chỉ đúng phía đầu vật thể | Độ lệch góc `yaw <= 30°` so với hướng di chuyển/đầu xe (nhận biết qua đèn pha, kính lái, đèn hậu trên camera); không ngược đầu `> 90°`. | `E4` |
| **R05 · Số điểm & Sót vật** | Hộp hợp lệ phải chứa cụm điểm thật; không bỏ sót vật rõ | Hộp trong `<= 50 m` có tối thiểu `>= 5` điểm LiDAR (với `Pedestrian`/`Cyclist`) hoặc `>= 10` điểm (với `Car`/`Truck`/`Bus`); xóa hộp nhiễu rỗng và thêm hộp cho vật rõ bị pre-label bỏ sót. | `E5` |
| **R06 · Trùng lặp** | Không đặt hai cuboid cho cùng một vật thể | Không tồn tại 2 hộp cùng lớp chồng lấn `BEV-IoU >= 0.50` trên cùng frame. | `E6` |

## Quy ước kiểm chéo (T → K1 → K2)
1. **Tác giả (T):** Chỉnh pre-label theo `R01`–`R06`, lưu và xuất `r1_L<n>_T.csv`.
2. **K1 & K2:** Kiểm trực tiếp trên máy tác giả, sửa lỗi đạt chuẩn, xuất `r1_L<n>_K1.csv` / `r1_L<n>_K2.csv` và ghi ngay mọi lỗi phát hiện vào `audit_log_r1.csv` kèm `frame`, `box_id`, `ma_loi`, `muc`, `bang_chung`.
