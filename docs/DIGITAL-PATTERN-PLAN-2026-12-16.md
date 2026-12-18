# Selling PDF patterns on the web (plan, 16/12/2026)

Elise 16/12: dragon-pattern (Etsy download, PDF) should sell on the web ("3. bán trên web").
Status: plan only. Build AFTER the stock branch (claude/cart-stock) is merged and deployed; target build 19-23/01/2027, attended deploy about 26/01. Until then the web shows the Etsy button (stock branch: downloads are never offered).
Launch guard: if the stock branch is NOT deployed before the shop opens, set dragon-pattern to "Không bán" first (today on a098e76 a hand switch offers it at $1.75 + $5.99 shipping with no file delivery).

## Tóm tắt gửi chị

Chị ơi, em đã lên cách bán mẫu PDF con rồng trên web:
- Khách trả tiền xong thấy ngay nút tải ở trang cảm ơn, và nhận email có link tải. Link dùng 30 ngày, tối đa 10 lần. Hết hạn thì chị bấm "Làm mới link" trong trang quản lý rồi gửi cho khách.
- Đơn chỉ có PDF không tính phí gửi và không trừ kho. Ở trang trả tiền khách vẫn điền địa chỉ ở Mỹ, để tính thuế và để web chỉ bán trong Mỹ. Khách nước ngoài vẫn mua trên Etsy như cũ.
- Chị để file PDF vào Google Drive, đừng bật chia sẻ công khai, rồi báo em tên file. Em kiểm tra file rồi cất vào kho file riêng; không có link thì không ai tải được.
- Hoàn tiền vẫn như đơn thường: chị hoàn trên Stripe rồi bấm "Đã hoàn tiền". Link tải tự khoá.
- Em sẽ gửi chị danh sách chữ mới để chị duyệt: trang sản phẩm, giỏ hàng, email, trang tải.
- Em không làm trước 02/01, để khỏi ảnh hưởng ngày mở web. Trong lúc đó PDF vẫn bán trên Etsy, web chỉ hiện nút Etsy. Em làm khoảng 19–23/01 và cập nhật khoảng 26/01. Hôm đó chị mua thử 1 bản $1.75 rồi hoàn tiền để kiểm tra.

1. PDF có được tính vào mức $55 để khách được miễn phí gửi hàng không? (em đề nghị: có, tính luôn cho đơn giản; nhiều nhất mình chịu một lần phí gửi $5.99)
2. Link tải dùng 30 ngày, tối đa 10 lần; PDF không hoàn tiền, trừ khi file bị lỗi? (em đề nghị: đồng ý)
3. Chị hỏi giúp em kế toán: bán file PDF mẫu móc cho khách ở Texas có phải thu thuế bán hàng không? (em đề nghị: trong lúc chờ, cứ thu thuế Texas như bán mẫu in giấy)

## Elise's answers (18/12/2026)
- Q1: Yes, a PDF counts toward the $55 free US shipping ("Có, tính luôn").
- Q2: Agreed: link 30 days, 10 downloads; pattern sales final except a faulty file.
- Timing: open PDF sales on the web AFTER the 02/01 launch ("Sau ngày mở web 02/01"). Build now on `claude/cart-downloads` (from `claude/cart-stock` 9734b8d); deploy mid-January after the stock branch is live.
- Q3 (accountant, Texas tax on a PDF pattern): still open; default stays "collect Texas tax as for a printed pattern".

## Questions for Elise

1. Should a PDF pattern count toward the $55 free US shipping?
   - Recommended: yes. One rule for the whole cart, and buyers need no extra explanation.
   - The most it can cost you is one $5.99 shipping fee, when someone adds the $1.75 pattern to reach $55.
   - An order that is only a pattern never pays shipping either way.

2. Download link and refund rules:
   - The link works for 30 days and up to 10 downloads. You can renew it in one tap in /manage/ ("Làm mới link", then "Chép link") and send it to the buyer.
   - Pattern sales are final, except when the file is faulty; then you fix it or refund.
   - Recommended: agree.

3. Please ask your accountant: is a downloaded PDF crochet pattern sold to a buyer in Texas subject to Texas sales tax?
   - Recommended: until they answer, charge Texas tax as for a printed pattern. Texas law treats a digital copy like the printed one, and collecting is safer than owing tax that was never collected.

## Plan

SELLING PDF PATTERNS ON THE WEB: the smallest safe design (built on claude/cart-stock after it merges)

Code checked read-only: purrlight-web a098e76, pw-stock 6a4c536, plus one aggregate query showing that no file metadata is stored and the Storage bucket is empty. Stripe docs were read directly: custom_text.shipping_address.message exists (up to 1200 characters), and shipping_options is optional.

====================================================
0. VERDICT AND TIMING
====================================================
- **Do not ship before 02/01.** This touches every payment path: shop_reserve, shop_complete, checkoutForm, the order email under its same-bytes rule, and the cart shipping rule. The stock branch replaces those same paths on 22-23/12, and the freeze is 23/12. Shipping digital delivery in the same window would put the launch at risk. Waiting costs little: the PDF keeps selling on Etsy at $1.75, and it has 0 web orders so far.
- **Before launch, nothing needs changing.**
  - On the stock branch, shop.unit_mode is 'none' for downloads, so the catalog answers {sell:false} even with sell_by_hand=true (pool.sql.test.mjs:68 pins this).
  - Keep sell_by_hand=true (Elise: "bán trên web"). The PDP keeps "Buy on Etsy" and its accurate "instant download via Etsy" line.
  - At the 22-23/12 deploy, confirm dragon-pattern reads {sell:false}.
  - Optional one-line tweak in the stock branch: the manage label "hàng tải về: web không bán" becomes "hàng tải về: web chưa bán (chờ phần gửi file)".
- **Schedule:** build 19-23/01, after P1a. It could go in 05-09/01 if Elise puts it ahead of P1a, but the first week of real orders is better kept quiet. Attended deploy around 26/01, then a live $1.75 smoke purchase by Elise, refunded.
- **Hard rule:** the new migration is written only after the stock branch is merged and deployed, because it re-creates shop_reserve and shop_complete in full.

====================================================
1. DATA MODEL (new migration 2027MMDD000100_shop_downloads.sql + rollback file)
====================================================
**The "download" kind**
- Use the existing shop.products.etsy_type = 'download', synced from Etsy every 30 minutes. No new kind column.
- A piece is sold as a download only when both are true:
  - (a) etsy_type = 'download';
  - (b) a row exists in shop.download_files. This is the go-live switch: no PDF uploaded means not offered.
- **shop.download_files:** one row per piece.
  - product_id (primary key, references products)
  - path: '^[a-z0-9-]{1,64}/v[0-9]{1,4}\.pdf$' in the private bucket 'downloads'
  - filename: the name the buyer's file gets, e.g. 'Purrlight-Studio-Sleeping-Dragon-Crochet-Pattern.pdf'
  - size_bytes ≤ 25 MB, sha256, uploaded_at
  - Files are never overwritten. A new version is v2.pdf plus a row update, and past buyers get the newest version on their next download.
- **shop.download_grants:** one row per order and digital piece.
  - gid uuid (gen_random_uuid), order_id, product_id, gen int default 1
  - expires_at: now()+30 days, or 1 day for test orders
  - max_uses 10, uses, first_at, last_at, revoked_at
  - unique (order_id, product_id)
  - No IP address and no email are stored (CONTRACT rule 4).
- **New columns:**
  - shop.order_items.digital boolean default false
  - shop.reservations.digital boolean default false
- **No stock:** digital lines never touch studio_qty, never write stock_ledger rows and are never "short". shop.unshipped(), the count screen (stock manage.js:1104) and stock_mode switching (stock :941-942) keep excluding them.

