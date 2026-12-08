# Bàn giao Role A — Nguyễn Thanh Quang (2A202603083)

## Kết quả

Candidate annotations đã được lưu và đọc lại từ CVAT local. Task/job URLs, label IDs và frame map nằm trong `evidence/cvat/task_job_inventory.json`. OMS job 36: wa01–wa05, 8 box. Pose job 40: wa01/wa03/wa04/wa05, 4 skeleton/68 node; wa05 để trống do `UNCERTAIN_SCOPE`.

`AUTOMATED_VALIDATION_PASS`: pytest 33 passed; manifest 20/20 SHA khớp; preflight PASS; checker subset 0 ERROR. OMS có 2 REVIEW do `can_review=true` trên các child.

`PENDING_HUMAN_REVIEW`: xem `qc_role_a.csv`, `review_log_role_a.csv` và `review_notes.md`. Age wa02, seat wa03, belt/harness wa04, child review flags, và geometry/scope wa05 cần người xác nhận.

`READY_FOR_REVIEWER`: có XML export CVAT 1.1, QC, review log, inventory, report, bằng chứng readback và checksums. Chưa phải quyết định Release. `verify-submission` toàn nhóm chưa áp dụng cho gói riêng này vì thiếu XML After và hồ sơ chung; Lead/E cần chạy sau khi ghép nhóm. Đây là CVAT local; workspace chính thức của Coach chưa được xác nhận.

## Tệp bàn giao

- `oms_role_a_before.xml`, `pose_role_a_before.xml`: export thật từ job CVAT Role A, metadata đã strip; không kèm ảnh.
- `qc_role_a.csv`: 8 câu, yes/no theo evidence; QC04 và QC07 là no.
- `review_log_role_a.csv`: 6 open, 2 fixed; không ghi nhận human reviewer giả.
- `annotation_inventory.csv`, `validation_report.md`, `review_notes.md`, `checksums.sha256`.
- `evidence/cvat/`: backup trước sửa, API readback, export ZIP/XML, task/job map. `evidence/qc/`: output checker.

## Bằng chứng khác

- Unit tests: 33 passed.
- CVAT version 2.74.1; OMS task 36/job 36; Pose task 37/job 40.
- Git branch `ThanhQuang`, commit `a12cd1271e681f8df02b03a19bf122c55f25a804`; không tạo branch/commit/PR.
