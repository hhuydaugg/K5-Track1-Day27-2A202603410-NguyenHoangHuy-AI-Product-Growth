# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI nghe cuộc họp và viết biên bản
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Giữ chân D30 → D60 · hiện 65% ở Đợt 3 · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Giữ chân D30 → D60 ★ | Đợt 3: 13 ÷ 20 = 65% (W4 → W6). Đợt 1: 35 ÷ 37 ≈ 94,6%, Đợt 2: 32 ÷ 34 ≈ 94,1% (W4 → W7) | ≥ 94,4% / 83,1–94,4% / < 83,1% | TỰ TÍNH | K1 | ĐỎ |
| BÁO SỚM | L2 | Biên bản có ích trong 24 giờ đầu | 4.080 ÷ 12.000 = 34% ghi xong biên bản, chưa biết có ai mở ra dùng | chưa có mốc | TỰ ĐO | O1 | XÁM |
| BÁO SỚM | L3 | Tiền AI nhóm dùng nặng ÷ giá gói | Khối 1: 85.000 ÷ 99.000 ≈ 0,86, nhóm 10% × 610 = 61 người | ≤ 0,29 / 0,29–0,64 / > 0,64 | TỰ TÍNH | K2 | ĐỎ |
| VẬN HÀNH | O1 | Lượt cài → trả tiền lần đầu | Chưa có số lượt cài. Tính trên đăng ký: 5,1%, tức mức cao nhất có thể | ≥ 4,5% / 2,1–4,5% / < 2,1% | NGÀNH | K1 | XÁM |
| VẬN HÀNH | O2 | Tỷ lệ huỷ gói mỗi tháng | Khối 2 không có số huỷ gói | ≤ 5,6% / 5,6–16,9% / > 16,9% | TỰ TÍNH | K1 | XÁM |
| VẬN HÀNH | O3 | Tổng tiền AI ÷ doanh thu gói | (610 × 28.000 + 9.000 × 2.500) ÷ (610 × 99.000) = 39,58 ÷ 60,39 triệu ≈ 0,655 | ≤ 0,29 / 0,29–0,64 / > 0,64 | TỰ TÍNH | K2 | ĐỎ |
| KẾT QUẢ | K1 | LTV / CAC | Chưa tính được vì thiếu O2 | ≥ 3 / 1–3 / < 1 | TỰ TÍNH | – | XÁM |
| KẾT QUẢ | K2 | Hoàn vốn CAC, có gánh gói miễn phí | 420.000 ÷ (99.000 × (1 − 0,655)) ≈ 12,3 tháng | ≤ 6 / 6–12 / > 12 tháng | TỰ TÍNH | – | ĐỎ |

Chỉ tô màu khi số đang có đủ để chắc màu. L1 đọc sớm, chưa tới D60 (W8): Đợt 3 phải tăng từ 13% lên 16,6% trong 2 tuần mới thoát đỏ, trong khi chưa đợt nào tăng lại. O1 để XÁM vì có thể xanh hoặc vàng, tuỳ số lượt cài.

## 5 luật (⏹ = luật ngừng)

<!-- Chép gọn mỗi luật của 4-rules.md thành MỘT dòng, đủ NẾU … TRONG … (VÀ …) THÌ … KHÔNG THÌ …, giữ ⏹. -->

1. ⏹ NẾU L1 < 83,1% TRONG 2 đợt liên tiếp VÀ mỗi đợt ≥ 100 người ở D30 THÌ dừng toàn bộ quảng cáo 3 tuần, sửa một lý do rời đi KHÔNG THÌ không đổ thêm quảng cáo bù người rơi.
2. NẾU L3 > 0,64 TRONG 2 tuần VÀ nhóm ≥ 10 người, nửa nhóm lặp lại THÌ giới hạn mức dùng ở 14.700đ tiền AI mỗi tuần, bán thêm phút cho phần vượt KHÔNG THÌ không tăng giá cho tất cả mọi người.
3. NẾU O1 < 2,1% TRONG 2 đợt đã chốt số VÀ mỗi đợt ≥ 500 lượt cài THÌ gọi 10 người không mua, sửa bước mất nhiều người nhất KHÔNG THÌ không giảm giá gói, không chạy thêm quảng cáo.
4. ⏹ NẾU O2 > 16,9% TRONG 1 tháng (cắt một nửa), 2 tháng liên tiếp (dừng hẳn) VÀ ≥ 100 người trả tiền THÌ dừng quảng cáo theo hai nấc đó, gọi 5 người vừa huỷ KHÔNG THÌ không giảm giá, không giấu nút huỷ.
5. ⏹ NẾU O3 > 0,64 TRONG 5 tuần liên tiếp VÀ gói miễn phí chiếm hơn nửa tiền AI THÌ dừng cấp 3 cuộc miễn phí cho tài khoản mới, hạ xuống 1 KHÔNG THÌ không kéo thêm người dùng miễn phí.

