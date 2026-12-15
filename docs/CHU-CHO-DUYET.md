# Chữ cho khách đang chờ chị Elise duyệt

Mỗi câu ở đây là bản nháp (tiếng Anh, đúng chữ khách sẽ thấy). Chưa duyệt thì phần chứa nó chưa "sẵn sàng". Chị duyệt
bằng cách nhắn số nhóm kèm chữ, ví dụ "G1 ok" hoặc "G2 sửa: …". Dòng nào chị đã duyệt: ghi ngày và chép nguyên văn tin
của chị, rồi chuyển xuống mục "Đã duyệt".

## G2. Trang trả tiền của Stripe (28/11/2026, nhánh `claude/cart-server`)
- Tên dòng hàng: "<tên món trên web> — <nhãn lựa chọn>" (chỉ tên món khi món không có lựa chọn).
- Phí ship: "US shipping" ($5.99) hoặc "Free US shipping" (từ $55).
- Ô ghi chú (không bắt buộc, tối đa 255 ký tự): "Personalization".

## G3. Nhãn lựa chọn của từng món
Bảng duyệt riêng: https://claude.ai/artifact/Sa9hA7gWVE4D5msHwxUJZ2 (dữ liệu: `server/catalog/options-review.json`
trên nhánh `claude/cart-checkout`). 17 món chỉ cần duyệt nhãn, 11 món cần chị quyết.

## G4. Ba trang chính sách
Bản nháp từ phiên Etsy-shop: `drafts/privacy-policy.md`, `drafts/terms-of-sale.md`, `drafts/returns-policy.md` trên
nhánh `claude/cart-checkout`. Ghi chú bàn giao của phiên đó nói chị đã duyệt nội dung trong chat của phiên đó ngày
28/11; bên này chưa thấy tin của chị, nên vẫn để chờ chị xác nhận khi đưa lên.

## G5. ĐÃ DUYỆT 15/12/2026 — Ba món mới từ Etsy (12/12/2026, `js/products.js`, nhánh `claude/cart-front` của purrlight-web)
Chị nhắn "ok đưa lên" cho 3 món. Chữ dưới đây em viết từ listing Etsy, chỉ lấy điều đã chắc; các chỗ Etsy còn ghi
"[FILL]" / "[CONFIRM]" (chất liệu búp bê thánh, móc khóa và nam châm của vòng ảnh) em bỏ ra. Ảnh: ảnh Etsy của chị,
cắt vuông (vòng ảnh dùng ảnh 5 vòng trên bàn gỗ, không dùng ảnh có mặt em bé).

**Crochet Saint & Rosary Gift Box** — Faith & Milestones, $47 (8 thánh, cùng giá), bán trong giỏ hàng
- A little crocheted saint and a one-decade rosary in a gift box, for a Confirmation, a godchild or a sponsor.
- Thân bài + 6 dòng chi tiết: cao ~12 cm; tràng hạt cotton bọc hạt gỗ, thánh giá hợp kim, dài 7–9.5 in; túi vải,
  thẻ cầu nguyện, thẻ gỗ, thiệp, hộp đen; ghi tên miễn phí; "A devotional keepsake for display. Contains small
  parts; not for children under 14"; gửi từ Pearland trong 2–4 ngày.

**Crochet Wreath Photo Ornament** — Heritage & Celebration, $11, KHÔNG bán trong giỏ (cần ảnh khách): nút Buy on Etsy
- A 3-inch crochet wreath with your photo under a clear glass dome, for the tree or a gift.
- Chi tiết: vòng ~3 in, ô ảnh ~1.5 in; gửi ảnh qua Etsy Messages trong 24 giờ; làm theo đơn, gửi 1–2 ngày sau khi
  nhận ảnh; có phần nhỏ và kính, tránh trẻ dưới 3 tuổi và thú cưng.

**Beret Bear Bag Charm** — Little Things, from $20 (Cocoa, Caramel, Yuki $20; bộ 2 $38; bộ 3 $56), bán trong giỏ
- A fuzzy crochet bear in a knit beret and scarf, on a gold-tone clasp for a bag, backpack or keys.
- Chi tiết: cao ~10 cm; len xù, mắt nhựa, móc khóa mạ vàng; 1 con hoặc bộ 2–3; có phần nhỏ, không cho trẻ dưới 14;
  chỉ lau nhẹ; gửi từ Pearland trong 1–2 ngày.

