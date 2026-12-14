# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Độ phẳng đường giữ chân sau W4 (mức rơi W4→W7) | ≤ 5,6% | 5,6% – 11,3% | > 11,3% | TỰ TÍNH: xem phép tính L1 | Để đạt LTV/CAC ≥ 3 từ Khối 1, mức rơi giữa 2 kỳ 30 ngày sau W4 phải ≤ 5,6%; vượt 11,3% thì vòng đời dưới 8,9 tháng và LTV/CAC tụt xuống dưới 1,5. |
| L2 | Tỷ lệ kích hoạt ngày đầu (D1 Activation) | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Deck Day 27 không có benchmark ngành cho tỷ lệ kích hoạt ngày đầu của app biên bản họp AI nên cần đo 2 tuần để lấy mốc nền trước khi đặt ngưỡng. |
| L3 | Tỷ lệ chi phí AI nhóm dùng nặng trên doanh thu mỗi người | < 30% | 30% – 60% | > 60% | TỰ TÍNH: xem phép tính L3 | Trên 60% doanh thu (> 59.400đ/tháng), lãi gộp nhóm dùng nặng tụt dưới 39.600đ khiến hoàn vốn CAC kéo dài quá 10,6 tháng, gần gấp đôi mục tiêu 6 tháng của Khối 1. |
| O1 | Tỷ lệ chuyển đổi dùng thử sang trả tiền | > 8,5% | 5,0% – 8,5% | < 5,0% | NGÀNH: RevenueCat State of Subscription Apps 2026 (03/2026, deck Day 27 slide 31) · kiểm tra 14/12/2026 | Trung vị chuyển đổi dùng thử sang trả tiền của app AI theo RevenueCat 03/2026 là 8,5%; dưới 5,0% là thấp hơn cả app không AI (5,6%) và đẩy chi phí miễn phí phân bổ tăng mạnh. |
| O2 | Tỷ lệ rời bỏ khách trả phí hằng tháng (Monthly Paid Churn) | ≤ 5,6%/tháng | 5,6% – 8,5%/tháng | > 8,5%/tháng | TỰ TÍNH: xem phép tính O2 | Với lãi gộp 71.000đ/tháng và CAC 420.000đ (Khối 1), rời bỏ tháng phải ≤ 5,6% mới đạt LTV/CAC ≥ 3; vượt 8,5% thì LTV/CAC rơi xuống dưới 2,0. |
| O3 | Chi phí AI bình quân phân bổ trên mỗi khách trả phí | ≤ 29.000đ/tháng | 29.000đ – 52.000đ/tháng | > 52.000đ/tháng | TỰ TÍNH: xem phép tính O3 | Để hoàn vốn CAC 420.000đ trong ≤ 6 tháng từ giá 99.000đ (Khối 1), tổng chi phí AI phân bổ tối đa là 29.000đ; vượt 52.000đ thì hoàn vốn kéo dài quá 9 tháng. |
| G1 | Tỷ số LTV / CAC | ≥ 3,0 lần | 2,0 – 2,9 lần | < 2,0 lần | TỰ TÍNH: xem phép tính G1 | Mục tiêu kinh tế đơn vị trong Khối 1 là LTV/CAC ≥ 3 lần; dưới 2,0 lần nghĩa là tổng lãi gộp vòng đời không còn đủ biên để bù chi phí cố định sau CAC. |
| G2 | Thời gian hoàn vốn CAC (CAC Payback) | ≤ 6,0 tháng | 6,1 – 9,0 tháng | > 9,0 tháng | TỰ TÍNH: xem phép tính G2 | Mục tiêu hoàn vốn của Khối 1 là ≤ 6 tháng (thực tế trước chi phí miễn phí là 5,92 tháng); vượt 9 tháng sẽ làm phình hố tiền mặt quảng cáo quá ngưỡng an toàn. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài A · Keeply (giá 99.000đ/tháng, chi phí AI trả phí TB 28.000đ/tháng, top 10% dùng nặng 85.000đ/tháng, chi phí AI miễn phí 2.500đ/tháng, CAC 420.000đ, mục tiêu LTV/CAC ≥ 3 và hoàn vốn ≤ 6 tháng).

### L1