**Changed functions** (create or replace, full copies of the stock-branch versions)
- **shop.unit_mode:** 'digital' when every product on the unit is etsy_type='download' AND has a download_files row. A download without a file stays 'none'.
- **shop.available:** 'digital' → 999, like 'made'. It is always 'in' and holds do not matter.
- **public.shop_catalog:** a download piece's item becomes {sell:true, digital:true, opts}. catalog.ts:6-9 and :74-76 carry `digital`, and CONTRACT documents it.
- **public.shop_reserve:**
  - A digital line with qty > 1 answers error 'stock' with left 1, so the existing 409 path trims the line.
  - Store reservations.digital.
  - v_phys = any non-digital line. v_ship = 0 when there is no physical line, otherwise today's rule (see Q1 for whether the PDF counts toward $55).
  - Return lines[].digital and a top-level ship_needed (= v_phys).
- **public.shop_complete:**
  - A digital line (from reservations.digital, or on the late p_lines path from products.etsy_type) inserts order_items.digital=true, then `continue` before any stock work, for test and real orders alike.
  - It inserts the grant with `on conflict do nothing`, so webhook duplicates create one grant.
- **public.shop_order_email_claim:** each item gains digital and, for digital lines, gid and gen.
- **public.shop_order_email_result:** when the outcome is 'sent' and every line is digital, set fulfillment='shipped' and fulfillment_at=now(). A failed email leaves the order in "Mới" with the existing failed tag.
- **public.shop_admin_orders:** per item, digital and download status {uses, max, expires_at, revoked}. It never includes gid.
- **public.shop_admin_order_refunded:** also sets revoked_at on the order's grants, whatever is chosen for restock.
- **shop_admin_products:** gains file status (version, size, date) for the Món screen.

**New functions** (service_role only, like every shop_* function)
- **shop_download_take(gid, gen):**
  - One update: gen matches, not revoked, not expired, uses < max, order status 'paid', file row present.
  - Then uses+1, first_at and last_at set; it returns path and filename.
  - Otherwise it returns a reason: expired | used_up | invalid | not_ready, and not_ready never counts a use.
  - It does not depend on the shop mode: a paid buyer can download even while the shop is closed.
- **shop_download_giveback(gid, gen):** returns one use when signing failed.
- **shop_download_by_session(session_id):** the order's digital lines {gid, gen, product_id}, only if the order is paid and created within 2 hours. 'pending' when no order exists yet.
- **shop_admin_download_renew(order_id, product_id):**
  - gen+1, 30 new days, uses reset to 0, revoked_at cleared. The old link dies.
  - Refused while the order's email is sending or waiting (same-bytes rule).
- **shop_admin_download_file_set(product_id, path, filename, size, sha256):** used at upload.

====================================================
2. CART (js/cart.js; absent flag = physical, so old server + new cart behaves as today)
====================================================
- readCatalog (:353-372) keeps `digital`. avail() caps a digital line at 1.
- shipping(sub) becomes shipping(sub, hasPhysical): "none" when there is no physical line. The page sends s=0, which matches SQL v_ship and TS.
- "{amount} away from free US shipping." is shown only when there is a physical line.
- Pattern-only cart: the shipping row shows C5 and the note uses the existing "Tax is worked out at checkout."
- Adding a second copy shows C6.
- tools/check-site.js gains a check on the new pages for banned words.

====================================================
3. CHECKOUT (_shared/stripe.ts, handlers.ts)
====================================================
- Line gains digital?: boolean. linesOk accepts it.
- Per line tax_code: digital → TAX_CODE_DIGITAL, otherwise txcd_99999999. Shipping keeps txcd_92010001.
- **Pattern-only cart** (held.ship_needed === false):
  - KEEP shipping_address_collection[allowed_countries][0]=US.
  - Send NO shipping_options, so there is no shipping line.
  - Add custom_text[shipping_address][message] = C7.
- **Why keep the address** instead of billing_address_collection=required:
  - (1) Stripe keeps web orders US-only. Non-US buyers use the Etsy button, which avoids foreign digital-VAT duties: unknown, not taken on.
  - (2) Stripe says a shipping address must be collected for Google Pay to be offered while using Stripe Tax in Checkout.
  - (3) It gives a full address for Texas tax; Stripe advises against ZIP-only there.
  - (4) The code change is smallest.
  - Cost: a buyer types an address for a PDF, and C7 explains why.
- **Mixed cart:** exactly as today, with the shipping amount from SQL's rule.
- shippingCents in handlers: 0 when ship_needed === false.
- linesFromStripe is unchanged: the late path re-derives digital in SQL from products.etsy_type.

====================================================
4. TAX
====================================================
- **Candidates:**
  - txcd_10302000 "Digital Books - downloaded - non subscription - with permanent rights": instructional works such as manuals and cookbooks.
  - txcd_10503000 "Digital other news or documents - downloadable - permanent rights": the fallback.
  - Do not use txcd_10000000, which Stripe advises against for US sales.
- **Texas:**
  - Tax Code §151.010 says a taxable item sold in electronic form keeps its tax status, and a printed pattern is tangible personal property.
  - So the default is to COLLECT Texas tax. This is an inference: no Comptroller ruling on PDF patterns was found.
  - Elise's accountant confirms (Q3). Over-collecting is easier to fix than owing tax that was never collected.
- **Verification before go-live:**
  - (a) A Stripe Tax Calculation with the test key, a Pearland 77581 address and each candidate code. Pick the code that is taxable in Texas.
  - (b) The live smoke purchase must show a Texas tax line on the PDF.
- Changing the code later is one constant plus a redeploy.
- Other states: no registration, so Stripe collects $0 there (as for dolls).

====================================================
5. DELIVERY: a stable link, no attachment
====================================================
**Token**
- `t = <gid hex32>.<gen>.<mac>`, where mac = base64url(HMAC-SHA256(DOWNLOAD_LINK_SECRET, "purrlight-dl-v1|"+gid+"|"+gen)).
- It is deterministic, so every email retry has the same bytes (order-email.ts:4-8, CONTRACT "Order email" item 2).
- The secret lives in the function secrets of shop-webhook, shop-download and shop-admin. Rotating it kills every link, but only do that with 0 emails waiting.

**Link**
- `<site>/order/download.html?t=<t>`.
- <site> is the buyer's checkout origin from success_url when it is in SHOP_ORIGINS or SHOP_TEST_ORIGINS (the photoBase rule), otherwise https://studiopurrlight.com. Links stay on the shop's own domain, which matches CONTRACT item 7 and deliverability advice.
- A query string, not a fragment: link rewriters keep query strings reliably. The page has `<meta name="referrer" content="no-referrer">` (like order/thanks.html:14).

**order/download.html** (new static page, noindex)
- Shows C10 and a "Download the PDF" button. Nothing happens on page load, so mail scanners that pre-open links neither burn a use nor fetch the file.
- The click sends POST /shop-download {t}.
- On {url}, location.assign(url). The URL is a Supabase signed URL valid 120 seconds, with download=filename, and it is never put in an email.

**POST /shop-download** (new Edge Function, _shared/download.ts)
- CORS is the shop origins.
- Rate limit: shop_rate_hit('dl:'+callerHash, 30, 3600).
- Strict token regex and a constant-time HMAC check before any database call.
- Then shop_download_take, then createSignedUrl('downloads', path, 120, {download: filename}). If signing fails, giveback and answer 503.
- Answers:
  - 200 {url}
  - 410 {expired | used_up}
  - 404 {invalid}
  - 503 {not_ready | busy}
  - 429
- Body {s: session_id}, from the thanks page: shop_download_by_session gives 200 {links:[{id, name, t}]} or 202 {pending}.

