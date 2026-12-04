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

## Phân tích bất đồng

