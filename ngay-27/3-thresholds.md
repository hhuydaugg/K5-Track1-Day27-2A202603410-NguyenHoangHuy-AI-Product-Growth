# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ chân D30 → D60 (đèn bật trước) | ≥ 94,4% | 83,1–94,4% | < 83,1% | TỰ TÍNH: xem phép tính L1 | Trên 94,4% thì khách ở lại đủ lâu để LTV/CAC đạt 3; dưới 83,1% thì tiền lãi từ một khách không trả nổi tiền quảng cáo đã mua khách đó. |
| L2 | Biên bản có ích trong 24 giờ đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 28/12/2026, dự kiến có mốc ngày 11/01/2027 | Mức 30% trong deck là số tự đo, không phải chuẩn ngành, và Khối 1 không có số nào suy ra được mức này, nên tôi đo 2 đợt tuần rồi mới đặt theo quy tắc ghi sẵn ở mục L2. |
| L3 | Tiền AI nhóm dùng nặng ÷ giá gói | ≤ 0,29 | 0,29–0,64 | > 0,64 | TỰ TÍNH: xem phép tính L3 | Ở 0,29 người dùng nặng vẫn hoàn vốn trong 6 tháng như mục tiêu; quá 0,64 thì cần hơn 12 tháng, trong khi rất ít khách gói tháng ở lại tới lúc đó. |
| O1 | Lượt cài → trả tiền lần đầu | ≥ 4,5% | 2,1–4,5% | < 2,1% | NGÀNH: RevenueCat 2026, app freemium, tải → trả tiền trong 35 ngày · kiểm tra 14/12/2026 | Dưới trung vị 2,1% là bán kém hơn một nửa số app cùng kiểu; xanh đặt ở nhóm 25% tốt nhất (4,5%) vì trung vị không phải đích đến. |
| O2 | Tỷ lệ huỷ gói mỗi tháng | ≤ 5,6% | 5,6–16,9% | > 16,9% | TỰ TÍNH: xem phép tính O2 | 5,6% là mức rời bỏ tối đa để LTV/CAC đạt 3; quá 16,9% thì mỗi khách mua bằng quảng cáo là một khoản lỗ. |
| O3 | Tổng tiền AI ÷ doanh thu gói | ≤ 0,29 | 0,29–0,64 | > 0,64 | TỰ TÍNH: xem phép tính O3 | Dưới 0,29 thì lãi gộp còn đủ hoàn vốn trong 6 tháng; quá 0,64 thì hoàn vốn kéo dài hơn 12 tháng, tính cả tiền AI cho người không trả đồng nào. |
| K1 | LTV / CAC | ≥ 3 | 1–3 | < 1 | TỰ TÍNH: xem phép tính K1 | 3 là mục tiêu công ty ở Khối 1; dưới 1 thì càng mua thêm khách càng lỗ. |
| K2 | Thời gian hoàn vốn CAC, có gánh gói miễn phí | ≤ 6 tháng | 6–12 tháng | > 12 tháng | TỰ TÍNH: xem phép tính K2 | 6 tháng là mục tiêu công ty ở Khối 1; 12 tháng là mức trần trong bộ chỉ số B2C của deck (slide 31). |

## Phép tính TỰ TÍNH

Số đầu vào lấy từ Khối 1 của bài A: giá 99.000đ, chi phí AI 28.000đ mỗi người trả tiền, 85.000đ mỗi người dùng nặng, 2.500đ mỗi người miễn phí, CAC 420.000đ.

**Giả định lớn nhất:** Khối 1 không nói 99.000đ đã trừ phí App Store, Google Play hay cổng thanh toán chưa. Tôi coi đây là tiền thực nhận. Nếu phí là 15% thì lãi gộp chỉ còn 99.000 × 0,85 − 28.000 = 56.150đ, hoàn vốn 420.000 ÷ 56.150 ≈ 7,5 tháng, trượt mục tiêu ngay từ đầu.

