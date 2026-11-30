# Bài tập Vòng 1–2–3 · EA1130

Thành viên duy nhất: PHẠM QUANG TUẤN — 2A202603824. Các lựa chọn bên dưới là lập luận của nhóm, dựa vào hồ sơ được phát.

## Vòng 1 · Ai quyết định?

Nguồn: [handout 02](../../docs/handouts/02-vong-1-ai-quyet-dinh.md) và [Hồ sơ CaseCo](../../docs/handouts/01-ho-so-caseco.md). **Governance (G)** đặt chính sách, mục đích, tiêu chuẩn, quyền và mức rủi ro được chấp nhận; **management (M)** thực hiện những điều đã được phê duyệt. Một thẻ có thể chứa cả hai; bảng chỉ rõ quyết định và phần thi hành.

| # | Việc trong thẻ | Quyết định bên trong | G hay M | Ai nên quyết, vì sao |
|---|---|---|---|---|
| 1 | DE muốn đổi tên cột bảng giá cước | Đây chỉ là đổi tên vật lý theo chuẩn đã duyệt, hay đổi hợp đồng/ý nghĩa dữ liệu mà ứng dụng đọc? | **M** nếu chỉ thi hành chuẩn, giữ ngữ nghĩa và tương thích; **G** nếu đổi hợp đồng hoặc chưa có chuẩn được duyệt. | **Trưởng nhóm Data Engineering** thực hiện đổi tên vật lý trong phạm vi được ủy quyền. Nếu thay nghĩa/hợp đồng, **Trưởng khối Vận hành**, owner bảng giá, ký thay đổi; **Trưởng nhóm Định giá** giữ định nghĩa và **Trưởng nhóm ứng dụng đặt xe** được hỏi về tác động. Thẻ chưa đủ dữ kiện để mặc định chỉ là đổi kỹ thuật. |
| 2 | Bảo hiểm xin dữ liệu chuyến đi | Có được cung cấp cho mục đích thiết kế bảo hiểm, với trường nào, cơ sở nào, hạn dùng nào? | **G**; trích xuất theo phạm vi được duyệt là M. | **Trưởng khối Vận hành**, owner đề xuất, chốt nghiệp vụ trong phạm vi CaseCo ủy quyền, sau rà soát quyền riêng tư/pháp lý. Yêu cầu từ đối tác không tự tạo quyền chia sẻ; không để DE tự duyệt chỉ vì có quyền xuất dữ liệu. |
| 3 | DE tự chọn xóa log hơn hai năm | Ai phê chuẩn thời hạn lưu và điều kiện xóa, gồm nghĩa vụ giữ lại khi có điều tra? | **G** ở việc tự đặt mốc hai năm; chạy job xóa đúng chính sách là M. | **Trưởng khối Vận hành**, giả định là owner của log ứng dụng phục vụ vận hành, phê chuẩn chính sách sau tham vấn pháp chế/quyền riêng tư và nhu cầu kiểm toán. Hồ sơ chưa định danh owner log nên phải xác nhận giả định trước thi hành; DE không tự đặt hạn vì lý do dung lượng. |
| 4 | Huấn luyện lại mô hình gợi ý giá bằng sáu tháng dữ liệu | Có cho dùng tập chuyến đi cho mục đích huấn luyện, với trường nào và tiêu chí nghiệm thu nào? | **G** về mục đích/tập dữ liệu/tiêu chí; chạy huấn luyện theo quy tắc là M. | **Trưởng khối Vận hành** ký mục đích và tiêu chí nghiệp vụ vì sở hữu quyết định giá/vận hành; **Trưởng nhóm Định giá** thực hiện và cung cấp kiểm chứng. “Sáu tháng gần nhất” không tự chứng minh phù hợp mục đích, chất lượng hay quyền xử lý. |
| 5 | Công bố dashboard doanh thu bản mới | Bản định nghĩa và đối soát nào đủ tin cậy để ban điều hành dùng ra quyết định? | **G** ở nghiệm thu ý nghĩa/mức chất lượng; dựng và phát hành bản đã duyệt là M. | **Giám đốc Tài chính (CFO)**, owner đề xuất, ký định nghĩa và điều kiện công bố; **Trưởng nhóm Phân tích kinh doanh** chuẩn bị đối soát, **Trưởng nhóm DE** vận hành. Không tự công bố chỉ vì dashboard tải thành công. |

Ánh xạ dữ liệu cá nhân theo handout 09: tổ chức CaseCo là bên quyết định/xử lý tùy thực tế; owner nội bộ không thay thế căn cứ pháp lý. Xem [bản đồ vai trò](ban-do-vai-tro.md) và các điều luật được dẫn tại đó.

## Vòng 2 · Một dòng RACI

Quyết định: **“Đổi công thức tính giá cước.”** Nguồn: [handout 03](../../docs/handouts/03-vong-2-mau-raci.md); Hồ sơ CaseCo ghi nhóm Định giá soạn, trưởng khối Vận hành phê duyệt.