**Thanks page** (order/thanks.html; cart.js thanksPage)
- It already reads ?s= and removes it at once (cart.js:1239). It keeps s in memory and, for an order with a pattern, shows C11.
- It polls up to 6 times over about 20 seconds while the webhook lands.
- This is the remedy for spam folders and mistyped emails.

**Order email** (order-email.ts)
- For each digital line, a download block (C8) after the lines table, in both HTML and text.
- "What happens next" per C9.
- The "Shipping" totals row, "Shipping to" and the shipping-page link only when the order has a physical line.
- A physical-only email stays byte-identical to today (snapshot test), so emails waiting at deploy cannot hit Resend 409.

**Why not an attachment:**
- The PDF size is unknown, up to 20 MB on Etsy, and attachments are heavy for spam filters.
- An attachment cannot be revoked on refund.
- It would make the claim and retry path carry megabytes.

**Re-send**
- **Core:** /manage/ "Làm mới link" (owner). It calls renew, gets back the new link, and shows a "Chép link" button. Elise pastes it into her reply to the buyer, who will have replied to the order email anyway.
- **Optional later (0.75 day):** a real "Gửi lại email" button. It needs the buyer email from the Stripe session in memory, a new short email and new words.

====================================================
6. FILE STORAGE AND UPLOAD
====================================================
**Bucket**
- 'downloads', private (public=false), with no storage.objects policies, so only service_role reaches it.
- file_size_limit 25 MB, allowed_mime_types ['application/pdf'].
- Deploy pre-check: `select public from storage.buckets where id='downloads'` must read false.

**Upload now** (attended, at the deploy)
- Elise puts the PDF in her own Google Drive with NO public link and tells Claude the file name.
- Claude reads it through the Drive connector, then checks:
  - %PDF- header, opens, page count, ≤ 25 MB;
  - Elise confirms page 1 is the final dragon pattern;
  - sha256.
- Claude uploads dragon-pattern/v1.pdf with the service key, downloads it back, compares sha256, then calls shop_admin_download_file_set.

**Later (optional, about 1 day)**
- "Tải PDF lên" in /manage/ Món (owner):
  - shop-admin returns createSignedUploadUrl for the next version path;
  - the page PUTs the file;
  - a second action checks size, header and sha256 and sets the row.

====================================================
7. MANAGE PAGE (manage/manage.js, admin.ts)
====================================================
- **Orders:**
  - A "tải về" tag on digital lines, plus "đã tải 2/10 · hạn 25/02" / "chưa tải" / "đã khoá".
  - The owner gets "Làm mới link" and "Chép link".
  - Pattern-only orders move to "Đã gửi" by themselves once the email is sent.
  - The refund dialog hides "trả lại kho" when there are no physical lines.
- **Món:**
  - "hàng tải về · PDF v1, 3,2 MB, 20/01", or "hàng tải về · chưa có file PDF — web chưa bán".
  - An alert when the file row exists but the object is missing.
- **Home:** an alert when more than 5 pattern-only orders arrive in 24 hours (possible card testing).
- **admin.ts:** a new owner-only action download_link (renew + build link). Staff never get it.

====================================================
8. REFUNDS AND DISPUTES
====================================================
- **Policy (Q2):** pattern sales are final, except a faulty file, which is fixed or refunded.
- **Mechanics:** unchanged. Refund in Stripe, then tap "Đã hoàn tiền". That revokes the link; there is no stock to restock.
- If the tap is forgotten, the link still dies after 30 days. The P1b charge.refunded prompt would cover it.
- **Dispute evidence:** uses, first_at and last_at per grant, entered as text in Stripe's access_activity_log. IPs are not kept (rule 4).

====================================================
9. CUSTOMER WORDS FOR APPROVAL (CONTRACT rule 6)
====================================================
None of these uses toy, plush, nursery, safe or "on its way", and none uses "instant", because email can lag.

**C1. PDP details, first line** (replaces "…instant download via Etsy after payment")
- EN: "Digital PDF in English, US crochet terms. Buy it here and we email you a download link right after payment, or buy it on Etsy."
- VN: File PDF tiếng Anh, thuật ngữ móc kiểu Mỹ. Mua trên web thì shop gửi link tải qua email ngay sau khi trả tiền, hoặc mua trên Etsy.

**C2. PDP details, last line** (replaces "Digital download — all sales final")
- EN: "Digital download: sales are final. If the file won't open or a page is missing, write to us and we'll put it right."
- VN: Hàng tải về không đổi trả. File không mở được hay thiếu trang thì khách nhắn, shop sửa cho.

**C3. PDP "Shipping & processing" → "Delivery", for patterns** (template block plus products.js `digital:true`; main.js swaps it)
- EN: "Nothing is mailed. After payment, a download link shows on the thank-you page and arrives by email. It works for 30 days and up to 10 downloads; if it runs out, reply to your order email and we'll send a new one."
- VN: Không gửi bưu điện. Trả tiền xong, link tải hiện ở trang cảm ơn và gửi qua email; dùng 30 ngày, tối đa 10 lần; hết thì trả lời email, shop gửi link mới.

**C4. PDP "The Purrlight Promise", for patterns**
- EN: "Questions while you crochet? Reply to your order email and we'll help you through it."
- VN: Đang móc có chỗ chưa rõ, khách trả lời email đơn hàng, shop chỉ cho.

**C5. Cart, pattern-only shipping row**
- EN: "No shipping: patterns are sent by email."
- VN: Không có phí gửi: mẫu gửi qua email.

**C6. Cart, second copy**
- EN: "This pattern is already in your cart."
- VN: Mẫu này đã có trong giỏ.

**C7. Stripe page, pattern-only order, beside the address**
- EN: "Your pattern comes by email; nothing is mailed. We ask for your US address to work out sales tax."
- VN: Mẫu gửi qua email, không gửi bưu điện. Shop hỏi địa chỉ ở Mỹ để tính thuế.

**C8. Email download block**
- EN heading "Your pattern"; button "Download the PDF"; note "The link works for 30 days and up to 10 downloads. If it stops working, just reply to this email."
- VN: "Mẫu của bạn" / "Tải file PDF" / Link dùng 30 ngày, tối đa 10 lần; link không dùng được thì cứ trả lời email này.

**C9. Email "What happens next"**
- EN: "Your pattern is ready now: use the button above to download it."
- Pattern-only orders get only this line. Mixed orders get it plus the two existing shipping sentences.
- VN: Mẫu đã sẵn sàng, bấm nút ở trên để tải.

**C10. Download page**
- EN:
  - title "Download your pattern"; button "Download the PDF"; "Getting your file…"
  - "This link has expired or has been used 10 times. Reply to your order email and we'll send you a new one."
  - "This link doesn't work. Please open it again from your order email."
  - "We couldn't get your file just now. Please try again in a few minutes."
- VN: Tải mẫu / Đang lấy file / Link hết hạn hoặc đã dùng 10 lần, trả lời email để nhận link mới / Link không đúng, mở lại từ email / Chưa lấy được file, thử lại sau vài phút.

**C11. Thanks page**
- EN:
  - "Your pattern is ready" + button "Download the PDF" + "We've emailed you the link too."
  - While waiting: "Getting your download link…"
  - Fallback: "Your download link will be in your email in a few minutes."
- VN: Mẫu đã sẵn sàng + nút tải + link cũng đã gửi qua email / Đang lấy link / Vài phút nữa link sẽ có trong email.

**C12. shipping-returns.html, new section "Digital patterns"**
- EN: "Patterns bought on this website are sent by email as a download link, with no shipping charge. Because a file can't be sent back, pattern sales are final. If your file won't open or something is missing, write to us and we'll fix it or refund you."
- VN: Mẫu mua trên web gửi bằng link tải qua email, không tính phí gửi. File không trả lại được nên không hoàn tiền; file lỗi hay thiếu thì shop sửa hoặc hoàn tiền.

