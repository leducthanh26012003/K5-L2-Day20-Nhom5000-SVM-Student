# Guideline v1 · Nhóm Nhom5000 · Road v2.0 · Ngày 05/12/2026

> Bản v1 áp dụng 3 CR đã duyệt (CR-5000-01, CR-5000-02, CR-5000-03), xem `changelog.md`. Chỗ đổi đánh dấu **[v1]**. Xuất PDF khi nộp (guideline_v1.pdf). Chỉ gán phần tử đường, không gán xe, người.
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

### Định nghĩa lớp

| Lớp | Là gì (gán) | Không phải (bỏ qua) | Cách vẽ |
|---|---|---|---|
| `lane` | Vạch sơn dọc theo chiều xe chạy, chia các làn hoặc đánh dấu mép phần đường xe chạy: nét đứt, nét liền, vạch đôi. | Vạch ngang (vạch dừng, vạch qua đường), mũi tên, chữ sơn, vệt bánh xe, vết nứt, bóng cây, vệt nước phản chiếu đèn. | Một polyline đi giữa vạch, từ điểm gần camera nhất đến điểm xa nhất còn thấy rõ; nét đứt theo **[v1] R-LANE-01**. Tối thiểu 2 điểm, thêm điểm khi đường cong lệch > 5 px. |
| `road_curb` | Ranh giới vật lý cao hơn mặt đường ở mép phần đường xe chạy: bó vỉa hè, bó đảo giao thông, bó dải phân cách. | Vạch sơn trên mặt đường, mép bãi cỏ không có bó, tường nhà, cọc tiêu, rào chắn tạm. | Một polyline theo chân bó, đúng chỗ bó tiếp giáp mặt đường. Mỗi đoạn bó liền mạch là một track. |
| `crosswalk` | Vùng vạch kẻ cho người đi bộ qua đường: các vạch trắng song song nằm ngang mặt đường. | Vạch giảm tốc, vạch dừng, vạch kẻ ô, vạch ngoài phần đường xe chạy. | Một polygon bao toàn bộ dải vạch, kể cả phần bị xe hoặc người che (ước lượng theo vạch hai bên). |
| `traffic_light` | Đầu đèn tín hiệu giao thông còn nhìn thấy mặt phát sáng: đèn ba màu, đèn người đi bộ, đèn vàng nhấp nháy. | Đèn chiếu sáng đường, đèn xe, đèn biển quảng cáo, mặt sau hoặc mặt bên của đầu đèn. | Một hộp ôm sát vỏ đầu đèn, không lấy cột và cần treo. Mỗi đầu đèn là một track. |
| `traffic_sign` | Biển báo giao thông và biển phụ theo QCVN 41 nhìn thấy mặt trước: biển cấm, hiệu lệnh, cảnh báo, chỉ dẫn, biển phụ ghi chữ. | Biển quảng cáo, biển tên cửa hàng, bảng số nhà, mặt sau biển; **[v1] R-SIGN-01** biển gắn trên khối bê tông điều hướng đặt trên đường. | Một hộp ôm sát mặt biển, không lấy cột. Biển phụ gắn dưới biển chính là một track riêng. |

**Thuộc tính.**
- `lane.position`: L1 và R1 là vạch gần nhất bên trái và bên phải tâm xe quay; L2 và R2 là vạch kế tiếp; xa hơn ghi `other`. Gán theo frame đầu tiên của track và giữ nguyên.
- `lane.style`: `dashed` khi vạch có khoảng trống lặp lại, `solid` khi liền. `lane.color`: `white`, `yellow`, `other`. `lane.kind`: `double` khi hai vạch song song sát nhau, còn lại `single`.
- `traffic_light.color`: màu của bóng đang sáng; `off` khi không bóng nào sáng; `unknown` khi không nhìn rõ. `traffic_light.type`: `vehicle` cho đèn xe, `pedestrian` cho đèn hình người, `beacon` cho đèn vàng nhấp nháy cảnh báo.
- `traffic_sign.group`: `prohibitory` biển cấm (viền đỏ, nền trắng); `mandatory` biển hiệu lệnh (tròn nền xanh); `warning` biển cảnh báo (tam giác viền đỏ, nền vàng); `information` biển chỉ dẫn (chữ nhật nền xanh); `supplementary` biển phụ ghi chữ hoặc số gắn dưới biển chính; `other` khi không thuộc các nhóm trên.

**Ngưỡng nhìn thấy.** Chỉ gán khi hộp có cạnh ngắn ≥ 8 px, hoặc polyline thấy rõ ≥ 40 px (xem R-TRK-03 và R-TRK-04).

## 2. Năm quy tắc quan trọng nhất cho video

Nguồn: Road v2.0 (`svmlab/taxonomy.py`, `cvat/labels.json`) · phiên bản v1.

