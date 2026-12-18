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

## G7. Nhóm hàng mới và trang For Business — ĐÃ DUYỆT 16/12/2026 với chữ chị sửa: Merlin "Crochet cats of original design, made by hand: …", Little Things "Small pieces made by hand to accompany you: …", For Business "We make crochet fiber art and wooden, clay, ceramic and linen pieces by hand. …", mô tả Google "… made by hand in the USA and Vietnam." (em sửa nhẹ ngữ pháp; commit purrlight-web 06b6cc4) (15/12/2026, `js/products.js` CATEGORIES và `business.html`, nhánh `claude/cart-checkout` của purrlight-web)
Xem trên bản xem thử: trang Shop, từng trang nhóm (bấm ô nhóm ở trang chủ), và trang For Business (menu trên cùng).

**Tên nhóm và câu giới thiệu** (câu này cũng là mô tả Google hiện dưới tên trang):
- Merlin's World & His Friends: "Crochet cats made by hand in small batches: Maine Coon, Siamese, Calico, Ginger Tabby, British Shorthair and White. Merlin's friends."
- Storybook & Heritage: "Hand-crocheted dolls from classic stories and American history: a red-braid trio, Elizabeth & Darcy, Elinor & Edward, George Washington, plus a Christmas elf."
- Faith & Milestones: "Keepsakes for christenings and days of faith: a lace and satin christening gown set, a decade rosary charm, Saint Joan of Arc and a saint gift box."
- Little Things: "Small pieces made by hand to carry along: a linen pocket doll and a beret bear, each made to clip onto a bag."
- Custom & Personalized: "Made for you: your pet or your soccer player crocheted from your photos, a photo ornament, a bride and groom in your colors, and an angel portrait doll."
- Feelings & Calm: "Knitted and crocheted companions for quiet moments: a large horse and giraffe, a sheep, a daisy duck, four animal friends, feelings faces and garden friends."
- Patterns & Printables: "A crochet pattern to make your own: the Sleeping Dragon, a downloadable PDF for a 120 cm dragon in super bulky chenille."

**Menu:** menu trên cùng ghi "Storybook" (đi tới Storybook & Heritage) và thêm "For Business"; "Partners" chỉ còn ở chân trang
(menu không đủ chỗ ở màn hình máy tính nhỏ). Chân trang thêm "For business".

**Trang For Business** (`business.html`):
- Tiêu đề: "For shops and brands"
- Mở đầu: "We make crochet and linen pieces by hand, in small batches. Businesses can ask us for two things: a crocheted mascot of their brand, and keepsakes for their gift shop."
- Phần Mascot Brand: "Your mascot, crocheted by hand". Ba ô:
  - "Your character": "Send us your logo, your character or a sketch of it: a drawing or a photo is enough."
  - "Size and number": "Tell us the size you have in mind, how many pieces you need, and the date you need them by."
  - "Our answer": "We reply by email with what is possible and a price. Nothing is made before you say yes."
  - Nút: "Ask About a Mascot" (mở email tới purrlightstudiollc@gmail.com)
- Phần gift shop: "Keepsakes for your shelves", ảnh Americana charm, tên "Americana Linen Doll Bag Charm", câu mô tả lấy từ listing,
  rồi: "For gift shops and souvenir stores, by inquiry: write to us with the number of pieces you would like, and we reply with a price."
  Nút: "Ask for a Price".
- Mô tả Google: "Crochet brand mascots made by hand, and handmade keepsakes for gift shops and souvenir stores. Purrlight Studio: designed in Pearland, Texas, made by hand in Vietnam."

Câu "Nothing is made before you say yes" là cách làm em đề nghị; chị sửa nếu chị làm khác.

## G8. ĐÃ DUYỆT 16/12/2026 — chị trả lời: gửi từ Pearland; chân thư "USA & Vietnam". Câu mới: "Your order ships from our studio in Pearland, Texas." (không hứa số ngày) và "Designed in Pearland, Texas · Handmade in the USA & Vietnam" (commit purrlight-web sau 63cc064). Thêm 16/12: chị duyệt câu cho trang Shipping và trang từng món "Orders placed on this website ship from our studio in Pearland, Texas, and our workshop in Vietnam." (em thêm dấu phẩy, viết thường "workshop"; commit purrlight-web 138a803). Email báo đơn thành công gửi khách (16/12/2026, `server/supabase/functions/_shared/order-email.ts`, commit purrlight-web 63cc064 nhánh `claude/cart-checkout`)
Gửi qua Resend ngay khi khách trả tiền xong. Mỗi đơn chỉ một email. Đơn thử chỉ gửi tới 3 email của chị.
Người gửi: `Purrlight Studio <orders@studiopurrlight.com>`. Khách bấm Trả lời thì thư về `purrlightstudiollc@gmail.com`.
Bản mẫu (đơn giả): `/tmp/claude-0/s/246072367654/scratchpad/orderemail/sample.html`.

**Tiêu đề:** "Thank you for your order - Purrlight Studio (#7)"

**Thân thư** (tên, món, địa chỉ là ví dụ giả; mọi câu khác lấy nguyên từ web):
- "Hi Mira,"
- "Thank you. Your order is in. Here's everything, so you have it in writing."
- "Order #7", rồi từng món: tên, "Option: …", "Quantity: 2 · $56.00 ($28.00 each)"
- "Personalization: …" (chữ khách ghi lúc trả tiền, nếu có)
- "Subtotal / Shipping / Tax / Total"
- "Shipping to:" + tên và địa chỉ khách nhập ở Stripe
- "What happens next": "Every piece is checked by hand before it ships. Most pieces ship with tracking straight from our Vietnam workshop, duties and import fees already paid; a few ready-made pieces ship from our Texas studio. Delivery typically takes 10–14 days once a piece leaves the workshop, though customs can add time, especially toward the end of the year."
- "Shipping & processing: https://studiopurrlight.com/shipping-returns#shipping"
- "Anything at all: just reply to this email, or write to purrlightstudiollc@gmail.com."
- Chân thư: "Made by hand. Made to be kept." / "Purrlight Studio · Designed in Pearland, Texas · Handmade in Vietnam" / "https://studiopurrlight.com/"

