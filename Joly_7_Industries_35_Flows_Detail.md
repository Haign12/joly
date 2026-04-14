# Nghiên Cứu Chi Tiết: 7 Ngành × 5 Flow — Ứng Dụng Joly AI Workflow Automation

> Tài liệu phân tích **35 luồng quy trình vận hành** cốt lõi của 7 ngành kinh doanh thực tế.
> Mỗi Flow được trình bày theo cấu trúc: Tình huống → Cách làm truyền thống → Joly AI tự động hóa → KPI đo lường.

---

## Mục Lục

| STT | Ngành | Trang |
|-----|-------|-------|
| 1 | Quản lý vận hành Căn hộ / Khu dân cư (SGTL) | Phần 1 |
| 2 | Công ty Bảo Vệ (SGTL) | Phần 2 |
| 3 | Công ty Vệ sinh Cảnh quan (SGT) | Phần 3 |
| 4 | Xưởng Gia công, Sản xuất sắt (Nhà anh Sa) | Phần 4 |
| 5 | Phân phối Linh/Phụ kiện điện thoại (Nhà Sếp Minh) | Phần 5 |
| 6 | Gia công Kính Nhôm, Cửa Kính (LuxSlim) | Phần 6 |
| 7 | Sản xuất Gia công Quần áo Thể thao (SiV) | Phần 7 |

---

## Phần 1: Quản Lý Vận Hành Căn Hộ / Khu Dân Cư (SGTL)

**Đặc thù ngành:** Xử lý khối lượng lớn yêu cầu nhỏ lẻ từ hàng ngàn cư dân mỗi ngày. Đòi hỏi tốc độ phản hồi nhanh, sự chính xác trong tính phí và tính minh bạch trong giao tiếp với cư dân.

---

### Flow 1.1: Tiếp Nhận Và Xử Lý Sự Cố Kỹ Thuật

**Tình huống:** Cư dân căn hộ B-1402 phát hiện bồn cầu bị nghẹt lúc 9 giờ tối. Họ cần báo sự cố và mong muốn được xử lý trong ngày.

#### Cách làm truyền thống (Không có Joly):

1. Cư dân gọi điện lên Hotline Ban Quản Lý hoặc nhắn tin qua group Zalo chung của toà nhà.
2. Nhân viên lễ tân ghi lại thông tin sự cố vào sổ tay giấy hoặc file Excel trên máy tính.
3. Lễ tân gọi điện thoại hoặc sử dụng bộ đàm để liên lạc với kỹ thuật viên phụ trách mảng cấp thoát nước.
4. Kỹ thuật viên đi lên căn hộ, kiểm tra và sửa chữa.
5. Kỹ thuật viên quay lại văn phòng BQL báo miệng "đã sửa xong" hoặc nhắn tin vào group nội bộ.
6. Cuối ngày, giám sát trưởng tổng hợp lại xem sự cố nào đã giải quyết, sự cố nào còn tồn đọng.
7. Không có ai báo lại cho cư dân là sự cố đã được xử lý xong — cư dân phải tự gọi lại hỏi.

**Điểm đau:** Thông tin bị mất giữa các khâu truyền miệng. Không có log theo dõi. Cư dân cảm thấy bị bỏ rơi vì không nhận được cập nhật.

#### Khi áp dụng Joly AI:

1. Cư dân nhắn tin vào Zalo OA của Toà nhà: *"Nhà B-1402 bị nghẹt bồn cầu"*.
2. Joly AI đọc hiểu tin nhắn, tự động phân loại đây là sự cố mảng **Cấp thoát nước** và danh mục **Độ khẩn cấp: Trung bình**.
3. Joly tự động tạo một Task (phiếu sự cố) trên hệ thống quản lý nội bộ (Trello, Google Sheet, hoặc phần mềm BQL tuỳ chọn). Task ghi rõ:
   - Căn hộ: B-1402
   - Loại sự cố: Nghẹt bồn cầu
   - Thời gian báo: 21h00
   - Trạng thái: Chưa xử lý
4. Joly gửi thông báo tự động (push notification hoặc tin nhắn Zalo) đến kỹ thuật viên phụ trách mảng Nước trong ca trực hôm đó. Nội dung chỉ rõ địa chỉ căn hộ và mô tả sự cố.
5. Kỹ thuật viên đến xử lý. Sau khi sửa xong, kỹ thuật viên chụp 1 tấm ảnh kết quả gửi lên group hoặc bấm nút "Xong" trên hệ thống.
6. Joly nhận diện sự cố đã được giải quyết, tự động cập nhật trạng thái Task thành **Đã hoàn thành**, lưu ảnh chứng cứ.
7. Joly gửi tự động một tin nhắn trả lời cho cư dân B-1402: *"Sự cố Nghẹt bồn cầu của anh/chị đã được xử lý lúc 22h30. Cảm ơn anh/chị đã phản hồi!"*.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Thời gian phản hồi trung bình | 45 phút | 2 phút |
| Sự cố có lưu vết & ảnh chứng cứ | ~30% | 100% |
| Cư dân nhận được cập nhật trạng thái | Không | Tự động |

---

### Flow 1.2: Tính Toán Và Gửi Thông Báo Phí Dịch Vụ Hàng Tháng

**Tình huống:** Mỗi tháng, Ban Quản Lý phải tính toán số tiền phí dịch vụ gồm phí quản lý, tiền điện, tiền nước, phí gửi xe cho từng căn hộ rồi gửi thông báo đến cư dân.

#### Cách làm truyền thống:

1. Kế toán chụp hoặc ghi lại chỉ số đồng hồ điện và đồng hồ nước của từng căn hộ.
2. Kế toán nhập chỉ số vào file Excel, đối chiếu với chỉ số tháng trước để tính mức tiêu thụ.
3. Kế toán tính tiền điện, tiền nước, cộng thêm phí quản lý cố định và phí gửi xe để ra tổng số tiền phải nộp của từng hộ.
4. Kế toán làm file PDF thông báo phí cho từng căn hộ, gồm tên chủ hộ, số căn hộ, bảng kê chi tiết, tổng tiền, hạn nộp.
5. In giấy thông báo, nhét vào khe cửa từng căn hộ HOẶC gửi email thủ công từng cái một.
6. Đợi cư dân nộp tiền. Theo dõi bằng cách đối soát số dư tài khoản ngân hàng thủ công.
7. Nhắc nợ cư dân chưa nộp bằng cách gọi điện hoặc gửi tin nhắn riêng lẻ.

**Điểm đau:** Quy trình mất 2–3 ngày lao động cho 1 người kế toán. Sai sót khi nhập liệu do tính tay. Cư dân phàn nàn không biết phải nộp bao nhiêu, không có link thanh toán tiện lợi.

#### Khi áp dụng Joly AI:

1. Quản lý ra lệnh: *"Joly, chốt số phí dịch vụ tháng 3 và gửi cư dân"*.
2. Joly tự động kết nối với hệ thống đồng hồ điện nước thông minh (smart meter) hoặc đọc dữ liệu từ file Excel chỉ số đã nhập sẵn.
3. Joly tính toán:
   - Tiền điện = (Chỉ số mới − Chỉ số cũ) × Đơn giá bậc thang
   - Tiền nước = tương tự
   - Cộng phí quản lý và phí xe theo bảng giá đã cài đặt sẵn
4. Joly tự động tạo bill (hoá đơn thông báo) cho từng căn hộ dưới dạng tin nhắn đẹp và rõ ràng, kèm link thanh toán có QR Code động (tích hợp VNPay, Momo hoặc chuyển khoản ngân hàng).
5. Joly gửi tin nhắn thông báo phí đến đúng Zalo hoặc Email của chủ hộ đã đăng ký trước đó.
6. Joly tự động theo dõi trạng thái thanh toán. Khi có số tiền vào tài khoản khớp với bill, Joly đánh dấu **Đã thanh toán** cho căn hộ đó.
7. Đến ngày thứ 10, Joly gửi tin nhắc nợ tự động đến những hộ chưa nộp. Đến ngày thứ 15, gửi nhắc nợ lần 2 với nội dung nghiêm khắc hơn.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Thời gian làm bill | 2–3 ngày | 15 phút |
| Sai sót tính toán | Thường xuyên | 0% |
| Tỷ lệ thu phí đúng hạn | ~60% | >85% |

---

### Flow 1.3: Đăng Ký Sử Dụng Tiện Ích (Booking BBQ, Hồ bơi, Sân Tennis)

**Tình huống:** Cư dân muốn đặt khu BBQ số 1 vào tối thứ Bảy tuần này để tổ chức sinh nhật.

#### Cách làm truyền thống:

1. Cư dân xuống sảnh lễ tân để đăng ký trực tiếp hoặc gọi điện.
2. Lễ tân mở sổ đăng ký (sổ giấy hoặc file Excel) kiểm tra xem khung giờ đó còn trống không.
3. Lễ tân kiểm tra xem căn hộ này đã đóng phí quản lý chưa (điều kiện bắt buộc tại nhiều chung cư).
4. Nếu đủ điều kiện, lễ tân ghi vào sổ và xác nhận bằng miệng với cư dân.
5. Lễ tân phải nhớ báo lại cho đội Bảo vệ sảnh để hỗ trợ cư dân vào khung giờ đặt.
6. Thường xuyên xảy ra tình trạng 2 hộ đặt trùng giờ vì lễ tân quên cập nhật sổ.

**Điểm đau:** Cư dân phải đi xuống sảnh hoặc gọi điện nhiều lần. Trùng lịch đặt. Không có hệ thống xác nhận tự động.

#### Khi áp dụng Joly AI:

1. Cư dân nhắn tin: *"Cho đăng ký khu BBQ số 1 tối thứ Bảy tuần này, từ 18h đến 21h"*.
2. Joly kiểm tra lịch trống theo thời gian thực trên Google Calendar hoặc hệ thống booking nội bộ.
3. Joly kiểm tra căn hộ đăng ký có nợ đọng phí quản lý không.
4. Nếu đủ điều kiện (lịch trống + không nợ phí), Joly xác nhận ngay: *"Đã đặt thành công khu BBQ số 1 cho căn hộ A-2201, ngày thứ Bảy 18h–21h. Chúc anh/chị có buổi tối vui vẻ!"*.
5. Joly tự động block khung giờ đó trên lịch chung của BQL để tránh đặt trùng.
6. Joly gửi thông báo tự động cho đội Bảo vệ sảnh: *"Tối thứ Bảy 18h–21h, căn hộ A-2201 sử dụng khu BBQ số 1, hỗ trợ mở cửa và giao khu vực"*.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Trùng lịch đặt | Thường xuyên | 0% |
| Thời gian đặt tiện ích | Phải đến sảnh | 24/7 qua điện thoại |
| Tải công việc lễ tân | Cao | Giải phóng hoàn toàn |

