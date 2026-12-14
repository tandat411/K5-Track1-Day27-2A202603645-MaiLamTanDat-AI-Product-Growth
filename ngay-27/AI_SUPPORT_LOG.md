# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chốt mô hình B2B2C và bảng 12 chỉ số ở Trạm 1 | AI nháp bảng và định nghĩa, tôi chốt đề C | Rà lại 3 câu hỏi thực tế (nhà xe trả qua nền tảng, hành khách gọi bot, chạm trực tiếp qua voice bot); giữ thật 2 chỉ số `Chưa biết cách đo` (CSAT hành khách, Repeat Rate) thay vì đưa lên dashboard |
| Phân tầng 8 chỉ số và cột `not_counted`, `predicts` ở Trạm 2 | AI đề xuất, tôi duyệt và tinh gọn | Từ chối đưa End-User CSAT vào 8 chỉ số chính vì không có đường dẫn dữ liệu tin cậy và không viết được `predicts` có kiểm chứng; giữ đúng 3 báo sớm, 3 vận hành, 2 kết quả và 1 chỉ số chi phí AI (`O3`) |
| Đặt ngưỡng ở Trạm 3 và tính toán `TỰ TÍNH` từ Khối 1 | Tôi chọn phương án không bịa `NGÀNH`, AI nháp phép tính, tôi kiểm lại từng dòng | Tự bấm lại toàn bộ phép tính: doanh thu sau chia 50% là `1.200 × 50% = 600đ/phút`; để lãi gộp ≥ 40% (`240đ/phút`) thì chi phí AI ≤ `360đ/phút` (mức Khối 1 `380đ/phút` cho biên `36,7%`); ngưỡng `O2 ≤ 9,5%` từ `380 ÷ 420 ≈ 90,5%`. Chạy `kiem_nop_bai.py` phát hiện lỗi thiếu toán tử tách `đ` ở `G2` và đã sửa trước khi commit `5a85131` |
| Viết 5 luật xử lý và Guardrail ở Trạm 4 | AI nháp khuôn luật, tôi kiểm vế `THÌ` và `KHÔNG THÌ` | Kiểm từng luật đảm bảo động từ hành động tuần tới, đủ 3 luật `⏹`, và vế `KHÔNG THÌ` chặn đúng phản xạ sai của B2B2C (không ký thêm đối tác/giảm giá khi tắc phễu kích hoạt) |
| Tô màu Trạm 5 theo Khối 2 và tự kiểm trước nộp | AI đối chiếu số Khối 2 sau khi đã commit ngưỡng (`5a85131`), tôi kiểm lại logic | Tách rõ `1/14 ≈ 7,1%` kích hoạt trong 14 ngày đầu (`ĐỎ`) khỏi `5/14 ≈ 35,7%` cả 60 ngày; giữ trung thực 5 ô `XÁM` (`L2`, `L3`, `O1`, `O2`, `G1`) khớp bảng `Chưa đo được`; kiểm tra cuối bằng `tom_tat.py` và `kiem_nop_bai.py` |