### L1

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ
- LTV tối thiểu để LTV/CAC = 3: 3 × 420.000 = 1.260.000đ
- Khách phải ở lại 1.260.000 ÷ 71.000 ≈ 17,7 tháng, tức mỗi tháng mất tối đa 71.000 ÷ 1.260.000 ≈ 5,6%
- **Xanh:** D30 → D60 là đúng một tháng, nên giữ lại ít nhất 100% − 5,6% = 94,4%
- Điểm lỗ: LTV bằng đúng CAC khi mỗi tháng mất 71.000 ÷ 420.000 ≈ 16,9%
- **Đỏ:** giữ lại dưới 100% − 16,9% = 83,1%
- Giả định: đợt khách gồm cả người miễn phí, vốn rời đi nhanh hơn người trả tiền, nên L1 dễ đỏ hơn O2. Tôi chấp nhận, vì kinh tế đơn vị của Keeply vốn gắt: CAC bằng gần 6 tháng lãi gộp.

### L2

- Chưa có phép tính. Quy tắc chốt sẵn để không chỉnh ngưỡng theo ý mình: đo hai đợt 28/12–03/01 và 04/01–10/01. **Xanh** là cao hơn đợt tốt hơn, **đỏ** là thấp hơn đợt kém hơn, **vàng** là nằm giữa.

### L3

- **Xanh:** hoàn vốn 6 tháng cần lãi gộp 420.000 ÷ 6 = 70.000đ/tháng, nên tiền AI tối đa 99.000 − 70.000 = 29.000đ, tức 29.000 ÷ 99.000 ≈ 0,29
- **Đỏ:** hoàn vốn 12 tháng cần lãi gộp 420.000 ÷ 12 = 35.000đ/tháng, nên tiền AI tối đa 99.000 − 35.000 = 64.000đ, tức 64.000 ÷ 99.000 ≈ 0,646, làm tròn xuống 0,64
- Khối 1 đã cho thấy nhóm này ở 85.000 ÷ 99.000 ≈ 0,86, hoàn vốn 420.000 ÷ (99.000 − 85.000) = 30 tháng. Đèn đỏ từ ngày đầu, và tôi giữ nguyên ngưỡng. Muốn xanh phải hạ tiền AI của cả app; việc gần là giới hạn mức dùng để về vàng (Luật 2).
- Vì sao trung bình 28.000đ chưa báo động: 90% còn lại chỉ tốn (28.000 − 10% × 85.000) ÷ 90% ≈ 21.667đ. Nhưng chỉ cần nhóm nặng tăng từ 10% lên (29.000 − 21.667) ÷ (85.000 − 21.667) ≈ 11,6% số người trả tiền là cả công ty trượt mục tiêu 6 tháng.

### O2

- **Xanh:** như L1, mỗi tháng mất tối đa 71.000 ÷ 1.260.000 ≈ 5,6%
- **Đỏ:** LTV bằng CAC khi mất 71.000 ÷ 420.000 ≈ 16,9% mỗi tháng
- Hai mức này chưa trừ tiền AI của gói miễn phí, nên là mức dễ nhất. O2 xanh chưa đủ để K1 xanh; phải đọc cùng O3.
- Đối chiếu ngành: app AI bán gói tháng còn 6,1% người trả tiền sau 12 tháng (RevenueCat 2026 · kiểm tra 14/12/2026), tương đương mất 1 − 0,061^(1/12) ≈ 20,8% mỗi tháng. App ở mức giữa ngành đã bị đèn này báo đỏ, nên ngưỡng không lỏng.

### O3