**Not customer-facing** (Vietnamese manage labels, listed in §7): no approval needed.

**Doc and tool fixes:**
- tools/shop-sync-catalog.js:28-30 and :93 (reason text; keep the :99 refusal of a web discount, so $1.75 = Etsy price).
- server/catalog/options-review.json:238-240.
- CONTRACT.md: a new "Downloads (v1.7)" section, plus the :57 / stock :59-63, :85, :541 lines.
- README.

**Web price:** $1.75. Stripe's fee on this account was not checked, but the fixed part is a large share of $1.75.

====================================================
10. TESTS
====================================================
**SQL** (new downloads.sql.test.mjs; offweb, pool, shop and orderemail updated)
- 'digital' only with etsy_type download plus a file row; catalog flag; reserve qty>1 → stock left 1.
- Pattern-only ship 0, with ship_seen mismatch → 409; mixed shipping per Q1.
- Digital lines never short and write no ledger rows; studio counts unchanged.
- One grant over duplicate deliveries and the late p_lines path; test grant 1 day.
- take: expiry, cap, revoked, refunded order, wrong gen, missing file (no use counted), giveback.
- Refund revokes; renew bumps gen and is refused while the email is waiting.
- Email claim shape; auto-"shipped" only on 'sent' and all-digital.
- by_session 2-hour window and pending.
- The stock_mode switch and the count screen refuse digital.
- The rollback file applies, and the stock suite passes unchanged.

**TS** (logic, handlers, order-email, admin)
- checkoutForm, pattern-only: US address, no shipping_options, custom_text, digital tax code.
- checkoutForm, mixed: shipping present, per-line codes. linesOk accepts digital.
- Token HMAC: deterministic, constant-time, bad shapes rejected before any database call.
- shop-download: rate limit, every answer, signed-URL shape, giveback on sign failure, CORS.
- Email: the same bytes over 5 retries with the link; a physical-only email byte-identical to the current snapshot; the link host is the shop site; no secret or personal detail in logs.
- admin: download_link is owner-only.

**Front end:** cart cap 1, shipping row and `s` value; banned-word check on new pages.

====================================================
11. DEPLOY ORDER (attended, hh:20-hh:40 UTC) AND ROLLBACK
====================================================
**Pre-checks**
- Copy approved; tax code verified.
- Bucket private. File uploaded with matching sha256.
- DOWNLOAD_LINK_SECRET set on all three functions.
- Resend click and open tracking confirmed OFF for the sending domain (current state unknown).
- 0 order emails 'waiting'; 0 live holds.

**Steps**
1. Deploy shop-checkout, shop-webhook, shop-admin and the new shop-download. They are backward compatible: absent flags mean physical.
2. Apply the migration. Nothing is offered yet because no file row exists.
3. Push the static site: cart.js, download.html, thanks, PDP and shipping-returns.
4. Run shop_admin_download_file_set. This is the go-live: dragon-pattern shows Add to cart.
5. Elise buys one copy live with her Pearland address. Check:
   - Texas tax line, no shipping line, Google Pay offered;
   - email with link; download works; order auto-"Đã gửi".
   Then refund in Stripe, tap "Đã hoàn tiền", and confirm the link answers "doesn't work".

**Rollback**
- R0: "Không bán" on dragon-pattern. Instant, and existing buyers' links keep working.
- R1: the rollback migration.
- R2: redeploy the functions from the previous commit. Only after R0, because old checkout code would charge shipping on a PDF.

====================================================
12. EFFORT (Claude days)
====================================================
| Work | Days |
|---|---|
| Migration, rollback and SQL tests | 1.5 |
| stripe/handlers/shop-download and TS tests | 1.0 |
| Order email and tests | 0.5 |
| cart.js, download page, thanks page, PDP template, products.js, shipping-returns, check-site | 1.0 |
| manage.js and admin action | 0.5 |
| Docs and tools | 0.25 |
| Independent review and fixes | 0.5 |
| **Total** | **about 5.25** |

- Plus a 1-hour attended deploy; Elise needs about 30 minutes there.
- Elise also: about 20 minutes to approve the words, putting the PDF in Drive, and asking her accountant.
- Optional later: the "Gửi lại email" button (0.75), owner upload in /manage/ (1.0), a per-order "Licensed to order #N" stamp on the PDF (about 1, not recommended for v1).

====================================================
13. CRITIC PASS: what could go wrong, and the fix built in
====================================================
1. **Link forwarded or posted online.**
   - Fix: 10 uses and 30 days; renew kills the old link (gen); refund revokes; rotating the secret kills every link; signed URLs last 120 seconds; private bucket; per-IP rate limit.
   - Residual: a buyer can share the PDF file itself. No link design stops that; it is the same on Etsy.
2. **Mail scanners open the link and burn uses or fetch the file.**
   - Fix: the email links to a static page; only a button click (POST) counts and signs; nothing downloads automatically.
3. **Resend click tracking rewrites the link** through a shared tracking domain (spam signal, and the link passes through another host).
   - Fix: tracking confirmed off before deploy; a test asserts the link host.
4. **Email in spam, mistyped address, or Resend failure.**
   - Fix: the thanks page shows the download within 2 hours, by session; the existing failed tag keeps the order in "Mới"; "Làm mới & chép link" lets Elise send it by hand. Reply-to already reaches her Gmail.
5. **Same-bytes rule broken** (Resend 409 counted as failed).
   - Fix: the link is built from stored gid and gen plus a fixed site, with no dates in the block; renew is refused while the email is pending; the physical-only email snapshot is unchanged; deploy with 0 waiting emails.
6. **File too large or wrong.**
   - Fix: bucket limit 25 MB, PDF type only; Claude checks header, page count and sha256 round trip; Elise confirms page 1; no attachment, so Resend's 40 MB limit never applies.
   - Egress: Supabase Free is 5 GB, about 250 downloads a month at 20 MB. The project's plan is unknown; check it, and the 10-use cap bounds abuse.
7. **File missing after a sale** (deleted, path typo).
   - Fix: offering is gated on the file row; versioned paths are never overwritten; take answers not_ready without counting; manage alerts "PDF thiếu".
8. **Tax wrong.**
   - Fix: both codes checked with a Pearland address in a Stripe Tax Calculation, plus the live smoke purchase; the accountant confirms; the default is to collect; the code is one constant.
9. **Non-US buyers / foreign VAT.**
   - Fix: a US address is required on every web order; buyers outside the US use the Etsy button.
10. **Card testing with a cheap download** (fees, $15 disputes).
    - Fix: the existing per-IP checkout limit and hold caps, card-only, Stripe Radar; the manage alert at more than 5 pattern-only orders in 24 hours; "Không bán" is instant.
11. **Chargebacks.**
    - Fix: use count and download times as evidence, without IPs (rule 4).
12. **Stale cart.js in a browser.**
    - Fix: an absent flag means physical; the server corrects with 409 (shipping, or stock left 1); the static site is pushed before the go-live row.
13. **Rollback mismatch** (old functions with new SQL would charge shipping on a PDF).
    - Fix: R0 "Không bán" always comes first.
14. **Stock interplay.**
    - Fix: digital lines never write ledger rows or touch studio_qty; the stock suite must pass unchanged; the count screen and mode switch exclude downloads.
15. **Refund done in Stripe but not tapped.**
    - Fix: the link still dies at 30 days; P1b's charge.refunded prompt.
16. **Shop closed** (mode or the 72-hour stale close) **strands paid buyers.**
    - Fix: downloads ignore the shop mode.