---

### Flow 1.4: Chuyển Đồ Đạc Ra/Vào (Move-in / Move-out)

**Tình huống:** Cư dân vừa mua căn hộ mới và cần chuyển đồ vào ngày thứ Hai tuần sau. Cần đăng ký trước để xe tải được vào hầm.

#### Cách làm truyền thống:

1. Cư dân lên văn phòng BQL lấy form giấy đăng ký chuyển đồ.
2. Cư dân điền thông tin: ngày giờ chuyển, số lượng xe, biển số xe tải.
3. BQL xem xét có phù hợp quy định không (ví dụ: không chuyển đồ vào Chủ nhật hoặc sau 20h).
4. BQL ký duyệt và phát giấy xác nhận cho cư dân.
5. Cư dân mang giấy xác nhận xuống cho bảo vệ xem khi xe tải đến.
6. Bảo vệ đối chiếu bằng tay: xem giấy, kiểm tra biển số xe, cho xe vào.
7. Không có log điện tử nào ghi lại sự kiện này.

**Điểm đau:** Nhiều bước giấy tờ. Cư dân phải đi lại nhiều lần. Bảo vệ khó đối chiếu khi không có giấy hoặc giấy bị mất.

#### Khi áp dụng Joly AI:

1. Cư dân điền form đăng ký online (form ngắn gọn trên điện thoại) do Joly cung cấp link.
2. Joly tự động kiểm tra quy định: Ngày chuyển có phải Chủ nhật không? Giờ chuyển có sau 20h không? Số lượng xe có vượt quá quy định không?
3. Nếu hợp lệ, Joly tự động phê duyệt và cấp một **mã QR Code thời hạn 1 ngày** gửi về Zalo của cư dân.
4. Xe tải đến cổng toà nhà, bảo vệ chỉ cần quét mã QR bằng điện thoại để xác nhận. Hệ thống tự động ghi nhận thời gian xe vào.
5. Khi xe ra, bảo vệ quét lại mã QR. Hệ thống ghi nhận thời gian xe ra và tự động đóng phiên đăng ký.
6. Toàn bộ log (thời gian vào/ra, biển số xe, căn hộ liên quan) được lưu trữ điện tử trong hệ thống.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Giấy tờ vật lý | 100% | 0% |
| Thời gian phê duyệt | Nửa ngày | 30 giây |
| Kiểm soát bảo vệ | Đối chiếu tay | Quét QR chính xác |

---

### Flow 1.5: Báo Cáo Vận Hành Cuối Ngày (Daily Operations Report)

**Tình huống:** Mỗi ngày lúc 17h, Trưởng Ban Quản Lý cần biết tình hình tổng quát: bao nhiêu sự cố phát sinh, bao nhiêu tiền thu được, có sự kiện an ninh bất thường nào không.

#### Cách làm truyền thống:

1. Giám sát trưởng gom số liệu từ bộ phận Kỹ thuật: số sự cố phát sinh, số sự cố đã giải quyết.
2. Gom số liệu từ bộ phận Kế toán: số tiền phí dịch vụ thu được trong ngày, số căn hộ còn nợ.
3. Gom số liệu từ bộ phận Bảo vệ: có sự kiện an ninh nào bất thường không, số xe ra vào.
4. Giám sát trưởng ngồi tổng hợp lại thành 1 bản báo cáo trên Word hoặc Excel.
5. Gửi bản báo cáo lên Group Zalo của Ban Giám đốc hoặc in ra để họp cuối ngày.

**Điểm đau:** Mất 1–2 tiếng mỗi ngày chỉ để gom số liệu và viết báo cáo. Báo cáo thường bị trễ, đến 19h–20h mới xong. Dữ liệu phụ thuộc vào việc mỗi bộ phận có báo đúng và đầy đủ không.

#### Khi áp dụng Joly AI:

1. Đều đặn lúc 17h00 hàng ngày, Joly tự động quét toàn bộ dữ liệu từ các nguồn:
   - Hệ thống Task sự cố (bao nhiêu phiếu mở, bao nhiêu phiếu đóng)
   - Hệ thống thu phí (tổng tiền thu trong ngày, số hộ còn nợ)
   - Hệ thống Bảo vệ (log ra vào, sự kiện bất thường)
2. Joly tổng hợp và đúc kết thành một bản tóm tắt ngắn gọn, dễ đọc, bao gồm:
   - Tổng sự cố phát sinh hôm nay và tỷ lệ giải quyết
   - Tổng tiền thu được và tỷ lệ thu so với kế hoạch
   - Các ngoại lệ an ninh (nếu có)
3. Joly gửi bản báo cáo này thẳng vào Group Zalo của Giám đốc vận hành hoặc qua email.
4. Nếu có bất thường nghiêm trọng (ví dụ: sự cố chưa giải quyết quá 24 giờ hoặc sự kiện an ninh cấp độ cao), Joly gửi cảnh báo riêng **ngay lập tức**, không đợi đến 17h.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Thời gian làm báo cáo | 1–2 tiếng | 0 phút (tự động) |
| Báo cáo đúng giờ 17h | Thường trễ | Luôn đúng giờ |
| Chất lượng dữ liệu | Qua lớp trung gian | Trực tiếp từ hệ thống |

---

## Phần 2: Công Ty Bảo Vệ (SGTL)

**Đặc thù ngành:** Nhân sự biến động cao, nhiều ca kíp, phân tán tại nhiều mục tiêu (toà nhà, công trường, sự kiện). Cần kiểm soát chấm công chính xác và phản ứng nhanh với sự cố.

---

### Flow 2.1: Tuyển Dụng Và Onboarding Từ Quy Mô Lớn

**Tình huống:** Công ty vừa trúng thầu bảo vệ cho 1 trung tâm thương mại mới, cần tuyển gấp 30 bảo vệ trong 2 tuần.

#### Cách làm truyền thống:

1. HR đăng bài tuyển dụng trên Facebook, Zalo và các group việc làm.
2. Ứng viên gọi điện hoặc nhắn tin hỏi thông tin. HR phải trả lời từng người một.
3. HR hẹn lịch phỏng vấn, nhiều ứng viên quên hoặc không đến.
4. Phỏng vấn trực tiếp, hỏi các thông tin cơ bản: tuổi, chiều cao, cân nặng, kinh nghiệm.
5. Ứng viên đạt yêu cầu thì HR nhập thông tin vào file Excel.
6. HR liên hệ lại ứng viên đạt để hẹn ngày đi làm, hướng dẫn thủ tục giấy tờ.
7. Cấp phát đồng phục, thẻ bảo vệ, phân công mục tiêu làm việc.

**Điểm đau:** Quy trình mất 3–5 ngày cho mỗi đợt tuyển. HR quá tải vì phải trả lời hàng trăm tin nhắn giống nhau. Mất ứng viên vì phản hồi chậm.

#### Khi áp dụng Joly AI:

1. Ứng viên bấm vào quảng cáo trên Facebook và bắt đầu chat với Joly AI trên Messenger hoặc Zalo.
2. Joly đóng vai trò **phỏng vấn viên sơ bộ** tự động: hỏi ứng viên về tuổi, chiều cao, cân nặng, kinh nghiệm làm bảo vệ, lịch làm việc mong muốn. Tất cả diễn ra bằng hội thoại tự nhiên.
3. Joly tự động chấm điểm ứng viên dựa trên tiêu chí đã cài đặt (ví dụ: nam, từ 20–45 tuổi, cao trên 1m65, không tiền án tiền sự).
4. Ứng viên đạt điểm → Joly tự động:
   - Lưu thông tin vào CRM Tuyển dụng
   - Gửi tin nhắn xác nhận cho ứng viên
   - Lên lịch hẹn phỏng vấn trực tiếp hoặc đi làm thử
5. Ứng viên không đạt → Joly gửi tin nhắn từ chối lịch sự và lưu hồ sơ để liên hệ lại khi có vị trí phù hợp.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Thời gian sàng lọc ứng viên | 3 ngày | 3 phút |
| Tỷ lệ ứng viên bỏ cuộc | Cao (phản hồi chậm) | Thấp (24/7 tức thì) |
| HR chỉ cần phỏng vấn | Tất cả | Chỉ người đã lọt vòng Joly |

---

### Flow 2.2: Sắp Ca Và Điều Động (Shift Scheduling)

**Tình huống:** Công ty có 200 bảo vệ phân bổ tại 15 mục tiêu khác nhau. Mỗi tuần phải lên lịch trực cho từng người, xử lý nghỉ phép, đổi ca, tăng cường.

#### Cách làm truyền thống:

1. Đội trưởng tại mỗi mục tiêu lên lịch trực bằng Excel cho tuần tiếp theo.
2. Gửi lịch cho Giám đốc vận hành duyệt bằng Zalo hoặc email.
3. Giám đốc kiểm tra xem có bị trùng người, thiếu người hoặc vi phạm quy định nghỉ bù không.
4. Khi có nhân sự xin nghỉ đột xuất, Đội trưởng phải gọi điện liên hệ từng người để tìm người thay.
5. Cập nhật lại lịch trực và thông báo đến các bên liên quan.

**Điểm đau:** Toàn bộ quy trình phụ thuộc vào 1 người (Đội trưởng). Lúng túng khi đội trưởng nghỉ. Khó nhìn thấy bức tranh tổng thể nhân sự toàn công ty.

#### Khi áp dụng Joly AI:

1. Joly nắm dữ liệu luật lao động (quy định nghỉ bù, số giờ làm tối đa, nghỉ phép năm) và thông tin năng lực từng bảo vệ (chứng chỉ, kinh nghiệm, mục tiêu phù hợp).
2. Joly tự động gợi ý lịch trực tối ưu cho từng mục tiêu dựa trên:
   - Số lượng bảo vệ cần thiết theo hợp đồng
   - Quy định nghỉ bù (ai đã làm đêm 3 ngày liên tiếp thì phải nghỉ)
   - Năng lực (mục tiêu cần bảo vệ có vũ trang thì chỉ phân bảo vệ có chứng chỉ)
3. Giám đốc vận hành xem xét lịch gợi ý của Joly, chỉnh sửa nếu cần và phê duyệt.
4. Joly gửi thông báo lịch trực đến từng bảo vệ qua Zalo: *"Tuần này anh trực tại Trung tâm Thương mại ABC, ca đêm từ 18h đến 6h, các ngày Thứ 2, Thứ 3, Thứ 4"*.
5. Khi có người xin nghỉ đột xuất, Joly tự động tìm người thay thế gần nhất (theo vị trí địa lý và lịch rảnh) và gửi đề nghị đổi ca.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Thời gian lên lịch | 4 tiếng | 20 phút |
| Trùng ca / Thiếu người | Thường xuyên | 0% |
| Tầm nhìn tổng quan nhân sự | Không có | Dashboard toàn công ty |

---

### Flow 2.3: Chấm Công Thông Minh (Face + GPS)

**Tình huống:** Bảo vệ đến mục tiêu làm việc, cần xác nhận đã có mặt đúng giờ đúng địa điểm.

#### Cách làm truyền thống:

1. Bảo vệ đến mục tiêu, ký tên vào sổ trực.
2. Hoặc bảo vệ gửi tin nhắn vào group Zalo của Đội: *"Em đã đến mục tiêu"*.
3. Đội trưởng xác nhận bằng mắt hoặc không xác nhận.
4. Cuối tháng, kế toán tổng hợp chấm công từ sổ trực giấy hoặc từ tin nhắn Zalo.
5. Dễ xảy ra gian lận: bảo vệ nhờ đồng nghiệp ký hộ, hoặc gửi tin nhắn Zalo nhưng chưa thực sự đến.

**Điểm đau:** Không có bằng chứng xác thực. Gian lận chấm công phổ biến. Kế toán mất nhiều ngày để đối soát.

#### Khi áp dụng Joly AI:

1. Bảo vệ đến mục tiêu, mở app hoặc Zalo Mini App, **chụp ảnh Selfie**.
2. Joly dùng AI nhận diện khuôn mặt (Face Recognition) để xác nhận **đúng người**.
3. Đồng thời Joly đọc vị trí GPS của điện thoại để xác nhận bảo vệ đang ở **đúng mục tiêu** (sai số cho phép 50 mét).
4. Nếu khuôn mặt khớp và vị trí đúng, Joly tự động tick **"Đã Check-in"** vào bảng công điện tử, ghi nhận thời gian chính xác đến từng phút.
5. Nếu bảo vệ đi trễ quá 15 phút so với giờ bắt đầu ca, Joly tự động gửi cảnh báo cho Đội trưởng và Giám đốc vận hành.
6. Cuối tháng, Joly tự động xuất bảng chấm công tổng hợp cho kế toán, không cần đối soát thủ công.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Gian lận chấm công | Phổ biến | Loại bỏ 100% |
| Kế toán đối soát bảng công | 2–3 ngày/tháng | 0 ngày (tự động) |
| Dữ liệu chấm công | Sổ tay giấy | Chính xác từng phút + ảnh |

---

### Flow 2.4: Tuần Tra Tự Động Bằng Checkpoint (Patrol Verification)

**Tình huống:** Bảo vệ phải tuần tra quanh khu vực mục tiêu mỗi 2 tiếng một lần theo lộ trình quy định.

#### Cách làm truyền thống:

1. Bảo vệ cầm gậy tuần tra có gắn chip RFID, đi qua từng trạm quẹt.
2. Dữ liệu chỉ được trút ra máy tính cuối tháng để kiểm tra.
3. Trong thời gian thực, không ai biết bảo vệ có đang tuần tra hay đang nằm ngủ.
4. Gậy tuần tra hay bị hư, mất, phí thay thế cao.

**Điểm đau:** Không giám sát được thời gian thực. Dữ liệu chỉ có sau 1 tháng. Thiết bị đắt tiền dễ mất và hư.

#### Khi áp dụng Joly AI:

1. Tại mỗi trạm tuần tra (cổng chính, tầng hầm, tầng thượng), dán 1 mã **QR Code** (chi phí gần như bằng 0).
2. Bảo vệ đi tuần tra, dùng điện thoại quét QR tại mỗi trạm. Joly ghi nhận: Ai quét, ở trạm nào, lúc mấy giờ.
3. Joly theo dõi thời gian thực. Nếu phát hiện 2 tiếng trôi qua mà không có log tuần tra nào, Joly lập tức gửi **cảnh báo notification** đến điện thoại của Chỉ huy trưởng mục tiêu.
4. Joly tạo báo cáo tuần tra hàng ngày tự động: số vòng tuần tra đã thực hiện, thời gian chính xác, các điểm bất thường.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Giám sát tuần tra | Sau 1 tháng | Thời gian thực |
| Chi phí thiết bị | Gậy RFID đắt tiền | QR Code ≈ 0 đồng |
| Cảnh báo bỏ tuần tra | Không có | Tự động tức thì |

---

### Flow 2.5: Tái Ký Hợp Đồng Và Báo Cáo SLA Định Kỳ

**Tình huống:** Hợp đồng bảo vệ với khách hàng A sắp hết hạn trong 30 ngày. Cần chuẩn bị báo cáo thành tích để thuyết phục khách hàng tái ký và tăng giá.

#### Cách làm truyền thống:

1. Giám đốc kinh doanh tự nhớ hoặc ghi vào lịch hẹn.
2. Khi gần đến hạn, Giám đốc hỏi Đội trưởng về tình hình vận hành để viết báo cáo.
3. Đội trưởng nhớ lại những gì mình nhớ, viết ra giấy hoặc email.
4. Giám đốc tự tổng hợp thành báo cáo để gửi khách hàng.
5. Thường là làm vội, không có số liệu cụ thể, khách hàng không ấn tượng.

**Điểm đau:** Quên ngày hết hạn hợp đồng (mất khách). Không có dữ liệu cụ thể để chứng minh giá trị dịch vụ. Không có cơ sở để đề xuất tăng giá.

#### Khi áp dụng Joly AI:

1. 30 ngày trước khi hợp đồng hết hạn, Joly tự động gửi nhắc nhở cho Giám đốc kinh doanh: *"Hợp đồng với khách hàng A còn 30 ngày hết hạn. Chuẩn bị tài liệu tái ký"*.
2. Joly tự động xuất **báo cáo thành tích 365 ngày qua**:
   - Tổng số sự cố đã xử lý an toàn: 500 vụ
   - Tỷ lệ chấm công đúng giờ: 98.5%
   - Tỷ lệ tuần tra đầy đủ: 99.2%
   - Số lần phản ứng sự cố khẩn cấp: 12 lần, trung bình 4 phút đến hiện trường
3. Joly tự động soạn sẵn 1 email chuyên nghiệp gửi khách hàng, đính kèm báo cáo và đề xuất giá mới (nếu có).
4. Giám đốc kinh doanh chỉ cần xem qua, chỉnh sửa nếu cần và bấm **Gửi**.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Tỷ lệ quên hết hạn HĐ | Cao | 0% |
| Báo cáo thành tích | Viết tay, không số liệu | Tự động, có data 365 ngày |
| Khả năng tăng giá dịch vụ | Khó (không có cơ sở) | Cao (có minh chứng) |

---

## Phần 3: Công Ty Vệ Sinh Cảnh Quan (SGT)

**Đặc thù ngành:** Sử dụng lượng lớn nhân công tay chân, yêu cầu cao về nghiệm thu bằng hình ảnh và quản lý kho vật liệu hoá chất.

---

### Flow 3.1: Lên Lịch Định Kỳ Và Điều Phối Nhân Sự

**Tình huống:** Hàng tháng cần vệ sinh kính toà nhà A và cắt cỏ khu B. Phải phân công đúng số lượng công nhân, đúng dụng cụ và đúng thời gian.

#### Cách làm truyền thống:

1. Trưởng team xem lịch hợp đồng để biết tháng này phải làm những gì.
2. Kiểm tra nhân sự rảnh vào ngày dự kiến.
3. Gọi điện hoặc nhắn tin từng người để phân công.
4. Liệt kê dụng cụ và hoá chất cần mang theo, báo từng người tự chuẩn bị.
5. Ngày làm việc, có người quên mang dụng cụ, phải quay về kho lấy, mất thời gian.

**Điểm đau:** Điều phối bằng miệng dễ sai sót. Nhân sự quên lịch. Không kiểm soát được dụng cụ.

#### Khi áp dụng Joly AI:

1. Quản lý gõ lệnh: *"Joly, lên lịch vệ sinh kính khu B ngày thứ Tư tuần này, cần 5 công nhân"*.
2. Joly quét lịch CRM tìm khung trống, kiểm tra nhân sự rảnh vào ngày đó.
3. Joly tự động phân công 5 nhân sự cụ thể, gửi thông báo lịch làm việc qua Zalo kèm địa chỉ mục tiêu.
4. Joly đính kèm **danh sách dụng cụ cần mang theo** (máy lau kính, dây an toàn, hoá chất X1) dựa trên loại công việc đã làm trước đó.
5. Sáng ngày làm việc, Joly gửi tin nhắn nhắc nhở 1 tiếng trước giờ bắt đầu.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Quên lịch / Sai địa điểm | Thường xuyên | 0% |
| Nhân sự nhận thông tin đầy đủ | Không đồng bộ | 100% chi tiết qua Zalo |
| Quên dụng cụ | Thường xuyên | Có checklist kèm theo |

---

### Flow 3.2: Báo Cáo Nghiệm Thu Trước – Sau (Before-After Inspection)

**Tình huống:** Sau mỗi lần vệ sinh, cần có ảnh chụp trước và sau để chứng minh chất lượng với khách hàng.

#### Cách làm truyền thống:

