# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Tỷ lệ kích hoạt nhà xe từ đối tác (Partner Activation) | ≥ 35% | 15%–34,9% | < 15% | TỰ ĐO: mốc khởi điểm 2 tuần từ 14/12/2026, hiệu chỉnh mốc ngày 28/12/2026 | Dưới 15% (chưa tới 1/6 nhà xe đối tác giới thiệu có ≥ 10 cuộc gọi thật) nghĩa là kênh đối tác gần như tắc ở khâu đấu nối, còn ≥ 35% cho thấy quy trình kích hoạt chạy đều. |
| L2 | Tỷ lệ đặt vé tự động thành công (Bot Booking Completion) | ≥ 65% | 45%–64,9% | < 45% | TỰ ĐO: mốc khởi điểm 2 tuần từ 14/12/2026, hiệu chỉnh mốc ngày 28/12/2026 | Dưới 45% cuộc gọi đặt được vé tự động thì tổng đài viên nhà xe vẫn phải xử lý quá nửa lượng gọi nên nhà xe dễ tắt bot, còn ≥ 65% giúp giảm rõ tải trực. |
| L3 | Tỷ lệ chuyển nhân viên hoặc rớt lỗi sớm (Early Handoff Rate) | ≤ 8% | 8,1%–18% | > 18% | TỰ ĐO: mốc khởi điểm 2 tuần từ 14/12/2026, hiệu chỉnh mốc ngày 28/12/2026 | Trên 18% cuộc gọi lỗi hoặc chuyển người trong 30 giây đầu đồng nghĩa gần 1/5 hành khách hỏng trải nghiệm ngay lời chào và làm nhà xe nhận khiếu nại trực tiếp. |
| O1 | Số phút tính phí bình quân mỗi nhà xe hoạt động | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Khối 1 không có số phút trung bình mỗi nhà xe hay chi phí hỗ trợ cố định theo tháng nên cần đo 2 tuần vận hành thật trước khi đặt ngưỡng. |
| O2 | Tỷ lệ phút AI không thu được phí (Unbilled AI Minutes) | ≤ 3% | 3,1%–9,5% | > 9,5% | TỰ TÍNH: xem phép tính O2 | Với chi phí gốc 380đ/phút ở Khối 1, vượt 9,5% phút không thu được tiền đẩy chi phí AI hiệu dụng trên mỗi phút tính phí lên > 420đ/phút và kéo lãi gộp xuống dưới 30%. |
| O3 | Chi phí AI mỗi phút đàm thoại tính phí | ≤ 360đ/phút | 361–420đ/phút | > 420đ/phút | TỰ TÍNH: xem phép tính O3 | Doanh thu giữ lại sau chia 50% là 600đ/phút nên chi phí AI phải ≤ 360đ/phút mới đạt mục tiêu lãi gộp ≥ 40%, còn vượt 420đ/phút làm lãi gộp tụt dưới 30%. |
| G1 | Doanh thu thuần sau chia hằng tháng | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 14/02/2027 | Khối 1 chưa cho mục tiêu quy mô doanh thu hay định phí công ty theo tháng nên cần đo 2 chu kỳ tháng đầu trước khi chốt ngưỡng. |
| G2 | Biên lãi gộp sau chia (Post-Share Gross Margin) | ≥ 40% | 30%–39,9% | < 30% | TỰ TÍNH: xem phép tính G2 | Mục tiêu công ty ở Khối 1 là lãi gộp sau chia ≥ 40%, hiện ở mức 380đ/phút mới đạt ≈ 36,7% (Vàng) và nếu tụt dưới 30% thì biên còn lại không đủ gánh vận hành. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### O3

- Giá nhà xe trả (Khối 1) = 1.200đ/phút.
- Phần chia cho nền tảng phần mềm bán vé (Khối 1) = 50% × 1.200đ = 600đ/phút.
- Doanh thu thuần sau chia công ty giữ lại = 1.200đ − 600đ = 600đ/phút.
- Mục tiêu lãi gộp sau chia (Khối 1) ≥ 40% → Lãi gộp tối thiểu mỗi phút = 600đ × 40% = 240đ/phút.
- Chi phí AI tối đa để đạt Xanh (biên ≥ 40%) = 600đ − 240đ = 360đ/phút.
- Mức chịu đựng tối đa (ngưỡng Đỏ, giữ lãi gộp tối thiểu 30%) = 600đ × (1 − 30%) = 600đ × 0,70 = 420đ/phút.

### G2

- Lãi gộp sau chia ở mức chi phí AI hiện tại (Khối 1: 380đ/phút) = 600 − 380 = 220đ/phút.
- Biên lãi gộp sau chia hiện tại (Khối 1) = 220 ÷ 600 ≈ 36,7% (đang nằm ở vùng Vàng, chưa đạt mục tiêu 40%).
- Ngưỡng Xanh theo mục tiêu công ty ở Khối 1 = ≥ 40%.
- Ngưỡng Đỏ ứng với chi phí AI vượt 420đ/phút = (600 − 420) ÷ 600 = 180 ÷ 600 = 30% (dưới 30% là Đỏ).

### O2

- Gọi w là tỷ lệ phút AI không thu được phí trên tổng phút AI chạy.
- Với chi phí AI gốc ở Khối 1 = 380đ/phút chạy AI, chi phí AI hiệu dụng trên mỗi phút tính phí = 380đ ÷ (1 − w).
- Muốn chi phí AI hiệu dụng không vượt ngưỡng Đỏ của O3 (420đ/phút, tương ứng lãi gộp 30%): 380 ÷ (1 − w) ≤ 420.
- Suy ra (1 − w) ≥ 380 ÷ 420 ≈ 0,9048 (90,5%), tức w ≤ 1 − 0,9048 ≈ 9,5% (ngưỡng Đỏ > 9,5%).
- Mức Xanh ≤ 3% giữ chi phí AI hiệu dụng ≤ 380 ÷ (1 − 0,03) ≈ 391,8đ/phút (chỉ tăng tối đa 11,8đ/phút so với gốc 380đ/phút).
