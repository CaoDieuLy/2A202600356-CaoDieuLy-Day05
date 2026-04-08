# Bài tập UX: phân tích sản phẩm AI thật

## Sản phẩm

- Sản phẩm: Vietnam Airlines - Chatbot NEO
- Kênh sử dụng: Website Vietnam Airlines
- AI feature: chatbot hỗ trợ khách hàng, trả lời FAQ về hành lý, check-in, đổi vé, hoàn vé, giấy tờ, Lotusmiles và điều hướng sang kênh hỗ trợ phù hợp

---

## Phần 1 - Khám phá

### Sản phẩm đang "marketing" AI feature như thế nào?

- NEO được định vị như một trợ lý hỗ trợ khách hàng 24/7, giúp hành khách tra cứu thông tin nhanh hơn mà không cần chờ tổng đài viên.
- Lời hứa chính là: user chỉ cần gõ câu hỏi tự nhiên, bot sẽ dẫn đến đúng policy hoặc đúng hướng dẫn thao tác.
- Kỳ vọng mà marketing tạo ra là trải nghiệm "hỏi gì đáp nấy", gần như ngay lập tức, đặc biệt cho các nhu cầu gấp trước chuyến bay.

### Nhận xét khi dùng thử

- NEO mạnh nhất ở các câu hỏi ngắn, một intent rõ ràng, đặc biệt là tra cứu giá vé cơ bản, tra cứu thông tin chuyến bay và tra cứu theo mã đặt chỗ/số vé.
- Bot phản hồi nhanh, thường gần như tức thì, tạo cảm giác hệ thống ổn định và dễ dùng.
- Điểm yếu xuất hiện khi câu hỏi có nhiều biến số hoặc diễn đạt hơi vòng, ví dụ có thêm mốc thời gian, ưu đãi, ngữ cảnh chuyến đi, hoặc khi user hỏi tiếp từ một câu trước đó.
- Khi không hiểu rõ, bot có xu hướng trả lời theo policy tổng quát, yêu cầu nhập lại thông tin, hoặc đẩy về link/menu thay vì làm rõ case của user.

---

## Phần 2 - Phân tích 4 paths

### 1. Khi AI đúng

- Tình huống: user hỏi "Hành lý xách tay được bao nhiêu kg?" hoặc "Check-in online trước bao lâu?"
- Hệ thống phản hồi gần như ngay lập tức, đưa ra câu trả lời ngắn gọn và có thể kèm điều hướng tới trang policy.
- User nhận được đúng thứ mình cần mà không phải chờ tổng đài viên hay tự đọc cả trang FAQ dài.
- Đây là path NEO làm tốt nhất vì bài toán rõ, ít rủi ro và intent dễ phân loại.

### 2. Khi AI không chắc

- Tình huống: user hỏi "Tôi bay nội địa nối chuyến quốc tế thì hành lý tính sao?" hoặc "Vé mua qua đại lý có đổi được không?"
- Bot thường không nói rõ là mình "không chắc", mà hay trả về câu trả lời chung cho policy liên quan.
- Với user, đây là vùng nguy hiểm vì câu trả lời nghe có vẻ hợp lý nhưng có thể không áp dụng đúng trường hợp cụ thể.
- Trong các ảnh chat, dấu hiệu "không chắc" còn thể hiện ở việc bot yêu cầu thêm dữ liệu khá máy móc như ngày đi/ngày về hoặc mã đặt chỗ, ngay cả khi user đã đưa một phần context từ trước.
- UX hiện tại chưa có bước hỏi làm rõ thông minh theo kiểu quick reply như: chuyến bay nào, mua qua kênh nào, đã check-in chưa, hạng vé gì.

### 3. Khi AI sai

- Case thể hiện rõ trong ảnh chat là: user hỏi giá vé theo tuần hoặc hỏi tiếp từ một ngữ cảnh trước đó, bot trả lời "NEO hiện chưa có thông tin..." rồi lặp lại gần như cùng một phản hồi nhiều lần.
- Một case khác là bot đang ở luồng tra cứu theo mã đặt chỗ/số vé nên kéo user trở về flow cũ, dù user đã chuyển sang hỏi chuyến bay/giá vé theo cách khác.
- User nhận ra bot sai hoặc lệch ý khi câu trả lời không khớp với điều mình đang hỏi, hoặc bot lặp lại phản hồi cũ mà không giúp tiến thêm bước nào.
- Recovery hiện tại còn nặng: user phải tự đổi cách diễn đạt, thử lại nhiều lần, hoặc bấm sang tư vấn viên.
- Đây là điểm gãy lớn nhất vì bot không chỉ "chưa hiểu", mà còn dễ tạo cảm giác spam, dead-end và bào mòn niềm tin rất nhanh.

### 4. Khi user mất niềm tin

