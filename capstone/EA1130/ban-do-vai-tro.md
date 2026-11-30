# Bản đồ vai trò · Hai bảng của CaseCo

- **Nhóm:** EA1130 · PHẠM QUANG TUẤN — 2A202603824.
- **Nguồn tình huống:** [Hồ sơ CaseCo, bảng dữ liệu và các bên](../../docs/handouts/01-ho-so-caseco.md).
- **Mẫu:** [handout 06, Bước 3](../../docs/handouts/06-capstone-lam-quen-caseco.md).

CaseCo là doanh nghiệp giả lập. Các chức danh và ngưỡng dưới đây là **đề xuất phân quyền của nhóm**, không phải owner đã được hồ sơ xác nhận. Hai bảng cần làm là doanh thu theo kênh và chuyến đi; không thay bằng bảng giá cước.

## Bản đồ hai bảng

| Nội dung | Bảng doanh thu theo kênh | Bảng dữ liệu chuyến đi |
|---|---|---|
| **Owner (một chức danh)** | **Giám đốc Tài chính (CFO)**: chốt định nghĩa doanh thu và chất lượng đủ để ra quyết định tài chính, chịu trách nhiệm khi số liệu làm lệch phân bổ ngân sách. | **Trưởng khối Vận hành**: chịu trách nhiệm mục tiêu vận hành chuyến đi và điều kiện dữ liệu đủ dùng; phê chuẩn mục đích và quyền truy cập trong phạm vi được CaseCo ủy quyền. |
| **Steward** | **Trưởng nhóm Phân tích kinh doanh**: giữ từ điển chỉ số, nguồn, cách tổng hợp, đối soát và xử lý câu hỏi về định nghĩa. | **Chuyên viên quản trị dữ liệu chuyến đi** (vị trí đề xuất thuộc Vận hành): giữ định nghĩa trường, chất lượng, vòng đời và sổ yêu cầu truy cập. |
| **Custodian** | **Trưởng nhóm Data Engineering**: vận hành nạp, tổng hợp, quyền kỹ thuật, sao lưu, log và chạy lại sau phê duyệt. | **Trưởng nhóm Data Engineering**: lưu kho, phân quyền, mã hóa, sao lưu và thực thi xóa/khử nhận dạng theo chính sách; lỗi từ ứng dụng được chuyển người vận hành nguồn sửa. |
| **Consumer** | **Giám đốc Marketing** là đầu mối tiêu dùng; **Tổng giám đốc** đọc để quyết ngân sách. Consumer dùng đúng phiên bản, báo số bất thường, không tự đổi định nghĩa. | **Trưởng bộ phận điều phối chuyến đi** dùng cho vận hành; **Trưởng nhóm Phân tích kinh doanh** dùng tập dữ liệu đã được giới hạn để phân tích. Đối tác bảo hiểm đang xin dữ liệu, chưa mặc nhiên có quyền dùng. |
| **Thuật ngữ Luật Dữ liệu 60/2024 tương ứng** | Theo giả định CaseCo tạo lập và có quyền hợp pháp đối với bảng: **CaseCo là chủ sở hữu dữ liệu** (Điều 3 khoản 14). Chủ quản theo khoản 13 là bên xây dựng/quản lý/vận hành theo yêu cầu chủ sở hữu; chức năng vận hành nội bộ hỗ trợ thực hiện nhưng không tự tạo một pháp nhân mới. Owner CFO là người được giao quyền trong CaseCo, không đồng nhất với chủ sở hữu pháp lý là công ty. | Tương tự, **CaseCo thực hiện quyền của chủ sở hữu trong phạm vi hợp pháp**; bên vận hành theo yêu cầu có chức năng chủ quản. Không kết luận công ty có quyền tuyệt đối đối với mọi thông tin hành khách; chủ thể được dữ liệu phản ánh vẫn là hành khách, quyền cá nhân được xét riêng. |
| **Vai trò Luật 91/2025 nếu là dữ liệu cá nhân** | Bảng tổng hợp chỉ ngày/kênh/doanh thu, đã không thể xác định hoặc giúp xác định cá nhân, thì không là dữ liệu cá nhân theo Điều 2 khoản 1. Nếu còn ID, nhóm quá nhỏ hoặc liên kết giúp nhận diện, vẫn phải áp dụng luật; theo giả định CaseCo quyết mục đích/phương tiện và trực tiếp xử lý, CaseCo là **bên kiểm soát và xử lý dữ liệu cá nhân** (khoản 9). | Có tên, điện thoại, điểm đón/trả nên giúp nhận diện hành khách: là dữ liệu cá nhân. Với cùng giả định, **CaseCo là bên kiểm soát và xử lý** (Điều 2 khoản 9). Nhà cung cấp độc lập xử lý theo yêu cầu qua hợp đồng có thể là **bên xử lý** (khoản 8). Không ghi nhóm Data Engineering nội bộ là bên xử lý độc lập chỉ vì vận hành kỹ thuật. |
| **Dữ liệu này của ai?** | CaseCo tạo số liệu nghiệp vụ và tổ chức quản trị; CFO nhận trách nhiệm quyết định nội bộ. Nếu nguồn còn phản ánh cá nhân, quyền của chủ thể không mất đi vì đã có owner. | Phản ánh **hành khách — chủ thể dữ liệu cá nhân**; CaseCo tạo/lưu bản ghi và chịu trách nhiệm xử lý hợp pháp. Hành khách không vì vậy trở thành owner/steward/custodian/consumer của kho dữ liệu. |
| **Ai được dùng, mục đích gì?** | Ban điều hành và Marketing được xem tổng hợp đã kiểm chứng để theo dõi doanh thu/phân bổ ngân sách. Phân tích kinh doanh có quyền làm chỉ số; DE có quyền vận hành theo nhiệm vụ. Xuất ra ngoài cần quyết định riêng, không dùng quyền kỹ thuật làm quyền chia sẻ. | Vận hành dùng phục vụ chuyến đi, giải quyết yêu cầu; Phân tích kinh doanh chỉ dùng trường cần thiết theo mục đích đã được phê duyệt. Bảo hiểm chưa được cấp quyền: phải xác định vai trò, cơ sở xử lý/chia sẻ và phạm vi, ưu tiên dữ liệu thực sự khử nhận dạng. Nếu dựa vào đồng ý, phải đáp ứng Điều 9; cung cấp cho bên khác xét Điều 15, gồm trường hợp pháp luật quy định khác. |
| **Thế nào là đúng?** | **Ngưỡng đề xuất:** 100% số tiền có đơn vị VND và phiên bản định nghĩa; không trùng khóa ngày/kênh/chiều phân tích; đối soát nguồn hoặc GL trên cùng kỳ, phạm vi và quy tắc ghi nhận, lệch ≤0,5%; có thời điểm cập nhật. Lệch >0,5% hoặc thiếu đối soát thì không công bố là bản đủ tin cậy để đổi ngân sách. CFO ký các ngưỡng. | **Ngưỡng đề xuất:** ID chuyến duy nhất 100%; trường thiết yếu theo mục đích đầy đủ 100%; thời gian kết thúc ≥ bắt đầu; đơn vị giá cước đúng; mỗi truy cập có tài khoản, mục đích, log; quyền truy cập hết hạn được thu hồi. Không bắt buộc thu thêm dữ liệu cá nhân chỉ để tăng tỷ lệ đầy đủ. Trưởng khối Vận hành ký quy tắc chất lượng; cơ sở pháp lý vẫn phải được rà riêng. |
| **Hỏng ai sửa, ai ký?** | Steward xác định khác biệt nghiệp vụ; custodian sửa pipeline/chạy lại; **CFO** ký định nghĩa và cho công bố lại. Consumer nhận thông báo dữ liệu bị thu hồi hoặc sửa, rà lại quyết định ngân sách đã dùng bản cũ. | Steward phân loại lỗi; custodian sửa trong kho hoặc chuyển **Trưởng nhóm ứng dụng đặt xe** sửa nguồn; **Trưởng khối Vận hành** ký chấp nhận lại. Sự cố dữ liệu cá nhân chuyển đầu mối quyền riêng tư đánh giá trách nhiệm pháp lý của CaseCo; chữ ký owner không thay nghĩa vụ pháp luật. |
| **Câu chưa trả lời được** | Doanh thu là gross hay net, đã trừ hoàn/khuyến mại/thuế chưa, cut-off và nguồn đối soát chuẩn nào? CFO có được ủy quyền chính thức chưa? Ngưỡng 0,5% có hợp lý theo trọng yếu tài chính không? | Thời hạn lưu từng trường là bao lâu và theo căn cứ nào? Phạm vi đồng ý hiện có bao gồm nghiên cứu giá/bảo hiểm không? Đối tác là bên xử lý hay tự quyết mục đích? Ai được ủy quyền phê duyệt việc cung cấp, và có hồ sơ đánh giá tác động phù hợp chưa? |

