# Ghi ch? review Role A ? candidate

C?c nh?n d??i ??y ?? ???c l?u trong CVAT local v? export, nh?ng l? AI-assisted candidate; reviewer c?n ??i chi?u ?nh g?c tr??c khi ch?t. ?nh g?c 960?640 kh?ng s?a. B?n quan s?t t?ng s?ng/crop v? overlay n?m ngo?i repo t?i `D:\lab22\class-a-student\role_a_observation\review`.

- `d22_wa01.jpg`: m?t ng??i candidate adult/S3; kh?ng th?y d?y vai-h?ng b?ng qua th?n; Pose 17 c? 17 node.
- `d22_wa02.jpg`: m?t ng??i candidate adult/S5, `belt=not_fastened`; tu?i l? ?i?m m? h?, c?n reviewer x?c nh?n. Kh?ng g?n Pose theo scope.
- `d22_wa03.jpg`: hai ng??i ri?ng; candidate S3 v? S5 theo h?ng; c?n reviewer x?c nh?n seat. M?i ng??i c? skeleton 17 node, ?nh/task frame mapping ?? s?a.
- `d22_wa04.jpg`: m?t child/S3 trong m?t child_seat/S3; `can_review=true`, belt `unknown`; skeleton 17 ?i?m. Hai warning R_PENDING li?n quan child review flags tr?n wa04/wa05 l? REVIEW c? ch? ??ch.
- `d22_wa05.jpg`: child/child_seat candidate S3 trong v?ng r?t t?i; `can_review=true`, belt `unknown`, box `occluded=true`. Kh?ng c? skeleton v? ch?a ?? b?ng ch?ng cho 6 visible points; reviewer quy?t ??nh `UNCERTAIN_SCOPE`.
- Ch?a ph?t hi?n item r?i trong 5 ?nh; item count 0.

## Checker

OMS: 0 ERROR, 2 REVIEW (`R_PENDING`, child can_review). Pose: 0 ERROR, 0 REVIEW. B?o c?o g?c trong `evidence/qc/`.
