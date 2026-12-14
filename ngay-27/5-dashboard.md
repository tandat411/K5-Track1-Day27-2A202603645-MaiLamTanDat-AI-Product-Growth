# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Tổng đài AI đặt vé qua nền tảng phần mềm nhà xe (Bài C)
- Loại: B2B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Tỷ lệ kích hoạt nhà xe từ đối tác · hiện 7,1% (1/14 nhà xe trong 14 ngày; cả 60 ngày 5/14 ≈ 35,7%) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Tỷ lệ kích hoạt nhà xe từ đối tác | 1 ÷ 14 ≈ 7,1% trong 14 ngày đầu (cả 60 ngày: 5/14 ≈ 35,7%) | ≥ 35% / 15%–34,9% / < 15% | TỰ ĐO (mốc 14/12/2026) | G1 · 4–6 tuần | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ đặt vé tự động thành công | Chưa tách mã vé thành công (Khối 2 chỉ có tổng chuyển người 31%) | ≥ 65% / 45%–64,9% / < 45% | TỰ ĐO (mốc 14/12/2026) | O1 · 2–4 tuần | XÁM |
| BÁO SỚM | L3 | Tỷ lệ chuyển nhân viên hoặc rớt lỗi sớm | Chưa tách mốc ≤ 30s (tổng chuyển người toàn cuộc: 31%) | ≤ 8% / 8,1%–18% / > 18% | TỰ ĐO (mốc 14/12/2026) | O1 · 2–3 tuần | XÁM |
| VẬN HÀNH | O1 | Số phút tính phí bình quân mỗi nhà xe | (41k+12k+9k+3k+1k) ÷ 5 = 13.200 phút/tháng (≈ 3.300/tuần) | chưa có mốc | TỰ ĐO (chưa có mốc) | G1 · 2–4 tuần | XÁM |
| VẬN HÀNH | O2 | Tỷ lệ phút AI không thu được phí | Chưa tách phút lỗi/test miễn cước trong Khối 2 | ≤ 3% / 3,1%–9,5% / > 9,5% | TỰ TÍNH | G2 · 1–2 tuần | XÁM |
| VẬN HÀNH | O3 | Chi phí AI mỗi phút đàm thoại tính phí | 380đ/phút (Khối 1; Khối 2 chưa cập nhật hóa đơn AI mới) | ≤ 360đ / 361–420đ / > 420đ | TỰ TÍNH | G2 · 1–2 tuần | VÀNG |
| KẾT QUẢ | G1 | Doanh thu thuần sau chia hằng tháng | 66.000 phút × 1.200đ × 50% = 39.600.000đ (tháng trước 22,8tr) | chưa có mốc | TỰ ĐO (chưa có mốc) | — | XÁM |
| KẾT QUẢ | G2 | Biên lãi gộp sau chia | (600 − 380) ÷ 600 ≈ 36,7% (tính theo Khối 1) | ≥ 40% / 30%–39,9% / < 30% | TỰ TÍNH | — | VÀNG |

## 5 luật (⏹ = luật ngừng)

1. NẾU L1 < 15% TRONG 2 tuần liên tiếp VÀ nền tảng đã giới thiệu ≥ 10 nhà xe mới THÌ dừng nhận nhà xe mới đại trà, gọi trực tiếp toàn bộ nhà xe chưa kích hoạt để tháo đấu nối KHÔNG THÌ không ký thêm đối tác nền tảng mới hay giảm giá kéo đăng ký. ⏹
2. NẾU L2 < 45% TRONG 2 tuần liên tiếp VÀ có ≥ 300 cuộc gọi đặt vé thật THÌ tạm dừng bật bot tuyến mới, nghe lại 50 cuộc trượt mã vé để sửa luồng KHÔNG THÌ không giảm giá phút hay bù người trực ngầm để che tỷ lệ tự động thấp. ⏹
3. NẾU L3 > 18% TRONG 2 tuần liên tiếp VÀ có ≥ 200 cuộc gọi thật THÌ chuyển đầu số lỗi sang lời chào ngắn và cập nhật từ điển bến xe cho ASR KHÔNG THÌ không giấu nút chuyển tổng đài viên để làm đẹp số.
4. NẾU O2 > 9,5% TRONG 2 tuần liên tiếp THÌ ngắt gọi test production không quota và tự ngắt cuộc gọi im lặng > 10 giây KHÔNG THÌ không miễn cước diện rộng hay đẩy phút lỗi sang đối tác mà chưa khóa nguồn lỗi. ⏹
5. NẾU O3 > 420đ/phút TRONG 2 tuần liên tiếp THÌ giới hạn ngữ cảnh LLM và phát audio thu sẵn cho câu lặp lại KHÔNG THÌ không tự ý tăng giá với nhà xe hay hạ chất lượng ASR làm tăng chuyển người.