**Chị cần quyết 2 chỗ:**
1. Đoạn "What happens next" nói phần lớn món gửi thẳng từ xưởng Việt Nam, 10–14 ngày. Ghi chú hợp đồng shop (27/11) lại ghi mọi món web có sẵn ở Pearland. Món bán trên web gửi từ đâu, mất mấy ngày?
2. Chân thư ghi "Handmade in Vietnam". G7 chị đã đổi mô tả Google thành "made by hand in the USA and Vietnam". Đổi chân thư cho giống không?

## G9 (ĐÃ DUYỆT 16/12). Phần "Why we stitch by hand" trên trang Our Story, và một link từ trang chủ (16/12/2026, `about.html` và `index.html`, nhánh `claude/cart-checkout` của purrlight-web)
Ý từ trang tham khảo chị gửi (phần giải thích "vì sao làm như vậy"): một câu mở đầu với vài chữ ngắn, bốn ý có ảnh, một đoạn
nói chất liệu với vài chữ ngắn. Chữ là của tụi mình, mỗi câu lấy từ điều web đã ghi; ảnh là ảnh thật của chị.
Vị trí: trang Our Story, sau "Merlin's World — the storybook", trước "Come say hi". Nó thay đoạn ngắn "What we believe" (ý của đoạn
đó đã nằm trong phần mới). Trang chủ: thêm một link chữ "Why we stitch by hand" cạnh nút "Read Our Full Story →".
Ảnh chụp (máy tính và điện thoại): `/tmp/claude-0/s/246072367654/scratchpad/whyhand/fix/shots/` (about-1440-band.png, about-390-band.png,
index-1440-story.png, index-390-story.png). Nhánh này chưa được đưa lên; đừng deploy nhánh `claude/cart-checkout` trước khi chị
duyệt G9, hoặc gỡ phần này ra trước khi deploy.

**Chữ trên trang** (tiếng Anh, đúng chữ khách thấy; nghĩa tiếng Việt ở sau dấu →):
- Tiêu đề: "Why we stitch by hand" → Vì sao tụi mình khâu, móc bằng tay
- Mở đầu: "Most of our dolls and keepsakes start with yarn or fabric and a pair of hands. We make them in small batches." → Phần lớn búp bê và đồ kỷ niệm của tụi mình bắt đầu từ len hoặc vải và một đôi tay. Tụi mình làm từng mẻ nhỏ.
- Bốn chữ ngắn: "Finished by hand" / "Never rushed" / "Makers paid fairly" / "Checked before it ships" → Hoàn thiện bằng tay / Không bao giờ làm vội / Người làm được trả công công bằng / Kiểm tra trước khi gửi đi
- Ý 1 (ảnh bé mèo tuxedo, bấm vào mở trang Custom Orders, mục Custom Cat / Dog / Pet Crochet):
  "Made to look like yours" — "Show us three photos of your pet. We crochet its markings, eye color and coat, and send you a mockup before we start."
  → Làm giống y bé nhà bạn: Cho tụi mình xem ba tấm ảnh thú cưng của bạn. Tụi mình móc đúng vằn đốm, màu mắt và bộ lông của bé, và gửi bạn bản phác thiết kế trước khi bắt tay làm.
- Ý 2 (ảnh búp bê linen bỏ túi, mở trang món đó):
  "No two quite alike" — "Each one is made by hand, so size and shape vary a little. Yours will be its own."
  → Không món nào giống hệt món nào: Mỗi món được làm bằng tay nên kích thước và dáng hơi khác nhau một chút. Món của bạn sẽ mang nét riêng của nó.
- Ý 3 (ảnh Elinor và Edward nằm trên tấm len kem, mở trang món đó):
  "Honest about time" — "Elinor and Edward are crocheted over three to four weeks. It takes that long because hands are not machines, and we say so up front."
  → Thật thà về thời gian: Elinor và Edward được móc trong ba đến bốn tuần. Lâu vậy vì đôi tay không phải máy móc, và tụi mình nói rõ ngay từ đầu.
- Ý 4 (ảnh bộ đồ rửa tội, mở trang món đó):
  "To keep and pass on" — "A christening set, a crocheted bride and groom, a portrait of the pet you miss. Pieces for a shelf or a memory box."
  → Để giữ và trao lại: Một bộ đồ rửa tội, một cặp cô dâu chú rể móc len, chân dung bé thú cưng bạn thương nhớ. Những món để đặt trên kệ hoặc cất vào hộp kỷ niệm.
- Tiêu đề nhỏ: "What goes into them" → Bên trong có gì
- Đoạn chất liệu: "Plain things you can name. A linen pocket doll has a natural linen body, a cotton dress, soft yarn hair and fiberfill inside. Elizabeth and Mr Darcy are crocheted in cotton blend yarn and filled with polyester fiberfill. Their faces are embroidered by hand, and they come with turned wood stands."
  → Toàn những thứ đơn giản, gọi được tên. Búp bê linen bỏ túi có thân vải linen tự nhiên, váy cotton, tóc len mềm và ruột bông nhồi. Elizabeth và Mr Darcy được móc bằng len pha cotton và nhồi bông polyester. Mặt được thêu tay, và đi kèm đế gỗ tiện.
