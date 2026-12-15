# Tái lập số liệu — Nhóm 16

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
```

Các lệnh kiểm tra biến thể giao thức và độ nhạy ngưỡng:

```
python -m evalkit --metrics all --v1 --consecutive-idsw
python -m evalkit --metrics all --consecutive-idsw
python -m evalkit --metrics all --v1 --iou 0.2
python -m evalkit --metrics all --iou 0.2
python -m evalkit --metrics all --v1 --iou 0.5
python -m evalkit --metrics all --iou 0.5
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số (hoặc cách đếm) | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% (83,38%) | 83,4% (83,38%) | 0,0 điểm % | 5683 / 6816 | Khớp hoàn toàn với công bố (làm tròn 1 chữ số thập phân) |
| Recall | v2 | 79,8% (79,78%) | 79,8% (79,78%) | 0,0 điểm % | 5438 / 6816 | Khớp hoàn toàn; v2 giảm 3,6 điểm % (−245 TP) so với v1 |
| Precision | v1 | 96,8% (96,83%) | 96,8% (96,83%) | 0,0 điểm % | 5683 / 5869 | Khớp hoàn toàn với công bố |
| Precision | v2 | 95,9% (95,86%) | 95,9% (95,86%) | 0,0 điểm % | 5438 / 5673 | Khớp hoàn toàn; v2 giảm 1,0 điểm % (−0,97 điểm %) so với v1 |
| IDSW | v1 | 49 | 49 | 0 | 49 sự kiện (đếm trên mỗi track nhãn khi `pred_id` khác lần khớp gần nhất trước đó, không yêu cầu frame liền kề) | Khớp hoàn toàn |
| IDSW | v2 | 94 | 94 | 0 | 94 sự kiện (cùng cách đếm như v1) | Khớp hoàn toàn; v2 tăng +45 lần (+91,8%) so với v1 |
| Frag | v1 | 207 | 207 | 0 | 207 sự kiện (cộng `số đoạn khớp liên tiếp − 1` trên mỗi track nhãn có ≥ 1 lần khớp) | Khớp hoàn toàn |
| Frag | v2 | 225 | 225 | 0 | 225 sự kiện (cùng cách đếm như v1) | Khớp hoàn toàn; v2 tăng +18 lần (+8,7%) so với v1 |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện cộng dồn qua 5 sequence.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% (1431/1662) | 98,7% (1431/1450) | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% (987/1079) | 100,0% (987/987) | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% (869/1155) | 86,4% (869/1006) | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% (1110/1422) | 98,7% (1110/1125) | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% (1286/1498) | 98,8% (1286/1301) | 9 | 41 |
| **Gộp 5 seq** | **6816** | **5869** | **5683** | **83,4% (5683/6816)** | **96,8% (5683/5869)** | **49** | **207** |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% (1350/1662) | 98,0% (1350/1378) | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% (931/1079) | 98,9% (931/941) | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% (825/1155) | 85,1% (825/969) | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% (1071/1422) | 97,5% (1071/1099) | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% (1261/1498) | 98,1% (1261/1286) | 16 | 43 |
| **Gộp 5 seq** | **6816** | **5673** | **5438** | **79,8% (5438/6816)** | **95,9% (5438/5673)** | **94** | **225** |

Nhận xét theo sequence:
- Recall giảm ở **cả 5/5 sequence** (mạnh nhất ở `sequence_02`: −5,2 điểm %, `sequence_01`: −4,9 điểm %, `sequence_03`: −3,8 điểm %, `sequence_04`: −2,7 điểm %, `sequence_05`: −1,7 điểm %).
- IDSW tăng ở **cả 5/5 sequence**, nổi bật ở `sequence_02` (0 → 11), `sequence_03` (12 → 22), `sequence_04` (10 → 20).
- `sequence_03` có Precision thấp bất thường ở cả hai bản (`86,4%` ở v1 và `85,1%` ở v2, trong khi 4 sequence còn lại đều ≥ 97,5%) và Recall thấp nhất ở cả hai bản (`75,2%` và `71,4%`) — dấu hiệu có lỗi nền (nhãn hoặc quy trình) cần cắt lát kiểm tra ở T3.

