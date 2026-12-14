# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 < 83,1%
- TRONG: 2 đợt khách tuần liên tiếp
- VÀ: mỗi đợt còn ít nhất 100 người dùng ở D30 (thiếu thì gộp đợt liền kề), và cửa sổ đo không chạm tuần Tết 06/02/2027
- THÌ: dừng toàn bộ quảng cáo trong 3 tuần, nhắn mọi người đã ngừng dùng sau D30, gọi 5 người trả lời đầu tiên, rồi sửa đúng một lý do rời đi được nhắc nhiều nhất; sau đó chỉ chạy lại một nửa ngân sách cho tới khi có đợt đạt 83,1%
- KHÔNG THÌ: không đổ thêm tiền quảng cáo để bù số người rơi, và không bắn thông báo hay tặng lượt hàng loạt để kéo người cũ mở lại app cho đẹp số

## Luật 2 · L3
- NẾU: L3 > 0,64
- TRONG: 2 tuần liên tiếp
- VÀ: nhóm dùng nặng có ít nhất 10 người, và ít nhất một nửa nhóm lặp lại ở cả hai tuần
- THÌ: giới hạn người mua mới ở số phút họp tương đương 14.700đ tiền AI mỗi tuần (14.700 × 30 ÷ 7 ÷ 99.000 ≈ 0,636); người đang trả tiền áp từ kỳ gia hạn sau, báo trước 7 ngày; ai cần vượt thì bán thêm phút
- KHÔNG THÌ: không tăng giá cho tất cả mọi người, vì 90% dùng nhẹ chỉ tốn khoảng 21.667đ tiền AI và đang nuôi công ty; không lén đổi sang mô hình rẻ làm biên bản kém đi

## Luật 3 · O1
- NẾU: O1 < 2,1%
- TRONG: 2 đợt tuần liên tiếp đã chốt số (đủ 42 ngày)
- VÀ: mỗi đợt có ít nhất 500 lượt cài (thiếu thì gộp đợt liền kề)
- THÌ: gọi 5 người đã dùng hết lượt miễn phí mà không mua và 5 người bỏ trước khi hết lượt, rồi sửa đúng bước mất nhiều người hơn
- KHÔNG THÌ: không giảm giá gói 99.000đ, và không chạy thêm quảng cáo để kéo số người trả tiền lên

## Luật 4 · O2 ⏹
- NẾU: O2 > 16,9%
- TRONG: 1 tháng thì cắt một nửa, 2 tháng liên tiếp thì dừng hẳn
- VÀ: có ít nhất 100 người trả tiền vào ngày đầu tháng
- THÌ: dừng quảng cáo theo hai nấc trên, thêm một câu hỏi lý do ở màn hình huỷ gói, và gọi 5 người vừa huỷ trong tuần
- KHÔNG THÌ: không tặng tháng miễn phí hay giảm giá để giữ người đang huỷ, vì lãi gộp thấp hơn thì điểm lỗ tới sớm hơn; không giấu hay thêm bước vào nút huỷ

## Luật 5 · O3 ⏹
- NẾU: O3 > 0,64
- TRONG: 5 tuần liên tiếp, đủ 35 ngày để một đợt mới kịp trả tiền
- VÀ: gói miễn phí chiếm hơn nửa tổng tiền AI (nếu không thì lỗi ở nhóm dùng nặng, chạy Luật 2)
- THÌ: dừng cấp 3 cuộc họp miễn phí cho tài khoản mới, hạ xuống 1 cuộc mỗi tháng; O3 dưới 0,64 đủ 4 tuần thì nâng lên 2 cuộc, không về thẳng 3
- KHÔNG THÌ: không kéo thêm người dùng miễn phí với lý do "đông rồi sẽ có người mua", và không khoá biên bản cũ của người đang dùng

L2 chưa có luật vì chưa có mốc. Ngày 11/01/2027 có mốc thì viết luật cho L2.

## Guardrail

- Khi đẩy O1 lên, O2 phải tăng ít hơn O1 (tính theo tỷ lệ), không được vượt 16,9%, và K1 không được xuống dưới 1. Ví dụ O1 tăng 10% mà O2 cũng tăng 10% (từ 8% lên 8,8%) thì LTV/CAC đứng yên: thay đổi đó không tính là thắng.
- Khi tăng ngân sách quảng cáo, K2 không được vượt 12 tháng. Vượt thì tắt kênh có chi phí trên mỗi người trả tiền cao nhất ngay trong tuần đó.

## Khi nhiều luật cùng chạy

- Luật 1 và Luật 4 cùng đỏ: theo mức cắt quảng cáo nặng hơn.
- Mỗi 3 tuần chỉ sửa một thứ trong sản phẩm, để biết thứ nào có tác dụng.
- Sau khi áp trần ở Luật 2, tách riêng O2 của người chạm trần trong 2 tháng. Họ rời đi thì gần như không mất lãi, không được để họ kích Luật 4.
- Người trả dưới 99.000đ vì mã giảm giá không được đếm là người trả tiền ở O1, O3, K1, K2. Không có dòng này thì phát mã giảm 90% là mọi đèn đều xanh.