1. Công nhân chụp ảnh trước khi làm vệ sinh.
2. Làm vệ sinh xong, chụp ảnh kết quả.
3. Gửi tất cả ảnh vào group Zalo, lẫn lộn với các tin nhắn khác.
4. Cuối tháng, quản lý phải lục lại ảnh từ Zalo để làm báo cáo. Thường là không tìm thấy hoặc bị mất.
5. Khách hàng phàn nàn không có bằng chứng chất lượng dịch vụ.

**Điểm đau:** Ảnh bị lẫn lộn trong chat. Không có định dạng báo cáo chuẩn. Mất thời gian gom ảnh cuối tháng.

#### Khi áp dụng Joly AI:

1. Công nhân mở Zalo Mini App hoặc form của Joly, chọn **Báo cáo Nghiệm thu**.
2. Chụp ảnh trước khi làm (gửi vào khung "Trước"). Chụp ảnh sau khi làm (gửi vào khung "Sau").
3. Joly tự động ghép ảnh Trước và Sau thành **1 file PDF báo cáo nghiệm thu** theo tiêu chuẩn 5S, lồng logo công ty, ghi ngày giờ địa điểm.
4. Joly phân loại báo cáo theo mục tiêu và lưu trữ tự động vào folder điện tử theo tháng.
5. Khi khách hàng yêu cầu xem báo cáo, quản lý chỉ cần hỏi Joly: *"Gửi báo cáo nghiệm thu tháng 3 của toà nhà A"* và nhận được ngay.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Công việc có ảnh minh chứng | ~40% | 100% |
| Thời gian làm báo cáo nghiệm thu | 2 ngày | 0 (tự động) |
| Uy tín với khách hàng | Thiếu bằng chứng | Báo cáo chuyên nghiệp |

---

### Flow 3.3: Xin Cấp Phát Và Quản Lý Vật Tư Hoá Chất

**Tình huống:** Giám sát tại mục tiêu A báo hết hoá chất tẩy bồn cầu, cần xin cấp phát từ kho.

#### Cách làm truyền thống:

1. Giám sát gọi điện về kho: *"Cho xin 5 chai Vim"*.
2. Nhân viên kho ghi vào sổ xuất kho bằng tay.
3. Giao hàng cho giám sát.
4. Cuối tháng kiểm kê kho, phát hiện số liệu sai lệch, không biết hao hụt ở đâu.

**Điểm đau:** Không có phiếu xuất kho điện tử. Số liệu kho thường sai. Không có cảnh báo khi sắp hết hàng.

#### Khi áp dụng Joly AI:

1. Giám sát gửi lệnh: *"Joly, xuất 5 chai Vim cho toà nhà A"*.
2. Joly kiểm tra tồn kho hiện tại. Nếu đủ, Joly tạo **phiếu xuất tự động** và trừ tồn kho.
3. Nếu số lượng Vim trong kho giảm xuống dưới ngưỡng an toàn (ví dụ còn 10 chai), Joly tự động **tạo đơn đặt hàng nhà cung cấp** và gửi cho quản lý duyệt.
4. Mọi phiếu xuất kho đều có ghi nhận chính xác: ai yêu cầu, cho mục tiêu nào, số lượng bao nhiêu, ngày giờ nào.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Hết hoá chất bất ngờ | Thường xuyên | 0% (cảnh báo tự động) |
| Phiếu xuất kho có lưu vết | Không | 100% |
| Thời gian xử lý cấp phát | 30 phút (gọi điện đợi) | 1 phút |

---

### Flow 3.4: Xử Lý Phát Sinh Khẩn Cấp (Tràn nước, Mưa bão gãy cây)

**Tình huống:** 2 giờ sáng, mưa to gãy cây tè vào lối đi toà nhà, BQL gọi điện yêu cầu xử lý khẩn cấp.

#### Cách làm truyền thống:

1. BQL toà nhà gọi điện cho trưởng nhóm vệ sinh.
2. Trưởng nhóm phải gọi từng nhân viên để tìm ai ở gần nhất có thể đến.
3. Mất 30 phút đến 1 tiếng để tìm được người và điều đến hiện trường.
4. Sau khi xử lý xong, không có báo cáo nào ghi lại.

**Điểm đau:** Phản ứng chậm vì phải gọi từng người. Không biết ai ở gần nhất. Không có log sự cố.

#### Khi áp dụng Joly AI:

1. BQL gửi tin nhắn khẩn cấp trên Zalo hoặc gọi điện. Joly nhận diện đây là sự cố cấp độ **khẩn cấp**.
2. Joly quét **vị trí GPS** của toàn bộ nhân sự đang trong ca trực trên bản đồ.
3. Joly phát hiện nhân sự X đang ở toà nhà bên cạnh, cách hiện trường 500 mét.
4. Joly gửi **task khẩn cấp** cho nhân sự X kèm địa chỉ cụ thể và chỉ đường Google Maps tự động.
5. Nhân sự X đến hiện trường trong vòng 5 phút, xử lý sự cố, báo cáo kết quả bằng ảnh chụp trên Joly.
6. Joly lưu toàn bộ log sự cố: thời gian báo, thời gian đến, thời gian hoàn thành, ảnh minh chứng.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Thời gian phản ứng | 30–60 phút | 5 phút |
| Sự cố khẩn cấp có lưu vết | 0% | 100% |

---

### Flow 3.5: Tính Toán Định Mức Và Báo Giá Khách Hàng Mới

**Tình huống:** Một toà nhà mới mời công ty đến khảo sát để báo giá dịch vụ vệ sinh và chăm sóc cảnh quan.

#### Cách làm truyền thống:

1. Nhân viên kinh doanh đến hiện trường đo đạc diện tích, đếm số tầng, số phòng vệ sinh.
2. Quay về văn phòng, mở file định mức cũ ra tính: bao nhiêu công nhân, bao nhiêu giờ, bao nhiêu hoá chất.
3. Tính chi phí nhân công, chi phí vật tư, cộng thêm lợi nhuận để ra giá báo.
4. Làm bảng báo giá trên Word hoặc Excel, gửi email khách hàng.
5. Quy trình này mất 2–3 ngày.

**Điểm đau:** Chậm, mất cơ hội vì đối thủ báo giá nhanh hơn. Tính sai định mức dẫn đến lỗ vốn.

#### Khi áp dụng Joly AI:

1. Nhân viên kinh doanh đo xong diện tích, nhập vào Joly: *"Cảnh quan 500m², nhiều cây cao. 3 tầng văn phòng, mỗi tầng 4 WC"*.
2. Joly khớp dữ liệu định mức đã cài đặt sẵn:
   - 500m² cảnh quan cần 2 công nhân × 4 tiếng, thuốc chống sâu X lít, máy cắt Y cái
   - 12 WC cần 1 công nhân × 2 tiếng, hoá chất Z lít
3. Joly tính toán chi phí: nhân công + vật tư + khấu hao máy + tỷ suất lợi nhuận chuẩn của công ty.
4. Joly tự động tạo bảng **Báo Giá chuyên nghiệp** dạng PDF với logo công ty, bảng kê chi tiết, điều khoản hợp đồng mẫu.
5. Joly gửi email báo giá cho khách hàng **ngay tại chỗ**, trước khi nhân viên kinh doanh rời khỏi hiện trường.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Thời gian báo giá | 2–3 ngày | 10 phút |
| Chính xác định mức | Tính tay, hay sai | Theo hệ thống chuẩn |
| Ấn tượng khách hàng | Bình thường | Rất cao (chuyên nghiệp, nhanh) |

---

## Phần 4: Xưởng Gia Công, Sản Xuất Sắt (Nhà Anh Sa)

**Đặc thù ngành:** Sản xuất theo đơn hàng, vật liệu sắt thép hao hụt lớn, cần quản lý phôi và bản vẽ chặt chẽ. Chạy theo tiến độ đơn hàng.

---

### Flow 4.1: Bóc Tách Khối Lượng Và Lên Báo Giá (Estimating)

**Tình huống:** Khách gửi bản vẽ cổng sắt và yêu cầu báo giá làm cổng lùa.

#### Cách làm truyền thống:

1. Chủ xưởng nhận bản vẽ từ khách qua Zalo hoặc email.
2. Đo đạc kích thước từng phần của cổng: khung chính bao nhiêu mét sắt hộp 40×80, nan dọc bao nhiêu thanh sắt 20×20.
3. Nhân số lượng với trọng lượng mét dài của từng loại sắt để ra tổng kg.
4. Tính thêm que hàn, sơn, phụ kiện (bánh xe, ray trượt).
5. Nhân với đơn giá sắt hiện tại (giá biến động theo ngày).
6. Cộng tiền công thợ, chi phí vận chuyển, lợi nhuận.
7. Làm bảng báo giá bằng tay trên Excel, gửi khách.

**Điểm đau:** Mất nửa ngày đến 1 ngày để tính 1 bản báo giá. Tính sai số mét sắt thì lỗ tiền. Giá sắt biến động mà dùng giá cũ thì lỗ thêm.

#### Khi áp dụng Joly AI:

1. Chủ xưởng gửi file thiết kế hoặc nhập số đo cơ bản: *"Cổng lùa rộng 4m, cao 2.2m, 2 cánh, có ray trượt"*.
2. Joly dựa trên hệ thống định mức đã cài đặt, tự động bóc tách thành phần vật tư:
   - Khung chính 40×80: 24 mét dài = 45.6 kg
   - Nan dọc 20×20: 40 thanh × 1.1 mét = 26.4 kg
   - Que hàn 3.2: 5 kg
   - Sơn chống rỉ: 2 lít
   - Bánh xe ray trượt: 1 bộ
3. Joly tự động cập nhật đơn giá sắt theo ngày (kết nối bảng giá nhà cung cấp hoặc nhập thủ công).
4. Joly tính: Tiền vật tư + Tiền công thợ (theo định mức giờ công) + Khấu hao máy (máy cắt, máy hàn) + Tỷ suất lợi nhuận.
5. Joly xuất bản **Báo Giá chuyên nghiệp** kèm bảng tiến độ thanh toán (đặt cọc 50%, thanh toán 50% khi giao) và gửi Zalo cho khách ngay.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Thời gian báo giá | 1 ngày | 15 phút |
| Độ chính xác bóc tách | Tính tay, hay sai | Theo định mức hệ thống |
| Cập nhật giá sắt | Dùng giá cũ, dễ lỗ | Cập nhật theo ngày |

