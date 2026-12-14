# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Người dùng cá nhân tự thanh toán gói tháng 99.000đ/tháng trực tiếp qua cổng thanh toán hoặc cửa hàng ứng dụng, không có doanh nghiệp ký hợp đồng hay đối tác chia doanh thu.
- Ai dùng: Chính người dùng cá nhân tự cài app Keeply để ghi âm và tạo biên bản cuộc họp hằng tuần của họ (người trả tiền và người dùng là cùng một người; ngoài ra có người dùng cá nhân ở gói miễn phí 3 cuộc họp/tháng).
- Chạm người dùng cuối: Không có trung gian — Keeply chạm trực tiếp người dùng cuối qua ứng dụng Keeply (mobile/desktop) dưới thương hiệu riêng, trực tiếp ghi nhận hành vi sử dụng, tạo biên bản và thu phí.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ người dùng cá nhân trả gói 99.000đ/tháng, người mở app dùng hằng tuần chính là người trả tiền đó (cùng nhóm cá nhân dùng gói miễn phí), và chúng tôi chạm trực tiếp người dùng cuối qua ứng dụng Keeply mà không qua bên trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa | Chưa đo được, làm được trong 2 tuần | Cần ghép sự kiện tạo biên bản thật theo đợt đăng ký (cohort W0–W8) trên app analytics và chờ các đợt đầu đi qua tuần 4–8 để xác định độ phẳng đường giữ chân |
| % người mới làm được một việc có ích ngay ngày đầu | Đo được hôm nay | Bảng sự kiện (event log) của app Keeply: ghép sự kiện tạo tài khoản mới và sự kiện xuất biên bản thật đầu tiên trong 24 giờ |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Đo được hôm nay | Khối 1 của đề (top 10% dùng nặng tốn 85.000đ/tháng, giá gói 99.000đ) và log gọi API/token theo user_id ghép cổng thanh toán |
| % người dùng thử chuyển sang trả tiền | Đo được hôm nay | Cổng thanh toán / App Store ghép với danh sách tài khoản gói miễn phí đã hoàn tất ít nhất 1 cuộc họp thật trong kỳ |
| Sau 12 tháng còn bao nhiêu người trả tiền | Chưa biết cách đo | Sản phẩm mới ra mắt tháng đầu, chưa có đợt khách nào đủ 12 tháng lịch sử và chưa rõ cách quy đổi chính xác từ tỷ lệ rời bỏ tháng đầu sang tỷ lệ giữ chân tháng thứ 12 khi đường giữ chân chưa ổn định |
| LTV / CAC · thời gian hoàn vốn (Day 24) | Chưa đo được, làm được trong 2 tuần | Khối 1 đã có giá (99.000đ), chi phí AI (28.000đ) và CAC (420.000đ), nhưng cần hoàn tất kỳ gia hạn đầu tiên để đo tỷ lệ rời bỏ tháng (paid churn) và chi phí AI miễn phí phân bổ thực tế |