- Dòng chữ ngắn dưới đoạn chất liệu: "Cotton yarn · Natural linen · Fiberfill · Hand embroidery · Wooden stands" → Len cotton · Vải linen tự nhiên · Bông nhồi · Thêu tay · Đế gỗ
- Dòng nơi làm: "Designed in Pearland, Texas, made by hand in the USA and Vietnam." → Thiết kế ở Pearland, Texas, làm bằng tay ở Mỹ và Việt Nam. (xem câu hỏi 1)
- Link: "See the details on each piece →" (mở trang Shop) → Xem chi tiết từng món →
- Chữ cho người đọc màn hình (mô tả ảnh):
  1. "A black-and-white crochet tuxedo cat with a name stitched on its white belly" → Bé mèo tuxedo móc len đen trắng, có tên thêu trên bụng trắng
  2. "Two linen pocket dolls with curly yarn hair and floral dresses" → Hai búp bê linen bỏ túi, tóc len xoăn, váy hoa
  3. "Elinor Dashwood and Edward Ferrars crochet dolls on a cream crochet blanket, with his brown top hat" → Búp bê móc Elinor Dashwood và Edward Ferrars trên tấm len móc màu kem, cạnh chiếc mũ chóp nâu của Edward
  4. "A white christening gown laid out with its bonnet, mittens, socks and booties" → Bộ váy rửa tội màu trắng trải ra cùng mũ, bao tay, vớ và giày nhỏ
- Link ở trang chủ: "Why we stitch by hand" → Vì sao tụi mình khâu, móc bằng tay

**Chị cần quyết 2 chỗ:**
1. Dòng nơi làm. Chị đã duyệt "made by hand in the USA and Vietnam" cho mô tả Google của trang For Business (G7) và chân thư
   email (G8). Trên trang Our Story, dải chữ trên cùng, đoạn câu chuyện thật và chân trang vẫn ghi "Handmade in Vietnam"; ghi
   chú cũ trong README (dòng 613) cũng dặn không ghi "Handmade in USA". Chị chọn một:
   a. Đổi dải chữ trên cùng và chân trang của mọi trang thành "Handmade in the USA & Vietnam" (và bỏ ghi chú cũ trong README); hoặc
   b. Phần mới này giữ đúng chữ của trang: "Designed in Pearland, Texas · Handmade in Vietnam".
   Chưa có câu trả lời thì trang này có hai cách ghi khác nhau, nên chưa đưa lên được.
2. Dòng chữ ngắn về chất liệu (Cotton yarn · Natural linen · …) lặp lại đúng đoạn văn ngay trên nó. Giữ (giống trang tham
   khảo chị thích) hay bỏ cho gọn?

## G10. Trang Hỏi đáp và các phần quy trình vẽ lại — ĐÃ DUYỆT 18/12/2026, chị nhắn "Duyệt G10" (17/12/2026, sửa 18/12, nhánh `claude/cart-checkout` của purrlight-web, commit 6283afa; dấu chờ duyệt đã bỏ ở 3ecc227)

Chữ mới đều mang dấu `data-pending="G10"`. Bản xem thử hiện được; web thật (nhánh main) sẽ không dựng nếu còn dấu này. Chị duyệt xong thì em bỏ dấu.

Mọi con số trên trang Hỏi đáp đều chép từ trang đã có, hoặc đọc từ catalog (phí ship $5.99, miễn phí từ $55). Nếu chỗ gốc đổi mà trang Hỏi đáp không đổi theo, máy kiểm sẽ chặn không cho đưa lên.

**1. Đổi trả cho đơn mua trên web** (trang Shipping & returns, và trang Hỏi đáp chép lại). Phần lớn lấy từ bản nháp chị OK ngày 28/11 (đổi trả 14 ngày):
- "Arrived damaged or wrong? It's on us, 100%. Email us with your order number and photos, and we'll replace it or refund you in full, including shipping." — Hàng hỏng hoặc sai: shop chịu 100%, gửi email kèm số đơn và ảnh, shop gửi món mới hoặc hoàn đủ tiền, kể cả tiền ship.
- "Changed your mind? You may return a ready-made piece within 14 days of delivery, unused and in its original condition. Email us with your order number to start a return, and we'll confirm the return address. Return shipping is yours to cover, unless the piece arrived damaged or we made a mistake." — Đổi ý: trả món làm sẵn trong 14 ngày kể từ khi nhận, chưa dùng, còn nguyên. Khách trả tiền ship gửi lại, trừ khi món hỏng hoặc shop làm sai.
- **Câu mới, chưa có trong bản nháp:** "Pieces personalized for you can't be returned for a change of mind." — Món cá nhân hoá (khắc tên, làm theo ảnh) không trả được vì đổi ý.
- "Refunds go back to your card through Stripe, typically within 5–10 business days after we receive and check the return." — Tiền hoàn về thẻ qua Stripe, thường 5–10 ngày làm việc sau khi shop nhận và kiểm món.

**2. Trang Shipping & returns**
- Câu mở đầu: "How shipping and returns work, wherever you buy from us: here on our website, in our Etsy shop, or on our Custom Orders page." — Cách gửi hàng và đổi trả, dù khách mua ở web, Etsy hay Custom Orders.
- "U.S. shipping is $5.99, and free from $55. Most pieces list how long they take to make under Details & materials." — Ship trong Mỹ $5.99, miễn phí từ $55. Phần lớn món ghi thời gian làm trong mục Details & materials. (5 món đan chưa ghi: ngựa, hươu cao cổ, Woodland, vịt, cừu.)
- Dòng cuối: "The short answers are on our Questions & answers page."
- Mô tả Google: "…website orders ship from Pearland, Texas, and our Vietnam workshop; most Etsy pieces ship tracked from Vietnam, duties included; custom orders ship free in the U.S."

**3. Trang từng món**
- Mục Shipping & processing chia hai phần: "Orders on this website" và "Pieces from our Etsy shop". Chữ giữ nguyên như cũ, chỉ thêm 2 tiêu đề lấy từ trang Shipping.
- Câu hứa đổi cho người mua trên web: "If something arrives less than perfect, email us at purrlightstudiollc@gmail.com, or message us on Etsy if you bought it there — we'll make it right." — Nếu món có vấn đề, gửi email; mua trên Etsy thì nhắn qua Etsy. Câu cũ chỉ ghi "nhắn qua Etsy".

