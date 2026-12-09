# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

Ngày tính từ ngày bắt đầu thử nghiệm (dự kiến 04/01/2027). Việc 1, 4, 5 là việc "chìm" cho các đầu vào `Chưa` ở dòng 4, 5, 3 của NV0.

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Xây bộ đề chuẩn 300 hóa đơn có đáp án (trường và tài khoản hạch toán), cho đội sản phẩm và kế toán viên duyệt | Đo được tỷ lệ đọc đúng trước khi để AI ghi vào sổ của khách | Ta tin rằng bộ đề 300 hóa đơn thật đã xóa thông tin nhận diện, đủ 3 loại (hóa đơn điện tử PDF, ảnh chụp hóa đơn giấy, phiếu bán lẻ) sẽ cho phép đo tỷ lệ đúng và đặt được cổng Mức 1 | 2 kế toán viên chấm độc lập khớp ≥ 90% số trường trên 300 hóa đơn, trước ngày 30 |
| 2 | AI đọc ảnh hoặc PDF hóa đơn và điền sẵn 10 trường (mã số thuế người bán, số và ngày hóa đơn, tiền trước thuế, thuế suất, tổng tiền…) cho kế toán viên của đội duyệt | Giảm một nửa thời gian nhập liệu mỗi hóa đơn mà không tăng lỗi | Ta tin rằng AI điền sẵn trường cho kế toán viên sẽ giảm thời gian xử lý từ khoảng 4 phút (ước lượng) xuống còn tối đa 2 phút mỗi hóa đơn | Đúng ≥ 95% số trường trên bộ đề 300 hóa đơn và thời gian duyệt trung bình ≤ 2 phút trên ≥ 500 hóa đơn thật, trước ngày 60 |
| 3 | Gợi ý tài khoản hạch toán dựa trên lịch sử hạch toán riêng của từng khách, cho kế toán viên | Kế toán viên ít phải chọn lại tài khoản hạch toán | Ta tin rằng học từ cách chính khách đó đã hạch toán các người bán cũ sẽ cho gợi ý đúng hơn quy tắc chung cho mọi khách | Kế toán viên phải sửa tài khoản < 10% trên ≥ 1.000 hóa đơn của khách đã có ≥ 3 tháng lịch sử, trước ngày 150 |
| 4 | Phân loại rủi ro hệ thống AI và quy trình đồng ý xử lý dữ liệu cá nhân, cho khách thử và đội vận hành | Đủ điều kiện pháp lý để lên Mức 2 mà không phải dừng hệ thống | Ta tin rằng làm phân loại rủi ro và điều khoản đồng ý ngay từ đầu sẽ tránh phải tạm dừng dịch vụ khi mở rộng | 100% khách thử ký đồng ý xử lý dữ liệu trước khi gửi hóa đơn đầu tiên; bản phân loại rủi ro được tư vấn pháp lý duyệt trước ngày 45 |
| 5 | Bộ bằng chứng: nhật ký từng lượt AI, bảng giám sát lỗi và báo cáo chạy thử, cho quản lý sản phẩm và trưởng nhóm kế toán | Có số liệu thật để ký qua cổng thay vì cảm nhận | Ta tin rằng ghi lại mọi lượt AI và mọi lần người sửa sẽ cho đủ bằng chứng để ký cổng Mức 1 và Mức 2 | ≥ 99% lượt AI có nhật ký đủ ảnh gốc, kết quả AI, kết quả sau duyệt, người duyệt, thời gian; báo cáo chạy thử 4 tuần xong trước ngày 60 |
| 6 | Kiểm chứng gói giá 400.000 đ/tháng (tối đa 200 hóa đơn) với 20 doanh nghiệp nhỏ, hộ kinh doanh dùng thử | Biết khách có trả tiền đều không trước khi xây tiếp | Ta tin rằng khách đang tự nhập hoặc thuê kế toán nhập hóa đơn sẽ trả 400.000 đ/tháng nếu nhận kết quả vào sổ trong 24 giờ | ≥ 8 trên 20 khách thử chuyển sang trả phí ở tháng thứ 3, trước ngày 90 |
| 7 | Phát hiện hóa đơn trùng và tra cứu mã số thuế người bán còn hoạt động, cho kế toán viên | Giảm rủi ro chi phí bị loại khi quyết toán thuế | Ta tin rằng cảnh báo hóa đơn trùng và mã số thuế ngừng hoạt động trước khi ghi sổ sẽ giảm sai sót khi quyết toán | Bắt ≥ 90% trong 100 ca trùng và mã số thuế sai cài sẵn, báo nhầm < 5%, trước ngày 180 |
| 8 | Trợ lý hỏi đáp quy định thuế chung cho chủ doanh nghiệp nhỏ | Giảm số câu hỏi thuế khách gửi cho kế toán viên | Ta tin rằng trả lời tự động các câu hỏi thuế phổ biến sẽ giảm tin nhắn hỏi đáp kế toán viên phải tự trả lời | Tin hỏi đáp gửi tới kế toán viên giảm ≥ 30% so với tháng đầu và đúng ≥ 95% trên 200 câu hỏi mẫu, trước ngày 180 |
| 9 | Tóm tắt chi phí tháng bằng lời cho chủ doanh nghiệp nhỏ | Chủ doanh nghiệp hiểu chi phí tháng mà không phải đọc sổ | Ta tin rằng một đoạn tóm tắt chi phí tháng gửi kèm sổ sẽ làm khách mở và dùng báo cáo tháng nhiều hơn | ≥ 50% khách mở báo cáo tháng và điểm hữu ích trung bình ≥ 4 trên thang 5 với ≥ 30 phản hồi, trước ngày 150 |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

