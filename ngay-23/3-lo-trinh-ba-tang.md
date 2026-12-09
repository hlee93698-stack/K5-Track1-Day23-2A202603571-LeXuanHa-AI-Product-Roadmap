# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md). Mỗi tầng 1–2 việc lấy từ [danh sách việc](1-danh-sach-viec.md) và [các mức tự động](2-muc-tu-dong.md).
>
> - **Bây giờ (0–3 tháng):** cam kết, có ngày giao. Đủ **8/8 dòng**.
> - **Tiếp theo (3–6 tháng):** định hướng. Có giả thuyết, chỉ số và **ngày ra quyết định**; chưa hứa ngày giao.
> - **Sau này (6–12 tháng):** khám phá. Ít chi tiết, **không ghi ngày**; ghi điều kiện để xem lại hoặc bỏ.

Ngày tính từ ngày bắt đầu thử nghiệm, dự kiến 04/01/2027. Mọi số kinh tế là ước lượng (chưa có CS9), lấy từ bảng C ở NV3.

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Bộ đề 300 hóa đơn (việc 1) + AI điền sẵn trường cho kế toán viên duyệt (việc 2) + kiểm chứng gói 400.000 đ/tháng với 20 khách thử (việc 6) | Lên Mức 2 cho việc đọc và hạch toán hóa đơn; thêm gợi ý tài khoản theo lịch sử riêng của từng khách (việc 3); mở rộng lên 60 khách | Mức 3 cho hóa đơn điện tử dưới 20 triệu; thử phát hiện hóa đơn trùng và mã số thuế ngừng hoạt động (việc 7) nếu nhà cung cấp hóa đơn điện tử chưa làm |
| 2. Giả thuyết | Ta tin rằng AI điền sẵn trường giảm thời gian duyệt xuống ≤ 2 phút mỗi hóa đơn, và khách sẽ trả 400.000 đ/tháng để nhận kết quả vào sổ trong 24 giờ | Ta tin rằng học từ lịch sử hạch toán của chính từng khách sẽ cho AI tự ghi sổ khoảng 85% hóa đơn mà vẫn đúng ≥ 97% | Ta tin rằng hóa đơn điện tử có cấu trúc rõ đủ an toàn để AI ghi sổ trọn, người chỉ giám sát |
| 3. Chỉ số và ngưỡng | Đúng ≥ 95% số trường trên bộ đề 300; thời gian duyệt ≤ 2 phút trên ≥ 500 hóa đơn thật; ≥ 8 trên 20 khách trả phí ở tháng thứ 3 | Đúng toàn bộ hóa đơn ≥ 97% trên ≥ 1.000 hóa đơn; sửa tài khoản < 10%; % duyệt ≤ 15%; khiếu nại < 1% | 0 lỗi nghiêm trọng trên 3.000 hóa đơn liên tiếp; người giám sát bắt ≥ 90% ca lỗi cài sẵn |
| 4. Mức tự động | Mức 0 → Mức 1 (Mức 1 chỉ cho hóa đơn điện tử PDF của người bán đã gặp ≥ 3 lần) | Mức 1 → Mức 2 | Mức 2 → Mức 3, chỉ trong phạm vi hẹp |
| 5. Cổng đánh giá | Hóa đơn phải sửa ít nhất 1 trường < 10% trên ≥ 500 hóa đơn chạy song song; 0 lỗi nghiêm trọng trên 500 hóa đơn đó (lỗi thật < 0,6%); trưởng nhóm kế toán xác nhận | Đúng toàn bộ ≥ 97% trên ≥ 1.000 hóa đơn; 0 lỗi nghiêm trọng trên 1.000 (lỗi thật < 0,3%); khiếu nại < 1% trong 4 tuần; trưởng nhóm kế toán và quản lý sản phẩm xác nhận | 0 lỗi nghiêm trọng trên 3.000 hóa đơn (lỗi thật < 0,1%); khiếu nại nhóm Mức 3 không cao hơn nhóm Mức 2 sau 8 tuần |
| 6. Điều kiện cần | Dữ liệu: 300 hóa đơn mẫu đã xóa thông tin nhận diện. Hạ tầng: nhật ký từng lượt AI và hàng chờ duyệt (công cụ mua, việc 5). Tuân thủ: báo khách hóa đơn do AI đọc; 100% khách ký đồng ý xử lý dữ liệu; bắt đầu phân loại rủi ro (việc 4). Con người: 1 kế toán viên duyệt, trưởng nhóm kế toán có quyền tắt AI | Bộ đề 1.000 hóa đơn; khách xuất sổ cũ ≥ 3 tháng; phân loại rủi ro đã được duyệt (bắt buộc trước Mức 2); luồng chuyển người cho hóa đơn trên 20 triệu | Bảng giám sát thời gian thực; tự lùi về Mức 2 khi lỗi vượt ngưỡng; kế hoạch giữ kỹ năng cho kế toán viên |
| 7. Căn cứ kinh tế | Ước lượng: Mức 0 biên 4%, Mức 1 biên 54%, chưa đạt 60%, nên chỉ thử với 20 khách. Ngân sách thử 3 tháng tối đa 120 triệu (1 kỹ sư, 1 kế toán viên). Nếu cả 20 khách trả phí: doanh thu 8 triệu/tháng | Mức 2 biên 75%; 60 khách × 400.000 đ = 24 triệu/tháng (ước lượng) | Mức 3 biên 83%; chỉ làm nếu giữ biên ≥ 75% sau khi tính chi phí giám sát |
| 8. Điều kiện dừng | NẾU đến ngày 90 AI đúng < 85% số trường trên bộ đề 300, hoặc thời gian duyệt > 3 phút mỗi hóa đơn, hoặc < 8 trên 20 khách trả phí, THÌ dừng mở rộng, giữ Mức 0 và thu hẹp phạm vi về hóa đơn điện tử PDF hoặc thiết kế lại gói giá. NẾU có 1 lỗi nghiêm trọng lọt vào sổ của khách khi đang ở Mức 1 THÌ lùi về Mức 0 ngay trong ngày | NẾU khiếu nại > 1% hoặc có 1 lỗi nghiêm trọng lọt vào sổ trong 4 tuần sau khi bật Mức 2 THÌ lùi về Mức 1 | Bỏ nếu nền tảng hóa đơn điện tử hoặc phần mềm kế toán lớn ra tính năng tự hạch toán miễn phí; chỉ xem lại khi Mức 2 qua 3 lần rà soát liên tiếp không phải lùi mức |

- Ngày giao của tầng Bây giờ: ngày 60 (05/03/2027): giao bộ đề 300 hóa đơn, luồng AI điền sẵn cho 20 khách thử, và báo cáo cổng Mức 1
- Ngày ra quyết định của tầng Tiếp theo: ngày 90 (04/04/2027) quyết định đi tiếp sang tầng Tiếp theo hay dừng; ngày 150 (03/06/2027) quyết định có bật Mức 2 hay không
