# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: N03_clip_086_dang.xml, N03_clip_086_viet.xml, N03_clip_086_vu.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### dang ↔ viet

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 83 | 17 | 17 | 0,83 | 0,83 | 0,83 | — | — |
| lane | polyline | 86 | 14 | 14 | 0,86 | 0,86 | 0,86 | 11,0 | 0,05 |
| road_curb | polyline | 50 | 50 | 0 | 0,50 | 1,00 | 0,67 | 5,0 | 0,74 |
| traffic_sign | rectangle | 12 | 72 | 4 | 0,14 | 0,75 | 0,24 | — | — |

F1 gộp (micro): **0,71**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 86 | -0,96 | cần sửa quy tắc (< 0,6) |
| lane.color | 86 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 12 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 231 track-frame đã khớp → **0,00 / 100 track-frame**

### dang ↔ vu

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 13 | 87 | 87 | 0,13 | 0,13 | 0,13 | — | — |
| lane | polyline | 88 | 12 | 12 | 0,88 | 0,88 | 0,88 | 5,5 | 0,56 |
| road_curb | polyline | 49 | 46 | 1 | 0,52 | 0,98 | 0,68 | 6,4 | 0,41 |
| traffic_sign | rectangle | 16 | 36 | 0 | 0,31 | 1,00 | 0,47 | — | — |

F1 gộp (micro): **0,54**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 88 | -0,96 | cần sửa quy tắc (< 0,6) |
| lane.color | 88 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 16 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 166 track-frame đã khớp → **0,00 / 100 track-frame**

### viet ↔ vu

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 44 | 56 | 56 | 0,44 | 0,44 | 0,44 | — | — |
| lane | polyline | 64 | 36 | 36 | 0,64 | 0,64 | 0,64 | 8,6 | 0,36 |
| road_curb | polyline | 87 | 8 | 13 | 0,92 | 0,87 | 0,89 | 8,4 | 0,44 |
| traffic_sign | rectangle | 31 | 21 | 53 | 0,60 | 0,37 | 0,46 | — | — |

F1 gộp (micro): **0,62**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 64 | 1,00 | tốt (≥ 0,8) |
| lane.color | 64 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 31 | 0,79 | tạm được (0,6–0,8) |

