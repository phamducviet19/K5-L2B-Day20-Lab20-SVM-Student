# Guideline v1 · Nhóm N03 · Road v2.0 · 2026-12-05

> Bản v1 cập nhật theo 4 CR được người dùng duyệt nội bộ. Chưa có phản hồi Coach trong hồ sơ. Chỉ gán phần tử đường, không gán xe, người.

Các ngưỡng F1, kappa và độ lệch dưới đây là mục tiêu kiểm tra; chưa có kết quả đo vòng v1. Năm quy tắc nền ở mục 2 được kế thừa từ v0. Các ví dụ clip/frame kế thừa từ hồ sơ v0, chưa được kiểm lại trên video trong lần cập nhật này.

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

## 3. Quy tắc bổ sung từ 4 CR đã duyệt nội bộ

### R-AREA-1 · CR-N03-01

[R-AREA-1] Khi phần đường cùng chiều có từ 2 làn ngăn bởi vạch kẻ đường, thì drivable phải tách làn xe ego đang chạy là area_type=direct và làn kề cùng chiều có thể chuyển sang là area_type=alternative bám sát vạch lane/road_curb, đạt F1 drivable ≥ 0,85 giữa các annotator.

Phạm vi áp dụng: Chuẩn hóa polygon drivable cho tất cả 7 clip ở vòng v1.

### R-LANE-2 · CR-N03-02

[R-LANE-2] Khi gán lane polyline, thì thuộc tính style phải gán solid cho vạch liền liên tục và dashed cho vạch đứt quãng, kind=single nếu bị lóa không thấy rõ hai vạch song song, và đỉnh polyline bám tâm vạch sơn, đạt kappa lane.style ≥ 0,80 và độ lệch TB ≤ 5 px.

Phạm vi áp dụng: Khắc phục lỗi đảo thuộc tính lane.style và giảm lệch polyline trên overlap clip và clip riêng vòng v1.

### R-TRK-5 · CR-N03-03

[R-TRK-5] Khi đường có lề vỉa hè hoặc dải phân cách cứng nhìn rõ ở bên phải và/hoặc bên trái hướng đi, thì road_curb phải gán đủ mọi biên lề nhìn rõ thành các track riêng biệt và bật occluded=1 nội suy mượt khi bị xe che tạm thời, đạt F1 road_curb ≥ 0,85 và độ lệch giữa 2 frame liền kề < 10 px.

Phạm vi áp dụng: Thống nhất số lượng track road_curb và xử lý che khuất trên toàn bộ clip vòng v1.

### R-SIGN-1 · CR-N03-04

[R-SIGN-1] Khi traffic_sign (bao gồm biển phụ supplementary và biển chỉ dẫn information) có hộp ≥ 20x20 px và phân biệt rõ mặt biển/nhóm biển theo hướng xe chạy, thì phải gán thành track rectangle riêng ngay tại frame đầu đạt ngưỡng và dừng outside khi ra khỏi khung hoặc nhòe không đọc được nhóm, đạt F1 traffic_sign ≥ 0,75 và sai lệch khởi tạo ≤ 1 frame.

Phạm vi áp dụng: Giảm chênh lệch bỏ sót/gán thừa biển báo (FP=72, FN=4) trên clip_086 và các clip riêng vòng v1.

## 4. Đối chiếu ca khó và kiểm tra vòng v1

- `R-AREA-1` / `CR-N03-01`: đối chiếu EC-01 và EC-06; kiểm ranh giới `direct`/`alternative`.
- `R-LANE-2` / `CR-N03-02`: đối chiếu EC-02 và EC-03; kiểm `style`, `kind` và hình học. `R-LANE-1` là mã câu hỏi về `kind` đã ghi ở v0/EC-02; giữ mã lịch sử này, nội dung xử lý nằm trong `R-LANE-2` của CR-N03-02.
- `R-TRK-5` / `CR-N03-03`: đối chiếu EC-04. EC-07 và EC-08 vẫn tham chiếu quy tắc nền `R-TRK-2`; khi che hoàn toàn và không xác định được biên, áp dụng điều kiện `outside` của quy tắc nền.
- `R-SIGN-1` / `CR-N03-04`: đối chiếu EC-05; kiểm biển phụ và biển chỉ dẫn theo ngưỡng đã nêu.

Giữ riêng bản v0. Mỗi annotator xuất bản v1 độc lập trên `clip_086` trước khi phân xử `team-gold`; xuất đủ 50 frame cho mỗi clip. Chạy IAA v0/v1 và kiểm track trên export thật để đánh giá các mục tiêu. Việc cập nhật guideline chưa xác nhận 8 ca khó đã được sửa hoặc kiểm xong.
