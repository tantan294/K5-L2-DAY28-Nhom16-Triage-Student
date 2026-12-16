# Báo cáo gửi đội mô hình — Nhóm 16

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Recall gộp giảm từ 83,4% (v1) xuống 79,8% (v2) và IDSW tăng từ 49 lên 94. Mẫu 40 episode cho thấy lỗi có nhiều nguyên nhân, nhưng chưa so cùng hộp giữa hai bản nên chưa quy được phần suy giảm cho riêng mô hình. (Cập nhật sau khi gộp `triage.json`.)

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (5683 / 6816 hộp nhãn), v2 = 79,8% (5438 / 6816 hộp nhãn). Chênh lệch = 3,6 điểm phần trăm (245 hộp nhãn). Mẫu 40 episode gồm: id 15, miss 12, fp 4, size 4, yaw 3, cls 2 (trên 1009 episode lỗi).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | (chờ Khải Hưng gộp) | 40 |
| LBL | (chờ Khải Hưng gộp) | 40 |
| SNS | (chờ Khải Hưng gộp) | 40 |
| PRC | (chờ Khải Hưng gộp) | 40 |

Chưa đủ chứng cứ để quy phần chênh lệch recall cho từng nguyên nhân: mẫu ưu tiên một số loại lỗi và chưa so cùng hộp, cùng frame giữa v1 và v2.

Nếu ước lượng phần chênh lệch recall theo nguyên nhân, ghi cách so cùng hộp và frame giữa hai bản, cách xử lý mẫu ưu tiên loại lỗi và giả định còn lại. Ghi “chưa đủ chứng cứ để quy phần chênh lệch” khi dữ liệu chỉ hỗ trợ mô tả mẫu v2.

## Căn cứ sửa nhãn

Ghi số thứ tự thao tác trong `fixes.csv`, lý do và phép đo LiDAR đã kiểm. Ghi phần chất lượng nhãn khôi phục khi coach trả kết quả.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | Nhãn thiếu hoặc lệch (LBL) | Nhiều hộp nhãn có 0 điểm LiDAR trong sequence_04; sequence_03 thấp ở cả hai bản (recall 75,2% và 71,4%, precision 86,4% và 85,1%). (Bổ sung số LBL từ triage.) | Rà và bổ sung nhãn ở sequence_03 và 04 | Cao |
| 2 | Theo dõi track (IDSW) | IDSW gộp tăng 49 → 94; sequence_03 từ 12 → 22, sequence_04 từ 10 → 20. | Xem lại bước gán ID của v2 quanh khoảng đứt | Cao |
| 3 | Lỗi dồn theo frame (PRC) | sequence_04 có 40 track lỗi cùng lúc ở frame 23; sequence_05 có 22 track lỗi ở frame 45. Các đoạn này không nằm cạnh khoảng đứt, nên cần kiểm thêm tỉ lệ so với frame khác. | Đo tỉ lệ track lỗi theo frame trước khi kết luận | Trung bình |

## Recall có trọng số theo class

**Bộ trọng số và lý do chọn** *(chọn theo mức độ rủi ro an toàn giao thông, dùng chung cho cả v1 và v2 với cùng giao thức khớp BEV IoU ≥ 0,3, không xét class)*:
- **Class 4** (xe hai bánh, 1320 hộp) = **2** và **Class 5** (người đi bộ / vật nhỏ, 522 hộp) = **2**: nhóm người tham gia giao thông dễ bị tổn thương (VRU), kích thước nhỏ và hậu quả va chạm nghiêm trọng nhất nếu mô hình bỏ sót.
- **Class 1** (ô tô con, 4597 hộp) = **1**, **Class 2** (xe van/tải nhỏ, 222 hộp) = **1**, **Class 3** (xe buýt/tải lớn, 155 hộp) = **1**: nhóm xe cơ giới bốn bánh trở lên, lấy làm mốc trọng số cơ bản.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số | Recall thường (TP / GT) |
| --- | ---: | ---: | ---: | ---: |
| v1 | 7231 | 8658 | **83,52%** (83,5%) | 83,38% (5683/6816) |
| v2 | 6762 | 8658 | **78,10%** (78,1%) | 79,78% (5438/6816) |
| **Chênh (v2 − v1)** | **−469** | **0** | **−5,42 điểm %** | **−3,59 điểm %** |

So với recall thường, khi gắn trọng số an toàn cho nhóm VRU (Class 4–5), mức suy giảm từ v1 sang v2 **nới rộng mạnh từ −3,59 điểm % lên −5,42 điểm %** (do 210/245 TP bị mất nằm ở Class 5 có trọng số 2; recall thường làm nhẹ đi rủi ro vì Class 1 chiếm 67,4% mẫu số). **Báo IDSW riêng theo số lần đổi ID:** v1 = **49** lần → v2 = **94** lần (**+45** lần, tăng **1,9 lần**; với `--consecutive-idsw`: 27 → 51, vẫn **1,9 lần**).

## Quyết định: Hold cho mô hình v2; Rework cho nhãn sequence_03 (chờ xác nhận) — điều kiện: chỉ chuyển Rework cho v2 khi phần lỗi do mô hình được xác nhận bằng so cùng hộp

Chi tiết trong `ket-qua/decision.md`.