17. **Free-shipping gaming** (if the PDF counts).
    - Worst case: one $5.99 fee lost when the physical subtotal is $53.25-$54.99. Revisit after a month.
18. **Banned or over-promising words.**
    - Fix: "instant" dropped; check-site scans new pages for toy/plush/nursery/safe/"on its way".
19. **Merge conflict with the stock branch.**
    - Fix: written only after it merges and deploys; both test suites run.
20. **Google Pay lost on pattern-only orders.**
    - Avoided: an address is still collected. Apple Pay and Google Pay sheet appearance is to be seen in the smoke test.

====================================================
14. UNKNOWNS (not guessed)
====================================================
- The PDF's file size.
- How Stripe Tax treats the two codes in Texas, and the Texas ruling for craft patterns (accountant).
- The account's Stripe API version and exact fees on $1.75.
- The Supabase plan.
- Whether Resend click tracking is on today.
- How the wallet sheets look without shipping options.

## Research: code

## Selling dragon-pattern (a PDF download) on the web: what has to change

This was a read-only investigation. I edited nothing and called no live Etsy, Stripe or Resend API. Base code is /home/user/purrlight-web at a098e76. The stock branch is /home/user/pw-stock (claude/cart-stock @ 6a4c536). Paths without a prefix are in purrlight-web; "stock:" marks the stock branch.

### 0. Live data (aggregate SQL, 16/12 about 22:15 UTC)
- **Product row:** id dragon-pattern, listing 4399784660, name "Sleeping Dragon — Crochet Pattern (PDF)".
  - sell_default=false, sell_by_hand=true, etsy_type='download'.
  - note=false, in_catalog=true, off_web=false, web_off_cents=0.
  - shop.sells(...)=true.
- **One option:** k 28087682218, sig "4399784660:", label "".
  - Price 175 cents on Etsy and 175 on the web.
  - Unit L:4399784660, etsy_qty 991, web_pending 0.
  - enabled, not hidden, reviewed; available()=991.
- **Etsy row (vietdelight.listing_details):**
  - state active, price 1.75, quantity 991, has_variations false.
  - extra.listing_type "download", shipping_profile_id null, personalizable false.
  - The Etsy title reads "Crochet Dragon Plush Toy, Stuffed Animal Dragon, Nursery Decor", which does not match a PDF. The site uses its own name.
- **Settings:** mode test, ship_flat_cents 599, free_from_cents 5500, automatic_tax true.
- **Live shop_catalog() for this piece:** `{sell:true, opts:[{k:"28087682218", label:"", priceCents:175, state:"in"}]}`.
  - So on test sites the piece is offered today, at $1.75 plus $5.99 shipping.
  - This happens because a hand switch beats etsy_type: server/supabase/migrations/20261215000100_shop_off_web.sql:33-34.
- **Orders and holds:** 0 orders (test or real) contain it; 0 live holds.
- **Schema state:**
  - The stock-pool migration is not applied live (no shop.stock.studio_qty).
  - The order-email migration is applied.
  - pgcrypto is installed.
  - storage.buckets is empty: no Storage bucket exists yet.
- **Launch risk:** if the shop opens on 02/01 before the stock branch is deployed, a real buyer could pay $7.74 and receive no file. Either deploy the stock branch first or set dragon-pattern to "Không bán".

### 1. What the code does today, and after the stock branch
- **a098e76:**
  - shop.sells lets sell_by_hand override etsy_type (off_web.sql:29-35).
  - The catalog offers the piece (off_web.sql:39-75) and reserve holds it (off_web.sql:170-172, 183).
  - Checkout charges shipping on it (handlers.ts:241, shipping.ts:13-15) and tags it as tangible goods (stripe.ts:9, 88).
  - Nothing delivers a file. `grep download` finds only shop.sql:34 (the etsy_type comment).
- **Stock branch:**
  - shop.unit_mode returns 'none' for any non-physical piece (stock: 20261217000100_shop_studio_pool.sql:139-150), so available() is null (:158-174).
  - The catalog drops the option (:250), reserve returns 409 left 0 (:262, via off_web.sql:183), and count/made-to-order refuse it (:941-942).
  - If a download line ever reached shop_complete, it would take 0 and be marked short (:384-406). The manage page would then show "thiếu hàng — kiểm tra ngay" (stock: manage/manage.js:719).
  - The manage page labels the piece "hàng tải về: web không bán" (stock: manage.js:1029).
  - Selling downloads means replacing this 'none' path with a real 'digital' mode. It must build on the stock branch after merge.

### 2. Change map

**A. Offer rules (SQL plus the list tool)**
- **stock: shop.unit_mode / shop.available (:139-174):** add a 'digital' mode, separate from 'none' and 'made'.
  - Always offered.
  - Never counted, never short, no ledger rows.
  - Gate it on a file existing for the piece, so it cannot go live before the PDF is uploaded. The new table/column is to be designed.
- **stock: shop_catalog (:223-261):** add a `digital: true` flag on the item.
  - Today an item is only `{sell, note?, opts}`: catalog.ts:6-9 and :74-76 must carry the flag, and CONTRACT.md must document it.
- **shop_reserve (off_web.sql:77-222; the stock branch leaves it unchanged):**
  - Skip availability for digital lines.
  - Cap their qty, e.g. 1 per order (currently qty 1..10 at :124, per-buyer cap 10 at :159).
  - Compute v_ship over physical lines only, and 0 when there are none (today it uses all lines at :198).
  - Return a per-line digital flag and a "needs shipping" flag (:211-220).
- **shop.reservations:** add a digital column (shop.sql:97-114; qty check at :105).
- **shop.orders / shop.order_items:** add a digital marker or a download-grant record (shop.sql:121-150).
- **tools/shop-sync-catalog.js:**
  - DIGITAL list at :41 and its reason "a file: stays on Etsy" at :93.
  - :99 refuses any web price for a DIGITAL piece. With MAX_OFF_SHARE 0.25 (:59), at most 43¢ off $1.75.
  - The header comment at :28-30 claims "the server also refuses any listing Etsy calls a download", which is false on a098e76.
- **Stale docs:** server/catalog/options-review.json:238-240 (status "no", "vẫn bán trên Etsy"); CONTRACT.md:57; stock: CONTRACT.md:59-63, :85, :541; stock: README.md:58, :316.

**B. Cart (js/cart.js; the stock branch changes only "Only N left")**
- **Quantity:** MAX_QTY 10 at :100 and MAX_PIECES 10 at :102. avail() (:295-305) caps a line from state/left.
  - A download needs cap 1 from the new catalog flag. Faking `low,left:1` would print "Only 1 left" on a098e76.
  - The 409 "fewer" message (:836-840) says "We have {n} … left", which is wrong for a PDF.
- **Flag parsing:** readCatalog (:353-372) drops unknown fields, so it must keep `digital`.
- **Shipping:**
  - shipping() (:326-331) applies flat/free to the whole subtotal. It must use the physical subtotal and return "no shipping" for an all-download cart.
  - The ship row draw is at :514-524 and :665-672.
  - Words: "US shipping", "{amount} away from free US shipping.", "Shipping and tax are worked out at checkout." (:61-65).
  - The page sends `s` (:888-889), and the server rejects it with 409 if it differs. Cart, SQL :198 and TS shipping.ts:13-15 must all use the same rule.
- **Server cart parse:** server/supabase/functions/_shared/cart.ts:7, 57, 66 hold the qty 1..10 check. It can stay; the SQL enforces the download cap.

