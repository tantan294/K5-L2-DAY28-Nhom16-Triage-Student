# Báo cáo cá nhân · Day 28

- MSSV: 2A202603177
- Họ và tên: Trịnh Đức Hưng
- Mã nhóm và vai trò: NHOM16 · P1 Trưởng đánh giá

## Việc đã thực hiện

| Chặng | Phần việc | Kết quả trong repo |
| --- | --- | --- |
| T2 | Tái lập số liệu v1 và v2 (gộp và theo từng sequence), đối chiếu với `model_report.json`, kiểm độ nhạy theo `--iou` (`0,2`–`0,7`), `--consecutive-idsw` và đối chiếu kết quả của P3 | `ket-qua/metrics_repro.md` |
| T3 | Cắt lát recall theo khoảng cách BEV, class 1–5, lát kết hợp; đối chiếu và gộp lát số điểm LiDAR của P3 cùng lát vị trí/khoảng đứt dữ liệu của P5 | `ket-qua/slices.md` |
| T4 | Phân loại episode 1–8 (5 MDL, 3 LBL) kèm bằng chứng có số, kiểm trực quan trên BEV; chuyển 3 ứng viên lỗi nhãn sang P3 xem xét `fixes.csv`; soát chéo bài P2 | gửi P2 gộp vào `ket-qua/triage.json` |
| T6 | Tính Recall có trọng số theo class (`1,1,1,2,2` cho Class 1–5) gửi P4; chuẩn bị nội dung Slide 2 và soát chéo số liệu trong báo cáo/slide | gửi P4 ghép vào `report/team/group_report.md` và `ket-qua/present.pdf` |

## Kiểm chứng và điều đã học

**Kết quả đã kiểm:** Mức suy giảm recall gộp từ v1 sang v2 (`83,4%` → `79,8%`, giảm `3,6 điểm %`, mất `245` TP) không phải do chọn ngưỡng đo hay lỗi nhãn hàng loạt, mà tập trung cục bộ ở **Class 5** (chiếm `85,7%` tổng số TP bị mất) và vẫn giữ nguyên trên mọi cấu hình ngưỡng IoU / cách đếm IDSW.

**Cách kiểm:**

- Chạy `python -m evalkit --metrics all --v1` và `python -m evalkit --metrics all`, đối chiếu với `model_report.json`: khớp tuyệt đối ở cả 4 chỉ số gộp và từng sequence (`5683/6816` vs `5438/6816`; Precision `96,8%` vs `95,9%`; IDSW `49` vs `94`; Frag `207` vs `225`).
- Thử biến thể giao thức (`--iou 0.2/0.5/0.7`, `--consecutive-idsw`) và đối chiếu khớp 100% với phép thử độc lập của P3: recall v2 luôn kém v1 từ `3,5` đến `4,2 điểm %`, tỉ lệ IDSW v2/v1 giữ nguyên `1,9 lần` ở cả 3 cấu hình (`94/49`, `92/48`, `51/27`).
- Cắt lát theo Class 1–5 và kết hợp với số điểm LiDAR (`src=label` trong `support.csv`): Class 1–4 gần như không đổi (`0,0` đến `−1,1 điểm %`), còn Class 5 sụp đổ từ `84,5% (441/522)` xuống `44,3% (231/522)` (`−40,2 điểm %`, mất `210/245` TP) trên cả 5/5 sequence; riêng lát **Class 5 & ≥ 20 điểm LiDAR** giảm **−60,0 điểm %** (`95,2% (300/315)` xuống `35,2% (111/315)`).
- Tính Recall có trọng số theo class dùng cùng bộ trọng số ưu tiên VRU (`1,1,1,2,2` cho Class 1–5): mức giảm v1 → v2 nới rộng từ `−3,59 điểm %` (recall thường) lên **`−5,42 điểm %`** (`83,52% (7231/8658)` xuống `78,10% (6762/8658)`), báo riêng IDSW tăng `49 → 94`.

**Điều đã học:** Một con số tổng hợp như recall gộp dễ che giấu hồi quy nghiêm trọng ở nhóm đối tượng thiểu số nhưng rủi ro an toàn cao (Class 5 chỉ chiếm `7,7%` tổng số hộp nhãn nhưng gánh `85,7%` tổng lượng TP bị mất). Cắt lát đa chiều có tử số/mẫu số kết hợp kiểm chứng bằng mật độ điểm LiDAR và đối chiếu v1–v2 giúp tách rạch ròi lỗi mô hình (`MDL`) khỏi lỗi nhãn (`LBL`) và cảm biến (`SNS`), thay vì tin vào một chỉ số đơn lẻ hay gán nguyên nhân theo loại lỗi.

**Giới hạn:** Các bảng cắt lát xác định được vùng tập trung chênh lệch v1 → v2, nhưng chưa đủ để quy tỷ lệ phần trăm suy giảm recall toàn cục cho từng nguyên nhân gốc vì mẫu 40 episode ưu tiên các loại lỗi cấu trúc nên không đại diện trực tiếp cho toàn bộ tập lỗi của v2.

## Sử dụng AI

- Em sử dụng công cụ AI chạy cục bộ trong IDE để hỗ trợ viết script Python cắt lát trên `evalkit`, tổng hợp bảng biểu và rà soát trình bày (không đưa ảnh chụp hay tệp dữ liệu VinFast lên công cụ bên ngoài).
- Cách kiểm lại: chạy lại toàn bộ lệnh `evalkit` trên máy, đối chiếu khớp 100% số liệu với `model_report.json`, kết quả độc lập của P3 (`--iou 0.5`, `--consecutive-idsw`, lát số điểm LiDAR) và P5 (lát vị trí, khoảng đứt), đồng thời kiểm trực quan từng episode 1–8 trên trình xem BEV của `error_triage.html`.
