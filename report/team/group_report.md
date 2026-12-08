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
| C — lượt đầu OMS `wa11–wa20` | Đã khóa bản xuất CVAT gồm 10 ảnh, 24 box tại `work/handoff/C/oms_first_pass/oms.xml`. Có thể dùng để đối chiếu với lượt độc lập của A và B. | 0 ERROR, 3 REVIEW. Hai box trẻ ở `wa17`, `wa18` còn thiếu `can_review`. |
| C — đối chiếu Pose `wa20` | Bản đối chiếu có 1 skeleton S5, đủ 17 điểm. [Kết quả đối chiếu trong review log](../../qc/review_log.csv) | 0 ERROR, 0 REVIEW trên XML riêng của ảnh. Bản đã được áp dụng vào Pose toàn nhóm và khớp box OMS S5. |
| C — review toàn nhóm | Nguyễn Việt Anh rà hai task ghép trên CVAT và lưu kết quả. Bản xuất sau review giữ 20 ảnh OMS, 41 box và 8 ảnh Pose, 7 skeleton. | 0 ERROR, 8 REVIEW do cờ `can_review` của trẻ. Bảy skeleton đều có đúng một box người khớp ảnh và ghế. |

### Quyết định theo ảnh

| Ảnh | Kết quả và căn cứ |
| --- | --- |
| `wa02`, `wa04` | Giữ `adult` ở `wa02` và `child` ở `wa04`. Cả hai dùng `not_fastened` trong bản sau review vì không thấy dây chéo trên phần thân nhìn rõ. |
| `wa03`, `wa05` | `wa03` giữ box ở S3 và S5, chỉ giữ Pose S5 vì người S3 thiếu mốc đầu. `wa05` giữ box OMS và để trống Pose vì ảnh quá tối. Tuổi và biên box người ở `wa05` còn khó xác nhận. |
| `wa08`, `wa09` | B đổi skeleton người bên phải sang S5 ở cả hai ảnh để khớp box OMS. Với `wa08`, B gán trẻ trên ghế S3 là `child` và bật `can_review`. Với `wa09`, người S5 cúi về cửa phải và chỉ có 5 điểm visible (ID 5, 7, 9, 12, 13). Sau khi C review, bản xuất giữ box OMS S5 và để trống Pose trên ảnh này. Ghế trẻ S3 được giữ là ghế trống. |
| `wa13`, `wa17` | B bật `can_review` cho box trẻ trong lượt OMS độc lập sau khi đối chiếu trẻ với ghế sơ sinh hoặc ghế trẻ. Các cảnh báo `R_PENDING` đã có lý do trong review log. |
| `wa20` | A và B cùng chọn S5. Bản đối chiếu giữ 10 điểm `visible` và 7 điểm `occluded` theo A (ID 4, 12–17). Tai bên phải bị khuất, còn hông, gối và cổ chân chỉ xác định được qua hình dáng quần và giày. Bản này dùng tọa độ của B cho mũi (ID 1), khuỷu (8–9) và cổ tay (10–11), dựa trên các mốc nhìn thấy trên ảnh. |

Đối chiếu sơ bộ B/C trên `wa08`: ba box OMS khớp lớp, ghế và các thuộc tính đã so, với IoU 0,930 (person S3), 0,939 (child_seat S3) và 0,991 (person S5). Ở Pose `wa08`, bản độc lập của C gán nhầm skeleton người bên phải là S3. Bản B và box OMS đều dùng S5. Bảng so điểm ghép skeleton này với S5 để tránh ghép nhầm với trẻ S3, đồng thời giữ nguyên nhãn gốc của cả hai bản. Sai khác tọa độ lớn nhất giữa hai người gán là 40,36 px cho người S5 `wa08` và 25,91 px cho trẻ S3 `wa13`. Hai bảng cục bộ nằm trong `work/group_review/A_comparison/` để A đối chiếu trên ảnh gốc.

## QC và quyết định bàn giao

**Hold về điều kiện nộp.** Đã có đủ bốn XML. Bản `before` là snapshot đúng bộ nhãn đã nạp vào CVAT ngay trước lượt review toàn nhóm của Nguyễn Việt Anh. Snapshot này đã bao gồm chỉnh sửa trước đó trong phần bàn giao của A và B. Bản `after` là bản xuất sau khi Việt Anh rà và lưu hai task. [OMS before](../../exports/before/oms.xml) · [Pose before](../../exports/before/pose.xml) · [OMS after](../../exports/after/oms.xml) · [Pose after](../../exports/after/pose.xml)

Hai lượt đều có 20 ảnh OMS, 41 box và 8 ảnh thuộc phạm vi Pose. Sau review, số skeleton giảm từ 8 còn 7 do nhóm để trống Pose `wa09`. Số REVIEW giảm từ 9 xuống 8, cả hai lượt đều có 0 ERROR. Tám REVIEW còn lại đến từ cờ `can_review` trên box trẻ. Cả bảy skeleton sau review khớp đúng một box `person` theo ảnh và ghế. Tỷ lệ lỗi box theo gold chưa được xác định. [Phiếu QC](../../qc/qc_form.csv) · [Review log](../../qc/review_log.csv) · [Tiêu chí Release/Hold/Rework](../../RUBRIC.md#release-hold-và-rework)

Nhóm chắt lọc các tiêu chí dưới đây từ bài học và dùng chúng để đối chiếu ảnh gốc với nhãn trên bản cuối.

| Tiêu chí QC | Bằng chứng hoặc việc cần xác nhận trên bản cuối |
| --- | --- |
| 1. Đủ box người, kể cả trẻ | Đã rà 20 ảnh OMS. Giữ box người ở `wa05` và `wa09` dù để trống Pose. |
| 2. Đủ box ghế trẻ, kể cả ghế trống | Bản sau review giữ box ghế trống ở `wa09`, `wa16`, `wa17`, `wa18` và `wa20`. |
| 3. Seat và trường hợp trùng ghế | Cả bảy skeleton khớp một box người cùng ảnh và ghế. Pose và box trẻ `wa20` đều S5. Bản OMS sau review giữ một box người S3 ở `wa14`. |
| 4. Age và `can_review` | Cả tám box trẻ đã bật cờ. Tuổi ở `wa05` còn khó xác nhận vì ảnh tối. |
| 5. Belt theo phần nhìn thấy | `wa02` và `wa04` không thấy dây chéo. `wa05` và `wa18` dùng `unknown` vì vùng dây tối. |
| 6. Item thuộc phạm vi và đủ cỡ | Chưa phân biệt được box item S3 ở `wa16` với nội thất xe. |
| 7. Box và cờ Occluded | Đã sửa biên box `wa03`, `wa04`, `wa05`. Biên người ở `wa05` còn khó xác nhận do ảnh tối. |
| 8. XML đúng định dạng và đủ thuộc tính | Đủ bốn XML CVAT for images 1.1, đã chạy `strip-metadata`. Hai bộ đúng phạm vi ảnh và qua checker với 0 ERROR. |

Nhóm giữ **Hold** vì còn ba ca cần xác nhận: tuổi và biên box ở `wa05`, kết quả đối chiếu Pose `wa08` của A, và lớp `item` ở `wa16`. [Review log](../../qc/review_log.csv)

## Phân công và lệnh chạy lại

Nhóm thực hiện bài với ba thành viên, mỗi người có MSSV và báo cáo cá nhân. Khi tự kiểm, phiên bản `verify-submission` trong repo vẫn dừng vì kiểm cứng 4–5 MSSV. Kết quả kiểm riêng của bốn XML và hai CSV đã được ghi ở mục QC.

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