**4. Trang Hỏi đáp** (`faq.html`, 18 câu, 6 nhóm). Phần đầu là bảng so sánh ba cách mua:
- **This website:** trả bằng thẻ trên trang thanh toán Stripe; ship $5.99, miễn phí từ $55; có vấn đề thì gửi email.
- **Etsy:** trả trên Etsy; thời gian giao thường 10–14 ngày sau khi món rời xưởng; có vấn đề thì nhắn qua Etsy.
- **Custom Orders:** đặt cọc 50%, trả phần còn lại khi duyệt ảnh; miễn phí ship trong Mỹ hoặc nhận ở Pearland Town Center; hỏng hoặc sai thì shop chịu 100%.

Một số câu trả lời mới chưa có ở trang khác:
- "Orders on this website ship within the U.S." — Đơn web chỉ gửi trong Mỹ (đúng với trang thanh toán Stripe hiện tại).
- "Etsy works it out at checkout." — Thuế đơn Etsy do Etsy tính lúc thanh toán.
- "Yes: any piece with an Add to Cart button." — Mua được ngay trên web với món có nút Add to Cart.
- "Close, but never identical." — Giống ảnh nhưng không bao giờ y hệt.

Câu trả lời ngắn sửa ngày 18/12 sau khi người kiểm đọc (để không nói nhiều hơn trang gốc):
- Huỷ đơn làm riêng: "Yes, if you cancel at least 5 days before we start." — Được, nếu huỷ trước khi bắt đầu làm ít nhất 5 ngày.
- Câu hỏi đổi tên thành "Can I return a piece?"; trả lời ngắn: "Ready-made pieces bought here: within 14 days of delivery. Etsy and Custom Orders have their own terms." — Món làm sẵn mua trên web: trả trong 14 ngày sau khi nhận. Etsy và Custom Orders có điều khoản riêng. (Bỏ chữ "exchange" vì web chưa có đổi món.)
- Cách giữ món: "Gently. Your piece's Details & materials say how." — Nhẹ tay; mục Details & materials của từng món ghi cách giữ.
- Trả tiền Custom Orders: "Pay it any of the ways shown on our Custom Orders page" — không ghi tên Zelle ở trang Hỏi đáp.
- Liên hệ: "By email, any time." — Qua email, lúc nào cũng được.

**Câu hỏi đã trả lời 18/12:** món làm theo đơn mua trên web thì không hoàn, không huỷ (chị nhắn "Món theo đơn ko hoàn ko hủy"). Câu chữ mới cho việc này nằm ở G12.

**5. Trang cảm ơn sau khi mua trên web.** Phần "What happens next" có 3 bước:
1. "Your receipt — Our email lists your pieces and your order number."
2. "Checked by hand — Every piece is checked by hand before it ships."
3. "Packed and shipped — Orders placed on this website ship from our studio in Pearland, Texas, and our workshop in Vietnam."

**6. Custom Orders.** Dưới "Pay your deposit" có hình hai nửa: "50% deposit, when you order" và "50% balance, when you approve the photo", kèm dòng nhỏ "Digital files: paid in full when you order." (file tải về trả đủ một lần, đúng như câu trên trang). Chân trang có thêm link "Questions & answers".

**Không đổi chữ, chỉ vẽ lại:**
- How it works (Custom Orders): thêm hình cho từng bước và sợi chỉ khâu nối các bước.
- Ba bước đặt mascot ở trang For Business.

## G11. Đánh giá của khách từ Etsy trên web — ĐÃ DUYỆT 18/12/2026, chị nhắn "Duyệt G11 và G12" (18/12/2026, nhánh `claude/cart-checkout` của purrlight-web, commit c07981f)

Đánh giá lấy thẳng từ Etsy mỗi ngày (phần máy chủ đưa lên trong buổi 22/12). Chữ khách viết, số sao, điểm trung bình và tổng số đánh giá đều là của Etsy, web không sửa. Hiện mọi mức sao, mới nhất trước, không chọn lọc. Không hiện tên hay ảnh người mua. Khi máy chủ chưa có dữ liệu thì khung tự ẩn.

**Trang chủ** (sau phần video, trước "Why Purrlight?"): 3 đánh giá mới nhất.
- Tiêu đề: "Reviews from our Etsy shop" — Đánh giá từ shop Etsy của chúng tôi.
- Link: "All reviews on Etsy →" — Xem tất cả đánh giá trên Etsy.
- Dòng tổng: "4.9 out of 5 · 128 reviews on our Etsy shop" (số thật lấy từ Etsy; điểm chỉ làm tròn xuống, không bao giờ cao hơn Etsy).

**Trang từng món** (trước "You may also love"): chỉ đánh giá Etsy gắn với đúng món đó, tối đa 6; món chưa có đánh giá thì không hiện.
- Tiêu đề: "What buyers said on Etsy" — Người mua nói gì trên Etsy.

**Dưới mỗi đánh giá:** "Etsy buyer · November 2026" (người mua trên Etsy · tháng), trang chủ có thêm tên món kèm link. Người dùng trình đọc màn hình nghe "Rated 5 out of 5".

## G12. Món làm theo đơn mua trên web: không huỷ, không trả vì đổi ý — ĐÃ DUYỆT 18/12/2026, chị nhắn "Duyệt G11 và G12" (18/12/2026, nhánh `claude/cart-checkout` của purrlight-web, commit 3ecc227)

Theo quyết định của chị ngày 18/12 ("Món theo đơn ko hoàn ko hủy"). Món hỏng hoặc sai vẫn theo câu đã duyệt: shop chịu 100%.

- **Trang Shipping & returns**, phần "Orders on this website", thêm một dòng: "Pieces marked Made to order can’t be cancelled or returned for a change of mind." — Món có nhãn Made to order thì không huỷ được và không trả vì đổi ý.
- **Trang từng món** (chỉ 20 món có nhãn Made to order), trong mục Shipping & processing: cùng câu trên.
- **Trang Hỏi đáp**, câu "Can I return a piece?": câu trả lời ngắn thêm "Made-to-order pieces: no." — Món làm theo đơn: không; phần chi tiết chép lại câu trên.