**C. Checkout (_shared/stripe.ts, handlers.ts)**
- **Line type:** `Line` (stripe.ts:16) and linesOk (:51-66) need the digital flag.
- **Tax code:** today TAX_CODE_GOODS = "txcd_99999999" (general tangible goods) is set on every line (:9, :88). Shipping uses txcd_92010001 (:10, :109).
  - A download needs a digital code. Candidates from Stripe's list:
    - txcd_10503000 "Digital other news or documents - downloadable - non subscription - with permanent rights" (txcd_10503001 is the "limited rights" variant).
    - txcd_10302000 "Digital Books - downloaded - … permanent rights" (txcd_10302001 is "limited rights").
    - txcd_10000000 "General - Electronically Supplied Services".
  - Which one is right for a personal-use crochet pattern is a tax decision, not made here.
- **Automatic tax:** automatic_tax[enabled] (:93) is fed by held.automatic_tax (handlers.ts:242); it is true live.
- **Shipping fields:** `shipping_address_collection[allowed_countries][0]=US` (:102) and a single fixed shipping_options rate (:103-109) are always set.
  - An all-download order should omit both.
  - A mixed cart keeps both, with the amount from physical lines only.
- **Effects of dropping the shipping address (from Stripe docs):**
  - Stripe Tax uses the billing address instead; with billing_address_collection 'auto' (the default), Checkout collects it "when needed".
  - "To make sure Google Pay is offered … while using Stripe Tax in Checkout, you must collect a shipping address", so an all-download checkout would lose Google Pay.
  - The US-only rule today exists only through the shipping address (:102). Without it, non-US buyers could pay. Stripe only collects tax where registered (Texas). I did not check how to limit billing countries, or foreign digital-VAT duties: unknown.
- **Words:** WORDS shipFree/shipFlat (stripe.ts:20-25).
- **Late-payment path:** linesFromStripe (:177-200) only reads item_id/k/sig. The digital flag can be re-derived from products.etsy_type, as stock :336-343 already looks the option up by sig or k.

**D. Webhook / shop_complete**
- handlers.ts:327-350 can stay. p_shipping_cents falls back to 0 (:339).
- **stock: shop_complete (:274-436):**
  - Digital lines take qty with no stock change and are never short. Today they would be 'none', take 0 and be marked short at :384-406.
  - Create the download grant here, once.
  - An all-download order could be set to fulfillment 'shipped', or to a new value. The check allows only new/making/shipped (20261213000100_shop_admin.sql:17, 49).
  - Test orders: decide whether a test order gets a working link.
- **stock: shop_admin_order_refunded (:991-1045):** already skips non-counted units. It should also revoke the download.

**E. Order email (_shared/order-email.ts, 20261216000100_shop_order_email.sql)**
- **Claim data:** shop_order_email_claim returns only name/label/qty/unit_cents per item (:67). It needs a per-line digital flag, and the order id/date for the link.
- **Current shipping wording:**
  - "What happens next": "Every piece is checked by hand before it ships." and "Orders placed on this website ship from our studio in Pearland, Texas, and our workshop in Vietnam." (order-email.ts:201-207).
  - A link to the shipping page (:208, :270, :323).
  - A totals row "Shipping" that would show $0.00 (:259).
  - "Shipping to" already hides when there is no address (:269, :320).
  - An all-download order needs different sentences; a mixed order needs both. These are new words for Elise to approve (CONTRACT.md:426-433, rule 6).
- **Where the download goes:**
  - HTML: a new block after the lines table, before "What happens next" (between :314-316 and :321).
  - Plain text: after the lines (:266-270).
  - An attachment would be an `attachments` field in the Resend body (:422).
- **Hard constraint:** every retry must send the same bytes under Idempotency-Key "order-confirmation/<order>" (order-email.ts:4-8, :566; CONTRACT.md:390-397). Otherwise Resend answers 409 invalid_idempotent_request, which counts as failed.
  - So a Storage signed URL made at send time cannot go in the email.
  - Use a stable link instead: either a token stored at shop_complete, or HMAC(secret, order id + k) computed by the function.
  - A new endpoint checks it (paid, not refunded, time window, download cap, rate limit via shop_rate_hit) and redirects to a short-lived signed URL.
  - supabase-js is already loaded (runtime.ts:3). Storage `createSignedUrl(path, expiresIn seconds, {download})` was checked in the docs; no bucket exists yet.
  - An attachment read from Storage is byte-stable too. Resend's limit is 40 MB per email after base64, and batch sends cannot carry attachments. The PDF's size is unknown.
- **Failure fallback:** a failed email tells Elise "chị gửi tay cho khách" (manage.js:643). For a download that means she emails the file herself.

**F. Manage page**
- **Orders (a098e76 manage/manage.js):**
  - Pills: :647-656. Fulfilment steps Mới/Đang làm/Đã gửi: :636, :765-771. Ship row: :757.
  - The home "đơn cần làm" filter is :583-584 (stock: :610).
  - Summary orders_new/orders_making count every paid order (stock: :769-770). shop_admin_orders `waiting` = fulfillment<>'shipped' (order_email.sql:117, :128; stock: :789, :802).
  - So an all-download order would sit in "Mới" forever unless it is auto-moved.
  - Items carry no digital flag (order_email.sql:124), so a download line needs a "tải về" tag.
- **Món:**
  - stock: stockText says "hàng tải về: web không bán" (:1029); the count screen excludes non-physical pieces (:1104), which is fine.
  - Needs a "PDF uploaded / missing" line and a way for a non-technical owner to upload or replace the file: a new admin.ts action, or the Supabase dashboard.

**G. Product page and copy**
- **js/products.js:189-200:** price 1.75, badge "", category "Patterns & Printables".
  - :198 says "This is the pattern only; no physical item is sent."
  - :199 says "instant download via Etsy after payment" and "Digital download — all sales final". This must change for web sales.
  - Also in NOT_HANDMADE (:590), QUIET (:597) and the CATEGORIES blurb (:618). The email thumbnail exists (assets/img/email/dragon-pattern.jpg; email-photos.ts:21).
- **product.html template**, baked into public/product-dragon-pattern.html (gitignored build output, tools/build-seo.js:51-131):
  - Price at :79. "Buy on Etsy" at :89 (cart.js puts Add to Cart before it).
  - "Shipping & processing" at :99-104 says web orders ship from Pearland and Vietnam (built page :96-100).
  - "The Purrlight Promise" at :107-110 says "Every piece is checked by hand before it ships… message us on Etsy" (built :106).
  - main.js:372-376 only hides the safety line and .pdp-note for NOT_HANDMADE. A download needs its own shipping and promise text.
- **shipping-returns.html:80-93** has no policy for downloads sold on the website.
- **Thanks page:** order/thanks.html:60 ("Look for your receipt in your email.") is generic and needs no change.

**H. Tests to extend**
- logic.test.mjs:190, 194, 267-268: tax code and US shipping fields.
- stock: shop.sql.test.mjs:167 ("a download stays on Etsy") and :718.
- stock: pool.sql.test.mjs:68-76, 159, 706-710.
- offweb.sql.test.mjs:103.
- admin.test.mjs:1389, 1427.
- order-email.test.mjs: words and same bytes across retries.

### 3. Delivery source (Etsy API docs, public OpenAPI spec)
- getAllListingFiles is GET /v3/application/shops/{shop_id}/listings/{listing_id}/files; getListingFile is …/files/{listing_file_id}. Both need OAuth scope listings_r.
- The ShopListingFile object has listing_file_id, listing_id, rank, filename, filesize, size_bytes, filetype and create_timestamp. There is no download URL.
- So the web cannot pull the PDF from Etsy. Elise must upload her own copy to a private Storage bucket.

