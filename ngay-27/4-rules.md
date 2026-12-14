# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 (mức rơi giữ chân sau W4) > 11,3%
- TRONG: 2 đợt khách liên tiếp
- VÀ: mỗi đợt có ≥ 1.000 người đăng ký mới
- THÌ: Đóng băng toàn bộ ngân sách quảng cáo kéo khách mới trong 3 tuần, chuyển cả đội sản phẩm về phỏng vấn 20 người vừa rời sau W4 và sửa luồng tạo biên bản cốt lõi.
- KHÔNG THÌ: Không đổ thêm tiền quảng cáo hoặc tung khuyến mãi giảm giá để bù lượng khách đang rơi (đổ nước vào thùng thủng làm CAC tăng mà LTV không đổi).

## Luật 2 · L3
- NẾU: L3 (tỷ lệ chi phí AI nhóm 10% dùng nặng nhất ÷ 99.000đ) > 60% (> 59.400đ/người/tháng)
- TRONG: 4 tuần liên tiếp (1 chu kỳ hóa đơn)
- VÀ: nhóm 10% dùng nặng có ≥ 30 khách trả phí
- THÌ: Áp trần mức dùng hợp lý tương đương ≤ 55.000đ chi phí AI/tháng (khoảng 2 lần mức dùng trung bình) cho gói 99.000đ và tách gói Pro 249.000đ hoặc tính phí phụ trội theo giờ cho nhóm vượt trần.
- KHÔNG THÌ: Không tăng giá gói 99.000đ đồng loạt cho toàn bộ người dùng (sẽ làm mất 90% người dùng nhẹ có biên lãi cao chỉ để bù lỗ cho 10% dùng nặng).

## Luật 3 · O1 ⏹
- NẾU: O1 (tỷ lệ chuyển đổi dùng thử sang trả tiền) < 5,0%
- TRONG: 4 tuần liên tiếp
- VÀ: có ≥ 500 người dùng miễn phí hoàn tất ít nhất 1 cuộc họp thật trong kỳ
- THÌ: Ngừng mở rộng chiến dịch quảng cáo kéo người dùng gói miễn phí, đặt lại paywall sau cuộc họp thứ 2 và kiểm thử thông điệp nâng cấp trên 200 người dùng mới.
- KHÔNG THÌ: Không nới rộng hạn mức gói miễn phí (tăng từ 3 lên 5–10 cuộc họp/tháng) vì chỉ làm phình hóa đơn AI miễn phí mà không tăng tỷ lệ trả tiền.

## Luật 4 · O3 ⏹
- NẾU: O3 (chi phí AI bình quân phân bổ mỗi khách trả phí) > 52.000đ/tháng
- TRONG: 2 tuần liên tiếp (quy đổi tháng)
- VÀ: tổng số người dùng hoạt động (trả phí + miễn phí) ≥ 1.000 người
- THÌ: Tắt mô hình AI đắt tiền trên gói miễn phí (chuyển gói miễn phí sang mô hình nhẹ có chi phí ≤ 1.000đ/người/tháng) và tạm dừng toàn bộ chiến dịch quảng cáo kéo user miễn phí không nhắm đúng nhóm trả phí.
- KHÔNG THÌ: Không giữ nguyên gói miễn phí dùng mô hình đắt tiền không kiểm soát rồi lấy lý do "cần tăng trưởng người dùng trước, tính lãi sau" khi hóa đơn AI đang phá vỡ mốc hoàn vốn 6 tháng.

## Luật 5 · O2
- NẾU: O2 (tỷ lệ rời bỏ khách trả phí hằng tháng) > 8,5%/tháng
- TRONG: 2 tháng liên tiếp
- VÀ: số khách trả phí hoạt động đầu mỗi tháng ≥ 200 khách
- THÌ: Gọi phỏng vấn trực tiếp 15 khách vừa hủy gói trong 48 giờ, gắn câu hỏi khảo sát lý do hủy bắt buộc trong app và sửa top 1 lỗi chất lượng biên bản gây hủy nhiều nhất trong 2 tuần.
- KHÔNG THÌ: Không tung mã giảm giá 30%–50% hàng loạt để níu khách sắp hủy khi chưa sửa xong lỗi chất lượng biên bản.

## Guardrail

- Khi đẩy O1 (tỷ lệ chuyển đổi dùng thử sang trả tiền) lên bằng cách siết paywall hoặc tối ưu thông điệp nâng cấp, O2 (tỷ lệ rời bỏ khách trả phí tháng đầu) không được vượt 8,5%/tháng và tỷ lệ hoàn tiền trong 7 ngày không được vượt 3%; vượt thì thay đổi đó không tính là thắng.
- Khi cắt giảm O3 bằng cách chuyển gói miễn phí sang mô hình AI nhẹ hơn, O1 (tỷ lệ chuyển đổi dùng thử sang trả tiền) không được giảm xuống dưới 5,0% trong 2 tuần liên tiếp; nếu giảm dưới 5,0% thì giữ lại mô hình chất lượng cao cho cuộc họp đầu tiên của người mới.
