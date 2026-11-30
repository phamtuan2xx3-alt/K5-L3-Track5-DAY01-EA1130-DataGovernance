# Báo cáo nhóm · Mổ xẻ một sự cố

- **Nhóm:** EA1130 · K5-L3 · Track 5 · Day 01.
- **Thành viên duy nhất:** PHẠM QUANG TUẤN — 2A202603824.
- **Ca phân tích:** Mars Climate Orbiter (NASA, 1999); tự chọn vì repo chưa ghi ca được giao.
- **Ngày lập bài:** 30/11/2026.
- **Phạm vi:** Phân tích không đổ lỗi. Phân biệt sự kiện có nguồn, suy luận của nhóm và giả định thiết kế; kiểm soát dưới đây chưa được NASA phê chuẩn hoặc triển khai.

## Tóm tắt cho lãnh đạo (tối đa 3 câu)

Mars Climate Orbiter bị mất ngày 23/9/1999 sau khi dữ liệu xung lực sai đơn vị đi vào tính quỹ đạo; nhóm xác định quyết định governance còn thiếu là bắt buộc đưa bất thường vào hồ sơ ISA và chỉ tiếp tục dùng dữ liệu sau khi có chấp thuận dựa trên kiểm chứng [N1, tr. 16, 22].
Bất thường được thấy từ tháng 4/1999, trước khi mất tàu khoảng 146–175 ngày; nguyên nhân sai đơn vị được xác định ngày 29/9/1999, còn tổng chi phí 100,72–154,2 triệu USD dưới đây là kịch bản giả định của nhóm [N1, tr. 13–14, 18].
Đề nghị Giám đốc dự án vận hành sứ mệnh phê duyệt cổng kiểm tra đơn vị và quy tắc xử lý ISA trong 10 ngày làm việc từ khi thông qua đề xuất, trước lần sử dụng dữ liệu dẫn đường tiếp theo.

## Quy ước nguồn

- **[N1]** NASA, *Mars Climate Orbiter Mishap Investigation Board Phase I Report*, 10/11/1999, [bản gốc](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf). Số trang là **số in trên trang**; ví dụ [tr. 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22).
- **[N2]** NASA/JPL, [*Mars Climate Orbiter Team Finds Likely Cause of Loss*](https://www.jpl.nasa.gov/news/mars-climate-orbiter-team-finds-likely-cause-of-loss/), 30/9/1999, các đoạn mô tả phát hiện sơ bộ và hai nhóm dùng khác hệ đơn vị.
- **[H1]** [Hồ sơ ca](../../docs/ho-so-ca/mars-climate-orbiter.md), dòng 3, 5, 7: sự kiện, ngày báo cáo, nguồn NASA.
- **[H2]** [Lab dạng web](../../docs/lab/lab-ngay-1.html), mục `const KIEU`: tên năm kiểu hỏng của bài học.

Đối chiếu nguồn ngày 30/11/2026. **Quyết định cần giao, chức danh owner đề xuất, ngưỡng và mức tiền giả định** là lập luận của nhóm, không trình bày thành kết luận nguyên văn của ban điều tra.

## Dòng thời gian

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh/vai trò) | Nguồn |
|---|---|---|---|
| Trước khi dùng tệp AMD trong hành trình; không rõ ngày đưa lỗi vào mã | `SM_FORCES` xuất lbf·s thay vì N·s theo SIS. Không suy ra được ngày commit lỗi. | Kỹ sư phần mềm mặt đất của nhà thầu tạo dữ liệu; kỹ sư dẫn đường dùng dữ liệu. | [N1], tr. 16–17. |
| 11/12/1998 | Phóng tàu; đây là mốc hành trình, không phải ngày đã chứng minh tệp AMD sai được dùng tính quỹ đạo. | Nhân sự vận hành sứ mệnh. | [N1], tr. 9, 13. |
| Tháng 4/1999 | Sau khoảng bốn tháng sửa định dạng/quaternion, bắt đầu dùng tệp có định dạng đúng; trong vòng một tuần thấy nội dung đánh giá thấp tác động của các lần xả mômen động lượng (AMD). | Kỹ sư dẫn đường vận hành. | [N1], tr. 17–18. |
| Xuân–hè 1999 | Nhận thấy khác biệt giữa các nghiệm dẫn đường; báo cáo không chính thức, dùng email thay vì quy trình ISA. | Kỹ sư dẫn đường vận hành; nhân sự vận hành tàu. | [N1], tr. 13, 22. |
| 15/9/1999 | Thực hiện TCM-4; tuần tiếp theo độ cao cận điểm tính toán giảm về 150–170 km. | Kỹ sư dẫn đường vận hành. | [N1], tr. 13. |
| 23/9/1999 | Mất tín hiệu khi vào quỹ đạo sao Hỏa. Tái dựng sau sự cố cho cận điểm khoảng 57 km, dưới mức 80 km được coi là sống sót. | Kíp điều khiển bay phát hiện mất liên lạc; kỹ sư dẫn đường tái dựng về sau. | [N1], tr. 13–14. |
| 27–29/9/1999 | Hai bên đối chiếu mô hình; ngày 29/9 xác định số liệu bị đánh giá thấp theo hệ số 4,45 vì khác đơn vị. | Kỹ sư dẫn đường vận hành và kỹ sư tàu. | [N1], tr. 14. |
| 30/9/1999 | Công bố nguyên nhân sơ bộ và các nhóm rà soát. | Lãnh đạo chương trình và cơ quan quản lý sứ mệnh. | [N2], ngày công bố và các đoạn 1–6. |
| 10/11/1999 | Báo cáo Phase I đưa ra khuyến nghị cho Mars Polar Lander; không phải đã khôi phục được MCO. | Chủ tịch ban điều tra sự cố. | [N1], bìa, tr. 6, 16, 23–25; [H1], dòng 5. |

