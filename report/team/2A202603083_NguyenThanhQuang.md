# Báo cáo cá nhân Day 22 OMS — Nguyễn Thanh Quang

- MSSV: 2A202603083
- Vai trò: A — Annotator
- Ca: Class A

## Phạm vi việc phụ trách

Phạm vi: OMS `d22_wa01.jpg`–`d22_wa05.jpg`; Pose `wa01`, `wa03`, `wa04`, `wa05`; calibration, QC và bàn giao.

## Đóng góp và kiểm chéo

Đồng bộ `origin/main`; kiểm guideline, schema và checker; cài/kiểm manifest Class A; chạy `install-pack`, `preflight`, pytest. Tạo hai task CVAT local theo config chung, xác minh job Role A, backup annotation trước khi ghi. Đã lưu candidate OMS/Pose qua API, đọc lại, export từ job, tạo overlay, normalize và chạy checker.

OMS candidate có 6 person, 2 child_seat, 0 item. Pose có 4 skeleton/68 keypoint; wa05 không gán skeleton vì chưa đủ 6 điểm visible và đã ghi log `UNCERTAIN_SCOPE`. Checker: 0 ERROR; OMS 2 REVIEW do child review. Các ca wa02 age, wa03 seat, wa04 belt, wa05 geometry/scope đang chờ human review. Chưa thực hiện kiểm chéo nhãn thành viên khác.

## Bằng chứng

- Branch/commit: `ThanhQuang` / `a12cd1271e681f8df02b03a19bf122c55f25a804`.
- CVAT local 2.74.1: OMS task 36/job 36; Pose task 37/job 40. Link và frame map trong `role_a_handoff/evidence/cvat/task_job_inventory.json`.
- XML: `role_a_handoff/oms_role_a_before.xml`, `role_a_handoff/pose_role_a_before.xml`.
- QC/review/checker: các tệp trong `role_a_handoff/`; checker exports trong `role_a_handoff/evidence/qc/`.
- Unit tests: 33 passed. Dataset/hash, giới hạn và checksums trong `role_a_handoff/validation_report.md` và `checksums.sha256`.

Đây là CVAT local; chưa xác nhận workspace chính thức của Coach. Các nhãn là candidate, không có ground truth để tuyên bố độ chính xác gold.
