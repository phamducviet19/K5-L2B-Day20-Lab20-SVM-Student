# Memo quyết định (5 dòng)

Nhóm: N03 · Guideline: v1 · Ngày: 2026-12-07
Mẫu kiểm: 62 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 0 (0,0%) · lỗi nhẹ: 0
Đồng thuận (overlap clip `clip_086`): F1 `0,54–0,71` → `0,77–0,88`, kappa `lane.style` `-0,96` → `1,00`, α `lane.style` `-0,447` → `1,000` (CI `[1,000; 1,000]`) · `traffic_sign.group` `0,810` → `0,849` (CI `[0,743; 0,941]`), ID switch/100 track-frame `0,00–0,44` → `0,00`
Quyết định: ✓ Release — lý do: 0 lỗi nặng, lỗi chính 0/62 (0,0% ≤ 5%), không còn ca mơ hồ chờ duyệt, F1 so team-gold đạt `0,77–1,00` (`0` ID switch).
Rủi ro còn lại: 7/7 clip bắt buộc đều là đường đô thị (4 ban ngày, 3 ban đêm, thiếu cảnh mưa/cao tốc, cột `weather` trống) và `clip_086` không có `traffic_light` nên `traffic_light.color` chưa đo được IAA (`0` đơn vị).
