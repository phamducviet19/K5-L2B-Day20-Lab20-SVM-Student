# Exit ticket và retro · Day 20 · Nhóm N03

> Các mục có đánh dấu `[CHỜ V1/GOLD]` cần điền số liệu thật sau khi hoàn tất vòng v1, phân xử `team-gold` và chạy `gold_compare`.

## Tự chấm (7 điểm)

### `phamducviet19`
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1**: Ở v0 (`dang ↔ viet` trên `clip_086`), `lane.style` có kappa `-0,96` (`α = -0,988`, `% thô = 0,0%` trên 86 cặp) và `traffic_sign` có F1 `0,24` (`TP=12, FP=72, FN=4`), F1 gộp `0,71` → sang v1: `[CHỜ V1]`.
2. **Quy tắc hoặc ca biên khó xử lý nhất**: `[R-LANE-2]` / `CR-N03-02` (đảo `solid`/`dashed` và lệch polyline `11,0 px` ban đêm ở `clip_086` `f0–f49`) và `[R-SIGN-1]` / `CR-N03-04` (`clip_086` `f27–f49`, biển phụ & biển chỉ dẫn ở xa).
3. **Quyết định của nhóm và số liệu QC**: `[CHỜ GOLD_REPORT: ghi Release / Hold / Rework kèm cỡ mẫu ≥ 60 nhãn, số lỗi nặng, tỷ lệ lỗi chính %]`.

### `phdang95`
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1**: `[CHỜ V1 — ghi giá trị v0 và v1]`.
2. **Quy tắc hoặc ca biên khó xử lý nhất**: `[Ghi Rule ID / CR ID và clip/frame]`.
3. **Quyết định của nhóm và số liệu QC**: `[CHỜ GOLD_REPORT]`.

### `hoangvu2004`
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1**: `[CHỜ V1 — ghi giá trị v0 và v1]`.
2. **Quy tắc hoặc ca biên khó xử lý nhất**: `[Ghi Rule ID / CR ID và clip/frame]`.
3. **Quyết định của nhóm và số liệu QC**: `[CHỜ GOLD_REPORT]`.

### `Theduckyman124`
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1**: `[CHỜ V1 — ghi giá trị v0 và v1]`.
2. **Quy tắc hoặc ca biên khó xử lý nhất**: `[Ghi Rule ID / CR ID và clip/frame]`.
3. **Quyết định của nhóm và số liệu QC**: `[CHỜ GOLD_REPORT]`.

## Retro nhóm (3 điểm)

1. **Bước nào trong quy trình nhóm muốn giữ lại? Vì sao?**
   - Chạy sớm `svmlab.check_tracks` và `svmlab.iaa_video` ngay sau v0 giúp phát hiện lập tức các lỗi hệ thống có số liệu cụ thể (ví dụ `lane.style` kappa `-0,96` trên 86 track-frame của `clip_086`, và `33` ứng viên `QCV-21` trên `clip_164`) trước khi lan sang vòng v1.
2. **Bước nào khiến nhóm mất thời gian hoặc bất đồng nhiều nhất? Nêu một tình huống cụ thể.**
   - Thống nhất phạm vi gán `traffic_sign` (`F1 = 0,24`, `FP = 72`, `FN = 4` trên `clip_086` `f27–f49`) và số biên `road_curb` (`F1 = 0,67`, `FP = 50` do một người gán 1 biên, người kia gán 2 biên) khi chưa có ví dụ trực quan trong guideline v0.
3. **Lần sau nhóm sẽ đổi việc gì và ai sẽ phụ trách?**
   - Chốt bảng đối chiếu ví dụ ảnh chụp 3 frame đầu cho cả 5 lớp (kèm quy ước `solid`/`dashed`, số biên `road_curb`, biển phụ `supplementary`) trước khi gán độc lập; `phdang95` (Guideline owner) phụ trách cập nhật guideline và `Theduckyman124` kiểm chéo nhanh 5 frame đầu của từng annotator ngay giữa vòng 1.