**Khoảng trễ:** Từ phóng 11/12/1998 đến một ngày trong tháng 4/1999 là khoảng 111–140 ngày; đây không phải thời gian từ lúc lỗi được đưa vào mã vì ngày đó chưa rõ. Từ tháng 4 đến mất tàu 23/9 là **146–175 ngày**, dùng hai đầu 30/4 và 1/4. Từ mất tàu đến xác định sai đơn vị 29/9 là **6 ngày**. Không nhầm “thấy bất thường” với “biết nguyên nhân”; chuỗi đứt ở **có người thấy → quyết định chính thức được ra**.

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, trang/dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | MCO bị mất ngày 23/9/1999 sau khi xung lực sai đơn vị làm sai ước lượng quỹ đạo, trong khi bất thường chưa được khép kín qua một quyết định chính thức. | [H1], dòng 3; [N1], tr. 13–14, 22. |
| 2 | Lỗi gì tồn tại? | SIS yêu cầu N·s nhưng `SM_FORCES` xuất lbf·s trong AMD; thuật toán dẫn đường đọc số như N·s nên đánh giá thấp tác động khoảng 4,45 lần. Đây là phần mềm/dữ liệu mặt đất; không khẳng định phần mềm trên tàu dùng sai đơn vị. | [N1], tr. 16–17, mục MCO Root Cause. |
| 3 | Ai đã thấy, khi nào? | Kỹ sư dẫn đường vận hành thấy dấu hiệu mô hình AMD sai từ tháng 4/1999, trong tuần đầu dùng tệp đã sửa định dạng; lúc đó chưa biết đúng nguyên nhân đơn vị. Nguyên nhân được hai nhóm xác định ngày 29/9. | [N1], tr. 18 và tr. 14. |
| 4 | Quyết định nào đã không được ra? | **Diễn đạt đề xuất:** Có cho phép tiếp tục dùng bộ dữ liệu có bất thường hay phải cách ly, mở ISA và kiểm chứng trước khi dùng? Phải có người được giao quyền ký điều kiện dùng lại và hạn đóng ISA; email trao đổi không thay thế quyết định này. | [N1], tr. 22: dùng email thay ISA; tr. 23: yêu cầu đưa quan ngại đến lúc được đóng chính thức. Đây là suy luận governance, không phải khẳng định đã có một lệnh dừng cụ thể trong lịch sử. |
| 5 | Vai trò nào lẽ ra phải quyết? | **Owner — Giám đốc dự án vận hành sứ mệnh (MSOP Project Manager)**, chức danh nhóm đề xuất giao quyền chốt vì chịu trách nhiệm mục tiêu vận hành, điều phối các bên, đặt điều kiện nghiệm thu và chấp nhận rủi ro. Người giữ định nghĩa hay vận hành tệp cung cấp bằng chứng, không tự quyết rủi ro của sứ mệnh. | [N1], tr. 9–10 phân công MSOP vận hành và JPL quản lý sứ mệnh; tr. 21 yêu cầu vai trò hệ thống rõ; tr. 23 giao project management thúc đẩy escalation. Hồ sơ không ghi một data owner lịch sử theo khung bài học. |
| 6 | Gần kiểu hỏng nào? Đo gì trước? | **Kiểu 2: Chính sách không ai thực thi.** Có SIS và quy trình ISA nhưng áp dụng thiếu. Đo tỷ lệ giao diện trọng yếu có test đầu-cuối và nghiệm thu (mục tiêu 100%), tỷ lệ trường sai/thiếu đơn vị (0%), số ISA nghiêm trọng quá hạn trước lượt dùng tiếp theo (0). Đây là ngưỡng đề xuất, không phải số đo lịch sử. | [H2], `const KIEU`, kiểu 2; [N1], tr. 25 ghi SIS không được áp dụng đúng, thiếu test đầu-cuối; tr. 24 ghi hạn chế hiểu/dùng ISA. |
| 7 | Thiệt hại theo ba loại? | Trực tiếp: mất tài sản/nhiệm vụ, kịch bản 100–150 triệu USD; làm lại: điều tra, sửa và kiểm chứng, 0,32–1,2 triệu USD; cơ hội: nguồn lực nghiên cứu chờ đợi, 0,4–3 triệu USD. Tổng 100,72–154,2 triệu USD; mọi mức tiền là **giả định**, xem cách tính dưới đây. | [N1], tr. 10–11 về mục tiêu khoa học/tiếp sóng; tr. 15 về điều tra; tr. 37 về công việc Phase II. Nguồn xác nhận loại tác động, không cung cấp hóa đơn cho mức tiền giả định. |

