# Changelog guideline v0 → v1

Ngày cập nhật: 2026-12-05. Áp dụng 4 CR theo yêu cầu duyệt nội bộ của người dùng trong cuộc trao đổi này; chưa có phản hồi Coach trong hồ sơ. Các số liệu v0 dưới đây được trích từ cr_form.csv, chưa được chạy đo lại trong lần cập nhật này. Mục tiêu của quy tắc không phải kết quả vòng v1.

| Rule ID | Thay đổi (thêm / sửa / bỏ) | CR | Lý do (có số liệu) |
|---|---|---|---|
| R-AREA-1 | bổ sung quy tắc chia direct/alternative thay câu hỏi để ngỏ | CR-N03-01 | F1 drivable v0 ghi trong CR: 0,83; mục tiêu ≥ 0,85. |
| R-LANE-2 | thêm tiêu chí style/kind và bám tâm vạch | CR-N03-02 | Kappa lane.style v0 ghi trong CR: −0,96 trên 86 cặp; độ lệch TB 11,0 px. Mục tiêu kappa ≥ 0,80 và độ lệch TB ≤ 5 px. |
| R-TRK-5 | bổ sung quy tắc số biên road_curb và che khuất thay câu hỏi để ngỏ | CR-N03-03 | F1 road_curb v0 ghi trong CR: 0,67; FP=50. Mục tiêu F1 ≥ 0,85 và độ lệch giữa 2 frame < 10 px. |
| R-SIGN-1 | thêm phạm vi biển phụ/biển chỉ dẫn và điều kiện bắt đầu/kết thúc track | CR-N03-04 | F1 traffic_sign v0 ghi trong CR: 0,24; FP=72, FN=4. Mục tiêu F1 ≥ 0,75 và sai lệch khởi tạo ≤ 1 frame. |

Năm quy tắc nền R-TRK-1…4 và R-LIGHT-1 kế thừa từ v0. Mã câu hỏi lịch sử R-LANE-1 ở EC-02 được giữ nguyên; quy tắc xử lý được dẫn chiếu tới R-LANE-2 / CR-N03-02. Trạng thái xử lý ca khó và kết quả QC cần được cập nhật sau khi kiểm bản v1 thực tế.