ID switch: **1** trên 226 track-frame đã khớp → **0,44 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 100 | 3 | 30,3% | -0,447 | [-0,499; -0,411] | không dùng (< 0,667) |
| lane.color | 100 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 32 | 3 | 95,2% | 0,810 | [0,629; 1,000] | tin dùng (≥ 0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| dang | 0 | 266 | — |
| viet | 0 | 384 | — |
| vu | 0 | 347 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N03_clip_086_dang.xml` · `229dbebf3cca95892a37df7a3036355f7b90c0b98a414a4848de883fab625e83`
- `N03_clip_086_viet.xml` · `9364830f94f8eb587f48e82e91c949cfa0232fe71ee775b0fb3353fd9e93c018`
- `N03_clip_086_vu.xml` · `197c06513acc0a5f66ed3ef3fab21d1e6da480d2cc715147a0555c2221f16806`

## IAA v1

- File: N03_clip_086_dang.xml, N03_clip_086_viet.xml, N03_clip_086_vu.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### dang ↔ viet

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 80 | 20 | 20 | 0,80 | 0,80 | 0,80 | — | — |
| lane | polyline | 92 | 8 | 8 | 0,92 | 0,92 | 0,92 | 7,7 | 0,22 |
| road_curb | polyline | 50 | 50 | 0 | 0,50 | 1,00 | 0,67 | 5,0 | 0,74 |
| traffic_sign | rectangle | 51 | 16 | 25 | 0,76 | 0,67 | 0,71 | — | — |

F1 gộp (micro): **0,79**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 92 | 1,00 | tốt (≥ 0,8) |
| lane.color | 92 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 51 | 0,85 | tốt (≥ 0,8) |

ID switch: **0** trên 273 track-frame đã khớp → **0,00 / 100 track-frame**

### dang ↔ vu

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 71 | 29 | 29 | 0,71 | 0,71 | 0,71 | — | — |
| lane | polyline | 97 | 3 | 3 | 0,97 | 0,97 | 0,97 | 7,4 | 0,36 |
| road_curb | polyline | 50 | 50 | 0 | 0,50 | 1,00 | 0,67 | 6,2 | 0,30 |
| traffic_sign | rectangle | 56 | 28 | 20 | 0,67 | 0,74 | 0,70 | — | — |

F1 gộp (micro): **0,77**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 97 | 1,00 | tốt (≥ 0,8) |
| lane.color | 97 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 56 | 0,75 | tạm được (0,6–0,8) |

ID switch: **0** trên 274 track-frame đã khớp → **0,00 / 100 track-frame**

### viet ↔ vu

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |
| lane | polyline | 75 | 25 | 25 | 0,75 | 0,75 | 0,75 | 6,8 | 0,41 |
| road_curb | polyline | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | 2,7 | 0,94 |
| traffic_sign | rectangle | 56 | 28 | 11 | 0,67 | 0,84 | 0,74 | — | — |

F1 gộp (micro): **0,88**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 75 | 1,00 | tốt (≥ 0,8) |
| lane.color | 75 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 56 | 1,00 | tốt (≥ 0,8) |

ID switch: **0** trên 331 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 100 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 100 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 65 | 3 | 94,0% | 0,849 | [0,743; 0,941] | tin dùng (≥ 0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| dang | 0 | 326 | — |
| viet | 0 | 367 | — |
| vu | 0 | 384 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N03_clip_086_dang.xml` · `fc32f09eaf479092d925b3461aef5bec9b8968599ac410d9303cc972e3466fe1`
- `N03_clip_086_viet.xml` · `a1ebd1f7445ec8d176a05a47ccaa40d6864a25c76cb412cfbe50269192e67e29`
- `N03_clip_086_vu.xml` · `2bd3ad69bc2b43990abc136a66adea5290a719d3f84082f3e4483e9fd9648d4d`

## Phân tích bất đồng

> Ghi chú chỉ số chưa đo được: `traffic_light.color` có `0` đơn vị ở cả v0 và v1 vì overlap clip `clip_086` (50 frame) không xuất hiện đèn giao thông.

1. **Ca 1 — Thuộc tính `lane.style` và độ lệch polyline `lane` (`clip_086`, `f0–f49`, `R-LANE-2` / `CR-N03-02`)**:
   - *Bất đồng ở v0*: `dang` gán ngược `#2` (`L1`, `yellow`) là `dashed` và `#3` (`R1`, `white`) là `solid`, trong khi `viet` và `vu` gán `#2` là `solid` và `#3` là `dashed`. Hệ quả là kappa `lane.style` đạt `-0,96` (`dang ↔ viet` trên 86 cặp và `dang ↔ vu` trên 88 cặp), Krippendorff `α = -0,447` (`% thô = 30,3%`, mức không dùng `< 0,667`), và độ lệch TB polyline là `5,5–11,0 px`.
   - *Xử lý và kết quả v1*: Áp dụng `R-LANE-2`, cả 3 annotator thống nhất `solid` cho vạch liền vàng `#2` và `dashed` cho vạch trắng đứt `#3`, đồng thời chỉnh lại đỉnh polyline bám tâm vạch. Ở v1, kappa `lane.style` tăng lên `1,00` ở cả 3 cặp, Krippendorff `α` tăng từ `-0,447` lên `1,000` (`% thô = 100,0%`, CI `[1,000; 1,000]`), F1 `lane` tăng lên `0,92` (`dang ↔ viet`) và `0,97` (`dang ↔ vu`), độ lệch TB giảm còn `6,8–7,7 px`.

2. **Ca 2 — Ranh giới `drivable` và số biên `road_curb` (`clip_086`, `f0–f49`, `R-AREA-1` / `CR-N03-01`, `R-TRK-5` / `CR-N03-03`)**:
   - *Bất đồng ở v0*: `vu` gộp 2 làn cùng chiều vào `#0 direct` và gán làn ngược chiều bên trái vạch vàng làm `#1 alternative`, làm F1 `drivable` chỉ đạt `0,13` (`dang ↔ vu`) và `0,44` (`viet ↔ vu`). Ở lớp `road_curb`, `dang` chỉ gán 1 biên (`#4`, 50 frame) còn `viet` và `vu` gán 2 biên (`#4`, `#5`), kéo F1 `road_curb` của `dang ↔ viet` xuống `0,67` (`TP=50, FP=50, FN=0`).
   - *Xử lý và kết quả v1*: Áp dụng `R-AREA-1`, F1 `drivable` tăng rõ rệt (`dang ↔ vu`: `0,13 → 0,71`; `viet ↔ vu`: `0,44 → 1,00` với `100/100 TP`). Ở `road_curb`, `viet ↔ vu` đạt `F1 = 1,00` (độ lệch TB `2,7 px`, `94% ≤ 5 px`), nhưng `dang` vẫn chỉ gán 1 biên (`#4`) nên `dang ↔ viet` và `dang ↔ vu` giữ `F1 = 0,67` (`FP=50`); Reviewer sẽ thống nhất đủ 2 biên rõ ràng theo `R-TRK-5` khi lập `team-gold`.

3. **Ca 3 — Phạm vi gán và nhóm biển `traffic_sign` (`clip_086`, `f0–f49`, `R-SIGN-1` / `CR-N03-04`)**:
   - *Bất đồng ở v0*: `dang` chỉ gán 1 biển cấm `#5` (`f34–f49`, 16 frame), còn `viet` (84 track-frame) và `vu` (52 track-frame) gán thêm biển chỉ dẫn và biển phụ, làm F1 `traffic_sign` chỉ đạt `0,24` (`dang ↔ viet`), `0,47` (`dang ↔ vu`), `0,46` (`viet ↔ vu`), kèm `1` ID switch (`0,44 / 100 track-frame`) ở cặp `viet ↔ vu`.
   - *Xử lý và kết quả v1*: Áp dụng `R-SIGN-1`, cả 3 annotator đều gán 3 biển trên `clip_086`; F1 `traffic_sign` tăng lên `0,71` (`dang ↔ viet`), `0,70` (`dang ↔ vu`), `0,74` (`viet ↔ vu`); Krippendorff `α` của `traffic_sign.group` tăng từ `0,810` (`32` đơn vị) lên `0,849` (`65` đơn vị, CI `[0,743; 0,941]`), và **ID switch giảm về `0`** trên cả 3 cặp (`0,00 / 100 track-frame`). Khác biệt còn lại ở biển phụ (`dang` gán `#7 information` `f27–f48`, `vu` gán `#8 supplementary` `f27–f48`, `viet` chỉ giữ `#8 supplementary` `f45–f48` tại đoạn hộp rõ) sẽ được phân xử dứt điểm trong `team-gold`.