### Phân vai để thi hành quyết định

| Vai quản trị | Một chức danh đề xuất | Việc được giao |
|---|---|---|
| Owner | Giám đốc dự án vận hành sứ mệnh | Ký điều kiện chấp nhận dữ liệu, hạn xử lý và việc cho dùng lại. |
| Steward | Trưởng nhóm kỹ thuật hệ thống sứ mệnh | Giữ SIS, từ điển đơn vị, ma trận kiểm chứng và hồ sơ ISA. |
| Custodian | Trưởng nhóm phần mềm hệ thống mặt đất | Cài cổng kiểm tra, cách ly, chạy lại và lưu phiên bản. |
| Consumer | Trưởng nhóm dẫn đường vận hành | Đánh giá khả năng dùng, báo bất thường và đọc kết quả đã được chấp thuận. |

Đây là thiết kế phân công của nhóm. [N1], tr. 28–29 ghi thiếu nhân sự systems engineering/mission assurance; đề xuất chức danh không có nghĩa vị trí ấy đã được bố trí đủ trong lịch sử.

### Chi phí: nguồn, khoảng và giả định

Đơn vị USD trên **cùng một mặt bằng giá giả định**. Chưa có quyết toán riêng MCO trong các trang nguồn dùng ở đây: các mức tiền sau là kịch bản phục vụ so sánh, không phải thiệt hại lịch sử đã kiểm toán. Không gộp chi phí Mars Polar Lander vào MCO.