Em thấy listing Etsy của gấu ghi chưa khớp (chị nên sửa trên Etsy): mô tả nói Duo $36 / Trio $52 nhưng lựa chọn là
$38 / $56; mô tả gọi gấu trắng là "Snow" nhưng lựa chọn là "Yuki"; mô tả ghi "Hand-crocheted in the USA". Trên web em
không ghi nơi móc.

## G6. ĐÃ DUYỆT 12/12/2026 — Ảnh nhiều tấm trên trang món (12/12/2026, `js/main.js`, nhánh `claude/cart-checkout` của purrlight-web)
Chữ mới chỉ là chữ đọc cho người dùng đọc màn hình (khách thường không thấy):
- Nhóm ảnh nhỏ: "Photos of <tên món>"
- Mỗi ảnh nhỏ: "Photo 3 of 6"
- Ảnh lớn sau khi chọn ảnh nhỏ: "<tên món> — photo 3"
Nút lựa chọn dùng lại chữ cũ ("Options", "sold out", "Only N left"), không có chữ mới.

## Đã duyệt
- 27/11/2026: dòng ghi chú cuối trang xác nhận booth (`DESK_CONFIG.recordLine`), chị nhắn "Ok duyệt dòng chữ mới".
- 12/12/2026: G1 (toàn bộ chữ giỏ hàng dưới đây, kể cả 5 dòng thêm 11/12), chị nhắn "ok G1".
- 12/12/2026: G6 (chữ cho người đọc màn hình của dải ảnh trang món), chị nhắn "ok G6".
- 15/12/2026: G5 (3 món mới: Saint & Rosary Gift Box, Beret Bear Bag Charm, Wreath Photo Ornament), chị nhắn "ok đưa lên vẫn để giá như cũ": duyệt chữ, giữ giá bằng Etsy (không hạ $2).

### G1. Giỏ hàng trên web — ĐÃ DUYỆT 12/12/2026, chị nhắn "ok G1" (28/11/2026, `js/cart.js` mảng `T`, nhánh `claude/cart-front` của purrlight-web)

**Trang món**
- Add to Cart · Options · Choose one · `{label} — {price}` · `— sold out` · Choose an Option
- Only {n} left · Sold out for now
- Personalizing it? You'll type the details at checkout.
- Or buy it on Etsy · See it on Etsy

**Giỏ hàng (ngăn kéo và `cart.html`)**
- Your cart · Your cart is empty. · Shop All Pieces · Keep Browsing · One moment…
- {price} each · Remove · Subtotal · US shipping · Free
- {amount} away from free US shipping.
- Tax is worked out at checkout.
- Shipping and tax are worked out at checkout.
- Checkout · You'll pay on Stripe's checkout page.

**Thông báo**
- {name} is in your cart.
- That's the most of this piece we can add right now.
- Your cart is full. Please check out before adding more.
- Something in your cart is no longer available, so we took it out.
- We have {n} of {name} left, so we updated your cart.
- {name} just sold out. It is no longer in your total.
- We can hold {n} of {name} for this order, so we updated your cart.   (thêm 11/12)
- We can't hold that many of {name} together. Please lower one of the amounts.   (thêm 11/12)
- We can't hold all of {name} together. Please take one of them out.   (thêm 11/12)
- One order can hold up to {n} pieces. Please lower the amounts, then press Checkout again.   (thêm 11/12)
- US shipping for this order is now {price}. · US shipping for this order is now free.   (thêm 11/12)
- Some pieces just changed. Please look over your cart, then try again.
- {name} is now {price}. · Please look over the new total, then press Checkout again.
- Some prices just changed. Please refresh the page, then try again.
- Checkout is busy right now. Please try again in a minute.
- Checkout is closed for the moment. Every piece is also in our Etsy shop.
- We couldn't start checkout. Please try again in a moment. Every piece is also in our Etsy shop.
- We couldn't load your cart. Please refresh the page.

**Cho người dùng trình đọc màn hình**
- Cart, 1 item / Cart, {n} items · Close cart · Quantity · One fewer: {name} · One more: {name}

**`cart.html`**: tiêu đề "Your cart — Purrlight Studio" · mô tả "Your Purrlight Studio cart." · khi tắt JavaScript:
"The cart needs JavaScript. Every piece is also in our Etsy shop."

**`order/thanks.html`**: tiêu đề "Thank you — Purrlight Studio" · mô tả "Thank you for your Purrlight Studio order." ·
"Thank you. Your order is in." · "Look for your receipt in your email." · nút "Keep Browsing", "Home".
