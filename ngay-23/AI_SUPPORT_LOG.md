# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn hoặc nhóm làm, và đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-va-nop-bai.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5) trong VS Code. Làm một mình, không có file từ buổi trước.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đọc đề (cả bài) | Tóm tắt README, RUBRIC, docs thành danh sách việc phải làm và các lỗi bị trừ nặng | Đọc bản tóm tắt, báo làm một mình và chưa có CS9, bộ đề, tài liệu yêu cầu | Đối chiếu với RUBRIC: ghi `Chưa` không bị trừ điểm, chỉ mất cơ hội điểm thưởng |
| Chọn sản phẩm (NV0) | Đề xuất 4 sản phẩm hợp với người làm một mình (phân loại hóa đơn, chăm sóc khách hàng, chấm bài tiếng Anh, sàng lọc CV) | Chọn dịch vụ AI đọc và hạch toán hóa đơn | Kiểm RUBRIC: không trùng sản phẩm của bản mẫu (trợ lý tin nhắn cửa hàng nhỏ) |
| Giả thuyết và việc chìm (NV1) | Soạn nháp 9 việc theo mẫu "Ta tin rằng … sẽ …", thêm việc chìm cho 3 dòng `Chưa` (bộ đề, bộ bằng chứng, phân loại rủi ro) | Đọc lại từng việc, giữ hay sửa ngưỡng theo hiểu biết của mình | Script kiem_nop_bai kiểm mỗi chỉ số có ngưỡng và ngày; mọi ngưỡng là ước lượng, đánh dấu rõ trong bài |
| Rủi ro bị nuốt (NV1–2) | Trả lời câu hỏi "việc nào có thể bị mô hình miễn phí làm thay trong 12 tháng": hỏi đáp thuế 0,9, tóm tắt chi phí 0,8, đọc trường hóa đơn 0,6 vì mô hình đa phương thức đã đọc hóa đơn khá tốt; gợi ý tài khoản theo lịch sử riêng chỉ 0,2 | Quyết định chọn Không làm cho việc 8, Mua cho việc 9 | Chưa đối chiếu với tính năng thật của phần mềm kế toán trên thị trường; để mức tự tin 0,5 cho các việc AI |
| Chấm điểm (NV2) | Đề xuất 7 yếu tố cho 9 việc theo quy tắc: Tự tin ≤ 0,8 vì chưa có số đo, Sẵn sàng đánh giá ≤ 0,3 vì chưa có bộ đề | Duyệt điểm và lý do đổi thứ hạng (việc 2 vào Bây giờ dù hạng 5; việc 5 chọn Mua dù hạng 4) | Điểm và Hạng do scripts/tinh_diem.py --ghi điền, không gõ tay |
| Chi phí theo mức (NV3) | Đề xuất số ước lượng: mô hình 150 đ, hạ tầng 100 đ, duyệt 2 phút, 50.000 đ/giờ, doanh thu 2.000 đ mỗi hóa đơn, kèm lập luận | Chấp nhận số ước lượng; ghi rõ không có CS9 ở dòng Nguồn | Bảng C do script tính: biên Mức 0 4%, Mức 1 54%, Mức 2 75%, Mức 3 83%; tự tính lại ngưỡng % duyệt ≤ 33% để Mức 1 đạt 60% |
| Cổng và cỡ mẫu (NV3–4) | Viết cổng 4 phần, chọn cỡ mẫu theo quy tắc ba: 500 ca cho lỗi < 0,6%, 1.000 cho < 0,3%, 3.000 cho < 0,1% | Duyệt vai trò người xác nhận từng cổng | Đối chiếu bảng cỡ mẫu ở docs/06; cổng tỷ lệ dùng ≥ 500 ca |
| Slide lãnh đạo (NV5) | Soạn 5 ô, câu trả lời "Bao giờ xong?" và "Nếu sai thì sao?", dựng file slide-lanh-dao.pdf | Đọc lại slide | kiem_nop_bai kiểm mỗi ô ≤ 60 chữ; đối chiếu số trên slide với bảng ba tầng (95%, 8 trên 20 khách, 400.000 đ, 120 triệu, ngày 04/04/2027) |