Quy ước chấm: chưa có số đo nào nên Tự tin tối đa 0,8, và chỉ dùng 0,8 khi lý do rất chắc (việc chìm bắt buộc phải có); việc phụ thuộc hành vi khách hoặc chất lượng AI chấm 0,5. Chưa có bộ đề (NV0 dòng 4 `Chưa`) nên Sẵn sàng đánh giá của mọi việc ≤ 0,3.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 3 | 0,8 | 2 | 0,5 | 0,2 | 0,1 | 3,85 | 1 | Tự làm | Sẵn sàng đánh giá đang 0,2: cả 3 cổng ở NV3 đều cần bộ đề này; dữ liệu là hóa đơn riêng của khách thử nên rủi ro bị nuốt chỉ 0,1 |
| 2 | 5 | 4 | 0,5 | 3 | 0,5 | 0,2 | 0,6 | 1,58 | 5 | Tự làm | Việc AI chính mà khách trả tiền. Rủi ro bị nuốt 0,6 vì mô hình đa phương thức đã đọc hóa đơn khá tốt, nên chỉ tự làm quy trình duyệt và ghi sổ, gọi mô hình nền qua API, không tự huấn luyện. Đổi thứ hạng: hạng 5 nhưng vào tầng Bây giờ trước việc 5 vì không có luồng này thì không có gì để đo |
| 3 | 4 | 4 | 0,5 | 3 | 0,4 | 0,2 | 0,2 | 1,56 | 6 | Tự làm | Dựa trên lịch sử hạch toán riêng của từng khách nên rủi ro bị nuốt 0,2: đây là phần khác biệt. Để tầng Tiếp theo vì Sẵn sàng dữ liệu 0,4 (khách chưa xuất sổ cũ) và phải qua cổng Mức 1 trước |
| 4 | 5 | 2 | 0,8 | 2 | 0,6 | 0,3 | 0 | 2,90 | 2 | Tự làm | Hạn cứng: phải có đồng ý xử lý dữ liệu trước hóa đơn đầu tiên và phân loại rủi ro trước khi lên Mức 2 (Luật Trí tuệ nhân tạo, Điều 9, slide trang 55). Không phụ thuộc mô hình nên rủi ro bị nuốt 0 |
| 5 | 5 | 2 | 0,8 | 2 | 0,7 | 0,3 | 0,3 | 2,55 | 4 | Mua | Đổi thứ hạng: hạng 4 nhưng không tự làm. Ghi nhật ký và bảng giám sát là việc chung, đã có công cụ ghi log cho ứng dụng mô hình bán sẵn (rủi ro bị nuốt 0,3); mua công cụ, chỉ tự viết báo cáo chạy thử |
| 6 | 2 | 4 | 0,5 | 1 | 0,3 | 0,3 | 0 | 2,60 | 3 | Tự làm | Kiểm chứng biến nguy hiểm nhất của căn cứ kinh tế: giá 400.000 đ/tháng chỉ là ước lượng, tự tin 0,5. Công sức 1, gần như không phải xây; Độ phủ 2 vì chỉ 20 khách thử |
| 7 | 3 | 3 | 0,5 | 3 | 0,3 | 0,1 | 0,4 | 0,72 | 8 | Chờ | Sẵn sàng đánh giá 0,1 và chưa có quyền tra cứu dữ liệu mã số thuế tự động; nhà cung cấp hóa đơn điện tử có thể ra sẵn tính năng này. Xem lại ngày 120 |
| 8 | 3 | 2 | 0,5 | 3 | 0,3 | 0,1 | 0,9 | 0,33 | 9 | Không làm | Rủi ro bị nuốt 0,9: trợ lý chung miễn phí đã trả lời câu hỏi thuế phổ biến; trả lời sai về thuế gây hại cho khách mà không thuộc phần khách trả tiền |
| 9 | 4 | 2 | 0,5 | 2 | 0,5 | 0,2 | 0,8 | 0,81 | 7 | Mua | Rủi ro bị nuốt 0,8: tóm tắt văn bản là tính năng có sẵn của mô hình nền và phần mềm kế toán; không tự xây, chỉ nối vào báo cáo tháng sau khi đạt Mức 2 |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Bộ đề 300 hóa đơn có điểm cơ bản cao nhất (6,00) nhờ Độ phủ 5 và Công sức chỉ 2, và gần như không bị trừ bởi rủi ro bị nuốt (0,1) vì dựa trên hóa đơn riêng của khách thử. Quan trọng hơn điểm: Sẵn sàng đánh giá của mọi việc AI đang ≤ 0,2–0,3, nên chưa có bộ đề thì việc 2 và việc 3 không qua được cổng nào ở NV3.
