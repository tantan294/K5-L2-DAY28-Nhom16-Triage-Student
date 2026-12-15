# Quyết định — Nhóm 16

Release = đủ tốt để dùng tiếp; Hold = chưa đủ bằng chứng, nêu phép đo cần làm; Rework = lỗi đã xác nhận, nêu phần phải làm lại và ai làm.

| Đối tượng (bản mô hình / sequence) | Quyết định | Lý do (kèm số liệu) | Điều kiện / việc cần làm |
| --- | --- | --- | --- |
| Mô hình v2 | Hold | Recall gộp giảm 83,4% (5683/6816) → 79,8% (5438/6816), IDSW 49 → 94. Chưa quy được phần chênh lệch cho nguyên nhân nào: mẫu 40 episode ưu tiên một số loại lỗi và chưa so cùng hộp, cùng frame giữa v1 và v2. | So cùng hộp và frame giữa v1 và v2 theo từng nguyên nhân. Chỉ chuyển sang Rework nếu phần lỗi do mô hình (MDL) được xác nhận. |
| Bộ nhãn sequence_03 | Rework (chờ xác nhận từ triage) | Recall thấp ở cả hai bản (v1 75,2% = 869/1155; v2 71,4% = 825/1155), precision 86,4% và 85,1%. Có dự đoán thừa với hàng nghìn điểm LiDAR trong hộp, nghi thiếu nhãn. | Rà và bổ sung nhãn thiếu. Giữ Rework nếu triage gán LBL cho phần lớn episode sequence_03; nếu không thì hạ xuống Hold. Người làm: (ghi tên). |
| Bộ nhãn sequence_04 | Hold (chờ xác nhận từ triage) | Recall v1 78,1% và v2 75,3%. Đoạn frame 18–24 có tới 40 track lỗi cùng lúc, nhiều hộp nhãn không có điểm LiDAR. | Phân biệt LBL với SNS bằng số điểm ở các frame lân cận của cùng track. Chuyển Rework nếu LBL được xác nhận. |
| Bộ nhãn sequence_01, 02, 05 | Hold (chờ số liệu từ triage) | Recall v1 lần lượt 86,1%, 91,5%, 85,8%; v2 lần lượt 81,2%, 86,3%, 84,2%. Chưa thấy lỗi nhãn tập trung nhưng chưa có số từ triage. | Chỉ chuyển Release khi triage không gán nhiều LBL cho sequence đó. |

**Giới hạn.** 40 episode không đại diện cho mọi lỗi của v2. Chưa so cùng hộp giữa v1 và v2 cho từng nguyên nhân, nên chưa đủ chứng cứ để quy phần chênh lệch.
