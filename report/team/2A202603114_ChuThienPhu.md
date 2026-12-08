# Báo cáo cá nhân Day 22 OMS

Chu Thiên Phú · MSSV 2A202603114 · vai trò **B** theo [team_plan.md](../../team_plan.md) · ca sáng (class-a)

## Phần việc phụ trách

| Việc | Ảnh | Loại nhãn | CVAT |
|---|---|---|---|
| Vẽ mới OMS | `d22_wa06.jpg`–`d22_wa10.jpg` | `person`, `child_seat`, `item` và thuộc tính | Task OMS, job 43 |
| Gán pose 17 điểm | `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` | skeleton `person` + `seat` | Task Pose, job 47 |
| Gán OMS độc lập lần hai | `d22_wa13.jpg`, `d22_wa17.jpg` (lần đầu: C, người chốt: A) | box OMS, bắt đầu từ nhãn trống | Task riêng, job 48 |
| Chuẩn bị task Pose | 8 ảnh `pose_required=true` | segment 4, overlap 0, 2 job | Task Pose |
| Tổng hợp review log, viết mục Before/after và ca khó | — | — | [review_log.csv](../../qc/review_log.csv), [group_report.md](group_report.md) |

## Đóng góp và kiểm chéo

- Gán 9 box OMS trên 5 ảnh `wa06`–`wa10`: 4 `child_seat` S3 (gồm 3 ghế trống ở `wa06`, `wa07`, `wa09`), 3 `person` (1 trẻ ở `wa08`), 2 `item` ở `wa10`.
- Gán 5 skeleton trên 4 ảnh pose, mỗi skeleton đủ 17 ID, đánh ID theo phía ảnh.
- Gán độc lập lần hai 6 box trên `wa13`, `wa17` trong task riêng, chỉ export rồi mới gửi người chốt.
- Tự kiểm bằng `normalize` + `check` sau khi sửa: 0 ERROR trên cả bản chính và bản lần hai.
- Sửa lỗi của chính mình phát hiện khi kiểm: `seat` của 3 skeleton để S3 trong khi người ngồi S5 (`wa08`, `wa09`, `wa20`); `can_review` chưa bật cho trẻ ở lượt hai `wa13`, `wa17`.
- Ghi 13 dòng review log, không còn dòng `open`.

**Ca đã giải quyết — `d22_wa09.jpg`.** Ảnh rất tối, người ngồi S5 cúi về cửa phải, đầu gần như ra ngoài khung. Pose chỉ có 5/17 điểm visible (ID 5, 7, 9, 12, 13) và tai ID 5 là mốc đầu duy nhất, nên theo guideline là `UNCERTAIN_SCOPE`. Tôi giữ skeleton và box OMS, ghi lý do vào review log; checker báo `R_SCOPE` (REVIEW) đúng ca này. Ghế trẻ S3 được tăng sáng để xem, không thấy bằng chứng có trẻ nên giữ là ghế trống.

**Ca tuổi — `d22_wa08.jpg`.** Người ngồi S5 có dáng thiếu niên nhưng không ngồi ghế trẻ, nên gán `adult` theo guideline (không đoán tuổi theo vóc dáng). Bé trên ghế trẻ S3 gán `child` và bật `can_review`.

## Bằng chứng

- Review log: [qc/review_log.csv](../../qc/review_log.csv), các dòng `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa17.jpg`, `d22_wa20.jpg`, người kiểm `Phu`.
- Báo cáo nhóm: mục "Before/after và ca khó" → "Phần B" trong [group_report.md](group_report.md).
- Export CVAT for images 1.1 đã bàn giao: `B_oms_job43.xml` và `B_pose_job47.xml` cho C ghép vào `exports/`, `B_lan2_oms.xml` cho A chốt.
- Lệnh tự kiểm đã chạy:

```text
python -m oms_lab normalize --input <thư mục chứa oms.xml, pose.xml> --manifest work/images.jsonl --out work/b
python -m oms_lab check --input work/b --out reports/b --config config/lab.yaml
```

Kết quả: bản chính `n_error=0`, `n_review=2` (`R_PENDING` ở `wa08`, `R_SCOPE` ở `wa09`); bản lần hai `n_error=0`, `n_review=2` (`R_PENDING` ở `wa13`, `wa17`).

- Dùng AI (Claude) để đọc đề, đối chiếu nhãn với guideline qua API CVAT và soạn review log; tôi tự gán toàn bộ nhãn trong CVAT và tự kiểm vị trí điểm pose.
