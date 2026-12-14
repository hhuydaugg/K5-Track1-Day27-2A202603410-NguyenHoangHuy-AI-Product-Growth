# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Cá nhân. Người dùng tự bấm mua gói tháng 99.000đ trong app (Khối 1). Không có công ty hay đối tác nào trả thay.
- Ai dùng: Chính người trả tiền. Họ tự cài app, tự ghi âm cuộc họp của mình và tự đọc biên bản. Nhịp dùng theo lịch họp, tính bằng tuần, không phải hằng ngày.
- Chạm người dùng cuối: Không có trung gian, vì người dùng tự cài và tự trả. Keeply chạm họ trực tiếp qua app và qua biên bản họ nhận sau mỗi cuộc họp.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến từ từng cá nhân tự trả 99.000đ/tháng, người dùng thật cũng chính là người trả tiền, và chúng tôi chạm họ trực tiếp qua app, không qua công ty hay đối tác nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa ★ | Chưa đo được, làm được trong 2 tuần | Cần sự kiện "tạo biên bản" gắn với ngày tạo tài khoản trong bảng sự kiện của app. Truy vấn viết xong trong 2 tuần, nhưng số D60 đầu tiên phải chờ đợt khách đầu đủ 60 ngày. Vào dashboard: L1 |
| % người mới làm được một việc có ích ngay ngày đầu | Chưa đo được, làm được trong 2 tuần | Đã đếm được biên bản được tạo. Cần gắn thêm sự kiện "người dùng bấm mở, chép, chia sẻ biên bản" để biết biên bản đó có ích, dự kiến xong trước 28/12/2026. Vào dashboard: L2 |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Đo được hôm nay | Khối 1: 85.000 ÷ 99.000 ≈ 0,86. Số hằng tuần lấy từ log gọi mô hình theo mã người dùng, khớp với hoá đơn nhà cung cấp. Vào dashboard: L3 |
| % người dùng thử chuyển sang trả tiền | Đo được hôm nay | Ghép bảng tài khoản với cổng thanh toán. Keeply không có bản dùng thử có hạn, nên tôi đo từ lượt cài app sang lần trả tiền đầu; mỗi đợt cần đủ 35 ngày, chốt số ở ngày 42. Vào dashboard: O1 |
| Sau 12 tháng còn bao nhiêu người trả tiền | Chưa biết cách đo | App mới chạy tháng đầu. Chờ đủ 12 tháng thì đã quá muộn, và tôi chưa có cách đọc sớm đáng tin. Tạm thay bằng tỷ lệ huỷ gói mỗi tháng, lấy từ cổng thanh toán: O2 |
| LTV / CAC (Day 24) | Chưa đo được, làm được trong 2 tuần | CAC có ở Khối 1 (420.000đ). Thiếu tỷ lệ huỷ gói: cần truy vấn trên cổng thanh toán, và ít nhất một kỳ gia hạn đã qua. Vào dashboard: K1 |
| Thời gian hoàn vốn (Day 24) | Đo được hôm nay | Khối 1: 420.000 ÷ (99.000 − 28.000) ≈ 5,9 tháng, chưa gánh tiền AI của gói miễn phí. Vào dashboard có gánh: K2 |
| Tổng tiền AI ÷ doanh thu gói (tôi thêm) | Đo được hôm nay | Hoá đơn nhà cung cấp mô hình chia cho tiền gói thu qua cổng thanh toán. Lý do thêm: deck nhắc tiền AI tiêu cho người không trả tiền, nhưng bộ chỉ số chưa có dòng nào bắt khoản này. Vào dashboard: O3 |
