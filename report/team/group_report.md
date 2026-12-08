# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

**Class A — ca sáng; gói `class-a-student.zip`.** Dataset gồm 20 ảnh SVIRO render từ khoang sau Renault Zoe, kích thước 960×640: wa01–wa10 gán mới và wa11–wa20 sửa prelabel. Có 8 ảnh `pose_required`: wa01, wa03, wa04, wa05, wa08, wa09, wa13, wa20. `qc/pack_manifest.jsonl` có 20 dòng; đối chiếu ảnh gốc đạt 20/20 SHA-256, kích thước 960×640 và seat map `zoe_rear_v1`.

Seat map camera sau: S1/S2 `not_present`; S3 (bên trái ảnh), S4 (giữa) và S5 (bên phải ảnh) `observable`. S4 hợp lệ khi hông người ở giữa băng ghế; không suy seat chỉ từ tọa độ X. Nguồn SVIRO / DFKI, giấy phép CC BY-NC-SA 4.0; ảnh synthetic, không phải hành khách thật.

Ảnh lớp, gold và các bản gán độc lập không được thêm vào repo public. `data/prelabels/work_noisy.xml` là starter có sẵn, được dùng để nạp prelabel vào các job C; không coi là nhãn cuối. Credential đã bị lộ ở commit nền và đã được loại khỏi `.env.example` hiện tại; lịch sử Git cần Lead xử lý theo quy định, không rewrite/force-push từ Role A.

## Before/after và ca khó

Ghi tên ảnh, mã annotation khi có, bất đồng giữa hai lượt gán và cách reviewer xử lý. Nêu trường hợp pose chưa đủ scope kèm bằng chứng.

## QC và quyết định bàn giao

Liên kết phiếu QC và review log. Ghi Release, Hold hoặc Rework cùng căn cứ.

## Phân công và lệnh chạy lại

Liên kết TEAM.md. Ghi lệnh dùng để chuẩn hóa, chạy checker và kiểm bài nộp.
