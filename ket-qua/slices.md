# Cắt lát và phân tích theo thời gian — Nhóm 16

Giao thức đo: BEV IoU ≥ 0,3, khớp tham lam không xét class, gộp 5 sequence (`n_gt = 6816`), dùng cùng điều kiện lọc hộp nhãn cho v1 và v2 (`lab_match >= 0`). Mọi ô ghi `tỉ lệ (a/b)`. Lát có mẫu số dưới 30 được đánh dấu `[ít mẫu]`.

## 1. Bảng cắt lát tổng hợp (gộp 5 sequence)

| Nhóm lát | Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Chênh v2 − v1 | Nhận xét |
| --- | --- | --- | --- | --- | ---: | --- |
| **Khoảng cách BEV** | 0–10 m | `hypot(x, y) < 10` m từ tâm hộp nhãn tới xe ego | 92,3% (492/533) | 91,2% (486/533) | −1,1 điểm % | Cao ở cả hai bản, giảm nhẹ |
| | 10–20 m | `10 ≤ dist < 20` m | 89,2% (1044/1171) | 80,8% (946/1171) | **−8,4 điểm %** | **Suy giảm mạnh nhất theo khoảng cách** (−98 TP) |
| | 20–30 m | `20 ≤ dist < 30` m | 84,8% (1077/1270) | 79,1% (1004/1270) | −5,7 điểm % | Giảm mạnh thứ hai (−73 TP) |
| | 30–40 m | `30 ≤ dist < 40` m | 83,2% (1157/1390) | 78,9% (1097/1390) | −4,3 điểm % | Giảm đáng kể (−60 TP) |
| | 40–50 m | `40 ≤ dist < 50` m | 83,1% (828/996) | 82,5% (822/996) | −0,6 điểm % | Gần như không đổi |
| | ≥ 50 m | `dist ≥ 50` m | 74,5% (1085/1456) | 74,4% (1083/1456) | −0,1 điểm % | Thấp ở cả hai bản (xa, điểm LiDAR thưa) |
| **Class nhãn** | Class 1 | Ô tô con (kích thước trung vị 4,4 × 1,8 × 1,6 m) | 82,8% (3808/4597) | 82,4% (3787/4597) | −0,5 điểm % | Gần như ổn định (−21 TP) |
| | Class 2 | Xe van / tải nhỏ (6,0 × 2,4 × 2,4 m) | 91,0% (202/222) | 91,0% (202/222) | 0,0 điểm % | Không đổi; không chứng minh v2 tốt hơn ở xe lớn |
| | Class 3 | Xe buýt / tải lớn (12,0 × 2,9 × 3,2 m) | 80,6% (125/155) | 80,6% (125/155) | 0,0 điểm % | Không đổi |
| | Class 4 | Xe hai bánh (2,3 × 0,8 × 1,4 m) | 83,9% (1107/1320) | 82,8% (1093/1320) | −1,1 điểm % | Giảm nhẹ (−14 TP) |
| | **Class 5** | Người đi bộ / vật nhỏ (0,8 × 0,8 × 1,7 m) | **84,5% (441/522)** | **44,3% (231/522)** | **−40,2 điểm %** | **Lát làm đảo ngược kết luận:** chiếm **210/245 TP** (85,7%) tổng suy giảm của v2 |
| **Số điểm LiDAR (`support.csv`, `src=label`, đối chiếu P3 — Tùng)** | **< 8 điểm (mốc mẫu)** | `n_points < 8` (gồm 0 điểm: 46/649 vs 45/649) | **8,2% (73/888)** | **8,0% (71/888)** | **−0,2 điểm %** | Cực thấp ở cả hai bản (nhãn không có điểm hoặc che khuất/xa) |
| | 0–9 điểm | `0 ≤ n_points ≤ 9` | 22,3% (238/1068) | 21,9% (234/1068) | −0,4 điểm % | Chiếm 73% tổng miss v1 (830/1133) và 61% của v2 (834/1378), nhưng chỉ lệch 4 TP giữa hai bản |
| | 10–29 điểm | `10 ≤ n_points ≤ 29` | 92,9% (1472/1584) | 89,2% (1413/1584) | −3,7 điểm % | Giảm −59 TP dù có đủ điểm |
| | **30–99 điểm** | `30 ≤ n_points ≤ 99` | **93,2% (1615/1732)** | **86,1% (1492/1732)** | **−7,1 điểm %** | **Giảm mạnh nhất theo số điểm:** chiếm **123/245 TP (50%)** tổng suy giảm của v2 |
| | 100–299 điểm | `100 ≤ n_points ≤ 299` | 96,3% (987/1025) | 92,1% (944/1025) | −4,2 điểm % | Giảm −43 TP ngay trên vật rất nhiều điểm |
| | ≥ 300 điểm | `n_points ≥ 300` | 97,4% (1371/1407) | 96,3% (1355/1407) | −1,1 điểm % | Cao và gần như ổn định ở cả hai bản (−16 TP) |
| **Vị trí trong sequence** | Đầu (f0–19) | Frame 0 đến 19 | 88,0% (2427/2758) | 83,8% (2310/2758) | −4,2 điểm % | v2 giảm mạnh ngay từ đầu sequence |
| | Giữa (f20–39) | Frame 20 đến 39 | 83,2% (1808/2174) | 79,2% (1722/2174) | −4,0 điểm % | Giảm tương đương đoạn đầu |
| | Cuối (f40–59) | Frame 40 đến 59 | 76,9% (1448/1884) | 74,6% (1406/1884) | −2,2 điểm % | Thấp ở cả hai bản do tỉ lệ hộp `< 8 điểm` cao hơn |
| **Khoảng đứt dữ liệu (`ego.json`)** | Gần khoảng đứt | ≤ 2 frame từ mép khoảng đứt (`g − 3 ≤ f ≤ g + 2`), `sequence_02–05` | 89,2% (1333/1495) | 85,2% (1274/1495) | −3,9 điểm % | **58/59 hộp mất thêm là Class 5**; Class 1–4 gần như không giảm (`90,0%` → `89,9%`, `1218/1354` → `1217/1354`) |
| | Ngoài khoảng đứt | Các frame còn lại trên cả 5 seq | 81,8% (4350/5321) | 78,3% (4164/5321) | −3,5 điểm % | Chênh lệch v1 → v2 gần tương đương quanh khoảng đứt |
| **Lát kết hợp (nhóm tự chọn)** | **Class 5 & ≥ 20 điểm** | `cls == 5` và `n_points ≥ 20` | **95,2% (300/315)** | **35,2% (111/315)** | **−60,0 điểm %** | **Bằng chứng trực diện lỗi mô hình (MDL):** vật Class 5 rất rõ điểm nhưng v2 bỏ sót 60% |
| | Gần (< 20 m) & ≥ 20 điểm | `dist < 20` m và `n_points ≥ 20` | 97,4% (1513/1553) | 91,0% (1414/1553) | −6,4 điểm % | v2 mất 99 TP ngay trong vùng gần, rõ điểm |
| | Xa (≥ 30 m) & < 8 điểm | `dist ≥ 30` m và `n_points < 8` | 8,8% (53/599) | 8,8% (53/599) | 0,0 điểm % | Hai bản thấp y hệt nhau — đặc trưng cảm biến (SNS) |