- Lãi gộp mỗi khách trả phí/tháng (Khối 1, trước chi phí miễn phí) = 99.000 − 28.000 = 71.000đ
- LTV tối thiểu để LTV/CAC ≥ 3 = 3 × 420.000 = 1.260.000đ
- Số tháng ở lại tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng
- Mức rơi tối đa theo chu kỳ 30 ngày sau W4 (mốc Xanh) = 1 ÷ 17,75 ≈ 5,63% (làm tròn ≤ 5,6%)
- Mốc nguy hiểm LTV/CAC = 1,5 (mốc Đỏ): LTV = 1,5 × 420.000 = 630.000đ → số tháng ở lại = 630.000 ÷ 71.000 ≈ 8,87 tháng → mức rơi = 1 ÷ 8,87 ≈ 11,27% (làm tròn > 11,3%)

### L3

- Tỷ lệ chi phí AI bình quân hiện tại (Khối 1) = 28.000 ÷ 99.000 ≈ 28,3% (đặt mốc Xanh < 30%, tức < 29.700đ/người/tháng, khớp mốc < 0,3 trên deck Day 27)
- Tại ngưỡng Đỏ 60% doanh thu: chi phí AI = 0,6 × 99.000 = 59.400đ/tháng → lãi gộp còn lại = 99.000 − 59.400 = 39.600đ/tháng
- Thời gian hoàn vốn CAC riêng nhóm nặng tại 60% = 420.000 ÷ 39.600 ≈ 10,61 tháng (gần gấp đôi mục tiêu 6 tháng; ở mức 85.000đ = 85,9% trong Khối 1, lãi gộp còn 99.000 − 85.000 = 14.000đ → hoàn vốn = 420.000 ÷ 14.000 = 30,0 tháng)

### O2

- Lãi gộp mỗi khách trả phí/tháng (Khối 1) = 99.000 − 28.000 = 71.000đ
- Để LTV/CAC ≥ 3 (mốc Xanh): LTV ≥ 3 × 420.000 = 1.260.000đ → số tháng ở lại ≥ 1.260.000 ÷ 71.000 ≈ 17,75 tháng → tỷ lệ rời bỏ tháng tối đa = 1 ÷ 17,75 ≈ 5,63%/tháng (≤ 5,6%)
- Để LTV/CAC ≥ 2 (mốc Đỏ): LTV = 2 × 420.000 = 840.000đ → số tháng ở lại = 840.000 ÷ 71.000 ≈ 11,83 tháng → tỷ lệ rời bỏ tháng tối đa = 1 ÷ 11,83 ≈ 8,45%/tháng (> 8,5% là Đỏ)

### O3

- Để hoàn vốn CAC 420.000đ trong ≤ 6 tháng (Khối 1): lãi gộp thuần tối thiểu = 420.000 ÷ 6 = 70.000đ/tháng
- Trần chi phí AI bình quân phân bổ (mốc Xanh) = 99.000 − 70.000 = 29.000đ/tháng (trước chi phí miễn phí đã là 28.000đ → chỉ dư 1.000đ/khách trả phí cho chi phí miễn phí)
- Tại ngưỡng Đỏ hoàn vốn > 9 tháng (vượt 50% mục tiêu): lãi gộp thuần = 420.000 ÷ 9 ≈ 46.667đ/tháng → trần chi phí AI phân bổ = 99.000 − 46.667 ≈ 52.333đ/tháng (làm tròn > 52.000đ/tháng là Đỏ)

### G1

- Mục tiêu Khối 1 (mốc Xanh): LTV ÷ CAC ≥ 3,0 lần (tương đương LTV ≥ 3 × 420.000 = 1.260.000đ)
- Mốc tối thiểu vận hành (mốc Đỏ): LTV ÷ CAC < 2,0 lần (tương đương LTV < 2 × 420.000 = 840.000đ)

### G2

- Hoàn vốn CAC (Khối 1, trước chi phí miễn phí) = 420.000 ÷ (99.000 − 28.000) = 420.000 ÷ 71.000 ≈ 5,92 tháng
- Mốc Xanh theo mục tiêu Khối 1 = ≤ 6,0 tháng; mốc Đỏ vượt quá 50% mục tiêu = 6,0 × 1,5 = 9,0 tháng (> 9,0 tháng là Đỏ)
