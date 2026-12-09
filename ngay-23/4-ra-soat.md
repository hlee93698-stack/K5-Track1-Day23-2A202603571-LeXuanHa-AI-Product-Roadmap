# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Bộ đề 300 hóa đơn xong, 2 kế toán viên khớp ≥ 90%; AI đúng ≥ 90% số trường trên bộ đề | Đạt: bắt đầu chạy song song cho 20 khách thử. Chưa đạt: sửa định nghĩa trường và báo trước rằng ngày giao 60 có thể trễ | Quản lý sản phẩm |
| Ngày 60 | Cổng Mức 1: hóa đơn phải sửa < 10% trên ≥ 500 hóa đơn, 0 lỗi nghiêm trọng; thời gian duyệt ≤ 2 phút | Qua: bật Mức 1 cho hóa đơn điện tử PDF. Chưa qua: giữ Mức 0 và báo lãnh đạo trước 30 ngày rằng ngày 90 có thể dừng | Trưởng nhóm kế toán ký cổng; quản lý sản phẩm quyết |
| Ngày 90 | ≥ 8 trên 20 khách trả phí; AI đúng ≥ 85% số trường; thời gian duyệt ≤ 3 phút | Đi tiếp sang tầng Tiếp theo / sửa phạm vi về hóa đơn điện tử / đổi gói giá / dừng theo dòng 8 tầng Bây giờ | Lãnh đạo, theo đề xuất của quản lý sản phẩm |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề 300 (1.000 khi có): tỷ lệ đúng không giảm quá 1 điểm %; chi phí mô hình mỗi hóa đơn không vượt 150 đ; chạy song song 2 tuần trước khi đổi | Đổi mô hình nếu đúng bằng hoặc hơn bản cũ và không đắt hơn; mô hình bị báo ngừng thì đổi xong trước hạn ngừng ≥ 30 ngày; báo khách nếu cách đọc thay đổi, theo dõi khiếu nại 2 tuần | Kỹ sư chạy bộ đề; quản lý sản phẩm quyết |
| Giá mô hình thay đổi | Chi phí mô hình mỗi hóa đơn tăng > 50% (vượt 225 đ) hoặc giảm > 50% (dưới 75 đ); biên Mức 2 tính lại | Tăng: biên Mức 2 dưới 70% thì đổi sang mô hình rẻ hơn hoặc tăng giá gói. Giảm: xem có lên Mức 2 sớm hơn hay hạ giá gói để lấy khách | Quản lý sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Tỷ lệ khách hủy gói > 10% trong 1 tháng, hoặc ≥ 3 khách nêu tên tính năng của đối thủ khi hủy | Bỏ việc bị nuốt (việc 7, 9) hoặc chuyển sang Mua; dồn sức vào gợi ý tài khoản theo lịch sử riêng của khách (việc 3) | Lãnh đạo |
| Quy định mới hoặc hạn tuân thủ | Số yêu cầu mới chưa đáp ứng = 0 trước ngày hiệu lực; 100% khách ký lại điều khoản nếu điều khoản đổi | Thêm biện pháp kiểm soát và bằng chứng; ghi hạn tuân thủ thành mốc cứng ở tầng Bây giờ; chưa đáp ứng thì không lên mức tiếp theo | Quản lý sản phẩm cùng tư vấn pháp lý |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Khách không chịu trả 400.000 đ/tháng vì đã có phần mềm kế toán đọc hóa đơn điện tử miễn phí, hoặc vẫn quen gửi cho kế toán dịch vụ | Điều kiện dừng | Dòng 8, tầng Bây giờ: dưới 8 trên 20 khách trả phí vào ngày 90 thì dừng mở rộng, thiết kế lại gói giá; kiểm chứng sớm bằng việc 6 |
| 2 | AI đọc sai tổng tiền hoặc thuế suất, lỗi lọt vào sổ, khách bị loại chi phí khi quyết toán và mất niềm tin | Việc tầng Bây giờ | Dòng 1 và dòng 5, tầng Bây giờ: bộ đề 300 hóa đơn (việc 1) và cổng 0 lỗi nghiêm trọng trên 500 hóa đơn trước khi lên Mức 1; dòng 8 lùi về Mức 0 khi có 1 lỗi lọt vào sổ |
| 3 | Nền tảng hóa đơn điện tử hoặc phần mềm kế toán lớn ra tính năng tự hạch toán miễn phí, làm phần lớn giá trị bị nuốt | Rủi ro theo dõi | Dòng "Đối thủ hoặc nền tảng lớn ra tính năng tương tự" ở mục A; dòng 8 tầng Sau này: bỏ Mức 3 nếu điều này xảy ra |
