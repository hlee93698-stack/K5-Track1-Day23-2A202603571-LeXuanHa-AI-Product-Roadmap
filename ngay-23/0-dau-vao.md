# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

Sản phẩm: dịch vụ AI đọc và hạch toán hóa đơn đầu vào cho doanh nghiệp nhỏ, hộ kinh doanh. Một "việc" là một hóa đơn. Làm một mình, chưa làm sản phẩm này ở các buổi trước nên cả 6 đầu vào đều là `Chưa`; mọi con số trong bài là ước lượng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Không có file CS9 cho sản phẩm này | Ước lượng nhanh ở NV3 mục B (giá gói 400.000 đ/tháng cho tối đa 200 hóa đơn, chi phí mô hình, phút duyệt), tự tin 0,5; kiểm chứng giá với 20 khách thử thành việc 6 ở NV1 |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Chưa | Không có tài liệu yêu cầu hay ghi chép phỏng vấn | Liệt kê việc từ mô tả sản phẩm ở README mục 1; phỏng vấn 20 khách thử về cách họ đang nhập hóa đơn gộp vào việc 6 |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Chưa | Chưa có kết quả đánh giá, danh sách rủi ro hay báo cáo chạy thử | Việc 5, tầng Bây giờ: làm bộ bằng chứng gồm nhật ký từng lượt AI, bảng giám sát lỗi và báo cáo chạy thử 4 tuần |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | Chưa có bộ đề hay định nghĩa thế nào là đọc đúng một hóa đơn | Việc 1, tầng Bây giờ: xây bộ đề chuẩn 300 hóa đơn có đáp án, 2 kế toán chấm độc lập |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Chưa phân loại rủi ro, chưa có điều khoản đồng ý xử lý dữ liệu | Việc 4, tầng Bây giờ: phân loại rủi ro và quy trình đồng ý xử lý dữ liệu cá nhân; phải xong trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Chưa có bảng theo dõi chỉ số | Dùng lịch rà soát mẫu 30/60/90 ở NV4 (`4-ra-soat.md`); không thêm việc |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số hóa đơn được hạch toán đúng (đủ trường, đúng tài khoản) và trả vào sổ của khách trong vòng 24 giờ kể từ lúc khách gửi, đếm mỗi tuần (hóa đơn/tuần)
- Chỉ số đầu vào 1: Tỷ lệ hóa đơn AI điền đúng mọi trường mà kế toán viên không phải sửa (%, đo hằng tuần)
- Chỉ số đầu vào 2: Thời gian duyệt trung bình mỗi hóa đơn của kế toán viên (phút, đo hằng tuần)
- Chỉ số đầu vào 3: Tỷ lệ hóa đơn AI tự ghi sổ không cần người duyệt (%, đo hằng tuần)
