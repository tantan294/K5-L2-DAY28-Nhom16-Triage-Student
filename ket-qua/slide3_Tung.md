# Slide 3 · Các lát: v2 kém v1 ở đâu? (Tùng, khoảng 1 phút)

File slide: `slide3_Tung.pptx` (1 trang, lời nói nằm trong ghi chú).

## Nội dung trên slide

**Tiêu đề:** Class 5 chiếm 85,7% phần recall v2 mất đi (210/245 hộp)

Cùng tập hộp nhãn cho v1 và v2, gộp 5 sequence, IoU 0.3.

| Lát | v1 | v2 | v2 − v1 (điểm %) |
|---|---|---|---|
| Class 5 (người đi bộ, vật nhỏ) | 84,5% (441/522) | 44,3% (231/522) | −40,2 |
| Class 5 và ≥ 20 điểm LiDAR | 95,2% (300/315) | 35,2% (111/315) | −60,0 |
| Class 1 (ô tô con) | 82,8% (3808/4597) | 82,4% (3787/4597) | −0,5 |
| Cách 10–20 m | 89,2% (1044/1171) | 80,8% (946/1171) | −8,4 |
| 30–99 điểm LiDAR | 93,2% (1615/1732) | 86,1% (1492/1732) | −7,1 |
| 0–9 điểm LiDAR | 22,3% (238/1068) | 21,9% (234/1068) | −0,4 |

Kèm biểu đồ `slide3_bieu_do.png` (recall theo số điểm LiDAR).

Hai ý cuối slide:
- Vị trí trong sequence (đầu −4,2; giữa −4,0; cuối −2,2) và khoảng đứt (gần −3,9; ngoài −3,5) không giải thích được phần giảm chung.
- Lát 0–9 điểm: cả hai bản cùng thấp, không phân biệt v1 với v2.

**Giới hạn:** ghép cặp không xét class; chưa quy được nguyên nhân cho từng hộp.

## Lời nói (khoảng 1 phút)

"Chúng em cắt recall theo nhiều lát trên cùng tập hộp nhãn. Lát làm thay đổi kết luận là Class 5: v2 chỉ còn 44,3% so với 84,5% của v1, chiếm 210 trên 245 hộp mất thêm. Kể cả hộp Class 5 có từ 20 điểm LiDAR trở lên, v2 vẫn chỉ đạt 35,2% so với 95,2%, nên khó đổ cho cảm biến hay nhãn. Class 1 đến 4 gần như không đổi. Vị trí trong sequence và khoảng đứt không giải thích được phần giảm chung. Hộp 0 đến 9 điểm thì cả hai bản đều thấp như nhau."

## Nguồn số

`ket-qua/slices.md`; lát số điểm LiDAR do Tùng làm (mốc 9/29/99/299).