---

### Flow 4.2: Quản Lý Hao Hụt Và Nhập/Xuất Kho Thép (Material Tracking)

**Tình huống:** Xưởng vừa nhập 5 tấn sắt V từ nhà cung cấp. Cần ghi nhận nhập kho và theo dõi sử dụng cho từng đơn hàng.

#### Cách làm truyền thống:

1. Xe chở sắt đến, quản lý kho đếm và cân trọng lượng.
2. Ghi phiếu nhập kho bằng tay vào sổ.
3. Khi thợ cần sắt làm đơn hàng, tự cắt tự lấy, không ghi chép.
4. Sắt dư cắt xong vứt xó góc xưởng.
5. Cuối tháng kiểm kê, số liệu tồn kho luôn sai lệch so với thực tế. Không biết sắt mất ở đâu.

**Điểm đau:** Thất thoát nguyên vật liệu nghiêm trọng. Không biết tỷ lệ hao hụt của từng đơn hàng. Số liệu kho không bao giờ chính xác.

#### Khi áp dụng Joly AI:

1. Quản lý kho dùng smartphone chụp ảnh phiếu nhập hoặc đọc giọng nói: *"Vừa nhập 5 tấn sắt V từ nhà cung cấp Hoà Phát"*.
2. Joly nghe, nhận diện thông tin và tự động cập nhật kho:
   - Sắt V tăng 5,000 kg
   - Nhà cung cấp: Hoà Phát
   - Ngày nhập: hôm nay
3. Khi thợ cắt sắt cho đơn hàng, quản lý ghi nhận: *"Xuất 100 kg sắt V cho đơn hàng Cổng sắt anh Tuấn"*.
4. Joly tự động trừ kho và gán chi phí vật tư vào đơn hàng tương ứng.
5. Khi đơn hàng hoàn thành, Joly tính: Xuất 100 kg, thành phẩm dùng được 90 kg, hao hụt 10 kg (10%). So sánh với định mức hao hụt cho phép (ví dụ 8%). Nếu vượt định mức, Joly cảnh báo: *"Đơn hàng Cổng sắt anh Tuấn hao hụt 10%, vượt định mức 2%. Kiểm tra lại"*.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Tồn kho chính xác | Cuối tháng, hay sai | Thời gian thực, chính xác |
| Phát hiện thất thoát | Cuối tháng | Ngay khi xảy ra |
| Tỷ lệ hao hụt | Không biết | Chính xác đến từng đơn hàng |

---

### Flow 4.3: Theo Dõi Tiến Độ Từng Công Đoạn Tại Xưởng (Production Routing)

**Tình huống:** Đơn hàng lan can cho khách đang ở bước nào trong quy trình sản xuất. Chủ xưởng muốn biết mà không cần chạy xuống xưởng hỏi.

#### Cách làm truyền thống:

1. Chủ xưởng phải đi xuống tận xưởng hỏi từng thợ: *"Cái lan can bao giờ xong?"*.
2. Thợ trả lời ước lượng, thường không chính xác.
3. Không có công cụ nào ghi nhận đơn hàng đang ở khâu nào.
4. Khách hàng gọi hỏi tiến độ, chủ xưởng không trả lời được chính xác.

**Điểm đau:** Không nhìn thấy tiến độ. Khách hàng mất niềm tin. Nút thắt cổ chai không được phát hiện sớm.

#### Khi áp dụng Joly AI:

1. Tại mỗi khu vực trong xưởng (Cắt → Hàn → Sơn/Sấy), dán 1 mã **QR Code**.
2. Khi sắt được cắt xong cho đơn hàng X, thợ dùng điện thoại quét QR khu vực Cắt và chọn đơn hàng X. Joly ghi nhận: **Đơn X hoàn thành khâu Cắt**.
3. Hệ thống tự động cập nhật thanh tiến độ: Đơn X đang ở bước 1/3 (33%). Hiển thị trên dashboard của chủ xưởng.
4. Khi thợ hàn xong, quét QR khu vực Hàn. Tiến độ cập nhật lên 2/3 (66%).
5. Khi sơn xong và sấy khô, quét QR khâu cuối. Tiến độ lên 3/3 (100%). Joly tự động báo: *"Đơn hàng Lan can cho khách A đã hoàn thành. Sẵn sàng giao hàng"*.
6. Chủ xưởng ngồi ở nhà cũng nhìn thấy trên điện thoại đơn hàng nào đang kẹt ở khâu nào.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Theo dõi tiến độ | Phải chạy xuống xưởng hỏi | Trên điện thoại, thời gian thực |
| Phát hiện nút thắt cổ chai | Không | Tự động cảnh báo |
| Trả lời khách về ngày giao | Ước lượng | Chính xác |

---

### Flow 4.4: Điều Phối Xe Giao Hàng Và Lắp Đặt Công Trình

**Tình huống:** Đơn hàng cổng sắt đã hoàn thành, cần book xe tải và đội thợ lắp đặt đến công trình.

#### Cách làm truyền thống:

1. Chủ xưởng gọi tài xế quen hoặc book xe Lalamove.
2. Gọi đội thợ lắp đặt báo ngày giờ và địa chỉ công trình.
3. Thường bị lệch set giờ vì tài xế đến mà thợ chưa sẵn sàng, hoặc ngược lại.
4. Giao hàng xong, không có biên bản bàn giao cụ thể.

**Điểm đau:** Phối hợp lệch set. Không có chứng từ bàn giao. Khách hàng phàn nàn giao trễ.

#### Khi áp dụng Joly AI:

1. Khi tiến độ khâu cuối (Sơn/Sấy) báo xong 80%, Joly tự động gửi cảnh báo: *"Đơn hàng X sắp hoàn thành. Cần chuẩn bị giao hàng"*.
2. Joly tự động gửi tin nhắn cho đội xe (hoặc book Lalamove qua API) và đội thợ lắp đặt: *"Sáng mai 8h giao hàng đơn X đến địa chỉ Quận 2. Tài xế anh A, thợ lắp đặt anh B và anh C"*.
3. Joly tự động tạo **Biên bản bàn giao điện tử** gồm: tên đơn hàng, số lượng món hàng, tình trạng (có ảnh chụp), chữ ký điện tử của khách hàng và đội giao.
4. Sau khi khách hàng ký xác nhận, Joly tự động cập nhật trạng thái đơn hàng thành **Đã giao thành công** và ghim vào sổ công nợ.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Giao hàng đúng hẹn | Hay lệch | Lên lịch tự động |
| Biên bản bàn giao | Không có | Điện tử, có ảnh + chữ ký |
| Đồng bộ công nợ | Thủ công | Tự động khi giao thành công |

---

### Flow 4.5: Theo Dõi Công Nợ Khách Hàng B2B Và Quyết Toán

**Tình huống:** Chủ thầu A đã nhận cổng sắt từ 2 tháng trước nhưng chưa thanh toán đợt 2. Cần nhắc nợ và đối soát.

#### Cách làm truyền thống:

1. Cuối năm chủ xưởng mở sổ ghi nợ ra đối soát, xem ai còn nợ bao nhiêu.
2. Gọi điện hoặc nhắn tin nhắc nợ từng khách một.
3. Một số khách trả một phần, chủ xưởng không ghi nhận kịp thời.
4. Làm tiếp đơn mới cho khách đang nợ cũ vì sợ mất mối quan hệ.

**Điểm đau:** Không biết tổng nợ ở đâu. Quên nhắc nợ. Tiếp tục làm cho khách nợ cũ, rủi ro thêm.

#### Khi áp dụng Joly AI:

1. Khi mỗi đơn hàng hoàn thành và bàn giao, Joly tự động ghim công nợ vào hồ sơ khách hàng: **Khách A nợ 50 triệu, hạn thanh toán ngày X**.
2. Đến hạn thanh toán, Joly tự động soạn email và tin nhắn Zalo gửi kế toán bên nhà thầu với nội dung lịch sự: *"Kính gửi anh/chị, đơn hàng Cổng sắt đã bàn giao ngày XY. Số tiền còn lại 50 triệu, xin vui lòng thanh toán trước ngày Z. Trân trọng!"*.
3. Khách thanh toán một phần (ví dụ 30 triệu), Joly tự động cập nhật **số nợ còn lại 20 triệu**.
4. Nếu khách nợ quá hạn 30 ngày, Joly cảnh báo chủ xưởng: *"Khách A đang nợ quá hạn 50 triệu. Đề xuất tạm ngưng sản xuất đơn mới cho khách này"*.
5. Chủ xưởng có thể hỏi Joly bất kỳ lúc nào: *"Tổng nợ của tất cả khách hàng hiện tại là bao nhiêu?"* và nhận được câu trả lời chính xác trong 3 giây.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Quên nhắc nợ | Thường xuyên | 0% (tự động) |
| Công nợ realtime | Cuối năm mới biết | Chính xác đến từng đồng |
| Cảnh báo khách nợ quá hạn | Không có | Tự động, giảm rủi ro |

---

## Phần 5: Phân Phối Linh/Phụ Kiện Điện Thoại (Nhà Sếp Minh)

**Đặc thù ngành:** Số lượng mã hàng (SKU) khổng lồ, giá biến động theo ngày, mạng lưới phân phối đại lý sỉ lẻ chằng chịt.

---

### Flow 5.1: Nhập Hàng Từ Nhà Sản Xuất (Procurement)

**Tình huống:** Tồn kho ốp lưng iPhone 16 Pro Max đang giáp hết, cần đặt hàng từ đối tác Trung Quốc.

#### Cách làm truyền thống:

1. Nhân viên kho đếm tồn kho và báo khi gần hết.
2. Sếp Minh làm bảng Excel đặt hàng với số lượng ước lượng.
3. Gửi đơn đặt hàng (PO) qua WeChat hoặc email cho đối tác TQ.
4. Đối tác xác nhận giá và thời gian giao. Sếp Minh chuyển tiền cọc.
5. Hàng về, kiểm đếm thủ công và nhập kho.

**Điểm đau:** Đặt hàng theo cảm tính, không dựa trên dữ liệu bán hàng thực tế. Thường đặt thừa hoặc đặt thiếu. Không có cảnh báo tự động khi sắp hết hàng.

#### Khi áp dụng Joly AI:

