# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Nhà xe trả 1.200đ/phút đàm thoại thông qua thỏa thuận chia đôi doanh thu (50/50) với nền tảng phần mềm bán vé; nền tảng giới thiệu nhà xe và chia lại 50% doanh thu (tương đương 600đ/phút) cho chúng tôi.
- Ai dùng: Hành khách gọi vào hotline của nhà xe để đặt vé với tổng đài AI là người dùng cuối trực tiếp tương tác hằng ngày; nhà xe sử dụng phần mềm bán vé để tiếp nhận vé được đặt. Người dùng cuối (hành khách) và bên trả tiền (nhà xe) không phải cùng một đối tượng.
- Chạm người dùng cuối: Có bên trung gian là nền tảng phần mềm bán vé và nhà xe sở hữu đầu số hotline; tuy nhiên chúng tôi chạm trực tiếp hành khách qua cuộc gọi thoại của tổng đài AI — kiểm soát trực tiếp luồng hội thoại giọng nói, transcript, kết quả tạo mã vé và điểm chuyển nhân viên.

## Câu chốt loại

- Loại: B2B2C
- Câu chốt: Chúng tôi là B2B2C vì doanh thu đến từ nhà xe do nền tảng phần mềm bán vé giới thiệu (chia 50/50), người dùng cuối là hành khách gọi đặt vé của nhà xe, và chúng tôi chạm trực tiếp họ qua cuộc gọi thoại với tổng đài AI cùng toàn bộ log hội thoại.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Tỷ lệ kích hoạt nhà xe từ đối tác (Partner Activation) | Chưa đo được, làm được trong 2 tuần | Cần ghép bảng danh sách nhà xe nền tảng giới thiệu (CRM đối tác) với log cuộc gọi thật đầu tiên trên tổng đài |
| Thời gian từ giới thiệu tới cuộc gọi thật đầu tiên (Time-to-First-Live-Call) | Chưa đo được, làm được trong 2 tuần | Cần gắn dấu thời gian (timestamp) ngày nền tảng bàn giao nhà xe và đối chiếu với cuộc gọi thật đầu tiên trong call log |
| Số nhà xe hoạt động trả phí (Active Paying Merchants) | Đo được hôm nay | Đọc từ bảng đối soát hóa đơn hằng tháng với nền tảng phần mềm bán vé và billing log tổng đài |
| Tỷ lệ đặt vé tự động thành công (Bot Booking Completion Rate) | Đo được hôm nay | Đọc từ webhook xác nhận tạo mã vé thành công của phần mềm bán vé chia cho tổng cuộc gọi đặt vé trong call log |
| Tỷ lệ chuyển nhân viên hoặc rớt lỗi sớm (Early Human Handoff Rate) | Đo được hôm nay | Đọc từ event trạng thái kết thúc cuộc gọi trong log tổng đài AI (`transfer_to_agent` hoặc `call_drop` ≤ 30 giây) |
| Số phút đàm thoại tính phí bình quân mỗi nhà xe | Đo được hôm nay | Đọc từ billing log tổng đài chia cho số nhà xe hoạt động trong kỳ (Khối 1: đơn giá 1.200đ/phút) |
| Chi phí AI mỗi phút đàm thoại (ASR + LLM + TTS + tổng đài) | Đo được hôm nay | Tổng hóa đơn nhà cung cấp ASR/LLM/TTS và cước tổng đài chia cho tổng phút đàm thoại (Khối 1: 380đ/phút) |
| Tỷ lệ phút AI không thu được phí (test nội bộ / cuộc gọi lỗi miễn cước) | Chưa đo được, làm được trong 2 tuần | Cần gắn tag phân biệt cuộc gọi test nội bộ và cuộc gọi lỗi được miễn cước với cuộc gọi tính phí trong call log |
| Doanh thu thuần sau chia cho nền tảng (Net Revenue after Share) | Đo được hôm nay | Tính từ tổng phút tính phí × 1.200đ × (1 − 50%) trên bảng đối soát tháng (Khối 1: chia 50%) |
| Biên lãi gộp sau chia (Post-Share Gross Margin) | Đo được hôm nay | Tính từ (Doanh thu thuần sau chia − Tổng chi phí AI) ÷ Doanh thu thuần sau chia (Khối 1: mục tiêu ≥ 40%) |
| Mức hài lòng của hành khách cuối cuộc gọi (End-User CSAT / NPS) | Chưa biết cách đo | Hành khách thường cúp máy ngay sau khi nghe xác nhận đặt vé nên tỷ lệ ở lại bấm khảo sát rất thấp, dữ liệu dễ bị lệch mẫu |
| Tỷ lệ hành khách gọi lại đặt vé lần 2 qua bot (End-User Repeat Rate) | Chưa biết cách đo | Chưa có quyền lưu hoặc băm (hash) số điện thoại người gọi do giới hạn chính sách dữ liệu khách hàng của nhà xe và nền tảng |
