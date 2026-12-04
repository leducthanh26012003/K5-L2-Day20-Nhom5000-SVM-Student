# So với team-gold và quyết định

Team-gold: `Nhom5000_clip_086_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| Nhom5000_clip_086_huy | 0,84 | 14,4 | 3 | 2,01 |
| Nhom5000_clip_086_thanh | 1,00 | 15,0 | 0 | 0,00 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| Nhom5000_clip_086_huy | lane | 100 | 0 | 7 | 0,97 |
| Nhom5000_clip_086_huy | road_curb | 49 | 0 | 51 | 0,66 |
| Nhom5000_clip_086_thanh | lane | 107 | 0 | 0 | 1,00 |
| Nhom5000_clip_086_thanh | road_curb | 100 | 0 | 0 | 1,00 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| Nhom5000_clip_086_huy | lane.style | 100 | — |
| Nhom5000_clip_086_huy | lane.color | 100 | 0,00 |
| Nhom5000_clip_086_thanh | lane.style | 107 | — |
| Nhom5000_clip_086_thanh | lane.color | 107 | 1,00 |

## Phiếu QC 2

Mẫu kiểm: 156 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 11 (7,1%) · lỗi nhẹ: 35 · ca mơ hồ chờ duyệt: 0

**Quyết định: ↻ Rework** — lý do: lỗi chính 11/156 = 7,1% > 5%.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| clip_086 | 11 | 207 | Đã lấy mẫu |
| clip_158 | 14 | 348 | Đã lấy mẫu |
| clip_224 | 20 | 101 | Đã lấy mẫu |
| clip_349 | 32 | 700 | Đã lấy mẫu |
| clip_354 | 20 | 400 | Đã lấy mẫu |
| clip_357 | 39 | 190 | Đã lấy mẫu |
| clip_421 | 20 | 500 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `Nhom5000_clip_086_huy.xml` · `d202fb4ee8243cb3ebac5ab8c58c81f20a273c3b74dac3c2b3e353eb993ca38b`
- `Nhom5000_clip_086_team-gold.xml` · `c8874dfcdb214725071bb72a5502906de2c9be1564cfe0eb6fe52147bbe6dcb2`
- `Nhom5000_clip_086_thanh.xml` · `dfae0fcdb1ab3d062badf9d9d629d41a9aa96e719e235563a76ce0b112582e6f`
- `Nhom5000_clip_158_duong.xml` · `fb2a66cd5c8f8ca75070ddc7adc43f31a8f5b403628baf5ab04e7343c11fb98f`
- `Nhom5000_clip_224_minh.xml` · `69e107b6d2b52b319d7499645672e923ed2898afc0d38a2083b709a6c5a9721a`
- `Nhom5000_clip_349_thanh.xml` · `9503bc07ee5979e202549c65ad284d432d2585414da503676165c4982f470c6d`
- `Nhom5000_clip_354_gemmap512.xml` · `ffbba67f71e7797fc7af9cfe1ca3db9ed188ecf3f25764562e3c34bcdaf44172`
- `Nhom5000_clip_357_huy.xml` · `ffd26b21fbb4d0bfef2786b08085aad207d4f62eb2c56d66c4654dcbd570a224`
- `Nhom5000_clip_421_duong.xml` · `1ae3ea49b52fb39bfda8b8765033e5730925e6d0d477326740b5a760649792cb`
- `qc2_sheet.csv` · `9642ac0dab8d1fd597fda56898cb58e59de94db17c97e580be09bf077849dcd3`