*(Ghi chú kiểm tra mẫu nhỏ: mọi lát tổng hợp trên đều có mẫu số từ 155 đến 5542. Khi cắt sâu theo từng sequence × class, các ô `[ít mẫu]` dưới 30 hộp gồm: `seq_01` Class 3 (25/26), `seq_02` Class 2 (4/4), `seq_03` Class 2 (24/25), `seq_04` Class 2 (26/29) và Class 3 (15/21) — cả hai bản đều khớp y hệt trên các ô ít mẫu này.)*

## 2. Phân tích theo thời gian và khoảng đứt dữ liệu

- **Tách nhiễu mật độ điểm theo vị trí trong sequence:** Khi chỉ xét các hộp có `≥ 8 điểm LiDAR`, recall của v1 gần như không đổi theo vị trí: Đầu `95,0% (2409/2536)`, Giữa `94,6% (1777/1878)`, Cuối `94,1% (1424/1514)` (tương ứng ở v2: `90,4% (2292/2536)`, `90,0% (1691/1878)`, `91,4% (1384/1514)`). Như vậy **vị trí trong sequence không phải nguyên nhân riêng**; đoạn cuối (`f40–59`) có recall gộp thấp ở cả hai bản chủ yếu do chứa nhiều hộp `< 8 điểm LiDAR` hơn.
- **Tác động tổng thể của khoảng đứt lên chênh lệch v1 → v2:** Trong vùng gần khoảng đứt (`≤ 2 frame` từ mép khoảng đứt ở `sequence_02–05`), v2 mất thêm `59` hộp so với v1 (`1333/1495` → `1274/1495`), nhưng **`58/59` hộp mất thêm là Class 5** (`81,6% (115/141)` → `40,4% (57/141)`), còn **Class 1–4 gần như không giảm**: `90,0% (1218/1354)` → `89,9% (1217/1354)`. Do đó khoảng đứt **không giải thích được phần recall giảm chung v1 → v2**, nhưng **chưa loại trừ lỗi quy trình (`PRC`) ở từng episode/cụm frame cụ thể**.