| Loại | Cách tính giả định | Khoảng USD | Căn cứ và giới hạn |
|---|---|---:|---|
| Trực tiếp (`C_hỏng`) | Giả định giá trị tài sản/phần nhiệm vụ đã đầu tư không thu hồi 100–150 triệu; không cộng lại chính khoản này dưới tên thay tàu. | 100.000.000–150.000.000 | Mất nhiệm vụ: [N1], tr. 10, 13–14. Khoảng tiền do nhóm đặt; cần ngân sách thực để thay thế. |
| Làm lại (`C_làm_lại`) | 20–40 người × 160–200 giờ/người × 100–150 USD/giờ cho điều tra, sửa, kiểm chứng tăng thêm. | 320.000–1.200.000 | Hoạt động điều tra và audit/test: [N1], tr. 15–16, 25. Số người, giờ, đơn giá đều giả định; chỉ tính phần phát sinh sau sự cố. |
| Cơ hội (`C_cơ_hội`) | 10–20 suất nguồn lực nghiên cứu × 6–12 tháng chờ × khoảng 6.667–12.500 USD/suất/tháng, làm tròn. | 400.000–3.000.000 | Mục tiêu khí hậu/tiếp sóng: [N1], tr. 9–11. Đại diện nguồn lực không tạo kết quả đúng hạn; không định giá chắc chắn khoa học, không tính lại giờ điều tra. |
| **Tổng `C`** | `C_hỏng + C_làm_lại + C_cơ_hội`. | **100.720.000–154.200.000** | Tổ hợp đầu thấp/đầu cao, không phải khoảng tin cậy thống kê. |

Không cộng giá thay thế với toàn bộ giá tàu đã mất; không coi ngân sách chương trình hai tàu là thiệt hại riêng MCO. Khi so kiểm soát bên dưới chỉ dùng `L = 100 triệu USD` từ đầu thấp của `C_hỏng`, bỏ phần cơ hội để tránh phụ thuộc vào định giá khó kiểm chứng.

## Phần B · Thẻ kiểm soát

Đây là **thiết kế đề xuất**, chưa cài vào hệ thống NASA. Ngưỡng phải được phê chuẩn trước vận hành; tự động chặn luồng dùng dữ liệu, không tự ra lệnh điều khiển tàu.

### Thẻ 1 · Cổng đơn vị và ca kiểm thử chuẩn

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Chỉ nhận xung lực đã kiểm chứng theo SIS. |
| Đặt ở đâu | Giao diện AMD → phần mềm dẫn đường, trước nạp mô hình; chạy lại khi đổi mã/SIS. Căn cứ: [N1], tr. 16, 25. |
| Ngưỡng hoặc điều kiện | 100% trường xung lực có kiểu, đơn vị N·s, nguồn, phiên bản; 0 trường sai/thiếu đơn vị. Mỗi bản phát hành vượt ca vật lý độc lập: 1 lbf·s → khoảng 4,44822 N·s, sai số tương đối ≤0,1%, kèm ca 0 và theo các trục. Phải kiểm trị số đầu-cuối, không chỉ nhãn. Sai một điều kiện hoặc kiểm tra không chạy được thì không được nạp. |
| Người ký (một chức danh) | **Giám đốc dự án vận hành sứ mệnh**, ký phiên bản quy tắc và việc cho dùng lại sau sửa. |
| Tự động thế nào | Pipeline chạy mẫu chuẩn độc lập, so với SIS; cổng nạp kiểm từng tệp và phiên bản đã đạt. Lỗi thì cách ly, mở ISA, cấm dùng tệp trong tính quỹ đạo; không tự đoán đơn vị rồi chuyển đổi. Nếu nhãn ghi N·s nhưng trị số vẫn là lbf·s, test chuẩn phải làm bản phát hành trượt. |
| Bằng chứng để lại | Hash tệp/mã, phiên bản SIS, đầu vào chuẩn, trị số kỳ vọng/thực tế, đạt/trượt, timestamp, ISA và chữ ký. Lưu cùng hồ sơ nhiệm vụ theo hạn owner phê chuẩn. |
| Đáng làm không | Giả định 80 giờ thiết lập × 100 USD + 300 lượt × 5 USD + 4 lần đổi bản × 2 giờ duyệt × 100 USD = **10.300 USD/nhiệm vụ**. Với `p = 1%`, `L = 100 triệu USD`, hiệu lực riêng `e = 80%`, giảm tổn thất kỳ vọng `p × L × e = 800.000 USD`; lớn hơn chi phí. Hòa vốn `p ≈ 0,0129%`. Xác suất/hiệu lực là giả định, không phải số đo NASA. |

