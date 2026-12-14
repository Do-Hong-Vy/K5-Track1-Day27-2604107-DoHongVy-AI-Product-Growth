# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Độ phẳng đường giữ chân sau W4 · hiện 35,0% (Đợt 3 rơi W4→W6: 20%→13%) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Độ phẳng đường giữ chân sau W4 (mức rơi W4→W7) | 35,0% trên Đợt 3 ((20−13)÷20, W4→W6); Đợt 1–2 đã phẳng 5,4%–5,9% | ≤ 5,6% / 5,6%–11,3% / > 11,3% | TỰ TÍNH | G1 | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ kích hoạt ngày đầu (D1 Activation) | 34,0% (4.080 ÷ 12.000 · đang lấy mốc nền TỰ ĐO) | chưa có mốc | TỰ ĐO | O1, L1 | XÁM |
| BÁO SỚM | L3 | Tỷ lệ chi phí AI nhóm dùng nặng trên doanh thu mỗi người | 85,9% (85.000 ÷ 99.000 · Khối 1, ước 61 khách nặng) | < 30% / 30%–60% / > 60% | TỰ TÍNH | G2 | ĐỎ |
| VẬN HÀNH | O1 | Tỷ lệ chuyển đổi dùng thử sang trả tiền | 5,1% (Khối 2) | > 8,5% / 5,0%–8,5% / < 5,0% | NGÀNH | G2 | VÀNG |
| VẬN HÀNH | O2 | Tỷ lệ rời bỏ khách trả phí hằng tháng | Chưa có kỳ gia hạn đầu tiên | ≤ 5,6% / 5,6%–8,5% / > 8,5%/tháng | TỰ TÍNH | G1 | XÁM |
| VẬN HÀNH | O3 | Chi phí AI bình quân phân bổ trên mỗi khách trả phí | 64.885đ/tháng ((610×28.000 + 9.000×2.500) ÷ 610) | ≤ 29.000đ / 29.000đ–52.000đ / > 52.000đ | TỰ TÍNH | G2 | ĐỎ |
| KẾT QUẢ | G1 | Tỷ số LTV / CAC | Chưa tính được do thiếu O2 tháng đầu | ≥ 3,0 / 2,0–2,9 / < 2,0 lần | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC | 12,3 tháng (420.000 ÷ (99.000 − 64.885)) | ≤ 6,0 / 6,1–9,0 / > 9,0 tháng | TỰ TÍNH | — | ĐỎ |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 > 11,3% TRONG 2 đợt khách liên tiếp VÀ mỗi đợt ≥ 1.000 người đăng ký mới THÌ đóng băng ngân sách quảng cáo 3 tuần, phỏng vấn 20 người rời sau W4 và sửa luồng tạo biên bản KHÔNG THÌ không đổ thêm quảng cáo hay giảm giá để bù người rơi.
2. NẾU L3 > 60% (> 59.400đ/người/tháng) TRONG 4 tuần liên tiếp VÀ nhóm nặng ≥ 30 khách trả phí THÌ áp trần mức dùng ≤ 55.000đ chi phí AI/tháng cho gói 99.000đ và tách gói Pro 249.000đ cho nhóm vượt trần KHÔNG THÌ không tăng giá gói 99.000đ đồng loạt cho 90% người dùng nhẹ.
3. ⏹ NẾU O1 < 5,0% TRONG 4 tuần liên tiếp VÀ ≥ 500 người dùng miễn phí tạo ≥ 1 cuộc họp thật THÌ ngừng mở rộng quảng cáo kéo user miễn phí và đặt lại paywall sau cuộc họp thứ 2 KHÔNG THÌ không nới hạn mức gói miễn phí từ 3 lên 5–10 cuộc họp/tháng.
4. ⏹ NẾU O3 > 52.000đ/tháng TRONG 2 tuần liên tiếp VÀ tổng người dùng hoạt động ≥ 1.000 người THÌ tắt mô hình AI đắt tiền trên gói miễn phí (≤ 1.000đ/người) và tạm dừng quảng cáo kéo user miễn phí KHÔNG THÌ không giữ nguyên gói miễn phí không kiểm soát để đốt tiền AI phá vỡ mốc hoàn vốn 6 tháng.
5. NẾU O2 > 8,5%/tháng TRONG 2 tháng liên tiếp VÀ đầu kỳ ≥ 200 khách trả phí THÌ gọi phỏng vấn 15 khách vừa hủy trong 48h, gắn khảo sát hủy và sửa top 1 lỗi chất lượng biên bản trong 2 tuần KHÔNG THÌ không tung mã giảm giá 30%–50% hàng loạt khi chưa sửa lỗi chất lượng.