Danh sách khoảng đứt (`T[k] = null` trong `ego.json`):
- `sequence_01`: không có khoảng đứt (`gaps = []`).
- `sequence_02`: `gaps = [28, 49, 52]`.
- `sequence_03`: `gaps = [5, 21]`.
- `sequence_04`: `gaps = [4, 7]`.
- `sequence_05`: `gaps = [3, 20, 26, 29, 36]`.

Các cụm lỗi đồng thời trên nhiều track trong cùng các frame:
1. **`sequence_03` ngay sau khoảng đứt `f21` (`f22–f26`) — cụm lỗi đồng loạt ở cả v1 và v2 (nghi ngờ mạnh `PRC`):**
   - Ở `f21` (trước khi đứt), cả hai bản khớp tốt: `f21` có `GT=53`, miss `v1=2 / v2=5`, `FP=0` ở cả hai bản.
   - Ngay từ `f22` (sau gap `f21`), lỗi bùng phát đồng loạt trên gần như toàn bộ track ở **cả hai phiên bản giống hệt nhau**:
     - `f22`: miss `33/35` (cả v1 & v2), đồng thời FP tăng vọt từ `0` lên `38` (v1) và `34` (v2).
     - `f23`: miss `23/24` (v1 & v2), FP `30` (v1) và `29` (v2).
     - `f24`: miss `15/16` (v1 & v2), FP `19` (v1 & v2).
     - `f25`: miss `9/10` (v1 & v2), FP `15` (v1 & v2); `f26`: miss `5/6`, FP `9`.
   - Có tới **100 episode** của v2 nằm trong cửa sổ `[f19..f23]`. Hiện tượng toàn bộ hộp nhãn bị miss đồng thời toàn bộ dự đoán thành FP ở cả v1 & v2 là dấu hiệu điển hình của **lệch frame / lệch tọa độ sau khoảng đứt (PRC)** và giải thích trực tiếp vì sao Precision của `sequence_03` tụt xuống `85–86%` (thấp hơn hẳn 4 sequence còn lại `≥ 97,5%`).
2. **Các cụm miss đồng loạt ở cả hai bản tại đoạn giữa/cuối (cần kiểm tra `SNS` hoặc `LBL` trong T4):**
   - `sequence_04` đoạn `f21–f24`: `f23` miss `31/55` (v1: `27/55`), `f24` miss `28/52` (v1: `27/52`), `f22` miss `24/52` (v1: `21/52`).
   - `sequence_05` đoạn `f42–f46`: `f45` miss `22/37`, `f46` miss `15/24`, `f44` miss `12/41` — số miss của v1 và v2 giống nhau hoàn toàn.
   - `sequence_01` đoạn `f44–f48`: `f48` miss `16/39` (v1: `14/39`), `f47` miss `11/26` (v1: `8/26`).
3. **Đổi ID quanh khoảng đứt:**
   - Trong `sequence_05`, các khoảng đứt `f26` và `f29` có tập trung episode loại `id` (`4` episode `id` quanh `f26`, `4` episode `id` quanh `f29`); `sequence_03` quanh gap `f5` cũng có `4` episode `id`.
