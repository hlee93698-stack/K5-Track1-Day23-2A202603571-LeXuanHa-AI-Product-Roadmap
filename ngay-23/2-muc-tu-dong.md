# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

Việc chính: **đọc và hạch toán một hóa đơn đầu vào** (việc 2, gộp việc 3 khi lên Mức 2). Việc hạng 1 là việc chìm (bộ đề) nên lấy việc AI làm có lựa chọn `Tự làm` và hạng cao nhất. Lỗi nghiêm trọng = sai tổng tiền, sai thuế suất hoặc sai mã số thuế người bán lọt vào sổ của khách.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Đọc ảnh hoặc PDF, điền sẵn 10 trường và đề xuất tài khoản hạch toán, không ghi gì vào sổ | Kế toán viên kiểm từng trường của mọi hóa đơn, sửa, rồi tự bấm ghi sổ | Không cần: điểm xuất phát | Dữ liệu: 300 hóa đơn mẫu đã xóa thông tin nhận diện. Hạ tầng: hàng chờ duyệt, nhật ký từng lượt AI. Tuân thủ: báo khách hóa đơn do AI đọc trước; khách ký đồng ý xử lý dữ liệu. Con người: 1 kế toán viên duyệt | 100% | Kế toán viên của đội vận hành |
| Mức 1 · Hỗ trợ có duyệt | Tự ghi sổ nhóm dễ: hóa đơn điện tử PDF của người bán đã gặp ≥ 3 lần, độ tin cậy cao | Duyệt mẫu ngẫu nhiên 20% nhóm dễ, duyệt toàn bộ ảnh chụp, người bán mới và ca AI không chắc | Tỷ lệ hóa đơn phải sửa ít nhất 1 trường < 10% trên ≥ 500 ca hóa đơn chạy song song, và 0 lỗi nghiêm trọng trên 500 hóa đơn đó (chứng minh lỗi nghiêm trọng thật < 0,6%). Trưởng nhóm kế toán xác nhận, ghi ngày và phiên bản bộ đề | Dữ liệu: bộ đề 300 hóa đơn khớp ≥ 90% giữa 2 người chấm. Hạ tầng: nút hoàn tác ghi sổ, bảng lỗi theo tuần. Tuân thủ: đang làm phân loại rủi ro (việc 4). Con người: trưởng nhóm kế toán có quyền tắt tự ghi sổ | 40% | Kế toán viên của đội vận hành |
| Mức 2 · Tự động một phần | Tự đọc và hạch toán phần lớn hóa đơn theo lịch sử riêng của từng khách; tự chuyển người khi độ tin cậy thấp, hóa đơn trên 20 triệu hoặc người bán mới | Xử lý ca chuyển lên; kiểm tra ngẫu nhiên 5% hóa đơn AI đã ghi sổ | Hóa đơn đúng toàn bộ (mọi trường và tài khoản) ≥ 97% trên ≥ 1.000 ca hóa đơn thật, 0 lỗi nghiêm trọng trên 1.000 hóa đơn đó (lỗi thật < 0,3%), khiếu nại của khách < 1% trong 4 tuần. Trưởng nhóm kế toán và quản lý sản phẩm cùng xác nhận | Dữ liệu: bộ đề tăng lên 1.000 hóa đơn; khách xuất sổ cũ ≥ 3 tháng. Hạ tầng: luồng chuyển người, cảnh báo khi tỷ lệ chuyển tăng. Tuân thủ: phân loại rủi ro đã được duyệt (bắt buộc trước Mức 2). Con người: người trực ca chuyển lên trong giờ hành chính; cài ca lỗi biết trước vào hàng chờ để đo người duyệt có đọc thật | 15% | Kế toán viên của đội vận hành |
| Mức 3 · Tự động có giám sát | Ghi sổ trọn mọi hóa đơn trong phạm vi (hóa đơn điện tử, dưới 20 triệu) | Theo dõi bảng giám sát, xử lý ngoại lệ, kiểm ngẫu nhiên 2% | 0 lỗi nghiêm trọng trên 3.000 ca hóa đơn liên tiếp (lỗi thật < 0,1%); khiếu nại nhóm Mức 3 không cao hơn nhóm vẫn ở Mức 2 sau 8 tuần; người giám sát bắt ≥ 90% ca lỗi cài sẵn. Kế toán trưởng và giám đốc vận hành xác nhận | Dữ liệu: dữ liệu hóa đơn điện tử tự đồng bộ. Hạ tầng: bảng giám sát theo thời gian thực, tự lùi về Mức 2 khi lỗi vượt ngưỡng. Tuân thủ: lưu vết đủ để giải trình với cơ quan thuế. Con người: kế hoạch giữ kỹ năng cho kế toán viên, kế toán trưởng có quyền dừng | 5% | Kế toán viên giám sát |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 150 đ
- Chi phí hạ tầng, công cụ khác mỗi việc: 100 đ
- Số phút mỗi lần duyệt: 2
- Chi phí một giờ của người duyệt: 50.000 đ
- Doanh thu hoặc giá trị mỗi việc: 2.000 đ
- Nguồn các số trên: Không có CS9, toàn bộ là ước lượng của tôi, tự tin thấp. Mô hình 150 đ: mỗi hóa đơn gọi 2 lượt (đọc trường, đề xuất tài khoản), cộng ảnh khoảng vài nghìn token, dùng mô hình loại vừa; chưa đo, phải đo lại ở tuần 2 thử nghiệm. Hạ tầng 100 đ: lưu ảnh, công cụ ghi nhật ký mua sẵn, máy chủ chia cho 3.000 hóa đơn/tháng của 20 khách thử. Duyệt 2 phút: kiểm 10 trường, bằng mục tiêu ở việc 2. Chi phí giờ 50.000 đ: lương kế toán viên khoảng 8–9 triệu/tháng cộng bảo hiểm, chia khoảng 176 giờ. Doanh thu 2.000 đ: gói 400.000 đ/tháng chia cho trần 200 hóa đơn; đây là kịch bản xấu vì khách dùng ít hơn trần thì doanh thu mỗi hóa đơn cao hơn

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.917 | 4% |
| Mức 1 | 40% | 917 | 54% |
| Mức 2 | 15% | 500 | 75% |
| Mức 3 | 5% | 333 | 83% |

- Kết luận từ bảng C: Biên ≥ 60% chỉ đạt từ Mức 2 (75%). Mức 0 gần hòa vốn (4%) và Mức 1 mới 54%, nên Mức 0 chỉ chạy 4–8 tuần đầu với 20 khách thử, Mức 1 là bước chuyển ngắn; muốn Mức 1 đạt 60% thì % duyệt phải ≤ 33%. Đích của 6 tháng là Mức 2; Mức 3 chỉ thêm 8 điểm biên (83%) nhưng cần cổng 3.000 hóa đơn nên để tầng Sau này.
