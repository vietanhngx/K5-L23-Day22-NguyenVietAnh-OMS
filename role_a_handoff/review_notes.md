# Ghi chú audit và review Role A — candidate labels

## Phạm vi và nguồn

Rà lại ảnh gốc Class A wa01–wa05 và overlay API readback của CVAT OMS job 36, Pose job 40. Kích thước ảnh 960×640; không sửa ảnh nguồn. Các candidate có AI hỗ trợ theo sự cho phép đã được xác nhận, nhưng chưa có human sign-off và chưa phải bản Release.

## OMS lần đầu

- **wa01:** một person adult/S3, belt `not_fastened`; box ôm phần nhìn thấy. Pose S3 đủ 17 node.
- **wa02:** một person adult/S5. Trên ảnh không thấy dây chéo vai–hông; giữ `not_fastened`. Không thuộc Pose.
- **wa03:** hai người lớn ở S3 và S5 theo vị trí hông, không trùng seat. Box S5 ban đầu bỏ hai bàn tay; đã sửa thành `[513,104,819,574]` và đọc lại từ CVAT.
- **wa04:** một child/S3 và child_seat/S3. Giữ `can_review=true`; `belt=unknown` vì không phân biệt chắc harness và belt xe. Đã mở rộng person box tới phần chân đang thấy và chỉnh child_seat box; hai shape `occluded=true`.
- **wa05:** candidate child và child_seat ở S3. Ảnh rất tối; gamma crop chỉ cho thấy một phần người trong ghế, không đủ chắc để chốt ranh giới và trạng thái occlusion. Giữ `can_review=true`, ghi review mở.
- Không thấy item rời thuộc scope trên năm ảnh; không gán chi tiết cố định của xe thành item.

## Pose 17 lần đầu

Kiểm overlay độ phân giải gốc cho toàn bộ 68 node của lượt đầu trên 4 skeleton: wa01 S3, wa03 S3/S5, wa04 S3. wa02 không thuộc pose. Đối chiếu visible/occluded/outside, mốc đầu và seat với OMS. Rà ảnh gốc làm thay đổi scope và trạng thái của các điểm dưới đây; export reviewed-after hiện có 3 skeleton/51 node.

- wa01 S3: 11 visible, 2 occluded, 4 outside. Hai điểm gối ID14/15 ban đầu đặt trên váy, không phải vị trí gối nhìn thấy; đổi thành outside vì không định vị được ±5/20 px. Cặp mắt/tai đúng phía ảnh.
- wa03 S3: bỏ skeleton khỏi reviewed-after. Ảnh cho thấy tóc/đầu cúi nhưng không xác định được mắt, tai hoặc mũi; ID1 ban đầu nằm trên đỉnh đầu, không phải mốc mũi. Cổ tay phải cũng không định vị chắc. Vì không còn head marker đáng tin cậy, người này không đạt scope tối thiểu; ghi open để reviewer kiểm.
- wa03 S5: 9 visible, 4 occluded, 4 outside. Audit phát hiện ID2/3 và ID4/5 ngược phía ảnh; đã đổi tọa độ/cờ theo vị trí mắt/tai trên ảnh.
- wa04 S3: 11 visible, 6 occluded, 0 outside. Audit phát hiện ID2/3 và ID4/5 ngược phía ảnh; đã đổi tọa độ/cờ theo mắt/tai. Điều chỉnh thêm gối/cổ chân tới chân thật trong car seat, thay vì đặt lên bolster ghế.
- wa05: không lưu skeleton. Ảnh gốc/crop sáng hơn không cho ít nhất 6 keypoint visible và một head landmark xác định được; `UNCERTAIN_SCOPE` đang chờ người phụ trách xác nhận.

## Annotation độc lập

Đã tạo task CVAT nhãn trống riêng, chỉ nạp ảnh gốc wa11, wa15 và wa20. Trước khi mở `work_noisy.xml` hoặc bất kỳ artifact lần đầu nào của B/C, đã gán, đọc lại API, chuyển job sang completed, export CVAT for images 1.1 và khóa SHA-256:

- OMS độc lập: task 38/job 42, ảnh wa11/wa15; 5 shape (2 người ở wa11; người lớn, trẻ và child_seat ở wa15).
- Pose độc lập: task 39/job 43, ảnh wa20; 1 skeleton S5 với 17 node (10 visible, 7 occluded, 0 outside).
- XML/ZIP, ảnh nguồn và thời điểm khóa ghi trong `D:\lab22\private_day22_role_a\independent\independent_lock_manifest.json`. Các bản độc lập nằm ngoài repo, chưa chia cho B/C trước khi artifact lần đầu của họ được khóa/export.

Sau khi khóa hai bản độc lập, kiểm tra main OMS job 38 và 39 đang trống trước khi nạp prelabel. Đã import `work_noisy.xml` theo từng job và API readback xác nhận 9 shape ở wa11–wa15, 10 shape ở wa16–wa20. Job 36 của A, job 37 của B và Pose job 40 của A không bị thay thế.

## Trạng thái review còn mở

wa04/wa05 child review flags vẫn cần người phụ trách xác nhận. Belt/harness wa04 và geometry/age wa05 chưa chốt. So sánh reviewer OMS wa08/wa13/wa17 và Pose wa08/wa13 đang `BLOCKED_WAITING_TEAM_ARTIFACTS`: chưa có đủ cặp export độc lập của B/C; không mở hay dựng thay annotation của họ. Workspace CVAT đang là localhost; chưa được xác nhận là workspace chính thức Coach.

## Đồng bộ handoff mới — 2026-12-08

Fetch xác nhận PR #2 (`origin/vanh-handoff`, commit `f7501bc`) có `role_c_handoff/oms_independent.xml` (wa08) và `role_c_handoff/pose_independent.xml` (wa08, wa13). PR ghi đây là export CVAT for images 1.1, nhưng không kèm lock manifest. PR #1 (`origin/phu`) vẫn mở; body của PR liệt kê `B_oms_job43.xml`, `B_pose_job47.xml` và `B_lan2_oms.xml` là tệp không có trong PR. Tìm toàn bộ `D:\lab22` cũng không thấy các tệp đó. Job 37 và 41 trên CVAT localhost hiện không có shape; không thể dùng chúng thay export đã khóa của B.

Do đó chưa xác nhận được điều kiện khóa/export cho các cặp cần review. Chưa mở nội dung XML C, chưa tính IoU/class/attribute/keypoint distance và chưa tạo overlay. Cần B cung cấp các export đã khóa cùng bằng chứng lock; cần C cung cấp export lượt đầu OMS wa13/wa17. Không dùng IoU liên annotator như độ chính xác gold. Sau khi có đủ cặp và bằng chứng khóa, A mới đối chiếu ảnh gốc, đề xuất phương án và chuyển ca chuyên môn cho người phụ trách.