- GUARDRAIL: Khi đẩy sản lượng phút tính phí (O1) hoặc tăng tốc kích hoạt nhà xe (L1), tỷ lệ chuyển nhân viên sớm (L3) không được vượt 18% và chi phí AI mỗi phút (O3) không được vượt 420đ/phút; vi phạm thì tăng trưởng không tính là thắng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹, vì theo Khối 2 trên mẫu 14 nhà xe (≥ 10 nhà xe) trong 60 ngày (> 2 tuần liên tiếp), chỉ có 1/14 nhà xe (7,1% < ngưỡng ĐỎ 15%) có cuộc gọi thật trong 14 ngày đầu.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · % nhà xe kích hoạt từ đối tác | ≥ 25% (ít nhất 4/14 nhà xe đạt ≥ 10 cuộc gọi thật trong 14 ngày) | File CRM đối tác đối chiếu `call_log_production.csv` và biên bản gọi 14 nhà xe | FIX: dừng nhận nhà xe mới đại trà, cử kỹ sư đấu nối trực tiếp từng nhà xe tồn đọng trong 14 ngày |
| Ngày 60 | L2 · Tỷ lệ đặt vé tự động thành công | ≥ 55% cuộc gọi đặt vé thật tạo mã vé hợp lệ không chuyển người | Báo cáo `booking_webhook_log.csv` và bảng chấm 50 bản ghi âm cuộc gọi trượt | PIVOT: thu hẹp bot chỉ phục vụ 2 tuyến cố định đơn giản nhất thay vì mở toàn bộ tuyến |
| Ngày 90 | G2 · Biên lãi gộp sau chia | ≥ 40% (chi phí AI ≤ 360đ/phút trên 600đ/phút thu về) | Bảng đối soát chia đôi tháng 3 với nền tảng và hóa đơn ASR/LLM/TTS | KILL: dừng mô hình chia 50% theo phút nếu biên lãi gộp sau chia vẫn dưới 30% sau tối ưu |

- KILL CRITERIA: Dừng dự án tổng đài AI đặt vé theo mô hình chia 50% nếu tới ngày 14/03/2027 (ngày 90) tỷ lệ kích hoạt nhà xe trong 14 ngày (L1) vẫn dưới 15% hoặc biên lãi gộp sau chia (G2) dưới 30%.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Tỷ lệ đặt vé tự động thành công | Gắn webhook xác nhận tạo mã vé thành công từ phần mềm bán vé khớp theo call_id | 28/12/2026 |
| L3 · Tỷ lệ chuyển nhân viên hoặc rớt lỗi sớm | Gắn timestamp sự kiện transfer_to_agent và call_drop để tách các ca ≤ 30 giây khỏi tổng chuyển người 31% | 28/12/2026 |
| O1 · Số phút tính phí bình quân mỗi nhà xe | Đã có số 13.200 phút/tháng (≈ 3.300/tuần) từ Khối 2 nhưng 3-thresholds.md chưa có mốc; cần đo thêm 2 chu kỳ tuần và xét độ lệch 41k vs 1k phút | 28/12/2026 |
| O2 · Tỷ lệ phút AI không thu được phí | Gắn tag phân biệt phút test nội bộ và phút lỗi miễn cước với phút tính phí trong billing log | 28/12/2026 |
| G1 · Doanh thu thuần sau chia hằng tháng | Đã tính được 39.600.000đ từ Khối 2 nhưng 3-thresholds.md chưa có mốc; cần đủ 2 chu kỳ tháng và định phí công ty để chốt ngưỡng | 14/02/2027 |