- GUARDRAIL: Đẩy O1 lên thì O2 phải tăng ít hơn O1, không vượt 16,9%, và K1 không dưới 1. Tăng ngân sách quảng cáo thì K2 không được vượt 12 tháng (hiện 12,3 nên chưa được tăng).
- LUẬT CHẠY ĐẦU TIÊN: Luật 2, vì L3 ≈ 0,86 vượt 0,64, nhóm nặng là 61 người trong 610 người trả tiền (Khối 2), và đây là số của cả tháng, dài hơn khung 2 tuần. Việc đầu tiên là kiểm trong log rằng ít nhất nửa nhóm lặp lại, rồi mới áp trần. Trần này bớt khoảng (85.000 − 63.000) × 61 ≈ 1,34 triệu đồng tiền AI mỗi tháng, đủ kéo O3 từ 0,655 về khoảng 0,633 (VÀNG). Luật 1 chưa chạy: mới một đợt đỏ, cần hai. Luật 5 chưa chạy: gói miễn phí đã chiếm 22,5 ÷ 39,58 ≈ 57% tiền AI, nhưng mới có số một tháng, cần 5 tuần.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | L2 · Biên bản có ích trong 24 giờ đầu | Có số của 2 đợt tuần, mỗi đợt ≥ 200 tài khoản mới, và đã chốt ngưỡng. Cổng học: người mới có làm được việc thật ngay ngày đầu không? | Bảng L2 theo đợt, xuất từ bảng sự kiện, và commit cập nhật `3-thresholds.md` | FIX một lần: gắn lại sự kiện đo trong 14 ngày |
| Ngày 60 (12/02/2027) | L1 · Giữ chân D30 → D60 | ≥ 83,1% ở 2 đợt đủ 60 ngày trước tuần Tết | Bảng giữ chân theo đợt, chốt ngày 31/01/2027 | FIX một lần, 30 ngày, theo Luật 1. Đo lại vẫn trượt thì PIVOT sang bán theo cuộc họp thay cho gói tháng |
| Ngày 90 (14/03/2027) | O2 · Tỷ lệ huỷ gói mỗi tháng | ≤ 16,9%, trung bình tháng 1 và tháng 2/2027, trên ít nhất 100 người trả tiền | Báo cáo gia hạn của cổng thanh toán, chốt ngày 08/02 và 08/03/2027 | KILL: dừng bán gói tháng cho cá nhân |

- KILL CRITERIA: Ngày 14/03/2027, nếu O2 trung bình của tháng 1 và tháng 2/2027 trên 16,9% hoặc vẫn chưa có đủ 100 người trả tiền, Keeply dừng bán gói tháng 99.000đ cho cá nhân và dừng toàn bộ quảng cáo.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Biên bản có ích trong 24 giờ đầu | Sự kiện "người dùng tự bấm mở, chép, chia sẻ biên bản", đo 2 đợt tuần từ 28/12/2026 | 11/01/2027 |
| O1 · Lượt cài → trả tiền lần đầu | Số lượt cài lần đầu từ App Store Connect và Google Play Console, ghép với cổng thanh toán; chờ đợt cuối đủ 42 ngày | 25/01/2027 |
| O2 · Tỷ lệ huỷ gói mỗi tháng | Danh sách gói còn hiệu lực ngày 01/12 và 31/12 từ cổng thanh toán | 08/01/2027 |
| K1 · LTV / CAC | O2 và tiền quảng cáo của từng tháng. Số đầu tiên chỉ để tham khảo, đủ 3 tháng mới dùng để quyết | 08/03/2027 |
| L1 · Giữ chân D30 → D60 (số chính thức) | Đợt 3 chạy tới W8. Màu ĐỎ hiện tại là đọc sớm ở W6 | 28/12/2026 |
