# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: Nhom5000_clip_086_huy.xml, Nhom5000_clip_086_thanh.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### huy ↔ thanh

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 96 | 4 | 4 | 0,96 | 0,96 | 0,96 | 3,6 | 0,81 |
| road_curb | polyline | 49 | 51 | 0 | 0,49 | 1,00 | 0,66 | 6,0 | 0,49 |

F1 gộp (micro): **0,83**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 96 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 96 | 0,00 | cần sửa quy tắc (< 0,6) |
| traffic_sign.group | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 145 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 96 | 2 | 52,1% | -0,308 | [-0,404; -0,232] | không dùng (< 0,667) |
| lane.color | 96 | 2 | 52,1% | -0,308 | [-0,404; -0,232] | không dùng (< 0,667) |
| traffic_sign.group | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| huy | 0 | 149 | — |
| thanh | 0 | 200 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `Nhom5000_clip_086_huy.xml` · `d202fb4ee8243cb3ebac5ab8c58c81f20a273c3b74dac3c2b3e353eb993ca38b`
- `Nhom5000_clip_086_thanh.xml` · `fbc40d504db965691c3d4cf25ac9808f7920730f39e496549b02545aaeadb381`

## IAA v1

- File: Nhom5000_clip_086_huy.xml, Nhom5000_clip_086_thanh.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### huy ↔ thanh

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 100 | 7 | 0 | 0,93 | 1,00 | 0,97 | 2,5 | 0,91 |
| road_curb | polyline | 49 | 51 | 0 | 0,49 | 1,00 | 0,66 | 6,0 | 0,49 |

F1 gộp (micro): **0,84**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 100 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.color | 100 | 0,00 | cần sửa quy tắc (< 0,6) |
| traffic_sign.group | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **3** trên 149 track-frame đã khớp → **2,01 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 100 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.color | 100 | 2 | 50,0% | -0,327 | [-0,421; -0,252] | không dùng (< 0,667) |
| traffic_sign.group | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| huy | 0 | 149 | — |
| thanh | 0 | 207 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `Nhom5000_clip_086_huy.xml` · `d202fb4ee8243cb3ebac5ab8c58c81f20a273c3b74dac3c2b3e353eb993ca38b`
- `Nhom5000_clip_086_thanh.xml` · `dfae0fcdb1ab3d062badf9d9d629d41a9aa96e719e235563a76ce0b112582e6f`

## Phân tích bất đồng

Overlap clip_086 (Hà Nội, đêm), 2 annotator độc lập (huy, thanh), 50 frame. Đã mở hai bản v0 chồng lên cùng frame. Tìm được 3 bất đồng; số frame tính từ 0.

| # | Clip / frame | huy gán | thanh gán | Khác biệt thấy được | Ảnh hưởng số đo | Triage |
|---|---|---|---|---|---|---|
| 1 | clip_086 f0–f49 (rõ nhất f25, f33) | Vạch làn L1 bên trái: `style=dashed`, `color=white` | Cùng vạch: `style=solid`, `color=yellow` | Ảnh cho thấy vạch tim đường bên trái là vạch vàng, liền. Hình học hai bản khớp (lệch TB 3,6 px), chỉ khác thuộc tính. | `lane.style` và `lane.color`: kappa 0,00, α −0,308, % thô 52,1% trên 96 cặp | A: huy gán sai thuộc tính |
| 2 | clip_086 f0–f49 (rõ nhất f25, f49) | Không vẽ lề bên trái | `road_curb` mép vỉa hè trái, từ (0,545) đến khoảng (511,493), bật `occluded` cả 50 frame | Bó vỉa trái nằm sau hàng xe máy đỗ và người đi bộ, chỉ thấy từng đoạn. Guideline chưa nói phải gán lề khi bị xe đỗ che gần hết hay bỏ qua. | `road_curb`: 51 FP, precision 0,49, F1 0,66 | B: quy tắc mơ hồ (R-TRK-02 và định nghĩa `road_curb`) |
| 3 | clip_086 f33; f0–f27 | Lề phải: vắng ở f33 rồi quay lại, không bật `occluded`. Không bật `occluded` cho vạch làn ở frame nào | Lề phải có mặt cả 50 frame, `occluded` 49 frame; vạch R1 `occluded` 28 frame, vạch L1 15 frame | Ở f33 xe máy che mép phải. Hai người dùng ngưỡng "che quá 50%" khác nhau nên cờ `occluded` lệch nhau trên phần lớn clip. | Không tính vào F1 hay kappa; `check_tracks` báo QCV-24 cho track lề của huy ở f33 | B: ngưỡng 50% trong R-TRK-02 khó ước lượng bằng mắt |

Hướng xử lý:

- Ca 1 ở v1: thanh đổi vạch L1 thành `dashed`, `yellow` và tách thành 2 track (#1 f0–f41, #4 f35–f49); huy giữ `dashed`, `white`. Kết quả v1: `lane.style` mọi cặp cùng `dashed` (kappa không xác định), `lane.color` vẫn kappa 0,00, α −0,327; ID switch tăng từ 0 lên 3 (2,01 / 100 track-frame) do tách track, trái R-TRK-01. Ảnh phóng to cho thấy vạch vàng, liền ở f10 và f30, đứt từ khoảng f38; nên cả hai bản đều ghi `dashed` ở đoạn đầu chưa khớp ảnh. Cần nhóm thống nhất: màu `yellow`, kiểu nét đổi theo đoạn (hoặc gửi CR cho phép đổi `style` trong một track), và gộp lại một ID.
- Ca 2 và ca 3 do quy tắc mơ hồ: đã ghi vào `edge_cases.csv` (EC-06, EC-07); cần gửi CR làm rõ (gán lề bị xe đỗ che hay không; cách ước lượng "che quá 50%").
- F1 gộp v1 0,84 (v0 0,83); `road_curb` vẫn 51 FP vì ca 2 chưa có quyết định.