- **Xanh:** hoàn vốn 6 tháng thì tiền AI tối đa 29.000đ trên mỗi người trả tiền, tức 29.000 ÷ 99.000 ≈ 0,29
- **Đỏ:** hoàn vốn 12 tháng thì tối đa 64.000đ, tức 64.000 ÷ 99.000 ≈ 0,64
- Khối 1 cho phần của người trả tiền: 28.000 ÷ 99.000 ≈ 0,28. Phần còn lại là gói miễn phí: (64.000 − 28.000) ÷ 2.500 = 14,4 người miễn phí trên mỗi người trả tiền là đèn đỏ.
- Thử với tỷ lệ người trả tiền trong deck (slide 33): giỏi như Duolingo 9%, mỗi người trả tiền gánh 91 ÷ 9 ≈ 10,1 người, O3 = (28.000 + 10,1 × 2.500) ÷ 99.000 ≈ 0,54 (vàng). Như ChatGPT 5%, gánh 95 ÷ 5 = 19 người, O3 = (28.000 + 19 × 2.500) ÷ 99.000 ≈ 0,76 (đỏ).

### K1

- **Xanh:** mục tiêu Khối 1, LTV ≥ 3 × 420.000 = 1.260.000đ
- **Đỏ:** LTV < 1 × 420.000 = 420.000đ, tức tiền lãi từ một khách không trả nổi tiền mua khách đó
- Giả định: tỷ lệ huỷ đều mỗi tháng. Khách gói tháng thường huỷ nhiều nhất ở kỳ gia hạn đầu, nên K1 của 3 tháng đầu chỉ để tham khảo.

### K2

- Chưa gánh gói miễn phí: 420.000 ÷ 71.000 ≈ 5,9 tháng, vừa đủ mục tiêu 6 tháng của Khối 1
- Phần dư mỗi tháng = 71.000 − 420.000 ÷ 6 = 1.000đ, chỉ đủ gánh 1.000 ÷ 2.500 = 0,4 người miễn phí
- CAC cũng không còn chỗ: 71.000 × 6 = 426.000đ, tức CAC chỉ cần tăng 6.000 ÷ 420.000 ≈ 1,4% là trượt
- **Xanh:** tôi vẫn giữ 6 tháng vì đó là mục tiêu công ty. Nhưng còn gói miễn phí thì K2 gần như không thể xanh, trừ khi hạ CAC hoặc hạ tiền AI. Đây là điều cần nói với sếp, không phải lý do để nới ngưỡng.
- **Đỏ:** trên 12 tháng, tức O3 vượt 0,64 ở mức CAC hiện tại

## Giả định chưa kiểm

- Ghi âm từ 5 phút mới tính là họp thật, và cửa sổ 14 ngày của L1: tôi đặt theo nhịp họp hằng tuần, chưa có dữ liệu.
- Độ trễ trong cột `predicts` của `2-metrics.csv`: suy từ lịch gia hạn và lịch chốt số, chưa đo.
- Ngày 14/12/2026 là ngày bắt đầu của mọi mốc trong bài.

## Vì sao có hai số khác deck

Tôi mở báo cáo gốc [State of Subscription Apps 2026](https://www.revenuecat.com/state-of-subscription-apps) ngày 14/12/2026 để kiểm tra trước khi dùng.

| Deck ghi | Báo cáo gốc | Tôi dùng |
|---|---|---|
| Dùng thử → trả tiền: 8,5% (app AI), 5,6% (app không AI) | Biểu đồ của hai số này là "Trial start rate", tức tỷ lệ **bắt đầu** dùng thử. Phần tóm tắt của chính báo cáo lại gọi là trial-to-paid, nên dễ nhầm | Keeply có gói miễn phí, không có bản dùng thử có hạn. Mốc đúng kiểu là app freemium, tải → trả tiền trong 35 ngày: trung vị 2,1%, nhóm 25% tốt nhất từ 4,5%. Vì vậy O1 lấy mẫu số là lượt cài |
| Sau 12 tháng còn 21,1% | Đúng, nhưng cho **gói năm**. Gói tháng của app AI còn 6,1% | Keeply bán gói tháng, nên O2 đối chiếu với 6,1% |
