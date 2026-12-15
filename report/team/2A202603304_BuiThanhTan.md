# Báo cáo cá nhân · Day 28

- MSSV: 2A202603304
- Họ và tên: Bùi Thanh Tân
- Mã nhóm và vai trò: NHOM16 · Trưởng nhóm, P5 Điều phối

## Việc đã thực hiện

| Chặng | Phần việc | Kết quả trong repo |
| --- | --- | --- |
| T1 | Chốt mã nhóm, chia vai, chia 40 episode và thứ tự soát chéo cho 5 người | `TEAM.md` |
| T3 | Cắt lát recall theo vị trí trong sequence và khoảng đứt dữ liệu, tách nhiễu theo số điểm LiDAR và class, gửi P1 ghép | `ket-qua/slices.md`, mục 1 và 2 |
| T4 | Phân loại episode 33–40: 4 MDL, 2 SNS, 1 LBL, 1 PRC | gửi P2 gộp vào `ket-qua/triage.json` |
| T6 | Viết slide 1 về giả thuyết và phương pháp | gửi P4 ghép vào `ket-qua/present.pdf` |

## Kiểm chứng và điều đã học

**Kết quả đã kiểm:** khoảng đứt dữ liệu không giải thích được phần recall giảm chung từ v1 sang v2.

**Cách kiểm:**

- Đối chiếu tổng của script cắt lát với `python -m evalkit --metrics all`: khớp ở v1 (5683/6816) và v2 (5438/6816).
- Trong vùng ≤ 2 frame quanh khoảng đứt, recall giảm từ 89,2% (1333/1495) xuống 85,2% (1274/1495). Khi tách theo class, 58/59 hộp mất thêm là class 5. Class 1–4 gần như không đổi: 90,0% (1218/1354) và 89,9% (1217/1354).
- Recall v1 ở cuối sequence thấp hơn ở đầu, 76,9% (1448/1884) so với 88,0% (2427/2758). Khi chỉ xét hộp từ 8 điểm LiDAR trở lên, hai số gần bằng nhau: 94,1% (1424/1514) và 95,0% (2409/2536).

**Điều đã học:** một lát có recall thấp chưa cho biết nguyên nhân. Vị trí cuối sequence trông như có vấn đề, nhưng khác biệt đến chủ yếu từ số điểm LiDAR. Cần giữ cố định yếu tố khác rồi so lại trước khi kết luận.

**Giới hạn:** kết luận trên áp dụng cho mức giảm chung, không loại trừ lỗi quy trình ở từng đoạn. Ở sequence_03, frame 22–30, nhãn chỉ khớp 9/118 hộp với dự đoán cùng frame nhưng khớp 109/118 hộp với dự đoán của frame kế tiếp, phù hợp với giả thuyết nhãn lệch 1 frame.

## Sử dụng AI

 Em dùng Claude Code để viết script cắt lát

Cách em kiểm lại: nghiên cứu script và hiểu luồng chạy của script.