## Ranh giới pháp lý và quản trị

Theo handout 08, Điều 3 khoản 12–14 và Điều 15 Luật 60/2024 phân biệt chủ thể, chủ quản, chủ sở hữu và quản trị/quản lý. Steward không có thuật ngữ tương ứng trực tiếp; custodian chỉ gần một phần phạm vi chủ quản. Theo handout 09, Điều 2 khoản 5, 7–9 Luật 91/2025 phân biệt chủ thể và các bên quyết định/xử lý dữ liệu cá nhân. **Owner là một chức danh nội bộ; các vai pháp lý phải xác định theo hoạt động thực tế, không ghép máy móc từng chức danh thành một bên pháp lý.**

Điểm đón/trả giúp nhận diện hành khách; nếu được xác định qua công nghệ định vị thì còn cần xét Điều 31 về dữ liệu vị trí. Che tên hoặc thay ID không tự chứng minh đã khử nhận dạng. Nhóm chưa có hợp đồng, quy trình đồng ý hoặc kiến trúc thực của CaseCo nên giữ các câu hỏi này ở trạng thái mở.

Nguồn đối chiếu học tập:

- [Handout 08 — Luật Dữ liệu](../../docs/handouts/08-trich-luat-du-lieu-60-2024.md); [toàn văn Chính phủ](https://datafiles.chinhphu.vn/cpp/files/vbpq/2025/01/luat60.pdf), Điều 3 và Điều 15.
- [Handout 09 — Luật BVDLCN](../../docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md); [toàn văn Công báo](https://congbaocdn.chinhphu.vn/CongBaoCP/VanBan/2025/6/45578/57730-1-2025971-97291-2025-qh15.pdf), Điều 2, 9, 15, 21, 31. Đọc đối chiếu ngày 30/11/2026; đây là ánh xạ trong bài học, không phải kết luận tuân thủ đầy đủ.

## Tự kiểm theo handout 06

- [x] Hai ô owner là một chức danh nghiệp vụ, không là tên phòng ban.
- [x] Data Engineering là custodian, không là owner của hai bảng.
- [x] Bảng chuyến đi có vai pháp lý theo Luật 91/2025.
- [x] Hành khách là chủ thể, không bị gán làm vai quản trị nội bộ.
- [x] Dòng cuối có câu hỏi chưa trả lời được cho cả hai bảng.
