# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Ghi ca, mã gói, seat map áp dụng và giấy phép SVIRO.

## Before/after và ca khó

Ghi tên ảnh, mã annotation khi có, bất đồng giữa hai lượt gán và cách reviewer xử lý. Nêu trường hợp pose chưa đủ scope kèm bằng chứng.

### Phần B (Chu Thiên Phú): OMS `wa06`–`wa10`, pose `wa08`, `wa09`, `wa13`, `wa20`, lượt hai OMS `wa13`, `wa17`

Chi tiết từng vấn đề ở [qc/review_log.csv](../../qc/review_log.csv).

| Ảnh | Lần đầu → sau sửa | Cách xử lý |
|---|---|---|
| `d22_wa08.jpg` | Skeleton người lớn bên phải ảnh `seat=S3` → `S5` | Đổi theo box `person` S5 cùng ảnh |
| `d22_wa09.jpg` | Skeleton người bên phải ảnh `seat=S3` → `S5` | Đổi theo box `person` S5 cùng ảnh |
| `d22_wa20.jpg` | Skeleton bé trên ghế trẻ `seat=S3` → `S5` | Hông ở x≈674/960, thuộc dải S5 |
| `d22_wa13.jpg`, `d22_wa17.jpg` | Lượt hai: box trẻ `can_review=false` → `true` | Trẻ trên ghế trẻ/ghế sơ sinh, guideline yêu cầu bật cờ |

Bản B sau sửa chạy `normalize` + `check`: 0 ERROR. REVIEW còn lại là `R_PENDING` ở `wa08`, `wa13`, `wa17` (trẻ đã bật `can_review`, đã đối chiếu ảnh) và `R_SCOPE` ở `wa09`.

**Ca khó**

- `d22_wa08.jpg`, person S5: dáng thiếu niên nhưng không ngồi ghế trẻ, gán `adult` theo guideline (không đoán tuổi theo vóc dáng). Bé S3 trên ghế trẻ gán `child`, bật `can_review`, `belt=not_fastened` vì không thấy dây chéo vai–hông.
- `d22_wa09.jpg`: ảnh rất tối. Person S5 cúi về cửa phải, đầu gần như ra ngoài khung. Pose là `UNCERTAIN_SCOPE`: 5/17 điểm visible (ID 5, 7, 9, 12, 13), mốc đầu duy nhất là tai ID 5, ID 1–4 outside. B giữ skeleton và box OMS; checker báo `R_SCOPE` đúng ca này. `child_seat` S3 đã tăng sáng, không thấy bằng chứng có trẻ, giữ ghế trống.

## QC và quyết định bàn giao

Liên kết phiếu QC và review log. Ghi Release, Hold hoặc Rework cùng căn cứ.

## Phân công và lệnh chạy lại

Liên kết TEAM.md. Ghi lệnh dùng để chuẩn hóa, chạy checker và kiểm bài nộp.