### 4. Decisions for Elise
1. Quantity cap for a PDF: 1 per order is recommended.
2. Mixed carts (PDF plus a doll) allowed? Does the PDF count toward free shipping from $55? Recommended: allowed, physical subtotal only.
3. Delivery method: a stable email link to a download endpoint (recommended: survives retries, can be revoked on refund, re-downloadable), an attachment, or both.
4. Link lifetime and download limit.
5. Tax code: ask her accountant.
   - Secondary sources and Tax Code §151.009/151.010 suggest Texas taxes digital products. I did not verify this against a Comptroller rule for PDF patterns.
   - On Etsy, Etsy collects that tax; on the web she does, under her Texas registration.
6. Non-US buyers of an all-download cart: allowed or not?
7. New buyer-facing words: PDP details and shipping block, cart shipping row, email "What happens next" and download block, refund policy for web downloads ("all sales final"?).
8. Web price: $1.75, same as Etsy. Any discount is at most 43¢ under the current 25% rule. Stripe's fixed per-charge fee was not checked but is a large share of $1.75.

### 5. Unknowns
- The PDF's file size.
- Whether Checkout can restrict billing countries.
- Foreign VAT duties on digital sales.
- The correct Stripe tax code for this product.
- How Texas taxes this specific product.
- resend.com docs could not be fetched (host not allowed in this session); the Resend facts above come from search results only.