## G14. Trang Quyền riêng tư, trang Điều khoản, dòng đồng ý dưới nút Checkout — ĐÃ DUYỆT 18/12/2026, chị nhắn "Duyệt G14" (18/12/2026, nhánh `claude/cart-checkout` của purrlight-web, commit 32b875e)

Viết theo đúng việc web đang làm, và theo câu trả lời của chị ngày 18/12: ghi chung thời gian giữ, món làm sẵn được huỷ nếu email trước khi gửi, mẫu PDF chỉ dùng riêng, xác nhận 3 câu (không bán thông tin khách; ảnh và mẫu là của shop; giới hạn trách nhiệm). Ngày hiệu lực: 02/01/2027. Nên nhờ luật sư đọc một lần.

- **Trang Privacy policy (privacy.html):**
  - Shop chỉ hỏi những gì cần để làm, gửi và hỗ trợ đơn. Thẻ trả qua Stripe hoặc Square nên shop không thấy số thẻ. Web không có công cụ đo lượt xem hay quảng cáo, code của shop không đặt cookie.
  - Thu gì: đơn web (email, tên, địa chỉ giao trong Mỹ, thẻ, nhập trên trang Stripe); form Custom Orders (tên, email, điện thoại, địa chỉ hoặc tự lấy, giờ nhận, ảnh, ghi chú); quầy hội chợ; email khách gửi; bản sao đơn Etsy; IP đã mã hoá khi thanh toán.
  - Chia sẻ với: Stripe, Square và Zelle, Tally, Resend, Supabase, Cloudflare, Gmail, Etsy, xưởng Việt Nam và hãng vận chuyển. "Shop không bán, không cho thuê thông tin cá nhân."
  - Giữ bao lâu: hồ sơ đơn và thanh toán giữ theo luật thuế, kế toán; email, form, ảnh, sổ quầy, bản sao đơn Etsy giữ khi còn cần cho đơn và sổ sách, khách xin thì xoá sớm hơn (trừ khi luật bắt giữ); IP mã hoá tự xoá trong khoảng một tuần.
  - Khách email để xin bản sao, sửa hoặc xoá thông tin. Web không dành cho trẻ dưới 13 tuổi.
- **Trang Terms of sale & use (terms.html):**
  - Món làm tay nên có thể hơi khác ảnh. Giá bằng đô la Mỹ, trả thẻ trên trang Stripe, thuế tính lúc thanh toán. Nếu món vừa hết đúng lúc khách đặt, shop hoàn đủ tiền món đó.
  - Đổi trả: chép nguyên văn các câu đã duyệt ở trang Shipping & returns, và Custom Orders theo trang Custom Orders.
  - Mẫu PDF: chỉ dùng riêng, không bán món làm từ mẫu, không chia sẻ, sao chép hay bán lại file. Mua mẫu là không hoàn, trừ khi file lỗi thì shop sửa hoặc hoàn tiền.
  - Thiết kế, ảnh, chữ trên web thuộc Purrlight Studio LLC. Đánh giá lấy từ shop Etsy.
  - Trong phạm vi luật cho phép, shop không chịu thiệt hại gián tiếp, trách nhiệm cho một đơn tối đa bằng số tiền khách đã trả; không lấy mất quyền luật cho khách. Áp dụng luật bang Texas.
- **Trang Shipping & returns**, thêm một dòng: "Want to cancel a ready-made piece? Email us before it ships and we’ll refund it in full." — Muốn huỷ món làm sẵn? Email trước khi gửi hàng, shop hoàn đủ tiền.
- **Giỏ hàng**, dưới nút Checkout: "By checking out, you agree to our Terms and Privacy policy." — Bấm Checkout là đồng ý Điều khoản và Chính sách quyền riêng tư.
- **Chân trang mọi trang:** thêm 2 link Privacy và Terms.

## G15. Bớt chữ trên web — ĐÃ DUYỆT 18/12/2026, chị nhắn "Duyệt G15" (18/12/2026, nhánh `claude/cart-textcut` của purrlight-web, commit 2e71815, sửa theo câu trả lời của chị ở c762947)

Theo yêu cầu của chị ngày 18/12 ("chị thấy text quá nhiều"). Chỉ bỏ hoặc rút ngắn câu có sẵn, không thêm ý mới. Không đụng giá, chính sách, dòng nơi làm và câu của Merlin. Bản đầy đủ (câu cũ, câu mới, lý do): báo cáo rà chữ trong scratchpad `textaudit/REPORT.md`.