1. Joly liên tục phân tích lịch sử bán hàng và tồn kho theo thời gian thực.
2. Joly phát hiện: *"Ốp lưng iPhone 16 Pro Max chỉ còn 45 cái, đủ bán 5 ngày nữa. Tốc độ bán trung bình 9 cái/ngày"*.
3. Joly tự động đề xuất PO với số lượng tối ưu dựa trên xu hướng bán: *"Đề xuất nhập 500 cái, đủ bán 55 ngày. Giá nhập tham khảo 25,000 VND/cái từ đối tác Hoa Thanh"*.
4. Sếp Minh xem xét, chỉnh sửa nếu cần và bấm **Duyệt**.
5. Joly tự động gửi PO cho đối tác qua email hoặc WeChat với nội dung chuyên nghiệp.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Hết hàng bất ngờ | Thường xuyên | 0% (cảnh báo tự động) |
| Đặt hàng theo dữ liệu | Cảm tính | Phân tích xu hướng bán |
| Thời gian làm PO | 2 tiếng | 5 phút |

---

### Flow 5.2: Xử Lý Đơn Hàng Bán Sỉ Từ Đại Lý (Wholesale Order Processing)

**Tình huống:** Đại lý anh Nghĩa Q5 gửi tin nhắn đặt hàng: *"Lấy a 50 ốp ip14 promax, 20 cục sạc 20W, 10 cáp type C nha em"*.

#### Cách làm truyền thống:

1. Nhân viên sale đọc tin nhắn đại lý trên Facebook hoặc Zalo.
2. Dịch tên sản phẩm từ ngôn ngữ hàng ngày sang mã sản phẩm: "ốp ip14 promax" là mã SP-OP-IP14PM.
3. Kiểm tra tồn kho từng mã hàng.
4. Nhập đơn hàng vào phần mềm KiotViet hoặc Haravan.
5. Tính tiền, áp chiết khấu cho đại lý, gửi lại bill xác nhận.
6. Đóng gói và book vận chuyển.

**Điểm đau:** Mất thời gian parsing tin nhắn đại lý (họ viết tắt, viết sai chính tả). Nhập sai mã hàng. Quên áp chiết khấu đúng tier.

#### Khi áp dụng Joly AI:

1. Đại lý gửi tin nhắn trên Zalo: *"Lấy a 50 ốp ip14 promax, 20 cục sạc 20W nha em"*.
2. Joly tự động **parsing tin nhắn**, nhận diện:
   - "ốp ip14 promax" = Mã SP-OP-IP14PM (Ốp lưng iPhone 14 Pro Max), số lượng 50
   - "cục sạc 20W" = Mã SP-SAC-20W (Củ sạc nhanh 20W), số lượng 20
3. Joly kiểm tra tồn kho tự động. Nếu đủ hàng, Joly tạo đơn hàng nháp trên hệ thống.
4. Joly nhận diện đại lý anh Nghĩa Q5 thuộc **tier VIP**, tự động áp chiết khấu 30%.
5. Joly gửi lại tin nhắn xác nhận: *"Đã lên đơn cho anh Nghĩa: 50 ốp IP14PM + 20 sạc 20W = 3.5 triệu (đã trừ CK 30%). Em book ship GHTK nhé anh?"*.
6. Đại lý xác nhận, Joly tự động book vận chuyển và in nhãn giao hàng.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Thời gian xử lý đơn | 15 phút | 1 phút |
| Sai sót dịch mã sản phẩm | Thường xuyên | 0% |
| Áp sai chiết khấu | Hay quên | Tự động theo tier |

---

### Flow 5.3: Quản Lý Chính Sách Chiết Khấu Và Công Nợ Đại Lý

**Tình huống:** Đại lý anh Nghĩa Q5 là khách VIP nhưng đang nợ 50 triệu quá hạn. Cần quyết định có chốt đơn mới cho anh ấy không.

#### Cách làm truyền thống:

1. Kế toán kiểm tra sổ công nợ: phát hiện anh Nghĩa nợ 50 triệu quá hạn.
2. Báo Sếp Minh. Sếp Minh phải cân nhắc giữa việc giữ mối quan hệ và rủi ro tài chính.
3. Thường thì ân nhượng và tiếp tục cho nợ vì sợ mất khách.

**Điểm đau:** Không có policy tự động. Quyết định theo cảm tính. Công nợ ngày càng phình to.

#### Khi áp dụng Joly AI:

1. Khi Joly nhận diện đại lý anh Nghĩa Q5 đặt đơn mới, Joly tự động **check công nợ**.
2. Joly phát hiện: *"Anh Nghĩa đang nợ 50 triệu quá hạn 15 ngày"*.
3. Theo policy đã cài đặt (ví dụ: nợ quá hạn trên 30 ngày thì tạm hold đơn mới), Joly cảnh báo: *"Sếp Minh ơi, anh Nghĩa đang nợ 50 triệu quá hạn 15 ngày. Anh có muốn tạm hold đơn mới này không?"*.
4. Sếp Minh quyết định: **Duyệt đơn** (Joly ghi nhận ngoại lệ) hoặc **Hold đơn** (Joly báo đại lý thu xếp nợ cũ trước).

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Đơn hàng được check công nợ trước | Hiếm khi | 100% |
| Rủi ro tài chính | Cao (theo cảm tính) | Giảm (có cảnh báo tự động) |
| Sếp vẫn làm chủ quyết định | — | Joly chỉ cảnh báo + đề xuất |

---

### Flow 5.4: Quy Trình Nhận/Trả Bảo Hành Lỗi (RMA)

**Tình huống:** Đại lý báo có 20 cái cáp sạc bị lỗi, muốn trả bảo hành.

#### Cách làm truyền thống:

1. Đại lý mang hàng lỗi ra cửa hàng hoặc gửi bưu điện.
2. Nhân viên kiểm tra từng cái xem có phải hàng công ty phân phối không.
3. Ghi sổ tay: 20 cái cáp sạc lỗi, đại lý X, ngày Y.
4. Gửi hàng lỗi về nhà cung cấp. Đợi nhà cung cấp xác nhận và đền bù.
5. Làm phiếu ghi nợ hoặc trừ vào công nợ đại lý tháng sau.

**Điểm đau:** Không có hệ thống tracking hàng lỗi. Không biết hàng này có phải của mình không (hàng nhái tràn lan). Mất thời gian đối soát.

#### Khi áp dụng Joly AI:

1. Đại lý báo hàng lỗi qua Zalo. Joly gửi **link form bảo hành**.
2. Đại lý quét mã vạch hoặc nhập mã sản phẩm. Joly tự động xác minh: mã này có trong hệ thống, thuộc lô hàng nhập ngày X, còn trong thời hạn bảo hành.
3. Joly tạo **phiếu bảo hành điện tử**, ghi nhận: Đại lý nào, mã sản phẩm nào, số lượng lỗi bao nhiêu, ngày báo.
4. Joly tự động tạo phiếu gửi hàng lỗi về nhà cung cấp và theo dõi trạng thái.
5. Khi nhà cung cấp xác nhận đền bù, Joly tự động **cấn trừ vào công nợ đại lý tháng sau**: *"Đã trừ 500,000 VND tiền bảo hành vào công nợ tháng 4 của đại lý X"*.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Hàng giả lẫn vào bảo hành | Có | 0% (kiểm tra mã hệ thống) |
| Quy trình minh bạch | Không | Cả 2 bên đều theo dõi được |
| Cấn trừ công nợ | Kế toán làm tay | Tự động |

---

### Flow 5.5: Báo Cáo Xu Hướng Hàng Tồn (Trend Report & Dead Stock Alert)

**Tình huống:** Cuối quý, Sếp Minh muốn biết mã hàng nào bán chạy, mã hàng nào đang ôm vốn.

#### Cách làm truyền thống:

1. Kế toán xuất dữ liệu bán hàng từ KiotViet.
2. Làm pivot table trên Excel để phân loại hàng bán chạy và hàng bán chậm.
3. Báo cáo thường bị trễ 1 tuần và khó đọc.

**Điểm đau:** Báo cáo chậm. Khó đọc. Không có gợi ý hành động cụ thể.

#### Khi áp dụng Joly AI:

1. Mỗi tuần, Joly tự động phân tích dữ liệu bán hàng và tồn kho.
2. Joly gửi báo cáo trực quan:
   - **Top 5 mã bán chạy nhất tuần này:** Ốp iPhone 16 PM (bán 320 cái, tăng 15% so với tuần trước)
   - **Top 5 mã bán chậm nhất, đang ôm vốn:** Cường lực iPhone 13 (tồn 2,000 cái, 90 ngày không bán được cái nào, giam vốn 40 triệu)
3. Joly đề xuất hành động cụ thể: *"Gợi ý mở chương trình xả kho Cường lực IP13: Sale 50% và bán kèm sản phẩm hot"*.
4. Joly dự báo xu hướng: *"iPhone 16 đang là model hot. Nên tăng tồn kho ốp lưng và phụ kiện dòng này lên 150% so với hiện tại"*.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Báo cáo xu hướng | Cuối quý, trễ | Tự động mỗi tuần |
| Phát hiện hàng tồn chết | Chậm | Cảnh báo ngay khi 60 ngày không bán |
| Gợi ý hành động | Không có | Cụ thể (xả kho, tăng tồn) |

---

## Phần 6: Gia Công Kính Nhôm, Cửa Kính (LuxSlim)

**Đặc thù ngành:** Sản phẩm mang tính Custom (cá nhân hoá, may đo theo kích thước nhà từng khách), yêu cầu độ chính xác 100% khi sản xuất.

---

### Flow 6.1: Khảo Sát Hiện Trường Và Số Hoá Dữ Liệu

**Tình huống:** Kỹ thuật viên đi đo kích thước cửa nhôm cho nhà khách hàng mới.

#### Cách làm truyền thống:

1. Kỹ thuật viên xuống nhà khách, dùng thước đo lần lượt từng vị trí cửa.
2. Ghi số đo vào quyển sổ tay: *"Cửa phòng khách Rộng 1.2m Cao 2.1m hệ nhôm Xingfa"*.
3. Quay về văn phòng ném quyển sổ cho bộ phận thiết kế.
4. Bộ phận thiết kế đọc sổ tay (thường khó đọc chữ viết tay) và vẽ lại trên máy tính.
5. Nếu đọc sai kích thước (ví dụ 1.2m thành 1.3m), cắt nhôm sai, **lỗ cả mảnh kính tiền triệu**.

