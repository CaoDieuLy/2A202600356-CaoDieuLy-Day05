# 02-ux-exercise --- Vietnam Airlines Chatbot NEO

## Product

-   Tên: Vietnam Airlines Chatbot (NEO)
-   Mô tả: Trợ lý ảo hỗ trợ tra cứu chuyến bay, giá vé, hành lý, 24/7

------------------------------------------------------------------------

## Phần 2 --- 4 Paths

### Path 1 --- Khi AI đúng

-   Trả về giá vé cơ bản (HN → TPHCM từ \~1.551.000 VND)
-   Có thông tin rõ ràng, dễ hiểu

### Path 2 --- Khi AI không chắc

-   Hỏi lại thông tin (ngày đi, ngày về)
-   Nhưng hỏi dư thừa → gây friction

### Path 3 --- Khi AI sai (WEAKEST ❌)

**Case thực tế:**

User: "giá vé từ HN đến TPHCM trong tuần này"\
Bot: "NEO hiện chưa có thông tin..."\
Bot (lặp lại): "NEO hiện chưa có thông tin..."

→ ❌ Spam response\
→ ❌ Không có hướng xử lý tiếp\
→ ❌ Không đưa option

### Path 4 --- Khi user mất tin

-   Chỉ đưa hotline/email
-   Không có fallback UX tốt (chat người thật ngay)

------------------------------------------------------------------------

## Path yếu nhất: Path 3 (AI sai + spam)

------------------------------------------------------------------------

## Sketch

### AS-IS

```
User
│
├─ "thông tin chuyến bay Hà Nội → Milan từ 1/8/2025"
│
↓
Bot
│
├─ "Vui lòng cung cấp ngày khởi hành và ngày về"
│
↓
User (bị khựng)
│
├─ ??? (đã nói rồi mà?)
│
↓
Bot (spam tiếp)
│
├─ "Vui lòng tiếp tục tra cứu chuyến bay"
│
↓
💥 BREAK
(User mất kiên nhẫn / rời đi)
```

🔴 Điểm gãy ❌ Không hiểu context (ưu đãi + mốc thời gian)\
❌ Hỏi lại thông tin dư thừa\
❌ Double message (spam)\
❌ Không có hướng đi tiếp

👉 Khoanh: - "cung cấp ngày" - "tiếp tục tra cứu"

→ friction / dead-end

------------------------------------------------------------------------

### TO-BE

```
User
│
├─ "thông tin chuyến bay Hà Nội → Milan từ 1/8/2025"
│
↓
Bot (hiểu context + xác nhận nhẹ)
│
├─ "Bạn đang quan tâm vé ưu đãi Hà Nội → Milan từ 01/08 đúng không?"
│
↓
Bot (đưa lựa chọn)
│
├─ [1] Xem giá rẻ nhất tháng 8
├─ [2] Xem lịch bay
├─ [3] Đặt vé luôn
│
↓
User chọn (1)
│
↓
Bot
│
├─ Hiển thị:
│   • Ngày rẻ nhất 🔥
│   • Khoảng giá
│
├─ CTA: "Chọn ngày này để đặt vé?"
│
↓
User tiếp tục flow
```

🟢 Điểm cải thiện ✅ Hiểu intent gần đúng\
✅ Không bắt nhập lại\
✅ Có lựa chọn → giảm friction\
✅ Có CTA rõ ràng
