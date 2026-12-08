# Kế hoạch nhóm Day 22 OMS — ca sáng

Phân công cho **A — Nguyễn Thanh Quang**, **B — Chu Thiên Phú** và **C — Nguyễn Việt Anh**.

Khi hoàn tất hồ sơ, điền tên và MSSV trong [TEAM.md](TEAM.md). Nếu nhóm chỉ có ba thành viên, báo Coach để chốt cách nộp. Đề yêu cầu 4–5 thành viên và checker yêu cầu 4–5 MSSV khác nhau.

## Bộ ảnh

Gói `class-a-student.zip` có 20 ảnh SVIRO, từ `d22_wa01.jpg` đến `d22_wa20.jpg`, cùng kích thước 960 × 640. Seat map áp dụng là [Zoe rear](config/seat_maps/zoe_rear.json).

- **OMS** · Vẽ mới trên `d22_wa01.jpg` đến `d22_wa10.jpg`. Kiểm và sửa box có sẵn trong `work_noisy.xml` trên `d22_wa11.jpg` đến `d22_wa20.jpg`.
- **Pose** · Chỉ tạo task với 8 ảnh `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg`, `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`.

## Phân công gán lần đầu

| Người | Job OMS | Job Pose | Việc bàn giao |
| --- | --- | --- | --- |
| **A** | Vẽ mới `d22_wa01.jpg` đến `d22_wa05.jpg` | `wa01`, `wa03`, `wa04`, `wa05` | Cài gói, chuẩn bị task OMS, nạp prelabel và viết mục seat map, bộ dữ liệu, giấy phép SVIRO trong báo cáo nhóm. |
| **B** | Vẽ mới `d22_wa06.jpg` đến `d22_wa10.jpg` | `wa08`, `wa09`, `wa13`, `wa20` | Chuẩn bị task Pose, kiểm phạm vi và 17 điểm, tổng hợp review log và viết mục Before/after và ca khó. |
| **C** | Sửa hai job có prelabel, `d22_wa11.jpg` đến `d22_wa15.jpg` và `d22_wa16.jpg` đến `d22_wa20.jpg` | Kiểm seat của box trên `wa13` và `wa20` cùng B sau khi khóa bản trước review | Điều phối QC, xuất bốn XML, chạy checker, viết hai mục còn lại trong báo cáo nhóm và chốt bản nộp. |

Trong các bảng, `waNN` là `d22_waNN.jpg`. A và B chia đúng hai job Pose theo thứ tự ảnh. Với mỗi người đủ phạm vi gán pose, kiểm skeleton có 17 ID và thuộc tính `seat` khớp box `person` trong bản cuối.

## Lượt gán độc lập và người chốt

Người gán lần hai vẽ từ ảnh gốc trong task riêng, bắt đầu với nhãn trống. Hai người chỉ mở bản của nhau sau khi cả hai đã export. Người chốt là thành viên thứ ba, đối chiếu cả hai bản với ảnh gốc và gửi lý do cùng kết quả cho B để ghi vào review log.

| Loại | Ảnh | Lần đầu | Lần hai | Người chốt |
| --- | --- | --- | --- | --- |
| OMS | `wa08` | B | C | A |
| OMS | `wa11`, `wa15` | C | A | B |
| OMS | `wa13`, `wa17` | C | B | A |
| Pose | `wa08`, `wa13` | B | C | A |
| Pose | `wa20` | B | A | C |

## Trình tự làm và nộp

1. **0–45 phút · Chuẩn bị.** Cả nhóm xem 4 ảnh calibration và thống nhất [guideline](docs/GUIDELINE.md). A giải nén gói bên ngoài fork rồi chạy `python -m oms_lab install-pack --pack "<thư mục giải nén chứa data/>"` từ gốc repo. A và B tạo task theo [đề bài](STUDENT_LAB.md), kiểm tên ảnh, quyền sửa job và quyền export. Chia job OMS 5 ảnh, job Pose 4 ảnh, overlap 0.
2. **45–150 phút · Gán và khóa bản trước review.** Gán lần đầu theo bảng và làm lượt độc lập trong task riêng. C xuất `exports/before/oms.xml` và `exports/before/pose.xml` ở cấp task bằng **CVAT for images 1.1** trước khi áp dụng kết quả review.
3. **150–210 phút · Review và xuất bản cuối.** Người chốt cập nhật kết quả trên task chính hoặc chuyển cho người có quyền sửa. B điền `qc/review_log.csv`. C tổng hợp đủ 8 mục trong `qc/qc_form.csv`, xuất `exports/after/oms.xml` và `exports/after/pose.xml`, chạy `normalize`, `check` và `compare` theo [lệnh tự kiểm](STUDENT_LAB.md#lệnh-tự-kiểm). Cả nhóm đối chiếu cảnh báo với ảnh và ghi căn cứ cho quyết định Release, Hold hoặc Rework.
4. **210–240 phút · Kiểm bài nộp.** Hoàn tất `TEAM.md`, đủ bốn mục của `report/team/group_report.md` và một báo cáo cá nhân cho mỗi MSSV. Giữ nguyên `qc/pack_manifest.jsonl` do lệnh cài gói tạo. C kiểm mỗi bản OMS có 20 ảnh và mỗi bản Pose có đúng 8 ảnh, chạy `python -m oms_lab strip-metadata` rồi `python -m oms_lab verify-submission`. Khi danh sách thành viên và hồ sơ hợp lệ, C tạo tag `day22-submission` theo [hướng dẫn nộp](SUBMISSION.md). Mỗi thành viên nộp cùng URL fork trên LMS.

Giữ ZIP, JPEG của ca, prelabel và các bản gán độc lập trên máy hoặc workspace CVAT của lớp. Tệp XML nộp chỉ chứa nhãn của ảnh bài làm.
