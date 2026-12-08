# Báo cáo kiểm tra Role A — Day 22 OMS

## Trạng thái

- `AUTOMATED_VALIDATION_PASS`: install-pack/preflight/tests và checker subset hoàn tất; **0 ERROR**.
- `PENDING_HUMAN_REVIEW`: các điểm open trong `review_log_role_a.csv`, gồm age wa02, seat wa03, hai ca child review, belt/harness wa04 và scope/geometry wa05.
- `READY_FOR_REVIEWER`: annotation đã được lưu/readback trên CVAT local, có XML export, QC CSV, review log, inventory và checksum.
- `BLOCKED`: không có lỗi kỹ thuật đang cản trở; CVAT này là local và chưa xác nhận là workspace chính thức của Coach.

## Môi trường và dataset

- Repo branch `ThanhQuang`; HEAD `a12cd1271e681f8df02b03a19bf122c55f25a804`, khớp `origin/main` sau fetch (0 ahead/0 behind). Không thấy PR Role A; GitHub Issues tắt.
- ZIP Class A: SHA-256 `132156910BC52A7571DFEB832BAABEFA5C5B257F27246A4B1AA1A30CF0749869`; ZIP test OK.
- Gói đã có tại `D:\lab22\class-a-student`; `install-pack` và `preflight` PASS. Manifest có 20 ảnh, 8 pose_required; 20/20 ảnh khớp SHA-256, ảnh thiếu/sai hash: 0. Ảnh gốc 960×640, không sửa.
- `.venv` sẵn có; `python -m pytest -q`: **33 passed**.
- CVAT local `2.74.1`, Docker services running. Credential dùng từ `.env.example` theo chỉ dẫn; không ghi token/password/cookie vào tệp bàn giao.

## Task và phạm vi CVAT

- OMS task 36, segment 5, overlap 0, 20 ảnh; Role A job 36, frame 0–4 = wa01–wa05.
- Pose task 37, segment 4, overlap 0, 8 ảnh; Role A job 40, frame 0–3 = wa01, wa03, wa04, wa05.
- URL task/job và label IDs trong `evidence/cvat/task_job_inventory.json`. Không sửa job khác. Hai job A được backup và checksum trước khi ghi; ban đầu rỗng.
- API readback xác nhận OMS 8 shapes; Pose 4 skeleton, mỗi skeleton đủ 17 node. Task/job đang `annotation`; dữ liệu đã lưu trên CVAT local.

## Thống kê từ XML export đã lưu

- OMS: 5 ảnh; person 6 (adult 4, child 2), child_seat 2, item 0; tổng rectangle 8.
- Pose: 4 ảnh phạm vi, skeleton 4; keypoint 68 = visible 39, occluded 15, outside 14. `wa02` Pose N/A. `wa05` Pose không gán; ghi một ca `UNCERTAIN_SCOPE`.
- Seat duplicate candidates 0; belt unknown 2; checker OMS: 0 ERROR / 2 REVIEW (`R_PENDING` cho child `can_review=true`); checker Pose: 0 ERROR / 0 REVIEW. Checker không phát hiện đối tượng bị bỏ sót; QC01/02 vẫn cần người đối chiếu.
- Hai điều chỉnh ghi trong log: sửa geometry wa05 sau khi xem ảnh sáng hơn; sửa mapping frame task Pose và loại frame wa08 ngoài phạm vi.

## Năm lượt QA

1. **Completeness:** rà ảnh gốc đủ 5 frame OMS; tạo 6 person và 2 child_seat riêng. Không thấy item rời thuộc scope. Wa05 cần xác nhận người/ghế do ảnh tối.
2. **Geometry:** overlay CVAT readback trên ảnh gốc; kiểm giới hạn ảnh/box và occlusion; hiệu chỉnh candidate wa05. Chưa tuyên bố đạt IoU gold (không có ground truth).
3. **Semantic:** kiểm lớp, seat map S3/S4/S5, age, belt, can_review. Không dùng S1/S2. Wa02 age và wa03 seat đang open.
4. **Pose:** export có đúng ID 1–17; frame map đã sửa theo filename. Seat pose khớp OMS. Wa05 không đạt bằng chứng 6 visible, nên không có skeleton.
5. **Export/QC:** export từ job CVAT, CVAT for images 1.1, Save images off; 5/4 ảnh đúng tên/kích thước; XML parse và normalize được; attributes có đủ; metadata đã strip; checker 0 ERROR.

## Giới hạn

Lệnh `verify-submission` của repo kiểm toàn bộ gói nhóm nên chưa áp dụng cho thư mục bàn giao Role A riêng; chạy trên thư mục này dừng vì thiếu `exports/after/oms.xml`. Không tạo file giả để vượt bước kiểm tra toàn nhóm. Lead/E cần chạy validator sau khi ghép đủ 20 OMS/8 Pose và các tệp Before/After/QC chung.

Các box/keypoint là AI-assisted candidate, chưa được Nguyễn Thanh Quang hoặc reviewer xác nhận trực tiếp trong UI. Không có ground truth để báo IoU/độ chính xác gold. CVAT ở localhost; chưa khẳng định đây là workspace chính thức của Coach. QC04/QC07 là `no`; các review còn mở phải được người phụ trách xác nhận trước khi release.
