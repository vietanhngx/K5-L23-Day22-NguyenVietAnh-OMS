# Báo cáo audit và validation Role A — Day 22 OMS

## Kết luận theo phạm vi

- `AUTOMATED_VALIDATION_PASS` cho phần Role A đã làm: test suite pass, preflight pass, XML parse/normalize được, checker subset không có `ERROR`.
- `PENDING_HUMAN_REVIEW`: QC04/QC07 vẫn `no`; wa04 child/belt-harness và wa05 age/geometry/occlusion/Pose scope cần người phụ trách xác nhận. Không ghi nhận human sign-off.
- `TEAM_SUBMISSION_PENDING`: PR #2 bàn giao C độc lập OMS wa08 và Pose wa08/wa13, nhưng chưa có `B_oms_job43.xml`, `B_pose_job47.xml`, `B_lan2_oms.xml`; chưa có export lượt đầu C OMS wa13/wa17. Chưa mở cặp, chưa tính metric/overlay do chưa xác nhận đủ lock/export. TEAM hiện mới có một MSSV điền; plan nêu ba người, trong khi checker yêu cầu 4–5. Lead cần Coach xác nhận ngoại lệ.
- CVAT đang là localhost, chưa được Coach xác nhận là workspace chính thức. Không tuyên bố toàn bài nhóm hoặc điểm 100/100.

## Môi trường, repo và dữ liệu

- Branch `ThanhQuang`, commit nền trước lượt hoàn tất `08415a03239a84aae2eac9141e5aba7b704baf63`; branch đã fetch origin trước khi đọc plan.
- ZIP Class A SHA-256: `132156910BC52A7571DFEB832BAABEFA5C5B257F27246A4B1AA1A30CF0749869`; ZIP test OK. Pack manifest có 20 ảnh, 8 pose_required; 20/20 ảnh khớp SHA-256, 0 ảnh thiếu/sai; kích thước 960×640. Preflight `OFFLINE_READY`, seat map `zoe_rear_v1`.
- CVAT local 2.74.1. Task 36 OMS có 20 ảnh/segment 5/overlap 0; task 37 Pose có 8 ảnh/segment 4/overlap 0. Schema class và thuộc tính khớp config của repo.
- Main OMS jobs 36/37/38/39 tương ứng wa01–05/06–10/11–15/16–20. Trước import, jobs 38/39 đã xác minh rỗng. Snapshot ngay sau import cho 9 shape ở job38 và 10 shape ở job39. Readback sau đó hiện job38 còn 8 shape; wa14 có 1 box thay vì 2 box trong source prelabel, và job ở trạng thái `in progress`. Giữ nguyên hiện trạng, không ghi đè; C/Lead cần đối chiếu. Job 36 của A, job 37 của B và Pose job 40/41 không bị thay.
- Pose jobs 40/41 tương ứng wa01/03/04/05 và wa08/09/13/20. Job 41 không bị Role A sửa.
- Đồng bộ cuối: `git fetch origin --prune` thành công; đã đọc `origin/main`, `origin/ThanhQuang`, `origin/phu`, `origin/vanh-handoff`. PR #1 và #2 đều OPEN, không merge. PR #2 commit `f7501bc` bàn giao artifact C độc lập; PR #1 body xác nhận ba file B không nằm trong PR. Tìm trong `D:\lab22` không thấy artifact B.
- Kiểm tra CVAT trực tiếp qua API với credential `.env` (không ghi credential): job36 có 8 shape; job40 có 3 skeleton; job42 `completed` có 5 shape; job43 `completed` có 1 skeleton/17 keypoint. So sánh XML với API theo từng ảnh, box/skeleton, class, toàn bộ attributes, tọa độ và trạng thái keypoint cho job36/40/42/43 đều khớp. Bốn hash XML/ZIP trong lock manifest độc lập A cũng khớp. Job37 và job41 hiện 0 shape; không thể coi chúng là export B đã khóa. Job38 có 8 shape và đang `in progress`; mismatch wa14 vẫn cần C/Lead xử lý. Không chỉnh sửa annotation trong lượt kiểm tra này.

## Audit và readback

