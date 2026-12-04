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
| delete | 0 | — | traffic_light | Box pre-label của `yolov8s-worldv2` lệch/nhầm vị trí đèn không khớp thực tế trong `clip_092`, bị xóa khi review |
| delete | 1 | — | traffic_sign | Box pre-label của `yolov8s-worldv2` không khớp biển báo hợp lệ trong `clip_092`, bị xóa khi review |

## Giải thích 3 ví dụ model bỏ sót (missed)

`yolov8s-worldv2` chỉ dự đoán dạng hộp (`rectangle`) cho một số đối tượng rời rạc và bỏ sót toàn bộ 12 track phần tử đường trong `clip_092` (`0% accept`, `0% edit`, `100% delete` trên 2 track model, `12 missed`):

1. **`#0 drivable` (`clip_092`, `f0–f49`, 50 frame)**: Vùng mặt đường chính (`area_type=direct`) là dạng `polygon` bám biên làn/vỉa hè nên model detection hộp `yolov8s-worldv2` không sinh được; annotator phải gán thủ công đủ 50 frame.
2. **`#4 lane` (`clip_092`, `f0–f49`, 50 frame)**: Vạch kẻ đường trắng đứt (`position=R1`, `style=dashed`, `color=white`, `kind=single`) là dạng `polyline` kèm 4 thuộc tính Road v2.0, nằm ngoài khả năng đầu ra của model pre-label.
3. **`#8 traffic_sign` (`clip_092`, `f14–f46`, 33 frame)**: Biển báo cấm (`group=prohibitory`) xuất hiện liên tục 33 frame trong điều kiện trời âm u nhưng không được `yolov8s-worldv2` phát hiện hoặc không đạt ngưỡng tin cậy; annotator phải bổ sung mới hoàn toàn.
