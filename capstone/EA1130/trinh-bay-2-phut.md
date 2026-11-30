# Chuẩn bị trình bày hai phút · EA1130

Người trình bày duy nhất: PHẠM QUANG TUẤN — 2A202603824. Dùng cùng nguồn và số liệu với [REPORT.md](REPORT.md); đây là bản chuẩn bị, không ghi nhận đã trình bày trực tiếp.

## Nội dung một tờ A1

**Quyết định cần giao:** Khi dữ liệu dẫn đường có bất thường, ai quyết cho tiếp tục dùng, với điều kiện kiểm chứng nào?

**Chuỗi sự kiện:** Tệp xuất lbf·s thay N·s → tháng 4/1999 thấy bất thường → email không thành xử lý ISA đầy đủ → mất tàu 23/9 → xác định nguyên nhân 29/9. Nguồn: NASA Phase I, tr. 13–14, 16, 18, 22.

**Một owner đề xuất:** Giám đốc dự án vận hành sứ mệnh. **Kiểu 2:** Chính sách không ai thực thi.

| Kiểm soát | Ngưỡng chính | Người ký | Bằng chứng |
|---|---|---|---|
| Cổng đơn vị | 0 trường sai/thiếu; ca thử đầu-cuối đạt | Giám đốc dự án vận hành sứ mệnh | SIS, hash, kết quả test, chữ ký |
| ISA bắt buộc | ISA trong 5 phút; 0 hồ sơ nghiêm trọng chưa đóng trước dùng lại | Giám đốc dự án vận hành sứ mệnh | ISA, mốc thời gian, kiểm chứng đóng |
| Kiểm chéo độc lập | Sai lệch ≤5% khi đủ độ quan sát; thiếu dữ liệu không tự đạt | Giám đốc dự án vận hành sứ mệnh | Hai nguồn, mô hình, sai lệch, quyết định |

**Đề cử:** Thẻ 1 chặn trực tiếp sai đơn vị với chi phí giả định 10.300 USD/nhiệm vụ. Với p = 1%, L = 100 triệu USD, hiệu lực 80%, lợi ích tránh mất kỳ vọng = 800.000 USD. Đây là kịch bản của nhóm, không phải chi phí/hiệu lực NASA đã xác nhận.

## Bản nói dự kiến

**0:00–0:25.** Nhóm EA1130 có một thành viên. Em phân tích Mars Climate Orbiter: dữ liệu mặt đất xuất đơn vị lbf·s trong khi đặc tả yêu cầu N·s. Thuật toán đánh giá thấp xung lực khoảng 4,45 lần. NASA ghi nguyên nhân ở trang 16 của báo cáo Phase I.

**0:25–0:50.** Điểm governance nằm ở chỗ đã thấy bất thường từ tháng 4/1999 nhưng trao đổi email không đi vào quy trình ISA đầy đủ. Trang 18 và 22 cho bằng chứng này. Nhìn thấy bất thường khác với xác định nguyên nhân: nguyên nhân đơn vị chỉ được xác định ngày 29/9, sau khi mất tàu sáu ngày.

**0:50–1:15.** Em đề xuất Giám đốc dự án vận hành sứ mệnh là owner ký điều kiện sử dụng dữ liệu. Ba lớp kiểm soát là cổng đơn vị có ca thử trị số độc lập, hồ sơ ISA bắt buộc gắn khóa dữ liệu, và đối chiếu vật lý bằng chuỗi tính thứ hai. Mỗi lớp có ngưỡng, người ký, tự động và log.

**1:15–1:45.** Thẻ 1 được đề cử vì chặn trực tiếp lỗi này trước nạp. Chi phí giả định là 10.300 USD một nhiệm vụ, thấp hơn mức giảm tổn thất kỳ vọng 800.000 USD khi giả định rủi ro một phần trăm và hiệu lực tám mươi phần trăm. Em đã kiểm tra độ nhạy: nếu rủi ro chỉ còn 0,01% thì lợi ích thấp hơn chi phí.

**1:45–2:00.** Bài học của nhóm là quy tắc trên giấy cần thành điều kiện được kiểm tra và một quyết định có người ký. Trong CaseCo, CFO giữ định nghĩa doanh thu, trưởng khối Vận hành giữ dữ liệu chuyến đi, còn DE thực hiện kỹ thuật.

## Câu hỏi chuẩn bị bảo vệ

- **Vì sao không chọn Thẻ 2 rẻ hơn?** Rẻ hơn nhưng không tự phát hiện đơn vị sai nếu không có test hoặc consumer báo; Thẻ 1 trực tiếp phát hiện bằng ca thử chuẩn.
- **Ngưỡng 5% từ đâu?** Là đề xuất phải thẩm định theo nhiễu/độ quan sát; không gán cho NASA.
- **Các khoản tiền có thật không?** Loại thiệt hại có cơ sở trong mô tả nhiệm vụ và điều tra; mức tiền, đơn giá, xác suất và hiệu lực là kịch bản nhóm ghi rõ.
- **Một người có phản biện độc lập không?** Không; nhóm tách lượt soạn/duyệt và dùng nguồn gốc, nhưng không tuyên bố tạo được độc lập bằng kiêm nhiệm.
