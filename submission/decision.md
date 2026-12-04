# Memo quyết định (5 dòng)

Nhóm: Nhom5000 · Guideline: v0 (chưa có CR được duyệt nên chưa có v1) · Ngày: 05/12/2026
Mẫu kiểm: 156 nhãn trên 7 clip (≥ 60) · lỗi nặng: 0 · lỗi chính: 11/156 = 7,1% (9 QCV-21, 1 QCV-22, 1 QCV-24) · lỗi nhẹ: 35 (QCV-23)
Đồng thuận (overlap clip_086, huy ↔ thanh): F1 micro 0,83 → 0,84; kappa `lane.color` 0,00 → 0,00; α `lane.color` −0,308 → −0,327 (CI 95% [−0,421; −0,252]); ID switch/100 track-frame 0,00 → 2,01. So với team-gold: F1 huy 0,84 (14,4/15), thanh 1,00 (15,0/15).
Quyết định: ↻ Rework — lý do: lỗi chính 7,1% > ngưỡng 5%; 9/11 lỗi chính là QCV-21 (nghi gộp hai biển vào một ID) ở clip_357 và clip_349.
Rủi ro còn lại: chỉ 1/7 clip được đo đồng thuận (clip_086, 2 annotator); `road_curb` F1 0,66 vì lề bị xe đỗ che (EC-06) và ngưỡng `occluded` (EC-07) còn mở; team-gold lấy từ bản thanh nên F1 1,00 của thanh không đo độc lập.