- OMS job 36 readback: 8 rectangle, 6 person (adult 4, child 2), 2 child_seat, 0 item. Sửa box person S5 wa03 để gồm hai tay đang thấy; mở rộng person wa04 tới phần chân; chỉnh child_seat wa04. wa02 giữ adult/S5, `belt=not_fastened`; wa04/wa05 `belt=unknown` khi thiếu bằng chứng dây.
- Pose job 40 readback reviewed-after: 3 skeleton đủ 17 node (51 keypoint): wa01 S3 11 visible/2 occluded/4 outside; wa03 S5 9/4/4; wa04 S3 11/6/0. Overlay ảnh gốc xác nhận đã sửa ID2/3 và ID4/5 ở wa03 S5 và wa04 S3; sửa lại knee/ankle wa04 và đổi knee wa01 đang đặt trên váy thành outside.
- Wa03 S3 không có skeleton trong reviewed-after: ID1 ban đầu đặt trên tóc, không xác định được head landmark đáng tin cậy; cổ tay phải cũng mơ hồ. Wa05 Pose cũng không có skeleton vì ảnh/crop không chứng minh đủ ít nhất 6 điểm visible cùng head landmark. Hai scope case đang chờ reviewer; checker không phát hiện người/skeleton bị bỏ sót.
- Reviewed-after XML được export riêng từ job 36/40 định dạng CVAT for images 1.1, không kèm ảnh và đã strip `<meta>`. Before XML được giữ riêng, không ghi đè.

## Annotation độc lập

- OMS task 38/job 42 nhãn trống, chỉ ảnh gốc wa11/wa15; 5 shape đọc lại, job completed và export riêng.
- Pose task 39/job 43 nhãn trống, chỉ ảnh gốc wa20; 1 skeleton/17 node đọc lại, job completed và export riêng.
- Hai bản độc lập được gán trước khi mở prelabel hoặc artifact lần đầu B/C, đã khóa bằng `independent_lock_manifest.json` với hash ảnh nguồn, XML/ZIP, timestamp UTC. Check riêng: OMS 2 ảnh/5 box, 0 ERROR/1 REVIEW; Pose 1 ảnh/1 pose, 0 ERROR/0 REVIEW.
- XML/ZIP độc lập, lock manifest và raw export metadata nằm tại `D:\lab22\private_day22_role_a\independent` và thư mục private cùng cấp, ngoài repo. Chưa chia cho B/C khi chưa có artifact đã khóa của họ.

## QC và lệnh kiểm

- QC 8 câu: yes, yes, yes, no, yes, yes, no, yes. QC04 no do age wa05 chưa đủ căn cứ; QC07 no do geometry/occlusion wa05 còn mờ.
- Checker Role A sau sửa: OMS 5 ảnh/8 box/0 pose/**0 ERROR/2 REVIEW** (`R_PENDING` child); Pose 4 ảnh/0 box/3 pose/**0 ERROR/0 REVIEW**. `--fail-on-confirmed-errors` exit 0.
- Unit tests: **33 passed**. `preflight`: `OFFLINE_READY`. Final normalize/check: OMS 5 ảnh/8 box/0 ERROR/2 REVIEW; Pose 4 ảnh/3 skeleton/0 ERROR/0 REVIEW. `verify-submission --root .` trả exit 2 vì thiếu `exports/after/oms.xml`; không tuyên bố PASS toàn nhóm.

## Security và giới hạn

- Credential đã chuyển vào `.env` local (được Git ignore); `.env.example` hiện chỉ có placeholder. Không stage `.env`.
- Hai XML `.raw` và hai ZIP export Before có metadata owner/user đã chuyển ra ngoài repo. Trong repo chỉ giữ XML đã strip metadata. Không thêm ảnh Class A hoặc ZIP vào commit.
- Credential từng nằm trong commit công khai `08415a03239a84aae2eac9141e5aba7b704baf63`. Sửa file hiện tại không xóa lịch sử; mật khẩu cần được đổi. Không rewrite history/force-push; Lead cần quyết định bước xử lý lịch sử với Coach.
- `TEAM_SUBMISSION_PENDING` vẫn còn do thiếu artifact review B/C, chưa có xác nhận Coach về workspace và ngoại lệ quy mô nhóm.

## Handoff artifact mới và yêu cầu tiếp theo

- C bàn giao qua PR #2: `role_c_handoff/oms_independent.xml` (wa08); `role_c_handoff/pose_independent.xml` (wa08, wa13). Chưa mở nội dung XML vì chưa đủ cặp đã khóa để đối chiếu.
- Cần B cung cấp `B_oms_job43.xml`, `B_pose_job47.xml`, `B_lan2_oms.xml` cùng bằng chứng lock; cần C cung cấp lượt đầu OMS wa13/wa17 và bằng chứng lock. Khi đủ điều kiện, A ghép box/keypoint, tính IoU/delta class/attributes/visibility và khoảng cách keypoint, tạo overlay ảnh gốc, rồi chuyển đề xuất và ca chuyên môn cho người phụ trách. IoU liên annotator không phải accuracy so với gold.
- Người phụ trách cần xác nhận: wa03 S3 scope; wa04 age và belt/harness; wa05 age, geometry/occlusion và Pose scope. QC04/QC07 vẫn `no`; không có human sign-off.