4. **Bước nhảy miss riêng của v2 so với v1:**
   - Tập trung rải rác theo nơi xuất hiện vật Class 5 chứ không trùng vào các khoảng đứt (`seq_01` f2: +8 miss dù `seq_01` không có gap; `seq_02` f9–f11: +5/+6/+5 miss; `seq_03` f18–f20: +5/+6/+6 miss; `seq_04` f1–f3: +5/+5/+6 miss).

## 3. Lát nào suy giảm nhiều nhất từ v1 sang v2?

- **Lát làm thay đổi hoàn toàn kết luận chung là `Class 5`:** Recall giảm **−40,2 điểm %** từ `84,5% (441/522)` xuống `44,3% (231/522)`, xảy ra nhất quán trên **cả 5 sequence** (`seq_01`: −48,3 pp; `seq_02`: −47,2 pp; `seq_04`: −42,5 pp; `seq_03`: −38,3 pp; `seq_05`: −19,8 pp). Riêng Class 5 chiếm **210 / 245 TP bị mất (85,7%)** của toàn bộ dữ liệu.
- Đặc biệt trên lát **`Class 5 & ≥ 20 điểm LiDAR`**, v1 đạt `95,2% (300/315)` nhưng v2 chỉ còn `35,2% (111/315)` (**−60,0 điểm %**). Điều này phản bác trực tiếp lập luận "nhãn sai gây giảm recall v2" của đội mô hình: trên cùng tập nhãn và cùng các hộp có ≥ 20 điểm LiDAR rõ ràng, v1 phát hiện tốt còn v2 bỏ sót nghiêm trọng.
- Theo khoảng cách và mật độ điểm, mức giảm v1 → v2 tập trung ở **10–20 m (−8,4 điểm %)**, **20–30 m (−5,7 điểm %)** và nhóm đủ điểm LiDAR **30–99 điểm (−7,1 điểm %, chiếm 123/245 = 50% tổng số TP bị mất)**, **100–299 điểm (−4,2 điểm %, 43 TP)**, **10–29 điểm (−3,7 điểm %, 59 TP)** — đây chính là vùng có mật độ Class 5 cao và rất rõ điểm, khó quy cho cảm biến.
- Ngược lại, **Class 1, 2, 3, 4** hầu như không thay đổi (`0,0` đến `−1,1 điểm %`), nên tuyên bố "v2 ổn định hơn ở xe lớn" cũng không thấy phản ánh qua recall của Class 2 (`91,0% → 91,0%`) và Class 3 (`80,6% → 80,6%`).

## 4. Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình v2)?

1. **Hộp nhãn rất thưa điểm LiDAR — `< 8 điểm` (`8,2%` vs `8,0%`; `73/888` vs `71/888`) và `0–9 điểm` (`22,3%` vs `21,9%`; `238/1068` vs `234/1068`):** Riêng nhóm 0 điểm chỉ đạt `7,1% (46/649)` và `6,9% (45/649)`. Lát `0–9 điểm` chiếm tới **73% tổng lượt miss của v1 (830/1133)** và **61% của v2 (834/1378)** nhưng chỉ lệch 4 TP giữa hai bản — đây là lỗi nền chung do cảm biến/che khuất (`SNS`) hoặc hộp nhãn không có điểm ủng hộ (`LBL`), không giải thích việc v2 kém v1.
2. **Khoảng cách `≥ 50 m` (`74,5%` vs `74,4%`, `1085/1456` vs `1083/1456`)** và **lát kết hợp `Xa ≥ 30 m & < 8 điểm` (`8,8%` ở cả hai bản, `53/599`):** phản ánh giới hạn mật độ tia LiDAR ở tầm xa (`SNS`).
3. **Đoạn ngay sau khoảng đứt `f21` của `sequence_03` (`f22–f26`)** và **đoạn cuối sequence (`f40–59`: `76,9%` vs `74,6%`):** lỗi xảy ra đồng loạt và giống hệt nhau giữa v1 và v2 (như `f22` miss `33/35` kèm FP `34–38`), nghiêng mạnh về lỗi quy trình (`PRC`) hoặc mất điểm cảm biến (`SNS`) hơn là khác biệt giữa v1 và v2.
