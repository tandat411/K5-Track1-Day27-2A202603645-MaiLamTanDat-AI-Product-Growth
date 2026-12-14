# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 < 15%
- TRONG: 2 tuần liên tiếp
- VÀ: nền tảng đã giới thiệu ít nhất 10 nhà xe mới trong kỳ
- THÌ: Dừng nhận thêm nhà xe mới qua kênh giới thiệu đại trà từ nền tảng và phân công Partner Ops gọi trực tiếp toàn bộ nhà xe chưa kích hoạt để tháo nút thắt đấu nối trong tuần tới
- KHÔNG THÌ: Không ký thêm đối tác nền tảng phần mềm mới hoặc tung ưu đãi giảm giá để kéo số lượng đăng ký khi phễu kích hoạt đang tắc

## Luật 2 · L2 ⏹
- NẾU: L2 < 45%
- TRONG: 2 tuần liên tiếp
- VÀ: tổng mẫu đạt ít nhất 300 cuộc gọi đặt vé thật từ hành khách
- THÌ: Tạm dừng bật bot tự động cho các tuyến xe phức tạp mới và giao Product Lead nghe lại 50 cuộc gọi trượt mã vé để sửa luồng hội thoại vào sáng thứ Hai
- KHÔNG THÌ: Không giảm đơn giá phút hoặc bù nhân viên trực tổng đài ngầm để che giấu tỷ lệ đặt vé tự động thấp

## Luật 3 · L3
- NẾU: L3 > 18%
- TRONG: 2 tuần liên tiếp
- VÀ: có ít nhất 200 cuộc gọi thật đến tổng đài AI
- THÌ: Chuyển các đầu số có tỷ lệ chuyển sớm > 18% sang kịch bản lời chào ngắn hơn và cập nhật bộ từ điển tên tuyến, tên bến xe cho mô hình ASR trong tuần sau
- KHÔNG THÌ: Không giấu hoặc gỡ nút chuyển tổng đài viên chỉ để ép giảm tỷ lệ chuyển người trên báo cáo

## Luật 4 · O2 ⏹
- NẾU: O2 > 9,5%
- TRONG: 2 tuần liên tiếp
- THÌ: Ngắt toàn bộ quyền gọi test nội bộ không gắn quota trên môi trường production và bật luật tự ngắt cuộc gọi im lặng sau 10 giây
- KHÔNG THÌ: Không tiếp tục miễn cước diện rộng cho nhà xe để xoa dịu lỗi hay gộp phút lỗi vào hóa đơn đối tác mà chưa khóa nguồn phát sinh phút rỗng

## Luật 5 · O3
- NẾU: O3 > 420đ/phút
- TRONG: 2 tuần liên tiếp
- THÌ: Giới hạn độ dài ngữ cảnh LLM và chuyển các câu xác nhận lặp lại sang phát audio thu sẵn (cached audio) thay vì gọi TTS/LLM thời gian thực
- KHÔNG THÌ: Không tự ý tăng giá phút với nhà xe hoặc hạ cấp mô hình nhận giọng nói xuống mức làm tăng tỷ lệ chuyển nhân viên

## Guardrail

- Khi đẩy số phút tính phí mỗi nhà xe (O1) hoặc tăng tốc kích hoạt nhà xe mới (L1), tỷ lệ chuyển nhân viên sớm (L3) không được vượt quá 18% và chi phí AI mỗi phút tính phí (O3) không được vượt 420đ/phút; vi phạm một trong hai mức này thì tăng trưởng phút đàm thoại không tính là thắng.
