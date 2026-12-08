# Báo cáo nhóm Day 22 OMS — Class A

## Seat map và bộ dữ liệu

Nhóm làm ca sáng với gói `class-a-student.zip`, gồm 20 ảnh tổng hợp SVIRO 960 × 640 từ camera nhìn hàng ghế sau Renault Zoe. Cả 20 JPEG đã được đối chiếu SHA-256 với manifest. Nhóm gán mới OMS trên `wa01–wa10`, sửa prelabel trên `wa11–wa20` và gán Pose 17 trên `wa01`, `wa03`, `wa04`, `wa05`, `wa08`, `wa09`, `wa13`, `wa20`. [Manifest gói ảnh](../../qc/pack_manifest.jsonl) · [Giấy phép SVIRO CC BY-NC-SA 4.0](../../data/licenses/SVIRO.md)

S3 ở trái ảnh, S4 ở giữa, S5 ở phải ảnh. Nhóm xác định `seat` theo vị trí hông trên bệ ghế. S1 và S2 nằm ngoài phạm vi quan sát của camera. [Seat map Zoe rear](../../config/seat_maps/zoe_rear.json) · [Guideline gán nhãn](../../docs/GUIDELINE.md)

## Before/after và ca khó

| Phạm vi | Bằng chứng hiện có | Kết quả kiểm |
| --- | --- | --- |
| A — OMS `wa01–wa05` và 4 ảnh Pose | Cả hai lượt export OMS có 8 box. Pose từ 4 còn 3 skeleton sau audit. A đã chỉnh box `wa03` S5 và `wa04`, đồng thời sửa một số điểm Pose trái/phải. [Bàn giao A](https://github.com/vietanhngx/K5-L23-Day22-NguyenVietAnh-OMS/blob/ae1ebfa/role_a_handoff/handoff.md) | Bản sau audit có 0 ERROR. OMS còn 2 REVIEW do cờ `can_review` trên box trẻ. |
| B — OMS `wa06–wa10` và Pose `wa08`, `wa09`, `wa13`, `wa20` | Hai XML từng job có 9 box và 5 skeleton. Bản độc lập OMS `wa13`, `wa17` có 6 box. [Các thay đổi của B](../../qc/review_log.csv) | Hai XML job chính có 0 ERROR, 2 REVIEW. OMS độc lập có 0 ERROR, 2 REVIEW. |
| C — lượt độc lập OMS `wa08`, Pose `wa08` và `wa13` | 3 box OMS và 3 skeleton. A có thể dùng cặp export B/C để đối chiếu. [PR bàn giao C](https://github.com/vietanhngx/K5-L23-Day22-NguyenVietAnh-OMS/pull/2) | 0 ERROR, 1 REVIEW do `can_review` trên box trẻ `wa08`. |
| C — đối chiếu Pose `wa20` | Bản đối chiếu `work/handoff/C/reviewed_wa20/pose.xml` có 1 skeleton S5, đủ 17 điểm. [Kết quả đối chiếu trong review log](../../qc/review_log.csv) | 0 ERROR, 0 REVIEW trên XML riêng của ảnh. Chờ áp dụng vào bản Pose toàn nhóm và xác nhận khớp box OMS. |
| Bản Pose ghép để rà soát | 8 ảnh đúng manifest, 8 skeleton. Ghép bản A sau audit, bản xuất của B và bản đối chiếu `wa20`. XML cục bộ tại `work/group_review/pose_after_candidate/pose.xml`. | 0 ERROR, 1 REVIEW (`R_SCOPE` tại `wa09`). Cần đối chiếu với OMS toàn nhóm trước khi xuất bản nộp. |

### Quyết định theo ảnh

| Ảnh | Kết quả và căn cứ |
| --- | --- |
| `wa02`, `wa04` | A giữ `adult` và `not_fastened` ở `wa02` sau audit. Ở `wa04`, phần nhìn thấy của ghế trẻ chưa đủ để xác nhận có dây chéo vai–hông của xe, nên A giữ `belt=unknown`. Tuổi và dây ở `wa04` còn chờ xác nhận cuối. |
| `wa03`, `wa05` | A loại skeleton `wa03` S3 khỏi bản sau audit vì thiếu mốc đầu đủ căn cứ. `wa05` có vùng người rất tối, chưa xác định được 6 điểm visible nên để trống Pose và giữ box OMS. Hình học box, occlusion và phạm vi Pose của `wa05` còn chờ xác nhận cuối. |
| `wa08`, `wa09` | B đổi skeleton của người bên phải sang S5 ở cả hai ảnh để khớp box OMS. Với `wa08`, B gán trẻ trên ghế S3 là `child` và bật `can_review`. Với `wa09`, người S5 cúi về cửa phải, chỉ có 5 điểm visible (ID 5, 7, 9, 12, 13) và tai ID 5 là mốc đầu. B giữ skeleton và ghi `UNCERTAIN_SCOPE`, checker báo `R_SCOPE`. Ghế trẻ S3 được giữ là ghế trống theo phần ảnh B đã kiểm. |
| `wa13`, `wa17` | B bật `can_review` cho box trẻ trong lượt OMS độc lập sau khi đối chiếu trẻ với ghế sơ sinh hoặc ghế trẻ. Các cảnh báo `R_PENDING` đã có lý do trong review log. |
| `wa20` | A và B cùng chọn S5. Bản đối chiếu giữ 10 điểm `visible` và 7 điểm `occluded` theo A (ID 4, 12–17). Tai bên phải bị khuất, còn hông, gối và cổ chân chỉ xác định được qua hình dáng quần và giày. Bản này dùng tọa độ của B cho mũi (ID 1), khuỷu (8–9) và cổ tay (10–11), dựa trên các mốc nhìn thấy trên ảnh. |

Đối chiếu sơ bộ B/C trên `wa08`: ba box OMS khớp lớp, ghế và các thuộc tính đã so, với IoU 0,930 (person S3), 0,939 (child_seat S3) và 0,991 (person S5). Ở Pose `wa08`, bản độc lập của C gán nhầm skeleton người bên phải là S3. Bản B và box OMS đều dùng S5. Bảng so điểm ghép skeleton này với S5 để tránh ghép nhầm với trẻ S3, đồng thời giữ nguyên nhãn gốc của cả hai bản. Sai khác tọa độ lớn nhất giữa hai người gán là 40,36 px cho người S5 `wa08` và 25,91 px cho trẻ S3 `wa13`. Hai bảng cục bộ nằm trong `work/group_review/A_comparison/` để A đối chiếu trên ảnh gốc.

## QC và quyết định bàn giao

**Hold.** Các bản từng phần đã chạy checker, nhưng nhóm chưa có đủ bốn XML toàn bộ để kiểm trước/sau review. Checker dừng ở `exports/after/oms.xml`. Tỷ lệ lỗi box theo gold chưa được xác định. [Phiếu QC](../../qc/qc_form.csv) · [Review log](../../qc/review_log.csv) · [Tiêu chí Release/Hold/Rework](../../RUBRIC.md#release-hold-và-rework)

Nhóm chắt lọc các tiêu chí dưới đây từ bài học và dùng chúng để đối chiếu ảnh gốc với nhãn trên bản cuối.

| Tiêu chí QC | Bằng chứng hoặc việc cần xác nhận trên bản cuối |
| --- | --- |
| 1. Đủ box người, kể cả trẻ | Kiểm đủ 20 ảnh OMS, ưu tiên trẻ trên ghế và người chỉ lộ một phần. Hiện thiếu XML lượt đầu và bản sau review của OMS `wa11–wa20`. |
| 2. Đủ box ghế trẻ, kể cả ghế trống | B đã xác nhận ghế S3 trống tại `wa09`. Kiểm ghế trống tại `wa16`, `wa17`, `wa18` và `wa20` trên OMS cuối. |
| 3. Seat và trường hợp trùng ghế | Đối chiếu box OMS với seat map và skeleton cùng ảnh. Pose `wa20` đã chốt S5. Với `wa14`, kiểm bản OMS cuối để xác nhận chỉ có một box cho người S3. |
| 4. Age và `can_review` | Các ca trẻ `wa08`, `wa13`, `wa17` đã có căn cứ trong bàn giao. Kiểm lại `wa04`, `wa05` và các box trẻ trên bản cuối. |
| 5. Belt theo phần nhìn thấy | Rà dây chéo vai–hông trên ảnh gốc. Đối chiếu trường hợp thiếu căn cứ ở `wa04`, `wa05` và các thuộc tính belt còn thiếu trong prelabel ở `wa12`, `wa19`. |
| 6. Item thuộc phạm vi và đủ cỡ | Đối chiếu các vật rời như carton `wa12`, túi `wa13`, ba lô `wa19` với box bản cuối. Item có cạnh ngắn dưới 20 px cần review. |
| 7. Box và cờ Occluded | Xác nhận box ôm phần nhìn thấy, nhất là `wa05` tối và người `wa11` bị cắt khung. Kiểm trạng thái 17 điểm trong các ca Pose khó theo bảng trên. |
| 8. XML đúng định dạng và đủ thuộc tính | Các bản từng phần đã mở được bằng parser. Cần xuất đủ hai OMS 20 ảnh và hai Pose 8 ảnh theo CVAT for images 1.1, bỏ metadata và chạy `verify-submission`. |

Trước khi chốt, nhóm cần kết quả đối chiếu của A cho OMS `wa08`, `wa13`, `wa17` và Pose `wa08`, `wa13`; kết quả của B cho OMS `wa11`, `wa15`; cùng bản tổng hợp trước/sau review. Cần chốt danh sách thành viên với Coach và bổ sung MSSV, báo cáo cá nhân còn thiếu theo hồ sơ thực tế. [Phân công người chốt](../../team_plan.md#lượt-gán-độc-lập-và-người-chốt) · [Hướng dẫn nộp](../../SUBMISSION.md)

## Phân công và lệnh chạy lại

| Thành viên | Phần việc |
| --- | --- |
| Nguyễn Thanh Quang (A) | Setup bộ ảnh và task OMS, gán `wa01–wa05`, gán độc lập và đối chiếu các ảnh theo kế hoạch. [Báo cáo cá nhân](2A202603083_NguyenThanhQuang.md) |
| Chu Thiên Phú (B) | Gán OMS `wa06–wa10`, Pose `wa08`, `wa09`, `wa13`, `wa20`, gán OMS độc lập `wa13`, `wa17` và tổng hợp review log. [Báo cáo cá nhân](2A202603114_ChuThienPhu.md) |
| Nguyễn Việt Anh (C) | Phụ trách OMS `wa11–wa20`, bàn giao lượt độc lập, đối chiếu `wa20`, điều phối QC và kiểm hồ sơ nộp. [Báo cáo cá nhân](2A202603095_NguyenVietAnh.md) · [Danh sách thành viên](../../TEAM.md) |

Chạy từ gốc repo với Python trong `.venv`, sau khi đã xuất đủ XML của nhóm:

```text
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