Sources: [Stripe tax codes](https://docs.stripe.com/tax/tax-codes), [Stripe Tax with Checkout page](https://docs.stripe.com/tax/checkout/page), [Resend attachments](https://www.resend.com/docs/dashboard/emails/attachments), [Supabase createSignedUrl](https://supabase.com/docs/reference/javascript/storage-from-createsignedurl), Etsy OpenAPI spec (https://www.etsy.com/openapi/generated/oas/3.0.0.json), [Texas Tax Code ch. 151](https://statutes.capitol.texas.gov/Docs/TX/pdf/TX.151.pdf), [MTC Texas slides](https://www.mtc.gov/wp-content/uploads/2023/07/MTC-B2B-training-Texas-Slides.pdf), [Sales Tax Handbook: Texas digital products](https://www.salestaxhandbook.com/texas/sales-tax-taxability/software-and-digital-products).

## Research: external

## External facts for selling dragon-pattern (a downloadable PDF) on the web

### How the research was done
- I could read docs.stripe.com and supabase.com directly. The proxy refused resend.com, developers.etsy.com and comptroller.texas.gov (connect_rejected 403). GitHub's etsy/open-api repo is not enabled for this session. Facts from those hosts below come from search-engine snippets of their pages, not from reading the pages. Each one is marked [snippet].
- Stripe's docs are shown at API version 2026-11-18.endive. `stripe.ts` sends no `Stripe-Version` header, so the account's default version applies, and I don't know which version that is.
- Local facts (read-only):
  - `shop.products` has 1 download listing (dragon-pattern: `sell_by_hand=true`, `in_catalog=true`) and 33 physical listings.
  - The Etsy token scopes are `transactions_r listings_r shops_r` (`/home/user/purrlight-web/server/supabase/functions/etsy-connect/index.ts:28`).
  - `/home/user/purrlight-web/server/supabase/functions/_shared/stripe.ts` sets `TAX_CODE_GOODS="txcd_99999999"` on every line (line 88). It always sets `shipping_address_collection` to US and one `shipping_options` rate (lines 102-109).

### 1. Stripe Tax code for a PDF pattern, and Texas tax
**Stripe's codes**
- Stripe has no code for "pattern" or "PDF". Its docs tell agents not to guess a code: list the candidates and let the owner (or her accountant) confirm. The two closest exact codes, both on Stripe's list (https://docs.stripe.com/tax/tax-codes):
  - `txcd_10503000` "Digital other news or documents - downloadable - non subscription - with permanent rights". Description: "Individual digital news articles, newsletters, and other stand-alone documents … downloaded to a device with permanent access granted."
  - `txcd_10302000` "Digital Books - downloaded - non subscription - with permanent rights". Description: "works … generally recognized … as books … novels, … repair manuals, … cookbooks".
- Less close: `txcd_10505001` (Digital Finished Artwork) and `txcd_20060358` (online courses with written material).
- Don't use `txcd_10000000` (General - Electronically Supplied Services) for US sales. Stripe: "This generic code doesn't capture the distinctions that determine taxability in many states" (https://docs.stripe.com/tax/digital-products).
- The tax code can be set on each line through `line_items[].price_data.product_data.tax_code` (https://docs.stripe.com/tax/checkout/page). So digital lines can carry a digital code while physical lines keep `txcd_99999999`.
- How Stripe Tax treats either code in Texas is not published in the docs I could read. Check it with a Stripe test-mode session or Tax Calculation using a TX address before launch.
- Stripe Tax only collects tax where the account has a registration. Elsewhere the calculation returns zero tax (https://docs.stripe.com/tax/customer-locations).

**Texas law**
- Tax Code §151.010: selling a taxable item "in electronic form instead of on physical media does not alter the item's tax status". §151.009 defines tangible personal property to include property "perceptible to the senses in any other manner" (https://statutes.capitol.texas.gov/Docs/TX/htm/TX.151.htm) [snippet].
- The Comptroller's Feb 2020 Tax Policy News: "educational materials, whether digital or physical, are taxable items", and related shipping or handling fees are taxable too (https://comptroller.texas.gov/taxes/tax-policy-news/2020-february.php) [snippet]. Secondary sources say downloaded e-books, music and images are taxable in TX (https://lorman.com/resources/texas-sales-and-use-tax-tangible-personal-property-16906).
- No Texas ruling on craft or knitting/crochet PDF patterns was found. Treating a downloaded pattern as taxable in TX is an inference, not a confirmed ruling.
- For contrast, New York ruled downloadable craft patterns not taxable there (https://tax.ny.gov/pdf/advisory_opinions/sales/a12_26s.pdf).
- Rates: 6.25% state tax plus up to 2% local.
- 2026 changes I found are about data processing / marketplace fees (Rule 3.330, adopted, prospective; https://taxnews.ey.com/news/2026-2618-texas-comptroller-adopts-rule-amendments-to-exclude-platform-fees-and-marketplace-services-from-the-definition-of-data-processing-services), streaming (Rule 3.313, proposed) and cloud/AI (Rule 3.308, proposed). None is about downloaded goods.
- Texas local-tax sourcing for in-state sellers is mostly based on where the order is received, with extra local use tax when delivered to a higher-rate area (https://comptroller.texas.gov/taxes/publications/94-105.php) [snippet]. Stripe still lists Texas among states where a ZIP code alone is not recommended (https://docs.stripe.com/tax/customer-locations).

### 2. Stripe Checkout for digital-only and mixed carts
**Digital-only session**
- `shipping_address_collection` and `shipping_options` are both optional (https://docs.stripe.com/api/checkout/sessions/create). Leaving both out means no address step and no shipping line.
- Without a shipping address, Checkout taxes on the billing address (https://docs.stripe.com/tax/checkout/page).
- `billing_address_collection`:
  - `auto` (default): "When using automatic_tax, Checkout will collect the minimum number of fields required for tax calculation."
  - `required`: always collects the full billing address.
- Stripe can calculate US tax from country plus ZIP code, but not from country and state alone. It recommends against ZIP-only in Texas and recommends a full address in the US. So for digital-only carts, `billing_address_collection=required` is the precise choice.
- The new `automatic_tax.address_collection_precision` (`minimal`/`full`) only takes effect when `ui_mode` is `form` (https://docs.stripe.com/changelog/endive/2026-11-18/automatic-tax-address-collection-precision). It does not apply to our hosted page.
- **Google Pay:** Stripe says that to make sure Google Pay is offered while using Stripe Tax in Checkout, "you must collect a shipping address" (https://docs.stripe.com/tax/checkout/page). Digital-only sessions without a shipping address may lose Google Pay. Apple Pay was not mentioned, so its behavior is unknown.
- **Non-US buyers:** Checkout has no allowed-countries list for the billing address. Stripe's documented workaround is a Radar rule that blocks when `billing_address_country` is not in a list (https://support.stripe.com/questions/block-payments-from-tax-unsupported-countries-using-radar) [snippet].
  - This matters because EU VAT on e-services/e-books sold to consumers by non-EU sellers has no threshold; the €10,000 threshold is only for EU-established sellers (https://vatit.com/blog/oss-for-digital-services-10-things-eu-and-non-eu-suppliers-need-to-check/). Secondary sources; the "from the first sale" point is an inference.
  - Today shipping is US-only, so physical orders are already limited to the US.

**Mixed cart**
- Stripe Tax uses a single customer address for the whole session. With a shipping address collected, that address is used for every line, the pattern included (https://docs.stripe.com/tax/customer-locations).
- The shipping rate keeps `tax_code` `txcd_92010001`.
- Whether the pattern counts toward the $55 free-shipping threshold is a business decision, not a Stripe rule.

**Other relevant Checkout options**
- `consent_collection.terms_of_service=required` adds a required checkbox. It needs a terms-of-service URL set in Dashboard → Public details.
- `custom_text.submit` / `custom_text.terms_of_service_acceptance` take up to 1200 characters (https://docs.stripe.com/api/checkout/sessions/create).
- Managed Payments (Stripe as merchant of record) does not support physical goods (https://docs.stripe.com/payments/managed-payments/eligibility), so it does not fit a shop that mixes both.

### 3. Resend: attachment or signed link
- **Size limit:** "Emails can be no larger than 40MB (including attachments after Base64 encoding)" (https://resend.com/docs/dashboard/emails/attachments, https://resend.com/docs/api-reference/emails/send-email) [snippet]. Base64 adds roughly a third to file size.
- **How attachments are given:** as `content` or as a remote URL in `path`. A snippet from the Create Draft endpoint says Resend downloads the `path` file itself; I could not confirm this for Send Email.
- Attachments are not supported by the batch endpoint.
- Some file types are blocked (executables/scripts such as .exe, .js, .bat). PDF is not on that list (https://resend.com/docs/knowledge-base/what-attachment-types-are-not-supported) [snippet].
- **Deliverability:** Resend's own pages say nothing specific about attachments. They do say [snippet]:
  - links should point to the sending domain;
  - click tracking rewrites links through a shared domain, which filters may flag;
  - turn off open/click tracking for transactional mail;
  - large email bodies are flagged.
  - Sources: https://resend.com/docs/dashboard/emails/deliverability-insights, https://resend.com/docs/dashboard/domains/tracking.
- A raw Supabase signed URL is on `<ref>.supabase.co`, not the shop's domain. That points toward a link on the shop's own domain that then hands out a short-lived signed URL. This is an implication, not a documented rule.

### 4. Supabase Storage
- **Private buckets:** "not accessible via a public URL". Access is only by "signing a time limited URL on the Server, for example with Edge Functions", or by an authenticated GET.
- **Signed URLs cannot be revoked one by one:** "You can't revoke individual signed URLs." To stop one, delete, move or rename the object. To stop all, rotate the URL signing key.
- **Download name:** the `?download` query parameter forces a download, and it can carry a custom filename (https://supabase.com/docs/guides/storage/serving/downloads).
- **`createSignedUrl(path, expiresIn, options)`:** `expiresIn` is "the number of seconds until the signed URL expires". The docs show `options.download: true` (https://supabase.com/docs/reference/javascript/storage-from-createsignedurl). No maximum expiry is documented.
- **Free plan limits:**
  - max file size 50 MB (Pro up to 500 GB) (https://supabase.com/docs/guides/storage/uploads/file-limits);
  - 1 GB storage and 5 GB egress (https://supabase.com/docs/guides/platform/billing-on-supabase);
  - newer pages split egress into 5 GB cached plus 5 GB uncached (https://supabase.com/docs/guides/platform/manage-your-usage/egress.md);
  - going over quota on Free brings restrictions rather than charges;
  - Free projects pause after 1 week of inactivity.
- I don't know the project's actual plan.

### 5. Etsy Open API v3: listing files
- `getAllListingFiles` is GET `/v3/application/shops/{shop_id}/listings/{listing_id}/files` and `getListingFile` is the same path plus `/{listing_file_id}`. A third-party catalog lists the scope as `listings_r` (https://apis.io/apis/etsy/etsy-shoplisting-file-api/) [secondary]. Our token already has `listings_r`. I could not confirm the scope in Etsy's own reference because developers.etsy.com is blocked.
- **The API returns file metadata only:** `listing_file_id`, `listing_id`, `rank`, `filename`, `filesize` (human-readable), `size_bytes`, `filetype` (MIME type), and timestamps. Third-party mirrors agree on these fields (https://learn.microsoft.com/en-us/connectors/etsy/, https://etsy.guimauve.digital/ShopListingFile.html). None of them shows a download URL or file bytes.
- So, as far as the sources show, the PDF itself cannot be fetched through the API, and it would have to be uploaded to the web side separately. This is not confirmed against Etsy's official schema.
- Etsy allows up to 5 files of 20MB each per digital listing (https://help.etsy.com/hc/en-us/articles/115015628347) [snippet]. Under that cap the file fits Supabase Free's 50 MB file limit. As an email attachment, a full 20 MB file comes to about 27 MB after Base64, which is under Resend's 40MB but large.

### 6. Common practice (notes only, no copy written)
**Download access**
- **Etsy:** "generally no limits for when or how many times you can download a file", from the Purchases page. Guests use the link in the receipt email. "Digital listings are not able to be returned or cancelled" (https://help.etsy.com/hc/articles/115013328108) [snippet].
- **WooCommerce:** a blank download limit means unlimited and a blank expiry means never; the default limit is -1 (unlimited) (https://woocommerce.com/document/digital-downloadable-product-handling/).
- **Easy Digital Downloads:** links last 24 hours by default, and the buyer can get a fresh link from their account or receipt. There is also an optional file-download limit (https://easydigitaldownloads.com/docs/do-download-links-expire/).
- **Shopify Digital Downloads:** limits are set per product, 0 means unlimited, and the default is unlimited according to a community answer (https://help.shopify.com/manual/apps/apps-by-shopify/digital-downloads).
- The common pattern: unlimited or generous re-downloads through a link that can be re-issued, with a short-lived actual file URL behind it.

**Disputes**
- Stripe's dispute evidence has an `access_activity_log` field for logs showing the customer downloaded the item, with IP addresses and timestamps, up to 20,000 characters. Stripe recommends keeping access logs for digital goods (https://docs.stripe.com/disputes/best-practices, https://docs.stripe.com/api/disputes/object).
- Logging IPs is customer data, so it needs a retention decision.

**No-refund wording**
- California AG: "When a store clearly displays a limited or no-refund policy, … refunds and exchanges are not required by law" (https://www.oag.ca.gov/consumers/general/refund_policies).
- Civil Code §1723 posting rules: whether they apply to downloads is unclear in the sources.
- I found no FTC rule on digital refunds. Unknown.

### Gaps that need a human or allowed hosts
- How Stripe Tax actually taxes `txcd_10503000` / `txcd_10302000` in Texas: check in Stripe test mode.
- The account's Stripe API version.
- Etsy's official ListingFile schema and scope (needs developers.etsy.com).
- Resend pages read directly (needs resend.com).
- The Comptroller's own text on craft patterns (needs comptroller.texas.gov, or Elise's accountant).
- The Supabase plan the project is on.