- **Mô tả từng món (sửa theo ý chị, để giữ SEO):** giữ nguyên toàn bộ đoạn mô tả trong trang (Google vẫn đọc hết). Trên điện thoại chỉ hiện 3 dòng (máy tính 4 dòng) và nút "See more" — Xem thêm; bấm vào hiện hết, nút đổi thành "See less" — Thu gọn. Đoạn ngắn không cần thì không có nút.
- **Our Story:** truyện "Merlin’s World — the storybook" gập dưới tiêu đề, bấm vào mới mở. Không đổi chữ nào.
- **Custom Orders, bỏ 4 câu bị ghi lần thứ hai** (câu gốc vẫn còn nguyên trên cùng trang): dòng cam kết thứ 2 ở đầu trang; 2 dòng ghi chú cạnh hộp "What's inside" của búp bê; câu "Digital files: paid in full when you order."; dòng chân trang còn "Prices in USD." — Giá tính bằng USD.
- **Trang danh mục:** ẩn tên danh mục lặp trên từng thẻ món (chữ vẫn trong trang). Trang Shop tất cả vẫn hiện.
- **Mèo Maine Coon:** "The same body also comes in a Ragdoll colorway, so you can pick the breed you love." → "You pick the colorway." — Bạn chọn màu lông. Dòng chi tiết "Maine Coon or Ragdoll colorway" → "Pick a colorway" — Chọn màu lông.
- **Thanh cam kết trang chủ:** "Most pieces ship straight from our Vietnam workshop, duties included" → "Ships from our studio in Pearland, Texas, and our workshop in Vietnam" — Gửi từ studio ở Pearland, Texas, và xưởng ở Việt Nam.
- **Câu trên các trang:**
  - faq.html: (bỏ) — Bỏ 2 hàng “How long” và “Something wrong?” trong bảng 3 cách mua; câu trả lời đã có ngay bên dưới (How long will my order take? / What if my piece arrives damaged or wrong?).
  - index.html: "That is why we only make things meant to be kept: soft heirlooms folded into memory boxes, not landfills." — Vì vậy chúng tôi chỉ làm những món để giữ lâu: kỷ vật mềm mại cất trong hộp kỷ niệm, không phải bãi rác.
  - about.html: "From three photos, we crochet your pet’s markings, eye color and coat." — Từ ba tấm ảnh, chúng tôi móc đúng vằn lông, màu mắt và bộ lông của thú cưng.
  - about.html: "Made by hand, so size and shape vary a little." — Làm tay nên kích thước và dáng hơi khác nhau một chút.
  - about.html: "Elinor and Edward take three to four weeks to crochet. Hands are not machines." — Elinor và Edward mất ba đến bốn tuần để móc. Tay người không phải máy.
  - about.html: "Pieces for a shelf or a memory box." — Những món để bày kệ hoặc cất vào hộp kỷ niệm.
  - shop.html: "Every piece is a chapter. Good things take stitches." — Mỗi món là một chương truyện. Đồ tốt cần từng mũi khâu.
  - about.html: "A linen pocket doll has a natural linen body, a cotton dress, soft yarn hair and fiberfill inside. Elizabeth and Mr Darcy are crocheted in cotton blend yarn and filled with polyester fiberfill." — Búp bê bỏ túi có thân vải lanh, váy cotton, tóc len mềm và bông gòn bên trong. Elizabeth và Mr Darcy móc bằng len cotton pha, nhồi bông polyester.
  - business.html: "We make crochet fiber art and wooden, clay, ceramic and linen pieces by hand." — Chúng tôi làm tay đồ móc len và các món gỗ, đất sét, gốm, vải lanh.
  - about.html: (bỏ) — Bỏ câu này; giữ tiêu đề “Come say hi” và hai nút.
  - shipping-returns.html: (bỏ) — Bỏ câu này; giữ tiêu đề “Ready when you are” và hai nút.
  - custom-orders: (bỏ) — Bỏ câu hướng dẫn; các bước 1–5 đã đánh số. Giữ nguyên câu thuế #tax-note.
  - index.html: "From one piece to a run for a whole team. Tell us who it’s for; Merlin will make a note." — Từ một món đến cả loạt cho nguyên một nhóm. Cho chúng tôi biết quà tặng ai; Merlin sẽ ghi lại.
  - shipping-returns.html: "Wherever you buy from us: here, on Etsy, or through Custom Orders." — Dù bạn mua ở đâu: tại web này, trên Etsy hay qua Custom Orders.
  - faq.html: (bỏ) — Bỏ câu này (trùng câu “How do I reach you?” ngay trên); giữ tiêu đề và nút Email Us.
  - custom-orders: "Handcrafted keepsakes made from your photos." — Kỷ vật làm tay từ ảnh của bạn.
  - partners.html: "Earn a commission on every sale you send through TikTok Shop's affiliate program." — Nhận hoa hồng cho mỗi đơn bạn giới thiệu qua chương trình affiliate của TikTok Shop.
  - shipping-returns.html: (bỏ) — Bỏ câu này; link Questions & answers đã có ở đầu trang và chân trang.
  - shop.html: "Tell us who it’s for, and we’ll stitch them into being." — Cho chúng tôi biết món quà dành cho ai, chúng tôi sẽ khâu nên hình người ấy.
  - business.html: "Write to us with the number of pieces you would like, and we reply with a price." — Viết cho chúng tôi số lượng bạn muốn, chúng tôi trả lời kèm giá.
  - about.html: "Most of our dolls and keepsakes start with yarn or fabric and a pair of hands." — Phần lớn búp bê và kỷ vật của chúng tôi bắt đầu từ len hoặc vải và một đôi tay.
  - faq.html: "Tap a question for the details." — Chạm vào câu hỏi để xem chi tiết.
  - custom-orders: "Your pet, in yarn — your markings, your eye color, your coat. A beautiful memorial or a gift they will keep forever." — Thú cưng của bạn bằng len — đúng vằn lông, màu mắt, bộ lông. Một kỷ vật tưởng nhớ đẹp hay món quà giữ mãi.
- **Chỉ đổi cách trình bày, không đổi chữ:** trang Shipping & returns mỗi câu chính sách xuống một dòng; trang Partners danh sách "Sound like you?" thành từng dòng.
- Số chữ hiện trên màn hình (phần thân trang, điện thoại): trang chủ 371 → 332, Shop 413 → 381, Our Story 711 → 411, Hỏi đáp 465 → 383, Shipping & returns 449 → 412, Custom Orders 927 → 858, For business 176 → 149, Partners 250 → 239.

## G13. Bán mẫu móc dạng file PDF trên web — ĐÃ DUYỆT 18/12/2026, chị nhắn "ok duyệt lên" (18/12/2026, nhánh `claude/cart-downloads` của purrlight-web)


Chữ theo đúng bản C1–C12 trong `docs/DIGITAL-PATTERN-PLAN-2026-12-16.md` (mục 9), và theo câu trả lời của chị ngày
18/12: mẫu PDF tính vào mức $55 miễn phí ship; link dùng 30 ngày, tối đa 10 lần tải; mẫu không hoàn tiền, trừ khi file
lỗi; mở bán sau ngày mở web 02/01; mẫu chỉ để dùng cá nhân, khách không được bán món móc từ mẫu. Không câu nào dùng toy, plush, nursery, safe, "on its way", instant, magical,
blessed (`tools/check-site.js` chặn các chữ này trên trang tải mẫu và mọi chỗ có dấu `data-pending="G13"`).