- Tình huống: user hỏi 2-3 lần nhưng bot vẫn trả lời lệch ý hoặc quá chung chung.
- Khi đó user thường bỏ bot để gọi hotline, nhắn fanpage, hoặc tìm cách gặp nhân viên hỗ trợ.
- Fallback thực tế có tồn tại khá thường xuyên qua nút `Gặp tư vấn viên` kèm hotline/email.
- Tuy nhiên fallback này còn tĩnh, lặp lại và thiên về "mời liên hệ kênh khác" hơn là hand-off mượt ngay trong cùng luồng chat.
- Với các case khẩn cấp như "sắp bay trong vài tiếng", việc không đưa lối thoát rõ ràng khiến trust giảm rất nhanh.

---

## Path yếu nhất

### Path yếu nhất: Khi AI sai

- Nhìn từ các ảnh chat, điểm yếu rõ nhất không phải là bot chậm mà là bot dễ trả lời lệch intent, lặp phản hồi và đưa user vào ngõ cụt.
- Path "AI không chắc" vẫn có vấn đề, nhưng chủ yếu là bước đệm dẫn tới Path 3: khi bot hỏi lại máy móc hoặc thiếu hiểu context, rất dễ trượt sang trả lời sai hoặc lặp.
- Điểm gãy lớn nhất là user không được dẫn sang một bước xử lý tốt hơn, mà thường chỉ nhận thêm một câu trả lời lặp hoặc fallback tĩnh.
- Trong domain hàng không, kiểu sai này rất nguy hiểm vì user có thể bỏ cuộc, tự xử lý sai, hoặc mất thêm thời gian ngay trước chuyến bay.

---

## Gap giữa marketing và thực tế

- Marketing tạo cảm giác NEO là một trợ lý thông minh hiểu nhu cầu của khách và hỗ trợ được 24/7.
- Thực tế hiện tại, NEO giống một lớp FAQ thông minh + điều hướng nhanh hơn là một trợ lý hiểu sâu toàn bộ ngữ cảnh hội thoại.
- Gap lớn nhất là ở kỳ vọng: user nghĩ bot hiểu "trường hợp của tôi", trong khi bot chủ yếu mới xử lý tốt "policy chung".

---

## Phần 3 - Sketch "làm tốt hơn"

### As-is

- User nhập câu hỏi có nhiều ngữ cảnh trong một lần.
- Bot trả lời nhanh nhưng có thể yêu cầu nhập lại thông tin, trả lời theo policy chung, hoặc lặp lại một phản hồi cũ.
- User phải tự quyết định xem bot đang "không hiểu", "thiếu dữ liệu" hay "đang trả lời sai".
- Nếu không đúng, user quay lại gõ lại từ đầu, thử cách diễn đạt khác, hoặc bỏ bot.

### To-be

- Bước 1: Bot phân loại intent trước, xác định đây là FAQ đơn giản hay case có nhiều biến số.
- Bước 2: Nếu case phức tạp hoặc bot đang không chắc, bot hỏi làm rõ bằng quick replies thay vì đoán hoặc yêu cầu nhập lại chung chung.
- Ví dụ câu hỏi làm rõ:
  - Bạn bay nội địa hay quốc tế?
  - Bạn đã check-in chưa?
  - Vé mua qua website hay đại lý?
  - Bạn muốn đổi vé, đổi chỗ hay mua thêm hành lý?
- Bước 3: Sau khi có đủ context, bot mới trả lời policy tương ứng và gắn nhãn kiểu "Áp dụng cho trường hợp của bạn".
- Bước 4: Luôn hiển thị sẵn nút `Gặp nhân viên hỗ trợ`, `Câu trả lời này chưa đúng` và `Thử cách tra cứu khác`.
- Bước 5: Nếu user bấm `Câu trả lời này chưa đúng`, hệ thống tạo hand-off ngay hoặc chuyển sang luồng hỗ trợ tiếp theo thay vì bắt user gõ lại.

---

## Tại sao phương án mới tốt hơn?

- Giảm rủi ro user hiểu nhầm policy tổng quát thành hướng dẫn chính xác cho booking của mình.
- Khi bot không chắc, hệ thống thể hiện điều đó bằng hành vi hỏi thêm, thay vì trả lời bừa.
- Fallback sang người thật được đưa ra sớm hơn, đúng lúc hơn.
- User có thêm lựa chọn "thử cách tra cứu khác" thay vì bị mắc kẹt trong một flow sai.
- Đồng thời tạo ra learning signal tốt hơn từ các lần user bấm `Câu trả lời này chưa đúng` hoặc `Gặp nhân viên hỗ trợ`.

---

## Placeholder tài liệu ảnh

- Ảnh 1: screenshot màn hình khởi động của NEO
- Ảnh 2: screenshot một câu hỏi FAQ đơn giản mà NEO trả lời tốt
- Ảnh 3: screenshot một câu hỏi mà NEO trả lời lệch ý hoặc lặp phản hồi
- Ảnh 4: ảnh sketch giấy As-is / To-be

---

## Ghi chú nộp bài

- File này đã bao phủ đủ 4 paths, path yếu nhất và gap giữa marketing với trải nghiệm thực tế.
- Khi bổ sung ảnh, có thể chèn trực tiếp vào cuối file hoặc nộp kèm `sketch.jpg`.
- Nếu cần đưa vào đúng cấu trúc repo nộp bài, file này có thể đổi tên thành `canhan/ux-exercise/analysis.md`.