| Bên | Một chữ | Vì sao |
|---|---|---|
| Nhóm Định giá | **R** | Soạn công thức, kiểm thử tác động và trình hồ sơ thay đổi. |
| Trưởng khối Vận hành | **A** | Là chức danh duy nhất phê duyệt công thức và chịu trách nhiệm về kết quả nghiệp vụ. |
| Data Engineering | **C** | Được hỏi trước về cách nạp, tương thích, đơn vị và khả năng thực thi; không tự quyết công thức. |
| Đội ứng dụng đặt xe | **I** | Được thông báo công thức/phiên bản và thời điểm hiệu lực để dùng khi báo giá. |

Đây là RACI của **quyết định công thức** với đúng một A và mỗi bên một chữ theo đề. Nếu thay đổi còn ảnh hưởng API hoặc hành vi báo giá, cần thêm dòng RACI cho triển khai: khi đó đội ứng dụng phải được hỏi trước khi phát hành, không chỉ nhận thông báo. Một bảng RACI không thay toàn bộ kế hoạch thay đổi.

**Xong sớm:** A cho “đổi cách tính doanh thu của một kênh” là **Giám đốc Tài chính (CFO)**, owner đề xuất: cách ghi nhận ảnh hưởng số báo cáo và quyết định tài chính; Phân tích kinh doanh soạn định nghĩa và đối soát, DE thực thi. Hồ sơ cố ý chưa chỉ định owner doanh thu nên đây là đề xuất có lý do.

## Vòng 3 · Ca nào thiếu gì?

Nguồn: [handout 04, ba thẻ ca](../../docs/handouts/04-vong-3-the-ca.md); chi tiết ca MCO được đối chiếu thêm báo cáo NASA trong [REPORT.md](REPORT.md). Với hai ca còn lại, nhận định chỉ dựa vào chi tiết đã cho trong thẻ, không tự thêm ngày phát hiện hoặc người ký chưa có bằng chứng.

| Ca | Thiếu gì (nhận định của nhóm) | Chuỗi đứt ở đâu | Bằng chứng trong thẻ |
|---|---|---|---|
| Mars Climate Orbiter | **Một bước kiểm tra/đóng bất thường bắt buộc**: kiểm giao diện đúng đơn vị và chuyển quan ngại thành ISA có quyết định. | **Có người thấy → quyết định chính thức**: có dấu hiệu và email nhưng chưa xử lý chính thức đủ để khép kín vấn đề. | Đặc tả N·s, phần mềm xuất lbf·s; thấy sai lệch từ 4/1999, trao đổi email nhưng không vào quy trình bất thường; mất tàu 23/9/1999. |
| London Whale | **Một bước kiểm tra điều kiện phê duyệt trước đưa vào dùng**; quy tắc đã có nhưng không được buộc thực thi. | **Quyết định có điều kiện → thi hành đúng điều kiện**. Chuỗi ba bước đơn giản chưa mô tả hết: có phê duyệt, nhưng mô hình chạy khi cơ sở dữ liệu tự động chưa xong. Thẻ không nêu thời điểm ai thấy lỗi công thức nên không tự điền mốc đó. | Mô hình được phê duyệt kèm điều kiện nạp tự động; chạy khi chưa đáp ứng, nhập tay vào bảng tính có lỗi làm rủi ro hiện thấp hơn thực tế. |
| Robodebt | **Một quy tắc nghiệp vụ đúng luật tại cổng tính nợ** và điều kiện không ra quyết định tự động khi thiếu thu nhập thực từng kỳ. | **Lỗi tồn tại → quyết định dừng/sửa hợp lệ** không được khép kín trong nhiều năm. Thẻ không nêu ai thấy vào ngày nào; chưa đủ để xác định chính xác điểm “có người thấy”. | Tính bình quân thu nhập năm thay vì thu nhập thực từng kỳ; chạy 2015–2019; hoàn 746 triệu AUD, tổng nợ xóa/giảm 1,751 tỷ AUD đã gồm khoản hoàn. Không cộng hai số thành tổng mới. |

## Năm kiểu hỏng để đối chiếu

Tên đúng theo `const KIEU` trong [lab HTML](../../docs/lab/lab-ngay-1.html):

1. **Mua công cụ trước khi có vai trò:** có hệ thống nhưng chưa ai được giao quyền quyết định.
2. **Chính sách không ai thực thi:** có quy tắc nhưng thiếu cổng buộc tuân thủ và người ký.
3. **Steward kiêm nhiệm:** có tên vai nhưng không có thời gian thật cho công việc.
4. **Không đo được:** thiếu bằng chứng về kết quả nên khó chứng minh giá trị.
5. **Chỉ biết nói không:** đường chính thức quá chậm nên phát sinh đường vòng.

Không suy rằng nhóm một người mặc nhiên thất bại theo kiểu 3: cần xem có phân thời gian và kiểm chứng thật hay không; vì vậy cam kết nhóm có lịch dành riêng cho steward và ghi rõ thiếu phản biện độc lập.
