# So với team-gold và quyết định

Team-gold: `N03_clip_086_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| N03_clip_086_dang | 0,77 | 11,6 | 0 | 0,00 |
| N03_clip_086_viet | 0,88 | 15,0 | 0 | 0,00 |
| N03_clip_086_vu | 1,00 | 15,0 | 0 | 0,00 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| N03_clip_086_dang | drivable | 71 | 29 | 29 | 0,71 |
| N03_clip_086_dang | lane | 97 | 3 | 3 | 0,97 |
| N03_clip_086_dang | road_curb | 50 | 0 | 50 | 0,67 |
| N03_clip_086_dang | traffic_sign | 56 | 20 | 28 | 0,70 |
| N03_clip_086_viet | drivable | 100 | 0 | 0 | 1,00 |
| N03_clip_086_viet | lane | 75 | 25 | 25 | 0,75 |
| N03_clip_086_viet | road_curb | 100 | 0 | 0 | 1,00 |
| N03_clip_086_viet | traffic_sign | 56 | 11 | 28 | 0,74 |
| N03_clip_086_vu | drivable | 100 | 0 | 0 | 1,00 |
| N03_clip_086_vu | lane | 100 | 0 | 0 | 1,00 |
| N03_clip_086_vu | road_curb | 100 | 0 | 0 | 1,00 |
| N03_clip_086_vu | traffic_sign | 84 | 0 | 0 | 1,00 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| N03_clip_086_dang | lane.style | 97 | 1,00 |
| N03_clip_086_dang | lane.color | 97 | 1,00 |
| N03_clip_086_dang | traffic_sign.group | 56 | 0,75 |
| N03_clip_086_viet | lane.style | 75 | 1,00 |
| N03_clip_086_viet | lane.color | 75 | 1,00 |
| N03_clip_086_viet | traffic_sign.group | 56 | 1,00 |
| N03_clip_086_vu | lane.style | 100 | 1,00 |
| N03_clip_086_vu | lane.color | 100 | 1,00 |
| N03_clip_086_vu | traffic_sign.group | 84 | 1,00 |

## Phiếu QC 2

Mẫu kiểm: 62 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 0 (0,0%) · lỗi nhẹ: 0 · ca mơ hồ chờ duyệt: 0

**Quyết định: ✓ Release** — lý do: 0 lỗi nặng, lỗi chính 0,0% ≤ 5%, không còn ca mơ hồ chờ.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| clip_086 | 14 | 384 | Đã lấy mẫu |
| clip_002 | 8 | 184 | Đã lấy mẫu |
| clip_092 | 8 | 411 | Đã lấy mẫu |
| clip_164 | 8 | 227 | Đã lấy mẫu |
| clip_174 | 8 | 212 | Đã lấy mẫu |
| clip_289 | 8 | 659 | Đã lấy mẫu |
| clip_349 | 8 | 796 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `N03_clip_002_dang.xml` · `1da7c6799da5d3eed677a5b00b5b1c01b3bf8ae625acdce77e3520f6d0e12127`
- `N03_clip_086_dang.xml` · `fc32f09eaf479092d925b3461aef5bec9b8968599ac410d9303cc972e3466fe1`
- `N03_clip_086_team-gold.xml` · `a2044a1b093c3bc0f54f370c0ab96abd6bd09271ce9d6c40b69bae720035d338`
- `N03_clip_086_viet.xml` · `a1ebd1f7445ec8d176a05a47ccaa40d6864a25c76cb412cfbe50269192e67e29`
- `N03_clip_086_vu.xml` · `2bd3ad69bc2b43990abc136a66adea5290a719d3f84082f3e4483e9fd9648d4d`
- `N03_clip_092_dang.xml` · `15043f76700e80b750ae1736ab01da5d81a8e0985b91139575300b45ebbedd6d`
- `N03_clip_164_viet.xml` · `68457d9a395345d383126ab831922c8ce053558937fea37615f99f259de759aa`
- `N03_clip_174_vu.xml` · `43c58f5fd82254f368fd9a1d9497cf2eaba830585fb92b4a430865b1adfd4580`
- `N03_clip_289_vu.xml` · `d36f226a39eb12d717351a6be86d76eb7bd4f05dec3907d08ee07de249e8047a`
- `N03_clip_349_viet.xml` · `8eef7b662fa12876204a25bb769bd633422ed7717bfbe87a1e5cb76d3933e6d5`
- `qc2_sheet.csv` · `e7ff7c5d9d601242cacae14c9cc5b5b19c6f28dbc1914db8cb3d9fd521fdeb68`