### Thẻ 2 · ISA bắt buộc và khóa bộ dữ liệu bất thường

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Bất thường có hồ sơ, hạn và quyết định đóng. |
| Đặt ở đâu | Sau nạp/tính dẫn đường và trước dùng dữ liệu cho quyết định trọng yếu; nối báo lỗi với quyết định chính thức. Căn cứ: [N1], tr. 22–24. |
| Ngưỡng hoặc điều kiện | Mọi kiểm tra trượt hoặc báo lỗi của consumer phải có ISA trong 5 phút, tiếp nhận trong 4 giờ, phương án trong 24 giờ. Trước lượt dùng tiếp theo, số ISA nghiêm trọng chưa có kiểm chứng đóng và chữ ký cho dùng lại phải bằng 0; quá hạn/thiếu chữ ký/chưa kiểm tra đạt thì giữ khóa. |
| Người ký (một chức danh) | **Giám đốc dự án vận hành sứ mệnh**, ký đóng ISA và cho dùng lại; email trao đổi không thay chữ ký đóng việc. |
| Tự động thế nào | Cảnh báo và biểu mẫu consumer gọi API tạo ISA gắn hash dữ liệu; bộ lập lịch kiểm hạn mỗi 5 phút, chuyển cấp khi quá hạn. Cổng dùng dữ liệu kiểm trạng thái/chữ ký; mất kết nối sổ ISA thì không phát hành kết quả mới. Dữ liệu sửa phải kiểm tra lại; cuộc họp không tự đổi trạng thái đạt. |
| Bằng chứng để lại | ID ISA, thời điểm thấy/mở/tiếp nhận/đóng, bất thường, hash trước/sau sửa, chức danh xử lý, nhắc hạn, kết quả chạy lại, chữ ký và thông báo kết quả cho consumer. |
| Đáng làm không | Giả định 40 giờ tích hợp × 100 USD + 300 lượt × 2 USD + 20 ISA × 1 giờ × 100 USD = **6.600 USD/nhiệm vụ**. Với cùng `p = 1%`, `L = 100 triệu USD`, `e = 50%`, lợi ích kỳ vọng **500.000 USD**, hòa vốn `p ≈ 0,0132%`. Mở ticket tự nó không phát hiện sai đơn vị; hiệu lực phụ thuộc phát hiện, xử lý và cổng khóa thực sự hoạt động. |

### Thẻ 3 · Đối chiếu vật lý độc lập

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Kiểm chứng chéo AMD trước phát hành nghiệm dẫn đường. |
| Đặt ở đâu | Bước dùng dữ liệu sau nạp, trước phát hành nghiệm quỹ đạo, tăng tần suất trước giai đoạn trọng yếu. Căn cứ: [N1], tr. 18, 22–23. |
| Ngưỡng hoặc điều kiện | Với sự kiện có độ quan sát đủ theo mô hình đã thẩm định: sai lệch giữa tính từ tệp và telemetry/chuỗi độc lập ≤5%, dùng mẫu số có sàn chống chia 0 do steward định nghĩa. >5%, thiếu nguồn độc lập hoặc thiếu độ quan sát thì mở ISA, không tự đánh dấu đạt. Trước phát hành, số kiểm tra bắt buộc thiếu bằng chứng đạt hoặc phê duyệt xử lý phải bằng 0. |
| Người ký (một chức danh) | **Giám đốc dự án vận hành sứ mệnh**, ký ngưỡng sau thẩm định và việc chấp nhận sử dụng. |
| Tự động thế nào | Job chạy chuỗi tính thứ hai không dùng chung hàm chuyển đơn vị, ghép cùng sự kiện/khung tọa độ, tính sai lệch, tạo ISA và chặn nghiệm mới khi trượt/thiếu dữ liệu. Không đủ độ quan sát thì chuyển cần đánh giá; [N1], tr. 18 chỉ ra hạn chế quan sát theo đường ngắm. |
| Bằng chứng để lại | Hash hai nguồn, phiên bản hai mô hình, độ quan sát, ghép sự kiện/khung tọa độ, sai lệch, ngưỡng, đạt/trượt, ISA và quyết định ký. |
| Đáng làm không | Giả định 160 giờ xây/thẩm định × 100 USD + 300 lượt × 10 USD + 20 cảnh báo × 1,5 giờ × 100 USD = **22.000 USD/nhiệm vụ**. Với `p = 1%`, `L = 100 triệu USD`, `e = 60%`, lợi ích kỳ vọng **600.000 USD**, hòa vốn `p ≈ 0,0367%`. Phải thử nhiễu, góc quan sát, lỗi có chủ ý trước chấp nhận ngưỡng 5%. |

