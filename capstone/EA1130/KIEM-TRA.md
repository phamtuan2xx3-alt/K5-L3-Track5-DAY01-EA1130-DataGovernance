# Danh mục bài nộp và kiểm tra · EA1130

Nhóm một thành viên: **PHẠM QUANG TUẤN — 2A202603824**. Ngày đối chiếu: **30/11/2026**, múi giờ Asia/Bangkok.

## Các sản phẩm

| Yêu cầu | Sản phẩm | Phạm vi |
|---|---|---|
| Thông tin thành viên và INDIVIDUAL | [TEAM.md](../../TEAM.md) | Đúng một thành viên, kiêm năm vai, có phần đóng góp và bài học. |
| Lab Phần A + Phần B | [REPORT.md](REPORT.md) | Ca MCO tự chọn, timeline, bảy câu, ba thẻ, ba loại chi phí, so sánh rủi ro và đề xuất. |
| Capstone Bước 1–2 | [cam-ket-nhom.md](cam-ket-nhom.md) | Năm vai, mục tiêu, cách chốt, lịch tuần và nơi lưu/người giữ. |
| Capstone Bước 3 | [ban-do-vai-tro.md](ban-do-vai-tro.md) | Hai bảng CaseCo, vai quản trị và pháp lý, chất lượng, sửa/ký, câu hỏi mở. |
| Ba vòng học | [bai-tap-vong-1-2-3.md](bai-tap-vong-1-2-3.md) | Năm thẻ G/M, RACI, ba ca; dẫn nguồn và không thêm mốc chưa biết. |
| Phiếu cá nhân | [phieu-ra-lop.md](phieu-ra-lop.md) | Quyết định chốt danh sách đủ điều kiện dự thi và chức danh nghiệp vụ đề xuất; hiện là tình huống minh họa, chưa xác nhận trải nghiệm thực tế. |
| Trình bày hai phút/A1 | [trinh-bay-2-phut.md](trinh-bay-2-phut.md) | Nội dung để đưa lên giấy A1, bản nói và câu hỏi bảo vệ; chưa phải ghi nhận đã trình bày. |

## Đối chiếu bảy tiêu chí rubric

Đây là vị trí bằng chứng để giảng viên đọc, **không tự chấm điểm**. Điểm thật thuộc giảng viên; không cộng hai lần cùng bằng chứng cho nhiều tiêu chí.

| Tiêu chí trong Rubric.md | Nơi kiểm tra trong REPORT.md |
|---|---|
| Quyết định bị thiếu (20) | Phần A câu 4: điều kiện cho tiếp tục dùng dữ liệu, cách ly, ISA và người ký; [N1] tr. 22–23. |
| Bằng chứng (15) | Timeline và Phần A: nguồn có ngày, trang báo cáo gốc hoặc dòng tệp; tách thấy bất thường/thấy nguyên nhân. |
| Vai trò (15) | Phần A câu 5 và bảng phân vai: một owner bằng chức danh, lý do dựa trách nhiệm vận hành [N1] tr. 9–10, 21. |
| Kiểu hỏng (10) | Câu 6: kiểu 2 đúng tên bài học, chỉ số đo được; [N1] tr. 24–25. |
| Chi phí (10) | Bảng ba loại: khoảng, công thức, nguồn xác nhận tác động và giả định mức tiền. |
| Thẻ kiểm soát (20) | Ba thẻ đủ ngưỡng, một signer, tự động và bằng chứng; là thiết kế, chưa triển khai thật. |
| Đáng làm không (10) | Chi phí thiết lập/lượt/xử lý, cùng kỳ một nhiệm vụ, p × L × e, hòa vốn, độ nhạy và không cộng trùng lợi ích. |

## Môi trường và lệnh kiểm tra

Máy Windows có launcher `py`, không có lệnh `python` trên PATH khi bắt đầu. Đã tạo `.venv` bằng Python 3.12.10 và cài `requirements.txt` trong đó; không sửa dependency hoặc mã nguồn đề bài.

Chạy từ gốc repo trong PowerShell:

```powershell
$env:PYTHONUTF8='1'
.\.venv\Scripts\python.exe scripts/prepare_data.py
.\.venv\Scripts\python.exe check_setup.py
.\.venv\Scripts\python.exe -c "import labkit as L; assert L.check_manifest(); assert L.check_submission('capstone/EA1130')"
git diff --check
git diff --exit-code -- data labkit
```

- `prepare_data.py`: đã chạy, **exit 0**, 13 tệp CSV khớp manifest, 13 view nạp được; `revenue_txn` có 40.440 dòng.
- `check_setup.py`: đã chạy, **exit 0**, Python và bốn thư viện đạt, manifest khớp, truy vấn thử thành công, in “Sẵn sàng”.
- `L.check_manifest()` và `L.check_submission('capstone/EA1130')`: đã chạy bằng lệnh có `assert`, **exit 0**, 13 tệp khớp và đủ ba tệp nộp; công cụ in “Sẵn sàng nộp”.
- `git diff --check` và `git diff --exit-code -- data labkit`: đã chạy **exit 0**; không sửa dữ liệu, manifest hoặc mã labkit.
- Rà cấu trúc bổ sung bằng Python trên bộ tệp hiện tại: **exit 0 / PASS**, 8 tệp Markdown, 31 liên kết nội bộ tồn tại, số cột bảng nhất quán, ba thẻ đủ bảy hàng yêu cầu, đúng một dòng thành viên; tính lại khoảng ngày, chi phí từng thẻ và tổng 38.900 USD.

## Kết quả nghiệm thu nội dung

Đã rà soát báo cáo, ba thẻ, chi phí, bản đồ vai trò và bài ba vòng theo yêu cầu lab. Đã sửa một dẫn nguồn Phase II sang **trang in 37** sau đối chiếu PDF NASA; không dùng số trong mục lục khi mục lục lệch trang thực tế.

**Phần cần bổ sung:** Phiếu ra lớp còn thiếu xác nhận tình huống thực tế; hiện giữ bản minh họa và ghi rõ giới hạn. Kết quả kiểm hình thức không thay thế việc đánh giá nội dung phiếu cá nhân.

`L.check_submission` chỉ kiểm ba tệp bắt buộc tồn tại và không còn ký tự chỗ trống trong báo cáo; không tự xác nhận lập luận đúng hoặc đủ điểm. Lab notebook CaseCo là phần mở rộng không tính điểm theo Rubric.md, nên không điền thay `starter.ipynb` vào bài bắt buộc.

## Giới hạn và việc thuộc buổi học

- Chưa có thông tin giảng viên phân ca: MCO được ghi là ca **tự chọn**.
- Phiếu ra lớp dùng ví dụ giả định, cần trải nghiệm thật của thành viên nếu giảng viên yêu cầu. Không bịa rằng trường đã xảy ra sự cố này.
- Đã chuẩn bị bản nói/nội dung A1; không tuyên bố đã trình bày, phản biện hoặc được chấm.
- Tham chiếu Google Docs về quy ước repo từ README không truy cập được qua công cụ; tên repo được đối chiếu theo quy tắc được ghi trực tiếp trong README.
- Các sản phẩm được quản lý trong repo nhóm; việc nộp lên hệ thống lớp thực hiện theo hướng dẫn giảng viên.
