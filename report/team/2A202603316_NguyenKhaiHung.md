# Báo cáo cá nhân · Day 28

- MSSV: 2A202603316
- Họ và tên: Nguyễn Khải Hưng
- Mã nhóm và vai trò: NHOM16 · P2 Trưởng phân loại

## Việc đã thực hiện

| Chặng | Phần việc | Kết quả trong repo |
| --- | --- | --- |
| T4 | Tạo mẫu 40 episode theo mã `NHOM16`, đối chiếu thứ tự với danh sách trong `error_triage.html` | `ket-qua/sample40.json` |
| T3–T4 | Soạn tiêu chí gán mã chung: ngưỡng điểm LiDAR thưa, cách xét khoảng đứt, cách so với v1, cách ghi khi phân vân | gửi cả nhóm qua kênh nội bộ |
| T4 | Phân loại episode 9–16: 7 MDL, 1 LBL | `ket-qua/triage.json` |
| T4 | Gộp bài của 5 người, đo lại các mục còn nghi vấn: đổi mã 4 episode, bổ sung bằng chứng cho 6 episode | `ket-qua/triage.json` |
| T5–T6 | Chuyển 11 episode LBL cho P3 và bảng số theo nguyên nhân cho P4 | đầu vào cho `ket-qua/fixes.csv` và `report/team/group_report.md` |

Kết quả gộp: 40/40 episode có mã và bằng chứng có số, gồm 20 MDL, 11 LBL, 6 SNS, 3 PRC.

## Kiểm chứng và điều đã học

**Kết quả đã kiểm:** hộp nhãn có 0 điểm LiDAR chưa đủ để kết luận là lỗi nhãn. Ba episode `miss` ở sequence_04 cùng có 0 điểm ở mọi frame lỗi nhưng có hai nguyên nhân khác nhau: 2 episode là SNS, 1 episode là LBL.

**Cách kiểm:**

- So với các hộp nhãn khác ở cùng frame. Ở một episode SNS, 30/31 hộp trong cung ±20° cũng có 0 điểm, còn các hướng khác chỉ 32/167. Ở episode LBL, 0/88 hộp khác bị 0 điểm, tức chỉ riêng nhãn đó không có điểm.
- Xem diễn biến theo thời gian. Ở hai episode SNS, số điểm rơi từ 159 và 61 về 0 trong khi nhãn vẫn di chuyển đều. Ở episode LBL, nhãn không có điểm nào trong suốt track.
- Kiểm ở mức đoạn frame. Sequence_04, frame 18–24, v2 sót 109/125 hộp nhãn trong cung 30–120° nhưng chỉ 43/208 hộp ngoài cung. v1 cũng sót 141 hộp so với 152 của v2, nên đây không phải lỗi riêng của v2.

**So với v1 trên cả mẫu:** ở 19/20 episode MDL, v1 không lỗi hoặc chỉ lỗi ở một phần nhỏ số frame. Ở cả 20/20 episode LBL, SNS và PRC, v1 lỗi cùng chỗ với v2.

**Điều đã học:** cùng một dấu hiệu có thể đến từ nhiều nguyên nhân. Phép đo có ích là phép đo tách được hai giả thuyết, chẳng hạn so với các hộp lân cận, so với v1 hoặc xem chuyển động của nhãn sau khi bù chuyển động xe thu. Vì vậy không nên gán mã theo loại lỗi: trong 15 episode `id` của mẫu có 9 MDL, 4 LBL, 1 SNS và 1 PRC.

**Giới hạn:** so với v1 cũng là một căn cứ khi gán mã, nên tỉ lệ 19/20 và 20/20 không phải bằng chứng độc lập cho độ đúng của mã. Mẫu 40 ưu tiên `id`, `cls`, `yaw`, `size` (24/40), nên tỉ lệ nguyên nhân trong mẫu không đại diện cho toàn bộ lỗi của v2. Episode LBL có 0 điểm nói trên vẫn có thể do vật bị che hoàn toàn, cần ảnh camera để loại trừ.

## Sử dụng AI

- Em dùng Claude Code để viết script đo trên `evalkit`, hỗ trợ đo số liệu và soạn báo cáo này.
- Cách kiểm lại: số liệu tính trực tiếp từ gói dữ liệu bằng `evalkit`; P1 soát chéo các episode có AI hỗ trợ; P4 đã xem lại và đồng ý với 2 episode được đổi mã từ LBL sang SNS; bản gộp được kiểm đủ 40/40 episode, đúng mẫu, mỗi bằng chứng đều có số.