### So sánh trên cùng một kỳ

Kỳ so sánh là **một nhiệm vụ giả định có 300 lượt xử lý**, không nhân xác suất mất nhiệm vụ với 300. `K = thiết lập + chi phí/lượt × số lượt + xử lý phát sinh`; lợi ích tránh mất kỳ vọng `= p × L × e`; lợi ích ròng `= p × L × e − K`.

| Thẻ | K/nhiệm vụ | Hiệu lực riêng giả định | Lợi ích ròng với p = 1%, L = 100 triệu USD |
|---|---:|---:|---:|
| 1 | 10.300 USD | 80% | 789.700 USD |
| 2 | 6.600 USD | 50% | 493.400 USD |
| 3 | 22.000 USD | 60% | 578.000 USD |

**Nhạy cảm:** Nếu `p = 0,1%`, lợi ích tránh mất lần lượt 80.000, 50.000, 60.000 USD vẫn lớn hơn chi phí; nếu `p = 0,01%`, lợi ích 8.000, 5.000, 6.000 USD đều thấp hơn chi phí. Vì vậy không kết luận luôn đáng làm. Không cộng ba lợi ích như các sự cố độc lập: ba thẻ cùng tác động một chuỗi lỗi. Chi phí cả ba = 38.900 USD; hiệu lực phối hợp phải đo riêng.

## Đề xuất của nhóm

**Đề cử Thẻ 1: chi phí thấp nhất trong các thẻ chặn trực tiếp lỗi sai đơn vị đã biết trước khi dùng.** Thẻ 2 rẻ hơn nhưng không tự nhận ra sai đơn vị nếu không có phép kiểm/người báo. Thẻ 3 đắt hơn và chịu hạn chế độ quan sát. Thẻ 1 kiểm cả ca trị số độc lập lẫn từng tệp, có thể chặn lỗi lbf·s/N·s ở giao diện; nối với Thẻ 2 để không bỏ qua cảnh báo, bổ sung Thẻ 3 cho rủi ro cả hai phía cùng sai. Đây là đánh giá có điều kiện theo thiết kế, chưa là chứng nhận kiểm soát thực tế.

**D0** là ngày người có thẩm quyền thông qua đề xuất. Hạn sau là kế hoạch đề xuất, không phải lịch sử NASA hoặc lịch đã được NASA chấp thuận.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên |
|---|---|---|---|
| Phê duyệt owner, SIS chuẩn và điều kiện cách ly/dùng lại. | Giám đốc dự án vận hành sứ mệnh | D0 + 2 ngày làm việc | Cao |
| Lập từ điển đơn vị, ma trận và ca thử độc lập. | Trưởng nhóm kỹ thuật hệ thống sứ mệnh | D0 + 5 ngày làm việc | Cao |
| Cài Thẻ 1 và nối Thẻ 2; thử sai đơn vị, nhãn sai, mất kết nối, ISA quá hạn. | Trưởng nhóm phần mềm hệ thống mặt đất | D0 + 10 ngày làm việc, trước lần dùng dữ liệu tiếp theo | Cao |
| Thẩm định ngưỡng và chuỗi tính độc lập của Thẻ 3. | Trưởng nhóm dẫn đường vận hành | D0 + 15 ngày làm việc, trước phát hành nghiệm trọng yếu | Vừa |
| Nghiệm thu kết quả, ISA mẫu và chữ ký; chưa đạt thì chưa mở cổng. | Giám đốc dự án vận hành sứ mệnh | Sau kiểm thử, trước vận hành | Cao |

## Chuẩn bị trình bày

Bản nói hai phút và nội dung tờ A1: [trinh-bay-2-phut.md](trinh-bay-2-phut.md). Đối chiếu yêu cầu và lệnh kiểm tra: [KIEM-TRA.md](KIEM-TRA.md). Trình bày trực tiếp, phản biện và điểm số thuộc buổi học/giảng viên; tạo tệp không đồng nghĩa đã thực hiện các bước đó.