1. **[R-TRK-01] ID ổn định.** Khi cùng một phần tử vật lý xuất hiện trong nhiều frame, thì track phải giữ **một ID** từ frame đầu đến frame cuối, kể cả khi thuộc tính đổi, đạt ID switch = 0 trên mỗi clip.
   Dương: đèn ở clip_158 giữ một ID từ f0 đến f49 dù đổi đỏ sang xanh. Âm: tạo track mới cho đèn khi đèn chuyển xanh ở f10.
2. **[R-TRK-02] Khi bị che.** Khi phần tử bị xe, người hoặc vùng làm mờ che quá 50% trong tối đa 10 frame rồi hiện lại, thì giữ track, bật `occluded` ở các frame bị che và vẽ theo vị trí ước lượng, đạt 0 track vắng giữa chừng mà không bật `occluded`.
   **[v1]** Lề (`road_curb`) bị xe đỗ che: vẫn gán nếu dự đoán được vị trí chân bó từ các đoạn còn thấy hai bên, bật `occluded` ở các frame bị che; không dự đoán được thì không gán.
   Dương: crosswalk ở clip_349 f0–f20 bị hàng xe máy che, vẫn giữ track; bó vỉa trái clip_086 sau hàng xe máy đỗ vẫn gán + `occluded`. Âm: xóa hộp biển cấm rẽ trái ở clip_158 f38 vì bị vùng làm mờ phủ.
3. **[R-TRK-03] Khi nào kết thúc track.** Khi phần tử chạm mép ảnh và ra khỏi khung, hoặc nhỏ dưới ngưỡng (cạnh ngắn của hộp < 8 px; polyline thấy rõ < 40 px) trong ít nhất 3 frame liên tiếp, thì đánh `outside` tại frame đầu tiên của chuỗi đó, đạt 0 hộp biến mất giữa ảnh (QCV-24).
   Dương: biển bên phải clip_357 ra khỏi mép phải thì đánh `outside` ngay frame đó. Âm: dừng track khi biển vẫn còn giữa ảnh.
4. **[R-TRK-04] Khi nào bắt đầu track mới.** Khi phần tử mới đạt ngưỡng kích thước ở R-TRK-03 trong ít nhất 3 frame liên tiếp, thì bắt đầu track tại frame đầu tiên đạt ngưỡng; phần tử vắng quá 10 frame rồi quay lại thì mở track mới, đạt 0 track ngắn hơn 3 frame.
   Dương: biển chỉ dẫn xanh ở clip_421 bắt đầu khi cạnh ngắn ≥ 8 px. Âm: tạo track 1–2 frame cho một chấm sáng ở xa.
5. **[R-LIGHT-01] Thuộc tính đổi theo thời gian.** Khi đèn đổi màu, thì `traffic_light.color` phải đổi **đúng ở frame đầu tiên** thấy bóng mới sáng và giữ nguyên đến lần đổi thật kế tiếp; lóa hoặc nhòe 1–2 frame không tính là đổi; không nhìn rõ bóng nào sáng thì ghi `unknown`, đạt flicker = 0.
   Dương: clip_158 đổi `red` → `green` tại f10; clip_349 đổi `red` → `green` tại f46. Âm: đổi màu ở f47 vì cả khung bị ám xanh.

## 3. Quy tắc bổ sung v1

6. **[v1] [R-LANE-01] Vạch nét đứt.** Khi vạch làn là nét đứt, thì không vẽ hộp hay polyline riêng cho từng đoạn vạch; vẽ **một polyline** qua điểm giữa các đoạn, từ đoạn gần camera nhất đến đoạn xa nhất còn thấy, nối thẳng qua khoảng trống; cả vạch là một track, đạt ID switch = 0 cho mỗi vạch.
   Dương: vạch L1 clip_357 là một polyline f0–f49. Âm: mỗi đoạn vạch đứt một hộp hoặc một track ngắn.
7. **[v1] [R-SIGN-01] Biển trên khối bê tông điều hướng.** Khi biển gắn trên khối bê tông điều hướng đặt trên mặt đường, thì **không gán** `traffic_sign`; chỉ gán biển trên cột, giá long môn hoặc cầu vượt.
   Dương: bỏ qua biển trên khối bê tông ở clip_349. Âm: tạo track `traffic_sign` cho biển đó.

## 4. Ca chưa rõ (để ngỏ, ghi vào edge_cases.csv)

- Cột đèn clip_158 có hai bóng sáng cùng màu: một hộp cho cả cụm hay hai hộp?
- Thanh chắn sơn đỏ trắng trên cầu clip_357 có tính là `road_curb` không?
- Biển phụ (chữ "CẤM …") dưới biển cấm ở clip_357: hộp riêng `supplementary` hay gộp vào biển chính?
- Vạch làn mờ và lóa phản chiếu trên đường ướt ở overlap clip_086: thấy bao nhiêu thì mới gán `lane`?