**Điểm đau:** Thông tin truyền từ sổ tay sang máy tính dễ sai sót. Chữ viết tay khó đọc. Một sai sót nhỏ dẫn đến lỗ tiền.

#### Khi áp dụng Joly AI:

1. Kỹ thuật viên xuống hiện trường, mở **form điện tử trên điện thoại** do Joly cung cấp.
2. Nhập trực tiếp: Vị trí (Phòng khách), Chiều rộng 1.2m, Chiều cao 2.1m, Hệ nhôm Xingfa, Loại kính cường lực 10mm.
3. Joly tự động **validate** (kiểm tra logic): Nếu Rộng 1.2m và Cao 2.1m, kính cường lực phải dùng ngàm trợ lực. Joly hỏi: *"Có áp dụng ngàm trợ lực không?"*. Tránh sai sót kỹ thuật.
4. Dữ liệu từ form điện thoại được đẩy thẳng về server xưởng thiết kế. Không cần quyển sổ tay.
5. Bộ phận thiết kế nhận dữ liệu chính xác, bắt đầu vẽ ngay không cần đợi kỹ thuật viên quay về.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Sai sót do đọc chữ viết tay | Thường xuyên | 0% |
| Thời gian chuyển dữ liệu | Nửa ngày (đợi người về) | 0 (realtime) |
| Phát hiện sai sót kỹ thuật | Khi cắt nhôm (quá trễ) | Tại hiện trường (validate) |

---

### Flow 6.2: Tối Ưu Hoá Đường Cắt Nhôm Tự Động (Optimize Nesting)

**Tình huống:** Có 10 đơn hàng cần cắt nhôm từ 1 lô nhôm thanh dài 6 mét. Cần sắp xếp cách cắt để ít phôi nhôm nhất.

#### Cách làm truyền thống:

1. Thợ cắt nhìn bản vẽ từng đơn và cắt lần lượt.
2. Cắt xong đơn A còn dư 0.8m nhôm, vứt đi. Cắt đơn B lại cần đoạn 0.7m nhưng đã vứt mất đoạn thừa của đơn A.
3. Tỷ lệ phôi nhôm lên tới 15–20%, lãng phí tiền triệu mỗi tháng.

**Điểm đau:** Cắt thủ công không tối ưu. Lãng phí nguyên vật liệu lớn.

#### Khi áp dụng Joly AI:

1. Joly nhận tất cả số đo từ 10 đơn hàng.
2. Joly tính toán **tối ưu hoá đường cắt** (Nesting Algorithm): Sắp xếp các đoạn cắt của nhiều đơn hàng lên cùng 1 thanh nhôm 6m sao cho phần dư là ít nhất.
3. Ví dụ: Thanh 1 cắt cho đơn A (1.2m) + đơn B (0.7m) + đơn C (2.0m) + đơn D (1.8m) = 5.7m, chỉ dư 0.3m (5% phôi). Thay vì cắt riêng lẻ thì dư 15% phôi.
4. Joly xuất bản **hướng dẫn cắt chi tiết** cho thợ: Thanh 1 cắt vị trí nào, cho đơn hàng nào.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Tỷ lệ phôi nhôm | 15–20% | 3–5% |
| Tiết kiệm nguyên liệu/tháng | — | Hàng chục triệu đồng |

---

### Flow 6.3: Update Báo Cáo Tiến Độ Tới Khách Hàng (Customer Progress)

**Tình huống:** Chủ nhà giục liên tục: *"Bao giờ thì mang cửa nhôm sang em ơi, nhà lạnh quá!"*.

#### Cách làm truyền thống:

1. Chủ nhà gọi điện hỏi. Nhân viên sale phải gọi lại xưởng hỏi.
2. Xưởng trả lời chung chung: *"Đang làm, vài ngày nữa"*.
3. Khách hàng không hài lòng vì không biết cụ thể.

**Điểm đau:** Khách hàng mất niềm tin. Nhân viên sale mất thời gian làm cầu nối.

#### Khi áp dụng Joly AI:

1. Mỗi khi xưởng hoàn thành xong một công đoạn (cắt nhôm → lắp ráp → dán kính → sấy keo), Joly tự động cập nhật tiến độ.
2. Joly tự động gửi tin nhắn **Zalo ZNS** cho chủ nhà: *"Kính phòng tắm khu Master của anh/chị đã gia công xong, hiện đang cho ráo keo. Dự kiến ngày mốt 8h sáng đội thợ sẽ lắp đặt"*.
3. Khách hàng nhận được cập nhật giống như theo dõi đơn hàng Shopee, cảm thấy yên tâm và chuyên nghiệp.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Cuộc gọi hỏi tiến độ từ khách | Rất nhiều | Giảm 90% |
| Trải nghiệm khách hàng | Bực bội | Yên tâm, chuyên nghiệp |
| Tỷ lệ giới thiệu khách mới | Thấp | Tăng cao |

---

### Flow 6.4: Điều Phối Thi Công Lắp Đặt (Installation Dispatch)

**Tình huống:** Cửa kính đã sản xuất xong, cần điều đội thợ và xe tải đến nhà khách lắp đặt.

#### Cách làm truyền thống:

1. Quản lý gọi thợ lắp đặt báo ngày giờ và địa chỉ.
2. Thợ đi làm, phát hiện thiếu ốc vít hoặc gioăng cao su. Chạy về kho lấy, mất nửa ngày.
3. Giao xong không có biên bản bàn giao chính thức.

**Điểm đau:** Thiếu phụ kiện khi đi lắp. Mất thời gian chạy đi chạy lại. Không có biên bản bàn giao.

#### Khi áp dụng Joly AI:

1. Khi lệnh xuất xưởng được tạo, Joly tự động đính kèm 1 **Check-list phụ kiện** dựa trên loại cửa:
   - Cửa trượt 2 cánh cần: Bản lề thuỷ lực 2 cái, Ke góc 4 cái, Gioăng cao su 5 mét, Ốc vít M8 20 con
2. Thợ dùng điện thoại kiểm tra từng món trong check-list trước khi bốc hàng lên xe. **Khớp đủ mới cho xuất phát**.
3. Joly gửi **vị trí công trình** và số điện thoại thầu chính cho thợ qua Zalo.
4. Lắp đặt xong, thợ chụp ảnh và khách hàng **ký xác nhận trên form điện tử**. Joly lưu biên bản bàn giao điện tử.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Thiếu phụ kiện khi đi lắp | Thường xuyên | 0% |
| Biên bản bàn giao | Không có | Điện tử, có ảnh + chữ ký |

---

### Flow 6.5: Kích Hoạt Bảo Hành Điện Tử Và Cross-sell

**Tình huống:** Thi công xong, khách hàng cần được bảo hành 5 năm. Sau 6 tháng, cần bảo trì gioăng cao su.

#### Cách làm truyền thống:

1. Viết giấy bảo hành bằng tay, khách hàng cất giữ.
2. 6 tháng sau khách mất giấy, không biết có còn bảo hành không.
3. Công ty không có cách nào liên hệ lại khách hàng để bảo trì hoặc bán thêm sản phẩm mới.

**Điểm đau:** Mất giấy bảo hành. Không có kênh chăm sóc sau bán hàng. Mất cơ hội upsell.

#### Khi áp dụng Joly AI:

1. Thi công xong nghiệm thu, thợ dán 1 tem **QR Code siêu nhỏ** ở góc cửa kính.
2. Chủ nhà quét QR bằng điện thoại, Joly phản hồi: *"Chúc mừng nhà mới! Bộ cửa LuxSlim được kích hoạt bảo hành 5 năm tại đây. Mã bảo hành: LX-2026-0413"*.
3. Mỗi khi cần bảo hành, khách chỉ cần quét QR và mô tả vấn đề. Joly tự động tạo phiếu bảo hành và hẹn lịch kỹ thuật viên đến kiểm tra.
4. **6 tháng sau**, Joly tự động gửi tin nhắn chăm sóc: *"Anh/chị ơi, đã 6 tháng từ khi lắp cửa kính. Nên bảo trì gioăng cao su để đảm bảo độ kín. Anh/chị có muốn hẹn lịch bảo trì miễn phí không?"*.
5. Trong tin nhắn chăm sóc, Joly khéo léo giới thiệu sản phẩm mới: *"Nhân dịp này, LuxSlim vừa ra mắt Tủ gương Lavabo nhôm xước siêu đẹp. Anh/chị xem thử nhé!"*.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Bảo hành | Giấy tay, hay mất | Điện tử, không bao giờ mất |
| Chăm sóc sau bán hàng | Không có | Tự động mỗi 6 tháng |
| Cơ hội upsell sản phẩm mới | Bỏ lỡ | Cross-sell tự động |

---

## Phần 7: Sản Xuất Gia Công Quần Áo Thể Thao (SiV)

**Đặc thù ngành:** Chạy theo mùa và trend. Chuỗi cung ứng sợi vải → dệt → in → may ráp → đóng gói rất rối rắm. Sản phẩm mang tính cá nhân hoá cao (logo đội bóng, tên cầu thủ).

---

### Flow 7.1: Thiết Kế Rập Và Lên Mẫu (Sampling & BOM)

**Tình huống:** Đội bóng đá FC Alpha gửi hình mẫu áo đấu muốn đặt may 50 cái theo ý tưởng riêng.

#### Cách làm truyền thống:

1. Khách gửi hình ảnh tham khảo qua Zalo (thường là ảnh chụp từ mạng, chất lượng thấp).
2. Designer xem ảnh, vẽ lại mẫu thiết kế mới trên Corel hoặc Illustrator. Mất nửa ngày.
3. Designer tính tay: Cần bao nhiêu mét vải, loại vải gì, chỉ bao nhiêu, in gì (decal hay thêu).
4. Làm bảng báo giá gửi khách. Thường mất 1–2 ngày mới xong.

**Điểm đau:** Chậm báo giá mất khách. Tính sai BOM (Bill of Material) dẫn đến lỗ vốn.

#### Khi áp dụng Joly AI:

