# Exit ticket và retro · Day 20 · Nhom5000

## Tự chấm (7 điểm)

### leducthanh26012003 (Thanh · Data lead)

1. **Chỉ số thay đổi rõ nhất v0 → v1:** ID switch trên overlap clip_086 tăng từ 0 (0,00 / 100 track-frame) lên 3 (2,01 / 100 track-frame), do vạch L1 trong bản v1 của thanh bị tách thành 2 track. F1 micro gần như không đổi: 0,83 → 0,84; kappa `lane.color` giữ 0,00 → 0,00.
2. **Quy tắc khó nhất:** R-TRK-02 (CR-5000-02), lề trái bị xe máy đỗ che ở clip_086 f25 và f49 (EC-06). Một người bỏ, một người gán + `occluded` cả 50 frame, làm `road_curb` có 51 FP, F1 0,66.
3. **Quyết định:** ↻ Rework. Mẫu kiểm 156 nhãn trên 7 clip; lỗi nặng 0, lỗi chính 11/156 = 7,1% (> 5%), lỗi nhẹ 35. 9/11 lỗi chính là QCV-21 (nghi gộp hai biển vào một ID) ở clip_357 và clip_349.

### (tài khoản GitHub của thành viên 2): Phạm Trần Anh

1. GemmaP512


### (tài khoản GitHub của thành viên 3): Nguyễn Viết Minh

1. minh23012003


### (tài khoản GitHub của thành viên 4): Phạm Quang Huy

1. feedfoot


### (tài khoản GitHub của thành viên 5): Cao Văn Dương

1. Duong122702


## Retro nhóm (3 điểm)

1. **Giữ lại:** chạy `check_tracks` và `cvat_video scrub` ngay sau mỗi lần export, trước khi commit. Bước này bắt được export clip_357 nhầm nội dung clip_086 và lỗi đổi màu đèn trễ một frame ở clip_349 trước khi tính IAA.
2. **Mất thời gian nhất:** export và kiểm lại từng clip. Clip_357 phải export lại 2 lần (lần 1 nhầm clip_086, lần 2 sai định dạng CVAT for images); clip_349 sửa đèn 2 lần. Bất đồng lớn nhất là màu và kiểu nét vạch L1 ở clip_086: huy `dashed`/`white`, thanh `yellow`, kappa `lane.color` 0,00 ở cả v0 và v1.
3. **Lần sau đổi:** (a) thử gán chung 3 frame của overlap clip và chốt quy tắc vạch, lề bị che trước khi gán độc lập; phụ trách: Huy (Guideline owner). (b) Đặt tên task CVAT theo `Nhom5000_clip_XXX_bidanh` ngay khi tạo task và kiểm định dạng export (CVAT for video 1.1) trước khi gửi; phụ trách: Thanh (Data lead).
