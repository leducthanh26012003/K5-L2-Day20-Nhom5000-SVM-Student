# Changelog guideline v0 → v1

Mỗi dòng trỏ tới một đề xuất (CR) đã được Coach duyệt (người duyệt: Nghĩa, xem `cr_form.csv`).

| Rule ID | Thay đổi (thêm / sửa / bỏ) | CR | Lý do (có số liệu) |
|---|---|---|---|
| R-LANE-01 | thêm | CR-5000-01 | v0 chỉ có một câu trong bảng định nghĩa, không có Rule ID. Trên overlap clip_086 v1, vạch L1 bị tách thành 2 track (#1 f0–f41, #4 f35–f49) → ID switch 0 → 3 (2,01 / 100 track-frame). Quy tắc mới: một polyline qua điểm giữa các đoạn vạch đứt, cả vạch một track. |
| R-TRK-02 | sửa | CR-5000-02 | EC-06: lề trái clip_086 bị xe đỗ che; huy bỏ, thanh gán + `occluded` 50/50 frame → `road_curb` 51 FP, precision 0,49, F1 0,66 (IAA v1). Quy tắc mới: vẫn gán lề bị xe đỗ che nếu dự đoán được, bật `occluded`. |
| R-SIGN-01 | thêm | CR-5000-03 | Định nghĩa `traffic_sign` v0 không nói về biển gắn trên khối bê tông điều hướng (clip_349, 7 track `traffic_sign` trong bản v1). Quy tắc mới: bỏ qua, không gán. |