Trên các trang HTML, mỗi câu dưới đây có dấu `data-pending="G13"`: web thật (nhánh main) không đưa lên được cho tới
khi chị duyệt và dấu được bỏ. Câu trong file JS (giỏ hàng, mô tả món, trang Stripe, email) không có dấu, nên ghi ở đây.

### Trang từng món (chỉ mẫu Sleeping Dragon, `digital: true` trong js/products.js)

- **Details & materials, dòng đầu** (C1, thay câu "…instant download via Etsy after payment"). Sửa 18/12 sau vòng soát
  lỗi: câu C1 tách làm hai, để trang không hứa gửi link qua web khi web chưa bán mẫu (chưa mở bán, chị chọn "Không
  bán", shop đóng, hoặc không tải được danh sách giá):
  - Phần luôn hiện (`js/products.js`, đúng cả khi mua trên Etsy): "Digital PDF in English, US crochet terms."
    — File PDF tiếng Anh, thuật ngữ móc kiểu Mỹ.
  - Phần chỉ hiện khi danh sách giá của web báo đang bán mẫu này (`js/cart.js`, chữ `pdfHere`, nối ngay sau phần trên
    trên cùng một dòng): "Buy it here and we email you a download link right after payment, or buy it on Etsy."
    — Mua trên web thì shop gửi link tải qua email ngay sau khi trả tiền, hoặc mua trên Etsy.
- **Details & materials, dòng quyền dùng mẫu** (`js/products.js`, thay câu cũ "Personal-use pattern; finished pieces you
  make by hand may be sold in small batches with credit to the designer", theo câu trả lời của chị 18/12: mẫu chỉ để
  dùng cá nhân, khách không được bán món móc từ mẫu):
  "For personal use only: please don't sell pieces made from this pattern."
  — Mẫu chỉ để dùng cá nhân: xin đừng bán món móc từ mẫu này.
  (Lưu ý: phần PERMISSIONS trên listing Etsy hiện vẫn ghi khách được bán thành phẩm theo lô nhỏ; nếu chị muốn hai nơi
  giống nhau thì cần sửa listing Etsy riêng.)
- **Details & materials, dòng cuối** (C2, `js/products.js`, thay "Digital download — all sales final"):
  "Digital download: sales are final. If the file won't open or a page is missing, write to us and we'll put it right."
  — Hàng tải về không đổi trả. File không mở được hay thiếu trang thì khách nhắn, shop sửa cho.
- **Mục "Shipping & processing" đổi thành "Delivery"** (C3, `product.html`; `js/main.js` và `tools/build-seo.js` ẩn
  khối "Shipping & processing" của mẫu, các món khác giữ nguyên). Sửa 18/12 sau vòng soát lỗi: khối "Delivery" để ẩn
  sẵn, `js/cart.js` chỉ cho hiện khi danh sách giá của web báo đang bán mẫu này; khi web chưa bán, trang mẫu không có
  khối giao hàng nào (mua trên Etsy thì Etsy giao file như thường). Chữ không đổi:
  - Tiêu đề: "Delivery" — Cách nhận mẫu.
  - "Nothing is mailed. After payment, a download link shows on the thank-you page and arrives by email. It works for 30 days and up to 10 downloads; if it runs out, reply to your order email and we'll send a new one."
    — Không gửi bưu điện. Trả tiền xong, link tải hiện ở trang cảm ơn và gửi qua email; dùng 30 ngày, tối đa 10 lần; hết thì trả lời email, shop gửi link mới.
- **Mục "The Purrlight Promise"** (C4, `product.html`, thay câu "Every piece is checked by hand…" cho mẫu):
  "Questions while you crochet? Write to us and we'll help you through it."
  — Đang móc có chỗ chưa rõ, khách nhắn cho shop, shop chỉ cho. (Đúng cho cả khách mua trên web lẫn trên Etsy.)

### Giỏ hàng (`js/cart.js`)

- **Giỏ chỉ có mẫu, hàng phí ship** (C5): "No shipping: patterns are sent by email." — Không có phí gửi: mẫu gửi qua email.
  (Dòng thuế dùng câu đã có: "Tax is worked out at checkout.")
- **Bấm thêm mẫu lần hai** (C6): "This pattern is already in your cart." — Mẫu này đã có trong giỏ.
  (Từ 18/12 câu này cũng hiện khi máy chủ báo giỏ có hơn một bản của mẫu và giỏ tự giảm về một; không có chữ mới. Giỏ
  có hai lựa chọn của cùng một mẫu thì giỏ dùng câu đã có: "We can't hold all of {tên mẫu} together. Please take one of
  them out.")

### Trang thanh toán Stripe, đơn chỉ có mẫu, cạnh ô địa chỉ (C7, `server/supabase/functions/_shared/stripe.ts`)

"Your pattern comes by email; nothing is mailed. We ask for your US address to work out sales tax."
— Mẫu gửi qua email, không gửi bưu điện. Shop hỏi địa chỉ ở Mỹ để tính thuế.

### Email xác nhận đơn (`server/supabase/functions/_shared/order-email.ts`)

- **Khối tải mẫu** (C8), sau bảng món:
  - Tiêu đề: "Your pattern" — Mẫu của bạn.
  - Nút: "Download the PDF" — Tải file PDF.
  - "The link works for 30 days and up to 10 downloads. If it stops working, just reply to this email." — Link dùng 30 ngày, tối đa 10 lần; link không dùng được thì cứ trả lời email này.
  - Đơn có từ hai mẫu trở lên: tên từng mẫu hiện trên nút của nó (tên món đã có trên web, không có chữ mới).
- **"What happens next"** (C9): "Your pattern is ready now: use the button above to download it." — Mẫu đã sẵn sàng, bấm nút ở trên để tải.
  Đơn chỉ có mẫu: chỉ câu này. Đơn có cả mẫu và món gửi đi: câu này rồi hai câu về gửi hàng đã duyệt.
  Đơn chỉ có mẫu cũng không có dòng "Shipping", "Shipping to" và link trang giao hàng. Email của đơn không có mẫu giữ nguyên từng chữ.

### Trang tải mẫu (C10, trang mới `order/download.html`, khách mở từ link trong email)

- Tên tab: "Download your pattern — Purrlight Studio"; mô tả trang: "Download your pattern." (trang không cho Google đọc).
- Tiêu đề: "Download your pattern" — Tải mẫu.
- Nút: "Download the PDF" — Tải file PDF.
- Khi đang lấy file: "Getting your file…" — Đang lấy file.
- Link hết hạn hoặc đã dùng hết: "This link has expired or has been used 10 times. Reply to your order email and we'll send you a new one." — Link hết hạn hoặc đã dùng 10 lần, trả lời email để nhận link mới.
- Link sai: "This link doesn't work. Please open it again from your order email." — Link không đúng, mở lại từ email.
- Máy chủ bận: "We couldn't get your file just now. Please try again in a few minutes." — Chưa lấy được file, thử lại sau vài phút.
- Ảnh Merlin và câu thay ảnh giống trang cảm ơn (đã có, không phải chữ mới).

### Trang cảm ơn sau khi trả tiền (C11, `order/thanks.html`; chỉ hiện khi đơn có mẫu)

- "Your pattern is ready" — Mẫu đã sẵn sàng.
- Nút: "Download the PDF" — Tải file PDF.
- "We've emailed you the link too." — Link cũng đã gửi qua email.
- Trong lúc chờ: "Getting your download link…" — Đang lấy link.
- Nếu sau khoảng 20 giây chưa có: "Your download link will be in your email in a few minutes." — Vài phút nữa link sẽ có trong email.
- Đơn chỉ có mẫu: phần "What happens next" (kiểm tay, đóng gói, gửi hàng) không hiện, vì mẫu không gửi đi. Không có chữ mới.

### Trang Shipping & returns, phần mới "Digital patterns" (C12, `shipping-returns.html`)

- Tiêu đề: "Digital patterns" — Mẫu tải về.
- "Patterns bought on this website are sent by email as a download link, with no shipping charge. Because a file can't be sent back, pattern sales are final. If your file won't open or something is missing, write to us and we'll fix it or refund you."
  — Mẫu mua trên web gửi bằng link tải qua email, không tính phí gửi. File không trả lại được nên không hoàn tiền; file lỗi hay thiếu thì shop sửa hoặc hoàn tiền.

### Không cần duyệt

Chữ tiếng Việt trong trang quản lý (`manage/manage.js`): nhãn "tải về", "đã tải 2/10 · hạn 25/02", "chưa tải",
"đã khoá", nút "Làm mới link" và "Chép link", "hàng tải về · PDF v1, 3,2 MB, 20/01", "hàng tải về · chưa có file PDF —
web chưa bán", cảnh báo "PDF thiếu", cảnh báo hơn 5 đơn chỉ có mẫu trong 24 giờ, và (thêm 18/12) cảnh báo "Kho file PDF
đang để công khai — ai đoán được tên file là tải được mẫu không cần mua. Chị vào Supabase, mục Storage, bucket
“downloads”, tắt Public ngay." khi kho file lỡ bị để công khai.

Chị xác nhận ngày 18/12/2026: mẫu Sleeping Dragon do chị làm ("Đây là do chị làm"), nên shop được bán file PDF trên web riêng.

## Đã duyệt
- 18/12/2026: G13 (chữ cho phần bán file PDF mẫu móc trên web), chị nhắn "ok duyệt lên". Dấu chờ duyệt bỏ ở commit 89f687f trên `claude/cart-downloads`. Mở bán sau ngày mở web 02/01, khoảng giữa tháng 1, theo README bước 12.
- 18/12/2026: G14 (trang Quyền riêng tư, trang Điều khoản, câu huỷ món làm sẵn trước khi gửi, dòng đồng ý dưới nút Checkout, link ở chân trang), chị nhắn "Duyệt G14". Dấu chờ duyệt bỏ ở commit e70bf9d, đã gộp vào `claude/cart-stock` (43c9b9b). Nên nhờ luật sư đọc một lần.
- 18/12/2026: G15 (bớt chữ, nút "See more" cho mô tả món, gập truyện Merlin, bỏ câu lặp ở Custom Orders, ẩn tên danh mục lặp, câu Maine Coon và thanh cam kết trang chủ), chị nhắn "Duyệt G15". Dấu chờ duyệt bỏ ở commit 96c2620, đã gộp vào `claude/cart-checkout` và `claude/cart-stock`.
- 18/12/2026: G11 (khung đánh giá Etsy) và G12 (món làm theo đơn không huỷ, không trả vì đổi ý), chị nhắn "Duyệt G11 và G12, Custom Orders giữ nguyên": quy định huỷ của Custom Orders (huỷ trước 5 ngày được hoàn) giữ nguyên.
- 18/12/2026: G10 (trang Hỏi đáp, các phần quy trình vẽ lại, đổi trả cho đơn web), chị nhắn "Duyệt G10".
- 16/12/2026: G9 ("Why we stitch by hand" trên Our Story + link trang chủ), chị nhắn "Đổi hết sang USA & Vietnam, bỏ dòng chất liệu": dải chữ trên cùng, chân trang, meta, llms.txt và các câu thương hiệu đổi sang "Handmade in the USA & Vietnam" / "made by hand in the USA and Vietnam"; bỏ dòng chữ ngắn về chất liệu. Nền dải đổi từ xanh xám sang màu kem (chị nhắn "ok đổi màu kem đi"). Dòng nguồn gốc từng món và câu giao hàng giữ nguyên.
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
