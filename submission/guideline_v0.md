# Guideline v0 · Nhóm N03 · Road v2.0 · 2026-12-04

> Tối đa một trang. Xuất PDF khi nộp (`guideline_v0.pdf`). Chỉ gán phần tử đường, không gán xe, người.

## 1. Lớp cốt lõi (5 lớp) và lý do

Dùng các lớp đã chọn cho cả hai vòng trên các clip được phân (`clip_086`, `clip_002`, `clip_092`, `clip_164`, `clip_174`, `clip_289`, `clip_349`).

| Lớp | Kiểu | Thuộc tính bắt buộc | Vì sao chọn (theo clip của nhóm) |
|---|---|---|---|
| `drivable` | `polygon` | `area_type` (`direct`, `alternative`) | Xác định vùng mặt đường xe đi được; hay gặp chia nhiều làn nên cần thống nhất ranh giới `direct`/`alternative`. |
| `lane` | `polyline` | `position`, `style`, `color`, `kind` | Xuất hiện liên tục trên đường phố; dễ lệch hình học và nhầm thuộc tính `style`/`color`. |
| `road_curb` | `polyline` | — | Phân tách mặt đường với vỉa hè/lề đường, làm biên ngoài cho `drivable`. |
| `traffic_light` | `rectangle` | `color` (mutable), `type` | Có thuộc tính `color` đổi theo thời gian, dễ phát sinh lỗi flicker (`QCV-22`) và nhầm khung hình chuyển đèn. |
| `traffic_sign` | `rectangle` | `group` | Xuất hiện nhiều ở giao lộ; dễ nhầm nhóm biển (`prohibitory`, `mandatory`, `warning`, `information`, `supplementary`, `other`). |

## 2. Năm quy tắc quan trọng nhất cho video

1. **ID ổn định**: `[R-TRK-1] Khi một đối tượng đường (làn, vạch, biển, đèn, vùng drivable) còn nằm trong khung hình ở các frame liên tiếp, thì track ID của đối tượng đó phải giữ nguyên một ID duy nhất, đạt 0 lần đổi ID/tách ID giả (ID switch = 0).`
   - Ví dụ dương: `clip_086` frame `0 → 20` (vạch vàng giữa đường và vạch trắng đứt giữ nguyên ID). · Ví dụ âm: tạo ID mới cho vạch trắng đứt ở frame `20` sau khi xe đi qua. · Nguồn: Road v2.0 §Track · Phiên bản: `v0`.

2. **Khi bị che khuất**: `[R-TRK-2] Khi đối tượng bị xe hoặc người che tạm thời nhưng vẫn đoán chắc được vị trí trong không gian đường, thì hình học phải giữ track và bật occluded/giữ nội suy hợp lý; nếu bị che hoàn toàn không xác định được biên thì dừng hiển thị (outside), đạt độ lệch giữ mạch dưới 10 px giữa 2 frame liền kề khi lộ lại.`
   - Ví dụ dương: `clip_086` frame `10` (xe ba gác che `road_curb` bên phải, giữ track và nội suy đến frame `20` khi lộ lại). · Ví dụ âm: ngắt track `road_curb` ở frame `10` rồi tạo track mới ở frame `20`. · Nguồn: Road v2.0 §Occlusion · Phiên bản: `v0`.

3. **Khi nào kết thúc một track**: `[R-TRK-3] Khi đối tượng ra khỏi khung hình hoàn toàn hoặc biến mất hẳn khỏi tầm nhìn không quay lại trong clip, thì trạng thái outside phải bật tại frame đầu tiên đối tượng mất hẳn, đạt không còn bounding box/polyline/polygon thừa ở các frame sau.`
   - Ví dụ dương: `clip_086` frame `10` (đoạn vạch/lề đã trôi hẳn khỏi mép dưới khung hình không kéo dài thêm). · Ví dụ âm: để thừa điểm polyline/polygon ngoài vùng nhìn thấy. · Nguồn: Road v2.0 §Lifecycle · Phiên bản: `v0`.

4. **Khi nào bắt đầu track mới**: `[R-TRK-4] Khi một đối tượng mới đi vào khung hình với diện tích hộp ≥ 20x20 px (đối với rectangle) hoặc chiều dài ≥ 20 px (đối với polyline/polygon) và nhìn rõ được lớp, thì phải tạo track mới ngay tại frame đầu tiên đạt ngưỡng, đạt sai lệch frame khởi tạo ≤ 1 frame.`
   - Ví dụ dương: `clip_086` frame `0` (khởi tạo đầy đủ `drivable`, `lane` vàng/trắng, `road_curb` ngay từ frame 0). · Ví dụ âm: bỏ sót vạch trắng đứt ở frame `0` đến frame `20` mới bắt đầu gán. · Nguồn: Road v2.0 §Lifecycle · Phiên bản: `v0`.

5. **Thuộc tính đổi theo thời gian**: `[R-LIGHT-1] Khi traffic_light đổi trạng thái màu trong clip, thì thuộc tính color phải cập nhật đúng tại frame đầu tiên đèn chuyển màu rõ ràng, đạt độ dài mỗi trạng thái ổn định ≥ 3 frame liên tiếp (tránh flicker QCV-22).`
   - Ví dụ dương: `clip_002` frame `1 → 3` (đèn bên phải đổi từ `red` ở frame 1 sang `green` ở frame 3 và giữ ổn định). · Ví dụ âm: đổi màu đèn sớm/muộn hơn frame chuyển thật hoặc nhấp nháy 1 frame (flicker). · Nguồn: Road v2.0 §traffic_light · Phiên bản: `v0`.

## 3. Ca chưa rõ (để ngỏ, ghi vào `edge_cases.csv`)

- `[R-AREA-1]` (`clip_086` frame `0`): phần đường cùng chiều có 2 làn ngăn bởi vạch trắng đứt — gộp 1 `drivable` (`direct`) hay tách `direct` (làn xe đang chạy) + `alternative` (làn kề)?
- `[R-LANE-1]` (`clip_086` frame `0, 10`): vạch vàng giữa đường ban đêm bị lóa đèn xe ngược chiều — gán `kind=single` hay `double`?
- `[R-TRK-5]` (`clip_086` frame `10`): xe ba gác và xe máy sát lề phải che khuất `road_curb` — nội suy `road_curb` xuyên qua xe hay tách đoạn?
