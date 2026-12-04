# Báo cáo pre-label

- Model: yolov8s-worldv2
- Pre-label: N03_clip_092_model.xml (2 track)
- Đã sửa: N03_clip_092_review.xml (12 track)
- Đã review: 2/2 track pre-label

| Accept | Edit | Delete | Missed |
|---|---|---|---|
| 0 (0%) | 0 (0%) | 2 (100%) | 12 |

Tỉ lệ accept / edit / delete tính trên số track pre-label đã review.
Missed là số track chỉ có trong bản đã sửa. Số này phản ánh các track bỏ sót mà nhóm đã bổ sung.

> Tỉ lệ edit bằng 0: bạn đã mở xem từng track chưa? Giữ nguyên lỗi của model làm đồng thuận cao giả.

## Model bỏ sót (dài nhất trước, chọn tối đa 3 điểm cho báo cáo)

| Track | Lớp | Frame | Số frame |
|---|---|---|---|
| #0 | drivable | f0–f49 | 50 |
| #1 | drivable | f0–f49 | 50 |
| #4 | lane | f0–f49 | 50 |
| #5 | road_curb | f0–f49 | 50 |
| #6 | lane | f10–f49 | 38 |
| #8 | traffic_sign | f14–f46 | 33 |
| #7 | traffic_sign | f14–f43 | 30 |
| #2 | lane | f0–f25 | 26 |
| #3 | lane | f0–f25 | 26 |
| #9 | traffic_light | f30–f49 | 20 |
| #10 | traffic_sign | f32–f49 | 18 |
| #11 | traffic_sign | f32–f49 | 18 |

## Chi tiết theo track

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| delete | 0 | — | traffic_light | — |
| delete | 1 | — | traffic_sign | — |
