# Guideline v0 · Nhóm Nhom5000 · Road v2.0 · Ngày 04/12/2026

> Tối đa một trang. Xuất PDF khi nộp (guideline_v0.pdf). Chỉ gán phần tử đường, không gán xe, người.
> Số frame theo CVAT, đếm từ 0: `f10` là ảnh thứ 11 của clip. Clip 10 s, 5 fps, 50 frame (f0–f49).

## 1. Lớp cốt lõi (5 lớp) và lý do

Dùng 5 lớp này cho cả hai vòng trên 7 clip phải nộp. Bỏ qua `stop_line`, `drivable`, `road_arrow`, `road_text`, xe và người.

| Lớp | Kiểu | Thuộc tính bắt buộc | Vì sao chọn (theo clip của nhóm) |
|---|---|---|---|
| `lane` | polyline | `position`, `style`, `color`, `kind` | Overlap clip_086 (đêm, đường ướt) và clip_357 (cầu) có vạch chia làn rõ. Đo được độ lệch polyline và kappa của `style`, `color`. |
| `road_curb` | polyline | — | Có ở clip_158, clip_224, clip_354, clip_357: dải phân cách, mép vỉa hè và đảo giao thông. |
| `crosswalk` | polygon | — | Vạch qua đường lớn ở clip_349 và clip_354, bị xe máy và người đi bộ che một phần. |
| `traffic_light` | rectangle | `color` (đổi theo thời gian), `type` | Có ở clip_158, clip_349, clip_354; đèn đổi màu trong clip nên kiểm được quy tắc thuộc tính theo thời gian. |
| `traffic_sign` | rectangle | `group` | Có ở clip_158, clip_349, clip_357, clip_421 (biển cấm, biển phụ, biển chỉ dẫn trên cầu vượt). |

**Cách vẽ chung.** `lane` và `road_curb`: vẽ theo mép vạch hoặc mép vỉa gần làn xe, từ điểm gần camera nhất đến điểm xa nhất còn thấy rõ, tối thiểu 2 điểm, thêm điểm khi đường cong lệch > 5 px. `lane.position`: L1/R1 là vạch gần nhất bên trái/phải xe quay, L2/R2 là vạch kế tiếp, còn lại `other`. `crosswalk`: một polygon bao toàn bộ dải vạch. Hộp `traffic_light`, `traffic_sign`: ôm sát phần vỏ đèn hoặc mặt biển, không lấy cột.

## 2. Năm quy tắc quan trọng nhất cho video

Nguồn: Road v2.0 (`svmlab/taxonomy.py`, `cvat/labels.json`) · phiên bản v0.

1. **[R-TRK-01] ID ổn định.** Khi cùng một phần tử vật lý xuất hiện trong nhiều frame, thì track phải giữ **một ID** từ frame đầu đến frame cuối, kể cả khi thuộc tính đổi, đạt ID switch = 0 trên mỗi clip.
   Dương: đèn ở clip_158 giữ một ID từ f0 đến f49 dù đổi đỏ sang xanh. Âm: tạo track mới cho đèn khi đèn chuyển xanh ở f10.
2. **[R-TRK-02] Khi bị che.** Khi phần tử bị xe, người hoặc vùng làm mờ che quá 50% trong tối đa 10 frame rồi hiện lại, thì giữ track, bật `occluded` ở các frame bị che và vẽ theo vị trí ước lượng, đạt 0 track vắng giữa chừng mà không bật `occluded`.
   Dương: crosswalk ở clip_349 f0–f20 bị hàng xe máy che, vẫn giữ track. Âm: xóa hộp biển cấm rẽ trái ở clip_158 f38 vì bị vùng làm mờ phủ.
3. **[R-TRK-03] Khi nào kết thúc track.** Khi phần tử chạm mép ảnh và ra khỏi khung, hoặc nhỏ dưới ngưỡng (cạnh ngắn của hộp < 8 px; polyline thấy rõ < 40 px) trong ít nhất 3 frame liên tiếp, thì đánh `outside` tại frame đầu tiên của chuỗi đó, đạt 0 hộp biến mất giữa ảnh (QCV-24).
   Dương: biển bên phải clip_357 ra khỏi mép phải thì đánh `outside` ngay frame đó. Âm: dừng track khi biển vẫn còn giữa ảnh.
4. **[R-TRK-04] Khi nào bắt đầu track mới.** Khi phần tử mới đạt ngưỡng kích thước ở R-TRK-03 trong ít nhất 3 frame liên tiếp, thì bắt đầu track tại frame đầu tiên đạt ngưỡng; phần tử vắng quá 10 frame rồi quay lại thì mở track mới, đạt 0 track ngắn hơn 3 frame.
   Dương: biển chỉ dẫn xanh ở clip_421 bắt đầu khi cạnh ngắn ≥ 8 px. Âm: tạo track 1–2 frame cho một chấm sáng ở xa.
5. **[R-LIGHT-01] Thuộc tính đổi theo thời gian.** Khi đèn đổi màu, thì `traffic_light.color` phải đổi **đúng ở frame đầu tiên** thấy bóng mới sáng và giữ nguyên đến lần đổi thật kế tiếp; lóa hoặc nhòe 1–2 frame không tính là đổi; không nhìn rõ bóng nào sáng thì ghi `unknown`, đạt flicker = 0.
   Dương: clip_158 đổi `red` → `green` tại f10; clip_349 đổi `red` → `green` tại f46. Âm: đổi màu ở f47 vì cả khung bị ám xanh.

## 3. Ca chưa rõ (để ngỏ, ghi vào edge_cases.csv)

- Cột đèn clip_158 có hai bóng sáng cùng màu: một hộp cho cả cụm hay hai hộp?
- Thanh chắn sơn đỏ trắng trên cầu clip_357 có tính là `road_curb` không?
- Biển phụ (chữ "CẤM …") dưới biển cấm ở clip_357: hộp riêng `supplementary` hay gộp vào biển chính?
- Vạch làn mờ và lóa phản chiếu trên đường ướt ở overlap clip_086: thấy bao nhiêu thì mới gán `lane`?
