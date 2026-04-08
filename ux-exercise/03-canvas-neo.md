# AI Product Canvas - NEO của Vietnam Airlines

---

## Canvas

|   | Value | Trust | Feasibility |
|---|-------|-------|-------------|
| **Câu hỏi guide** | User nào? Pain gì? AI giải quyết gì mà cách hiện tại không giải quyết được? | Khi AI sai thì user bị ảnh hưởng thế nào? User biết AI sai bằng cách nào? User sửa bằng cách nào? | Cost bao nhiêu/request? Latency bao lâu? Risk chính là gì? |
| **Trả lời** | **User:** Hành khách nội địa/quốc tế, khách sắp bay, khách cần hỗ trợ gấp ngoài giờ hành chính, hội viên Lotusmiles.<br><br>**Pain:** Chờ tổng đài lâu, khó tìm đúng policy trên website, khó tra cứu giá vé/chuyến bay theo cách tự nhiên, và dễ bị lạc giữa nhiều menu hoặc flow tra cứu khác nhau.<br><br>**AI giải quyết gì:** NEO giúp user hỏi bằng ngôn ngữ tự nhiên và nhận được câu trả lời/hướng dẫn gần như ngay lập tức. Từ evidence đã quan sát, giá trị mạnh nhất hiện tại nằm ở các tra cứu cơ bản như giá vé, thông tin chuyến bay, và tra cứu theo mã đặt chỗ/số vé. Giá trị lớn nhất không phải "biết hết mọi thứ", mà là rút ngắn thời gian từ câu hỏi đến đúng thông tin hoặc đúng kênh xử lý. | **Ảnh hưởng khi AI sai:** User có thể hiểu sai thông tin, mất thời gian thử lại nhiều lần, bỏ cuộc giữa chừng, hoặc chuyển sang kênh khác trong trạng thái bực bội. Trong các case sát giờ bay, việc lệch intent hoặc lặp phản hồi cũng tạo rủi ro thật cho trải nghiệm.<br><br>**User biết AI sai bằng cách:** Câu trả lời lạc đề, quá chung, lặp lại cùng một phản hồi, hoặc bot kéo user quay lại một flow cũ dù user đã đổi ý định truy vấn.<br><br>**User sửa bằng cách:** Gõ lại câu hỏi đơn giản hơn, đổi cách diễn đạt, thử menu khác, hoặc bấm nút `Gặp nhân viên hỗ trợ` để hand-off sang người thật. | **Cost/request:** Rẻ, vì bài toán hiện tại phù hợp với intent matching + retrieval + lớp trả lời định dạng lại, không nhất thiết cần LLM lớn cho mọi request.<br><br>**Latency:** Cần rất thấp, tốt nhất dưới 1-2 giây để user có cảm giác đây là công cụ hỗ trợ tức thời trước chuyến bay.<br><br>**Risk chính:** Trả lời sai policy; trả lời sai trường hợp áp dụng; bot bị loop "NEO chưa hiểu"; bot kéo user vào nhầm flow; user over-trust bot trong các case nhạy cảm. |

---

## Automation hay augmentation?

☐ Automation — AI làm thay, user không can thiệp

☑ Augmentation — AI gợi ý, user quyết định cuối cùng

**Justify:** Với các tác vụ tra cứu cơ bản như giá vé, thông tin chuyến bay, hoặc tra cứu theo mã đặt chỗ, NEO có thể trả lời khá gần với automation vì đầu ra chủ yếu là thông tin. Nhưng khi user chuyển sang các trường hợp có nhiều biến số hoặc có yếu tố giao dịch/quyết định, NEO chỉ nên đóng vai trò hướng dẫn luồng xử lý. AI có thể tóm tắt policy, chỉ đúng bước tiếp theo, hoặc điều hướng sang màn hình thao tác, nhưng quyết định xác nhận cuối cùng vẫn phải thuộc về user hoặc nhân viên hỗ trợ. Nếu để AI "làm thay" trong domain hàng không, chi phí sai sót và rủi ro pháp lý là quá lớn.

Gợi ý: nếu AI sai mà user không biết thì automation nguy hiểm, nên ưu tiên augmentation.

---

## Learning signal

| # | Câu hỏi | Trả lời |
|---|---------|---------|
| 1 | User correction đi vào đâu? | Đi vào chat logs và event logs. Các tín hiệu quan trọng gồm: user hỏi lại nhiều lần, đổi cách diễn đạt, bị mắc trong cùng một flow, hoặc bấm `Gặp nhân viên hỗ trợ`. Các transcript này sẽ được team Product/Data review để tìm luồng gãy, gán lại intent, cập nhật policy hoặc thêm bước làm rõ context. |
| 2 | Product thu signal gì để biết tốt lên hay tệ đi? | **Tín hiệu tường minh (Explicit):** CSAT, thumbs up/down, đánh giá cuối phiên chat.<br>**Tín hiệu ngầm định (Implicit):** tỷ lệ user tự giải quyết được mà không cần gọi tổng đài, tỷ lệ hand-off sang người thật, tỷ lệ hỏi lại cùng một vấn đề, tỷ lệ drop-off giữa chừng, số case bot bị loop, và số lần bot kéo user quay lại flow không phù hợp. |
| 3 | Data thuộc loại nào? ☑ User-specific · ☑ Domain-specific · ☐ Real-time · ☑ Human-judgment · ☐ Khác: ___ | Chủ yếu là dữ liệu domain-specific và user-specific: câu hỏi nghiệp vụ bay, policy của Vietnam Airlines, ngữ cảnh booking của khách, và log các flow mà user thường bị kẹt hoặc phải hỏi lại. Ngoài ra còn có human-judgment khi agent hoặc team nội bộ review transcript sai. |

**Có marginal value không?**  
Có, và khá lớn. Foundation model có thể biết kiến thức chung về hàng không, nhưng không biết chính xác policy nội bộ, thay đổi theo mùa, theo hạng vé, theo tuyến bay, hoặc trạng thái booking cụ thể của khách Vietnam Airlines. Dữ liệu hội thoại thật giữa khách và NEO giúp xây ra "data moat" về support flows: biết user thường kẹt ở đâu, intent nào hay nhầm, case nào cần hand-off sớm. Nếu trải nghiệm càng tốt, user càng dùng nhiều, và hệ thống càng thu thêm tín hiệu để cải thiện.

___

---

## Gợi ý triển khai cho NEO Plus

1. Tập trung trước vào các nhóm intent đã quan sát rõ từ thực tế dùng thử: giá vé, thông tin chuyến bay, tra cứu theo mã đặt chỗ/số vé, và các câu hỏi dẫn hướng sang flow phù hợp.
2. Với mỗi intent, thiết kế sẵn 3 lớp:
   - câu hỏi làm rõ context
   - câu trả lời/policy đúng nguồn
   - fallback sang người thật khi rủi ro cao
3. Ưu tiên sửa path "AI không chắc" và đặc biệt là "AI sai/lặp flow" trước path happy case, vì đây là chỗ trust bị bào mòn nhanh nhất.

---

*AI Product Canvas — Ngày 5 — VinUni A20 — AI Thực Chiến · 2026*
