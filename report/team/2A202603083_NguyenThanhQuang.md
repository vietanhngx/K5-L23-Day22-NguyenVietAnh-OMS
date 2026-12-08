# Báo cáo cá nhân Day 22 OMS — Nguyễn Thanh Quang

- MSSV: 2A202603083
- Vai trò: A — Annotator, reviewer được phân công
- Ca/gói: Class A / `class-a-student.zip`

## Công việc và bằng chứng

- Đồng bộ hướng dẫn nhóm mới; cài gói, kiểm manifest và preflight. Manifest có 20 ảnh Class A, 8 ảnh pose_required; 20/20 SHA-256 khớp.
- Tạo và dùng task OMS 36 (20 ảnh, segment 5, overlap 0) và Pose 37 (8 ảnh, segment 4, overlap 0) trên CVAT local 2.74.1. Gán OMS wa01–wa05 và Pose wa01/wa03/wa04/wa05. Candidate đầu: 8 box (6 person, 2 child_seat) và 4 skeleton/68 keypoint; sau audit, reviewed-after có 3 skeleton/51 keypoint.
- Audit bằng ảnh gốc/overlay; sửa box người wa03 S5 và wa04, xác nhận wa02 adult/S5 và `not_fastened`, giữ belt wa04/wa05 là unknown. Sửa cặp Pose trái/phải ID2/3 và ID4/5 ở wa03 S5 và wa04 S3, sửa knee/ankle wa04 và đặt knee wa01 không đủ căn cứ thành outside. Wa03 S3 không có head marker đáng tin cậy; wa03 S3 và wa05 không có skeleton trong reviewed-after, có scope evidence và chờ người phụ trách xác nhận.
- Sau khi hai lượt độc lập đã được khóa, nạp prelabel `work_noisy.xml` vào các job C trống. Snapshot ngay sau import: OMS job 38 có 9 shape wa11–wa15, job 39 có 10 shape wa16–wa20; job36 của A và job37 của B được giữ nguyên. Readback hiện tại job38 có 8 shape, wa14 còn 1 box thay vì 2; job đang `in progress`, nên không ghi đè và đã ghi việc cần C/Lead đối chiếu trong review log.
- Gán độc lập từ ảnh gốc và nhãn trống: OMS task38/job42 wa11,wa15 (5 shape); Pose task39/job43 wa20 (1 skeleton/17 điểm). Đã đọc lại, hoàn tất job, export và khóa checksum trước khi mở prelabel/artifact B/C. XML/ZIP nằm ngoài repository tại `D:\lab22\private_day22_role_a\independent`; chưa chia cho B/C khi chưa khóa bản lần đầu của họ.
- Hoàn thành phiếu QC 8 câu, review log và ghi rõ các ca còn chờ người. QC04/QC07 vẫn `no`; không tự ghi human sign-off.
- Trách nhiệm reviewer OMS wa08/wa13/wa17 và Pose wa08/wa13 đang `BLOCKED_WAITING_TEAM_ARTIFACTS`; chưa có các cặp export độc lập B/C. Không dựng thay hoặc mở nhãn của thành viên khác.
- Bổ sung mục “Seat map và bộ dữ liệu” trong báo cáo nhóm và thông tin Role A của TEAM.md. Nhóm hiện có ba tên trong kế hoạch trong khi checker yêu cầu 4–5 MSSV; Lead cần Coach xác nhận ngoại lệ.

## Export, kiểm tra và giới hạn

- Bản xuất từng phần của tôi được nhóm dùng để ghép bộ XML chung. Xem [OMS trước review](../../exports/before/oms.xml), [Pose trước review](../../exports/before/pose.xml), [OMS sau review](../../exports/after/oms.xml) và [Pose sau review](../../exports/after/pose.xml).
- CVAT API readback xác nhận job36 có 8 shape; job40 có 3 skeleton đủ 17 node ở reviewed-after (candidate ban đầu có 4 skeleton/68 keypoint). Job38/39 đã nạp prelabel đúng ảnh; job37/41 không bị Role A sửa.
- Checker subset: OMS 0 ERROR / 2 REVIEW (child review flags); Pose 0 ERROR / 0 REVIEW. Checker không phát hiện đối tượng bị bỏ sót. Các box/keypoint là candidate; chưa đối chiếu gold và chưa được người review xác nhận.
- Base commit trước phần hoàn tất: `08415a03239a84aae2eac9141e5aba7b704baf63` trên branch `ThanhQuang`. Commit chứa bàn giao sẽ được xác định bằng Git sau khi tạo; không gắn SHA base thành SHA sản phẩm.
- CVAT ở localhost; chưa xác nhận đây là workspace chính thức của Coach. Lệnh `verify-submission` toàn nhóm chưa chạy trên gói Role A riêng.
