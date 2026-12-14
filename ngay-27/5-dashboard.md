# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI nghe cuộc họp và viết biên bản
- Loại: B2C
- Cập nhật: <!-- TODO: dd/mm/yyyy -->
- ĐÈN BẬT TRƯỚC: <!-- TODO: id · tên · hiện <số> · <MÀU> -->

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | <!-- TODO --> | | <!-- TODO: số từ Khối 2, kèm phép tính ngắn --> | <!-- TODO: chép từ 3-thresholds.md --> | <!-- NGÀNH / TỰ TÍNH / TỰ ĐO --> | <!-- id --> | <!-- TODO --> |
| BÁO SỚM | | | | | | | |
| VẬN HÀNH | | | | | | | |
| VẬN HÀNH | | | | | | | |
| VẬN HÀNH | | | | | | | |
| KẾT QUẢ | | | | | | | |

## 5 luật (⏹ = luật ngừng)

<!-- Chép gọn mỗi luật của 4-rules.md thành MỘT dòng, đủ NẾU … TRONG … (VÀ …) THÌ … KHÔNG THÌ …, giữ ⏹. -->

1. <!-- TODO -->
2. <!-- TODO -->
3. <!-- TODO -->
4. <!-- TODO -->
5. <!-- TODO -->

- GUARDRAIL: <!-- TODO: chép từ 4-rules.md -->
- LUẬT CHẠY ĐẦU TIÊN: <!-- TODO: "Luật N", vì số nào trong Khối 2 vượt ngưỡng nào, trong khung thời gian của luật -->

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
| <!-- TODO: id · tên --> | <!-- TODO --> | <!-- TODO: dd/mm/yyyy --> |
| | | |
