# Báo cáo cá nhân Day 22 OMS — Nguyễn Việt Anh

**Vai trò C · Ca sáng · Gói `class-a-student`**
**MSSV:** 2A202603095

## Phần việc phụ trách

Tôi phụ trách OMS lượt đầu trên `wa11–wa20`, gán độc lập OMS `wa08` và Pose `wa08`, `wa13`. Tôi cũng phụ trách đối chiếu Pose `wa20` giữa A và B, tổng hợp phiếu QC, review log và kiểm hồ sơ nhóm trước khi nộp. [Kế hoạch nhóm](../../team_plan.md)

## Đóng góp và kiểm chéo

- Tôi gán độc lập trên CVAT Job 9 và Job 10. Bản OMS `wa08` có 3 box. Bản Pose có 2 skeleton trên `wa08` và 1 skeleton trên `wa13`, mỗi skeleton đủ 17 điểm. Sau khi export, tôi dùng Codex hỗ trợ chạy checker và bàn giao hai XML cho A. Checker báo 0 ERROR và 1 REVIEW do box trẻ `wa08` bật `can_review`. [PR bàn giao #2](https://github.com/vietanhngx/K5-L23-Day22-NguyenVietAnh-OMS/pull/2)
- Tôi tập hợp bản xuất của A và B để đối chiếu với manifest và xác định phần còn thiếu. Bản độc lập của A có manifest SHA-256, khớp cả bốn tệp xuất và ba ảnh gốc. Ba XML của B qua checker với 0 ERROR trên từng bộ.
- Khi so hai lượt trên `wa08`, tôi phát hiện skeleton tôi gán cho người bên phải để S3. Box OMS và skeleton của B đều xác định S5. Tôi ghi bất đồng để A chốt và giữ XML độc lập đã bàn giao làm bằng chứng.
- Với Pose `wa20`, tôi dùng Codex hỗ trợ đối chiếu hai XML với ảnh gốc. Hai bản cùng chọn S5. Bản đối chiếu giữ 10 điểm `visible` và 7 điểm `occluded` (ID 4, 12–17) theo A, dùng tọa độ của B cho mũi, khuỷu và cổ tay (ID 1, 8–11). Checker trên bản này báo 0 ERROR, 0 REVIEW. Bản lưu cục bộ để đưa vào bộ Pose toàn nhóm.
- Tôi sửa OMS `wa11–wa20` trên CVAT và lưu snapshot lượt đầu gồm 10 ảnh, 24 box. Ở lượt review, tôi kiểm hai task toàn nhóm, cập nhật các biên box và cờ occlusion, rồi để trống Pose `wa09` vì người S5 chỉ có 5 điểm visible. Box OMS của người này vẫn được giữ.
- Tôi tổng hợp tám tiêu chí QC từ bài học và ghi bằng chứng vào phiếu. Tôi dùng snapshot trước lượt review toàn nhóm làm mốc `before`. Bản sau review có 20 ảnh OMS, 41 box, 8 ảnh Pose và 7 skeleton. Checker báo 0 ERROR và 8 REVIEW do `can_review`. Nhóm giữ **Hold** vì còn các ca QC cần xác nhận trong review log.

## Bằng chứng

- Hai bản gán độc lập của tôi trong [PR #2](https://github.com/vietanhngx/K5-L23-Day22-NguyenVietAnh-OMS/pull/2).
- Dòng “Đối chiếu hai lượt Pose wa20” trong [review log](../../qc/review_log.csv). XML đã đối chiếu lưu tại `work/handoff/C/reviewed_wa20/pose.xml`.
- [Phiếu QC nhóm](../../qc/qc_form.csv) và [báo cáo nhóm](group_report.md), gồm kết quả kiểm, bằng chứng từng phần và các lệnh chạy lại.
- [OMS sau review](../../exports/after/oms.xml) và [Pose sau review](../../exports/after/pose.xml).