- GUARDRAIL: Khi đẩy O1 lên bằng siết paywall, O2 tháng đầu không được vượt 8,5%/tháng và tỷ lệ hoàn tiền 7 ngày không được vượt 3%; khi giảm O3 bằng mô hình nhẹ cho gói miễn phí, O1 không được tụt dưới 5,0% trong 2 tuần liên tiếp.
- LUẬT CHẠY ĐẦU TIÊN: Luật 4 (O3 ⏹), vì số Khối 2 (610 khách trả phí và 9.000 người dùng miễn phí) đẩy O3 lên 64.885đ/tháng vượt ngưỡng đỏ 52.000đ, đủ cửa sổ 2 tuần và mẫu 9.610 ≥ 1.000 người; Luật 2 (L3 = 85,9% > 60%, ước 61 ≥ 30 khách) chạy kế tiếp khi chốt chu kỳ 4 tuần, còn Luật 1 (L1 ⏹) dù Đợt 3 đã ĐỎ (rơi 35,0% W4→W6) nhưng mới vi phạm 1/2 đợt liên tiếp nên chưa đủ điều kiện chạy.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | L2 · Kích hoạt ngày đầu (D1 Activation) | Chốt xong mốc nền 2 chu kỳ và đạt ≥ 38% người đăng ký mới xuất ≥ 1 biên bản thật trong 24h (cải thiện rõ so với 34,0% tháng đầu) | File CSV sự kiện onboarding (event log) ghép bảng tổng hợp phỏng vấn 20 người mới chưa kích hoạt | FIX · Dành 30 ngày sửa duy nhất luồng onboarding ghi biên bản đầu tiên (rút ngắn bước nối mic/lịch), không mở thêm kênh quảng cáo mới |
| Ngày 60 (12/02/2027) | L1 · Độ phẳng đường giữ chân sau W4 | Mức rơi W4→W7 ≤ 11,3% trên 2 đợt khách liên tiếp sau khi sửa onboarding (mỗi đợt ≥ 1.000 đăng ký mới) | Bảng cohort retention W0–W7 xuất từ app analytics, có người ngoài đội sản phẩm đối chiếu | PIVOT · Đổi người trả tiền từ cá nhân B2C sang gói nhóm/doanh nghiệp nhỏ (B2B) hoặc thu hẹp về một nhóm nghề họp hằng ngày |
| Ngày 90 (14/03/2027) | O1 · Tỷ lệ chuyển đổi dùng thử sang trả tiền | ≥ 5,0% trên ≥ 2.000 người dùng miễn phí đã hoàn tất ≥ 1 cuộc họp thật trong 30 ngày | Báo cáo đối soát cổng thanh toán (Stripe/App Store) ghép bảng user_id đã kích hoạt gói miễn phí | KILL · Dừng Keeply bản B2C cá nhân, khóa toàn bộ ngân sách quảng cáo và chuyển nhân sự sang dự án khác |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 (Ngày 90), sau khi đã sửa onboarding và tối ưu gói miễn phí mà tỷ lệ chuyển đổi dùng thử sang trả tiền (O1) vẫn dưới 5,0% trên ≥ 2.000 người dùng miễn phí đã hoàn tất ≥ 1 cuộc họp thật, dừng hẳn Keeply bản B2C cá nhân và chuyển đội sang sản phẩm khác.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Tỷ lệ kích hoạt ngày đầu (D1 Activation) | Đã có số tháng đầu 34,0% nhưng chưa có mốc ngưỡng TỰ ĐO; cần đo trọn 2 chu kỳ tuần để chốt ngưỡng Xanh/Vàng/Đỏ | 28/12/2026 |
| O2 · Tỷ lệ rời bỏ khách trả phí hằng tháng | Chờ 610 khách trả phí cuối tháng đầu bước qua kỳ gia hạn đầu tiên và xuất log hủy gói/thất bại thanh toán từ Stripe/App Store | 14/01/2027 |
| G1 · Tỷ số LTV / CAC | Cần số O2 thực tế sau kỳ gia hạn tháng đầu ghép với O3 (64.885đ) và CAC (420.000đ) để tính LTV thuần chính xác | 14/01/2027 |
| Tỷ lệ giữ chân khách trả phí sau 12 tháng | Chờ đợt khách trả phí đầu tiên đi đủ 12 chu kỳ thanh toán (hiện chỉ có thể ước lượng gián tiếp từ O2) | 14/12/2027 |