1. Khách gửi hình ảnh mẫu áo và mô tả: *"Áo đá bóng cổ tròn, in decal, vải thun lạnh, màu xanh đậm"*.
2. Joly phân tích hình ảnh và mô tả, tự động phân loại tag:
   - Loại vải: thun lạnh
   - Kiểu cổ: cổ tròn
   - Kỹ thuật in: decal
   - Màu sắc: xanh đậm
3. Joly dựa trên hệ thống định mức đã cài đặt, tự động lập **BOM nháp**:
   - 50 áo size M cần khoảng 75 mét vải thun lạnh
   - Chỉ may: 2 cuộn
   - Giấy in decal A3: 50 tờ
   - Giá thành: nhân công + khấu hao máy
4. Joly xuất bảng **Báo Giá Mẫu sơ bộ** gửi khách trong vòng 10 phút.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Thời gian báo giá mẫu | 1–2 ngày | 10 phút |
| Tính đúng BOM | Hay sai | Theo định mức hệ thống |

---

### Flow 7.2: Dự Báo Và Gom Đơn Sợi Vải (Material Sourcing Aggregation)

**Tình huống:** Tuần này có 15 đội bóng khác nhau đặt may áo chất Mè Nhuyễn màu Xanh Đen. Thay vì mua vải lẻ cho từng đơn, cần gom lại để mua sỉ giá rẻ hơn.

#### Cách làm truyền thống:

1. Kế toán xem từng đơn hàng để tính tổng số vải cần.
2. Cộng lại bằng tay: Đơn 1 cần 50m, đơn 2 cần 30m… cộng 15 đơn.
3. Liên hệ xưởng dệt hỏi giá sỉ cho tổng số kg vải.
4. Thường gom không đủ vì có đơn đến muộn hơn.

**Điểm đau:** Gom thiếu vì không có hệ thống tổng hợp tự động. Mua lẻ giá đắt hơn sỉ.

#### Khi áp dụng Joly AI:

1. Joly tự động tổng hợp trên hệ thống: Tuần này có 15 đơn hàng đều cần vải Mè Nhuyễn màu Xanh Đen. Tổng cộng cần **500 kg**.
2. Joly gom 15 đơn lẻ tẻ này thành **1 Lệnh Đặt Vải duy nhất** 500 kg gửi thẳng xưởng dệt/nhuộm.
3. Mua sỉ 500 kg giá rẻ hơn **15–20%** so với mua lẻ từng đơn.
4. Khi vải về, Joly tự động chia vải về từng đơn hàng theo số lượng đã tính.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Tiết kiệm chi phí nguyên liệu | — | 15–20% nhờ mua sỉ |
| Đồng màu vải giữa các đơn | Hay lệch (khác lô nhuộm) | Cùng lô nhuộm |
| Gom đơn | Thủ công, hay thiếu | Tự động, chính xác |

---

### Flow 7.3: Theo Dõi Chuyền May (Production Line Tracking)

**Tình huống:** Quản lý muốn biết chuyền may nào đang quá tải, chuyền nào đang rảnh để điều phối.

#### Cách làm truyền thống:

1. Quản lý đi từng chuyền may hỏi: *"Chuyền 1 đang làm gì? Còn bao nhiêu?"*.
2. Thợ trưởng chuyền trả lời ước lượng.
3. Quản lý ghi nhận và phân phối lại công việc bằng miệng.
4. Khâu kiểm tra chất lượng (KCS) phát hiện lỗi, báo cáo bằng miệng hoặc giấy.

**Điểm đau:** Không có data thời gian thực. Nút thắt cổ chai bị phát hiện trễ. Lỗi chất lượng không được ghi nhận hệ thống.

#### Khi áp dụng Joly AI:

1. Tại mỗi chuyền may (Cắt → May 1 kim → Vắt sổ → In pet → Đóng gói), dán mã QR hoặc dùng RFID.
2. Khi bó vải chuyển từ khâu Cắt sang khâu May, công nhân quét QR. Joly ghi nhận: **Đơn X đã qua khâu Cắt, đang ở khâu May**.
3. Joly hiện trên **Dashboard thời gian thực**: *"Chuyền May 1 Kim đang quá tải 150% (15 đơn đang chờ). Chuyền In Pet đang rảnh 30%"*.
4. Joly đề xuất: *"Chuyển 3 đơn từ Chuyền May 1 Kim sang Chuyền May 2 để cân bằng tải"*.
5. Khi KCS kiểm tra phát hiện áo bị lỗi (lệch đường chỉ, sai màu), báo cáo trên Joly. Joly tự động giảm số lượng Pass QC và báo lại đội Kinh doanh: *"Đơn X còn 48 áo đạt chuẩn thay vì 50 áo. Cần may bù 2 áo"*.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Trạng thái chuyền may | Đi hỏi từng chuyền | Dashboard thời gian thực |
| Cân bằng tải giữa chuyền | Không có | Tự động đề xuất |
| Lỗi chất lượng | Báo miệng | Ghi nhận hệ thống, phản hồi nhanh |

---

### Flow 7.4: Chia Size Và Đóng Gói Phân Luồng (Packaging & Fulfillment)

**Tình huống:** 50 áo đã may xong, cần phân theo size (3M, 5L, 1XL cho từng đội) và đóng gói đúng đơn hàng.

#### Cách làm truyền thống:

1. Nhân viên đóng gói nhìn danh sách đơn hàng (giấy hoặc Excel) để biết đơn này cần bao nhiêu áo size gì.
2. Nhặt tay từng áo, xem nhãn size, xếp vào túi.
3. Dễ nhầm size: Gửi M cho người đặt XL. Khách phàn nàn và trả hàng.
4. In nhãn vận chuyển bằng tay trên GHTK hoặc GHN.

**Điểm đau:** Nhầm size phổ biến. Mất thời gian nhặt tay. In nhãn vận chuyển thủ công.

#### Khi áp dụng Joly AI:

1. Áo may xong chạy qua máy quét barcode (hoặc nhân viên quét bằng tay).
2. Joly tự động đối chiếu: Áo này là size M, thuộc đơn hàng của đội FC Alpha (cần 3 áo M, 5 áo L, 1 áo XL).
3. Joly phát lệnh **in nhãn Shipping Label tự động** và dán lên túi nylon.
4. Hệ thống đóng gói **báo lỗi ngay** nếu dư hoặc thiếu 1 sản phẩm so với đơn hàng: *"Đơn FC Alpha còn thiếu 1 áo size XL. Chưa đủ điều kiện xuất"*.
5. Khi đơn đủ, Joly tự động kết nối chành xe và đẩy **mã vận đơn GHTK/GHN**.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Nhầm size | Thường xuyên | 0% (quét barcode đối chiếu) |
| In nhãn vận chuyển | Thủ công | Tự động |
| Cảnh báo thiếu/dư | Không có | Báo lỗi ngay trước khi xuất |

---

### Flow 7.5: Lưu Rập Điện Tử Và Chăm Sóc Re-order Tự Động

**Tình huống:** 1 năm sau, đội bóng FC Alpha quay lại muốn đặt thêm 30 áo mẫu mới nhưng giữ nguyên form cũ.

#### Cách làm truyền thống:

1. Đội bóng liên hệ lại. Nhân viên sale tìm file thiết kế cũ.
2. File Corel lưu đâu đó trong máy tính cũ, không tìm thấy.
3. Phải làm lại rập từ đầu, mất thời gian và chi phí.
4. Khách hàng thất vọng vì công ty không lưu thông tin cũ.

**Điểm đau:** Mất file thiết kế. Phải làm lại từ đầu. Mất khách hàng cũ.

#### Khi áp dụng Joly AI:

1. Toàn bộ file Corel, Illustrator, thông số form quần áo (cổ, vai, eo, dài tay theo từng size) được lưu trong **Customer Profile** trên hệ thống Joly.
2. **1 năm sau**, trước mùa Hè Giải Cúp phong trào, Joly chủ động gửi tin nhắn cho Captain của đội bóng: *"Anh Tùng ơi, mẫu Cúp Sài Gòn 2024 của đội anh bọn em nâng cấp chất vải mới siêu mát, anh muốn làm áo giải năm nay chỉ cần 'Say Yes', Joly lên đơn tự động nhé!"*.
3. Anh Tùng trả lời *"OK, nhưng đổi màu đỏ nhé"*. Joly tự động:
   - Lấy rập cũ ra, đổi màu thành đỏ
   - Tính lại BOM với chất vải mới
   - Xuất báo giá mới gửi anh Tùng xác nhận
4. Anh Tùng duyệt, Joly tạo đơn hàng và đẩy vào quy trình sản xuất tự động.

**KPI đo lường:**

| Chỉ số | Truyền thống | Joly AI |
|--------|-------------|---------|
| Mất file thiết kế | Thường xuyên | 0% (lưu đám mây) |
| Chủ động chăm sóc khách cũ | Không | Tự động nhắn trước mùa giải |
| Thời gian lên đơn re-order | 2 ngày | 5 phút |

---

## Tổng Kết: 3 Trụ Cột Giá Trị Xuyên Suốt 7 Ngành

| Trụ cột | Mô tả | Ví dụ minh hoạ |
|---------|-------|----------------|
| **Lắng Nghe Ngôn Ngữ Tự Nhiên** | Người dùng không cần học phần mềm phức tạp. Chỉ cần Nhắn Tin, Đọc Giọng Nói, Chụp Ảnh. Joly hiểu và hành động. | Cư dân nhắn "bồn cầu nghẹt" → Joly tạo Task tự động |
| **Hành Động Ngầm (Hidden Engine)** | Joly đứng ở giữa xử lý mọi sự lộn xộn: biến tin nhắn hỗn độn thành Đơn hàng, biến ảnh chụp thành Báo cáo nghiệm thu, biến số đo tay thành Lệnh sản xuất. | Đại lý chat "50 ốp ip14pm" → Joly tạo đơn hàng hoàn chỉnh |
| **Phản Hồi Lập Tức (Realtime Output)** | Kết xuất tự động Báo cáo Tối/Ngày/Tuần gửi thẳng cấp quản lý. Cảnh báo bất thường ngay khi xảy ra, không đợi cuối tháng. | Joly báo "Hao hụt sắt vượt định mức" ngay khi đơn hàng xong |

---

*Hết báo cáo.*
