# Bàn giao Role A — Nguyễn Thanh Quang (2A202603083)

## Trạng thái

- **AUTOMATED_VALIDATION_PASS** cho phạm vi Role A: 33 test passed, preflight PASS, normalize XML 5 ảnh OMS/4 ảnh Pose; checker 0 ERROR. OMS còn 2 REVIEW do child `can_review=true`.
- **PENDING_HUMAN_REVIEW**: wa04 age/belt-harness; wa05 age, geometry/occlusion và Pose scope; reviewer cần xác nhận trước Release. QC04 và QC07 giữ `no` theo bằng chứng hiện có.
- **TEAM_SUBMISSION_PENDING**: PR #2 có artifact C độc lập OMS wa08, Pose wa08/wa13. Chưa có `B_oms_job43.xml`, `B_pose_job47.xml`, `B_lan2_oms.xml` hoặc lượt đầu OMS C wa13/wa17 kèm bằng chứng lock. A chưa mở XML hoặc tính toán/overlay vì thiếu cặp đã khóa. Nhóm có ba tên trong kế hoạch trong khi quy định cần 4–5 MSSV; Lead cần Coach xác nhận ngoại lệ.
- **Workspace**: CVAT localhost 2.74.1; chưa xác nhận là workspace chính thức của Coach.

## CVAT và annotation

- OMS task 36: 20 ảnh, segment 5, overlap 0; job 36 wa01–wa05, job 37 wa06–wa10, job 38 wa11–wa15, job 39 wa16–wa20. Schema person/child_seat/item đúng. Prelabel `work_noisy.xml` đã nạp vào job 38 (snapshot ngay sau import 9 shape) và job 39 (10 shape) sau khi xác nhận cả job trống; job 36 của A và job 37 của B không bị thay. Readback hiện tại job38 có 8 shape, wa14 thiếu một box so với prelabel và snapshot; job ở trạng thái `in progress`, đã giữ nguyên để C/Lead đối chiếu, không ghi đè.
- Pose task 37: 8 ảnh, segment 4, overlap 0; job 40 wa01/03/04/05, job 41 wa08/09/13/20. Skeleton `person` có 17 điểm. Job 41 của B không bị thay.
- OMS reviewed-after: 8 box (6 person, 2 child_seat, 0 item). Sửa box wa03 S5 và wa04 sau khi đối chiếu ảnh gốc.
- Pose reviewed-after: 3 skeleton/51 keypoint trên wa01, wa03 S5, wa04. Sửa cặp ID2/3 và ID4/5 tại wa03 S5 và wa04 S3; sửa gối wa01 và chân wa04 sau khi overlay độ phân giải cao. Wa03 S3 không đạt head-marker scope nên bỏ khỏi reviewed-after; wa05 cũng không có skeleton. Cả hai trường hợp có lý do trong review log và chờ reviewer.
- **Annotation độc lập**: CVAT task 38/job 42 cho OMS wa11/wa15 (5 shape); task 39/job 43 cho Pose wa20 (1 skeleton/17 node). Hai job đã hoàn tất, export và khóa checksum trước khi mở prelabel hoặc artifact B/C. Bản độc lập và ZIP nằm ngoài repo tại `D:\lab22\private_day22_role_a\independent`; chưa chia cho peer khi họ chưa khóa bản lần đầu.
- Task/job URLs, frame map và label IDs: `evidence/cvat/task_job_inventory.json`.
- CVAT readback trực tiếp mới nhất: job36=8 shape, job40=3 skeleton, job42=`completed`/5 shape, job43=`completed`/1 skeleton với 17 node; job37/job41 hiện 0 shape. Job38 đang `in progress`, 8 shape; wa14 vẫn lệch 1 box so với prelabel.

## Tệp bàn giao

- `oms_role_a_before.xml`, `pose_role_a_before.xml`: snapshot trước các sửa audit.
- `oms_role_a_reviewed_after.xml`, `pose_role_a_reviewed_after.xml`: export CVAT for images 1.1 sau các sửa audit, không có metadata owner.
- `qc_role_a.csv`, `review_log_role_a.csv`, `annotation_inventory.csv`, `review_notes.md`, `validation_report.md`, `checksums.sha256`.
- `evidence/cvat/`: API readback đã làm sạch, backup rỗng trước ghi và task/job map. Raw XML/ZIP export có metadata được chuyển ra ngoài repo.
- Bản độc lập và lock manifest: `D:\lab22\private_day22_role_a\independent\independent_lock_manifest.json`.

## Security

`.env.example` hiện dùng placeholder; credential local ở `.env` và file này nằm trong `.gitignore`. Không stage credential. Credential từng xuất hiện trong lịch sử công khai ở commit nền `08415a03239a84aae2eac9141e5aba7b704baf63`; Role A không rewrite history/force-push. Người dùng cần đổi mật khẩu đã lộ; Lead cần quyết định cách xử lý lịch sử với Coach.

## Handoff review artifact mới

PR #2 (`f7501bc`, OPEN) bàn giao C độc lập: OMS wa08 và Pose wa08/wa13. PR #1 (OPEN) không chứa ba file B đã liệt kê trong body: `B_oms_job43.xml`, `B_pose_job47.xml`, `B_lan2_oms.xml`. Cần B gửi chúng kèm bằng chứng khóa/export; C cần gửi lượt đầu OMS wa13/wa17 cùng lock evidence. Sau đó A sẽ ghép nhãn, tính IoU/attribute deltas và keypoint distance, tạo overlay có bất đồng, rồi chuyển đề xuất và ca cần xác nhận cho B/C. Không coi IoU giữa annotator là accuracy so với gold.