## Giao thức đã kiểm và kiểm tra độ nhạy

- **Ngưỡng IoU:** BEV IoU ≥ 0,3 (bỏ qua tọa độ z và chiều cao h).
- **Cách khớp:** Tham lam (greedy) theo IoU giảm dần trong từng frame; hòa thì ưu tiên chỉ số nhãn rồi chỉ số dự đoán.
- **Có xét class không:** Không (class-agnostic).
- **Cách gộp sequence:** Cộng tử số và mẫu số của cả 5 sequence rồi mới chia (micro-average / pooled). Nếu lấy trung bình cộng recall 5 sequence (macro-average): v1 = `83,34%`, v2 = `79,69%` (chênh −3,65 điểm %, không đổi kết luận).
- **Đối chiếu với `model_report.json`:** Số đo của nhóm khớp chính xác tuyệt đối đến từng đơn vị ở cả 4 chỉ số (gộp và từng sequence). Không có chênh lệch chưa giải thích được.

### Kiểm tra độ nhạy theo ngưỡng IoU và biến thể đếm *(đã đối chiếu khớp 100% với phép thử độc lập của P3 — Bùi Sỹ Tùng)*

| Phép thử (gộp 5 seq) | Recall v1 (TP/GT) | Recall v2 (TP/GT) | Chênh Recall | Precision v1 → v2 | IDSW v1 → v2 (tỉ lệ v2/v1) | Frag v1 → v2 |
| --- | --- | --- | ---: | --- | --- | --- |
| Mặc định (`--iou 0.3`) | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 điểm % | 96,8% → 95,9% | 49 → 94 (+45; **1,9 lần**) | 207 → 225 (+18) |
| Nới lỏng (`--iou 0.2`) | 83,6% (5695/6816) | 80,0% (5450/6816) | −3,6 điểm % | 97,0% → 96,1% | 50 → 95 (+45; **1,9 lần**) | 207 → 225 (+18) |
| Siết chặt (`--iou 0.5`) | 82,1% (5598/6816) | 78,6% (5359/6816) | −3,5 điểm % | 95,4% → 94,5% | 48 → 92 (+44; **1,9 lần**) | 221 → 233 (+12) |
| Rất chặt (`--iou 0.7`) | 70,3% (4792/6816) | 66,2% (4509/6816) | −4,2 điểm % | 81,7% → 79,5% | 47 → 87 (+40; **1,9 lần**) | 345 → 329 (−16) |
| Đếm IDSW liền kề (`--consecutive-idsw`, IoU 0,3) | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 điểm % | 96,8% → 95,9% | 27 → 51 (+24; **1,9 lần**) | 207 → 225 (+18) |
| Yêu cầu đúng cả class (IoU 0,3) | 82,8% (5642/6816) | 78,6% (5357/6816) | −4,2 điểm % | — | — | — |

**Kết luận về độ nhạy:**
1. Đổi ngưỡng từ `0,3` lên `0,5` làm recall giảm `1,2–1,3 điểm %` ở cả hai bản; mức suy giảm Recall của v2 so với v1 vẫn ổn định quanh **−3,5 đến −4,2 điểm %** trên mọi ngưỡng IoU (`0,2` đến `0,7`). Xu hướng suy giảm của v2 **không phụ thuộc vào ngưỡng IoU**.
2. Khi bật `--consecutive-idsw`, Recall và Precision không đổi; IDSW giảm gần một nửa ở cả hai bản (`49 → 27` ở v1; `94 → 51` ở v2 — cho thấy `22/49` ở v1 và `43/94` ở v2 xảy ra sau khi đứt khớp ≥ 1 frame), nhưng tỉ lệ **IDSW v2 / v1 giữ nguyên ở mức 1,9 lần** trên mọi cấu hình.
3. Khi kiểm tra thêm điều kiện khớp đúng class, khoảng cách suy giảm nới rộng từ −3,6 lên **−4,2 điểm %** (số cặp khớp bị lệch class tăng từ 41 ở v1 lên 81 ở v2).
