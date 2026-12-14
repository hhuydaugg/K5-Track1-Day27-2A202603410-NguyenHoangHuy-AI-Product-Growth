# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài | Huy chọn Bài A · Keeply | Không cần |
| Đọc deck 57 slide, đề và rubric | AI (Claude Code) | Mở lại hình slide 31 để so với chữ trích ra, vì chữ bị lẫn cột |
| Kiểm benchmark RevenueCat | AI | Mở báo cáo gốc ngày 14/12/2026. Thấy 8,5% và 5,6% nằm ở biểu đồ "Trial start rate", và 21,1% là của gói năm. Đổi sang mốc của app freemium và của gói tháng, ghi lý do ở cuối `3-thresholds.md` |
| Chọn 8 chỉ số, viết định nghĩa, tính ngưỡng | AI viết | AI chạy Python tính lại từ Khối 1. Một phiên AI thứ hai, bị cấm mở Khối 2, tính lại độc lập và soi định nghĩa |
| Soi chỉ số và ngưỡng: 14 điểm | AI thứ hai soi, AI thứ nhất sửa | Nhận: O3 cũ (số người miễn phí trên mỗi người trả tiền) còn xanh tới sát lúc K2 đỏ nên đổi thành tổng tiền AI ÷ doanh thu; K1 quên trừ tiền AI gói miễn phí; O1 phải chia cho lượt cài; L2 không kịp đo từ 14/12; ngưỡng 0,65 làm tròn sai chiều |
| Gợi ý bị từ chối ở bước ngưỡng | AI | Nới L3 cho dễ xanh: từ chối, vì Khối 1 đã cho 0,86, nới lúc này là sửa ngưỡng theo số. Tách L1 thành hai dòng, thêm 3 chỉ số mới: từ chối, vì bảng đã đủ 8. Đo L2 trong 7 ngày: từ chối, vì đợt theo tuần đã gồm đủ các ngày, lệch cuối tuần giống nhau ở mọi đợt |
| Viết 5 luật, guardrail, 3 cổng | AI viết, commit trước khi mở Khối 2 | Phiên AI khác red-team 14 điểm. Bắt được lỗi số học: trần 64.000 ÷ 99.000 ≈ 0,646 vẫn đỏ theo ngưỡng 0,64, nên đổi thành 14.700đ mỗi tuần. Nhận thêm: tuần Tết làm hỏng số D60, mã giảm giá làm đẹp mọi đèn, nhắn hàng loạt để lách Luật 1 |
| Gợi ý bị từ chối ở bước luật | AI | Luật 1 chỉ cắt một nửa quảng cáo: từ chối, vì dưới 83,1% thì mỗi khách mua thêm là lỗ. Luật 3 chạy ngay sau một đợt: từ chối, vì với 500 lượt cài, sai số khoảng ±0,6 điểm % quanh mức 2,1% |
| Tô màu bằng Khối 2, chọn luật chạy đầu tiên | AI | Tính bằng Python, theo ngưỡng ở commit `99aea82`. Không sửa ngưỡng nào sau khi thấy số: không đèn nào xanh |
| Kiểm lại bài sau khi AI viết xong | Huy | Huy tự kiểm lại bài ngày 14/12/2026, sau khi đã push. Không sửa thêm ngưỡng, luật hay màu nào |
