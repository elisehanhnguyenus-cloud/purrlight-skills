# Self-run site plan (16/12/2026)

Elise asked (16/12): edit content, banner, popup and blog from the site; tags; more photos per piece; image SEO/GEO; a stock check (show it or not? where do numbers sync?); some look settings; so one person can run the site alone.

## Elise's answers (16/12/2026, evening)
- Verbatim: "vấn đề là tồn kho có thể sẽ khác, do việc chị đi bán ở hội chợ và bán trên web. Chị nghĩ cách tốt nhất cho việc theo dõi tồn kho là có 1 hạn mức riêng cho Etsy khoảng 50 món. hội chợ và website sẽ được nhập chung. các câu còn lại chị ok"
- Stock model CHANGED: Etsy keeps its own allotment (about 50 pieces); the website and fairs share ONE studio pool whose numbers she enters. The web stops using Etsy quantities as its stock. The "Đã trừ trên Etsy" routine (decision 2) is superseded. A new stock design is being prepared.
- Approved as recommended: decision 3 (both banners: the thin top line and the big home banner), decision 4 (everything inside /manage/, starting after launch), decision 5 (blog: Claude drafts and she approves for now; she writes in /manage/ from about March).

This is the corrected plan (design A, "one place": everything in /manage/, content in Supabase, "Đăng lên web" rebuilds through a Workers Builds Deploy Hook). Nothing here is built yet. Status: decisions 3-5 approved 16/12; stock redesigned as two pools (see "Elise's answers").

## Tóm tắt gửi chị

Chị ơi, em xem kỹ lại và chốt như sau:
- Đổi "USA & Vietnam" và bỏ dòng chất liệu: đã làm xong, đã ghi chị duyệt. Lên web cùng ngày chạy web.
- Chị sửa mọi thứ ở MỘT chỗ: trang quản lý chị đang dùng, tiếng Việt, không phải học thêm công cụ.
- Dòng chữ trên cùng và popup: chị lưu xong khoảng 1 phút là hiện.
- Banner lớn trang chủ, ảnh món, chữ, tag: chị bấm "Đăng lên web", 1–2 phút là lên. Lỡ sai thì bấm quay lại bản cũ.
- Mỗi ảnh có dòng mô tả để Google và AI hiểu ảnh. Em viết nháp sẵn, chị chỉ cần duyệt.
- Tồn kho: Etsy tự đưa số sang web mỗi 30 phút, đang chạy đều. Nhưng web bán thì Etsy chưa tự trừ, hội chợ cũng vậy.
- Nên mỗi đơn web sẽ có nút "Đã trừ trên Etsy": chị trừ trên Etsy rồi bấm một lần là xong.
- Trước ngày 02/01 em chỉ làm phần tồn kho cho an toàn. Ảnh, banner, popup xong khoảng 30/01. Chữ, tag, bố cục trang chủ xong khoảng 20/02.

Chị trả lời em 5 câu nhé:
1. Web chỉ hiện "Hết hàng", tắt "Chỉ còn 1" được không? Chị sửa giúp em số Woodland trên Etsy cho đúng nhé? (em đề nghị: được)
2. Mỗi đơn web, chị trừ trên Etsy rồi bấm "Đã trừ" được không? Chỉ chị bấm, nhân viên không bấm? (em đề nghị: được)
3. Chị nói "banner" là dòng chữ nhỏ trên cùng, hay tấm ảnh lớn ở trang chủ? (em đề nghị: làm cả hai)
4. Tất cả sửa trong trang quản lý, làm sau ngày chạy web, chị đồng ý không? (em đề nghị: có)
5. Blog tạm để em viết nháp, chị duyệt; khoảng tháng 3 chị tự viết được không? (em đề nghị: có)

## Decisions for Elise

FIVE DECISIONS (each with Claude's recommended answer)

## 1. Stock on the site (needed by 20/12, part of P0)
**Question:** show only "Sold out for now" and turn "Only N left" off?
**Recommended: YES.**
- Also fix the placeholder quantities on Etsy when she can: Woodland 1 per option; sheep, horse, giraffe, elf and duck at 1-2. The cart caps at those numbers.
- Later she can tick pieces whose Etsy number is real; only those show "Only 1-2 left".

## 2. The routine after each web order (needed by 20/12)
**Question:** keep Etsy as the true number, and after each web order lower it on Etsy, then tap "Đã trừ trên Etsy" on that order?
**Recommended: YES.**
- For a refund: tap "Đã hoàn tiền", and answer whether Etsy was already lowered.
- After each fair: lower Etsy for booth sales.
- Turn on Stripe's payment notifications on her phone.
- May staff tap "Đã trừ trên Etsy"? Recommended: NO, owner only for now. Staff can read the stock list.
- Automatic write-back to Etsy stays optional (P3, needs her present).

## 3. What "banner" means to her
**Question:** the thin line at the top of every page, the big photo banner on the home page, or both?
**Recommended: BOTH.**
- The thin line: she schedules it and it shows within about 1 minute.
- The big home banner (photo, headline, button): she changes it and taps "Đăng lên web" (1-2 minutes, one tap to undo).
- Both are ready by end of January.

## 4. One place, and when
**Question:** everything (photos, home banner, text, tags, popup, layout) inside the existing management page, starting after launch?
**Recommended: YES.**
- No GitHub account or second tool.
- Schedule:
  - photos, image SEO, the home banner, the top line and the popup by about 30/01;
  - page text, tags and home layout by about 20/02.
- In January she does a one-time setup with a guide (about 20 minutes): create one Deploy Hook in Cloudflare and paste two secrets. Never in chat.

## 5. Blog
**Question:** keep "the Journal session drafts, chị duyệt" for now, and move blog writing into the management page later (P3, about March, after the blog is merged into the shop site)?
**Recommended: YES.**

## Smaller choices later (Claude drafts first, she approves)
- Popup: wanted at all, and the words of the first one. It is off by default. (P1b)
- Bulk approval of alt texts for the 107 existing photos, and confirming which Etsy photos are her own. (P1b)
- Tag starter list (8-12; EN names with VI notes; which become pages and shop chips). (P2)
- Colour themes: dropped from the core. She can ask again in March if she still wants them.
- Bio sentence on the Journal ("artisan partners in Vietnam"): change it to match "USA & Vietnam", or keep it?
- AI bots at domain hookup:
  - search and answer bots must stay allowed (this is how AI answers find the shop);
  - training bots (GPTBot, ClaudeBot, CCBot) are her call;
  - today the Journal blocks them and the shop allows them, and the two must agree.

## Stock: sync and display

Q2. "CÓ CHỖ NÀO ĐỒNG BỘ SỐ LIỆU KHÔNG?" (is there a place that syncs the numbers?)

Yes, but only in one direction. Checked live today (aggregate SQL, 17:57 UTC): the newest Etsy data is from 17:45.

**Etsy → web: automatic.**
- The etsy-catalog job reads every active listing and its quantities every 30 minutes. A planned 90-minute gap runs from 22:15 to 23:45 UTC, around the nightly token refresh.
- It has run since 12/12 with no failed log line.
- One run on 14/12 left no log line at all, even though cron said it succeeded. So alerts watch the AGE of the data, not the cron status.
- If Etsy data is more than 3 hours old, the shop closes itself.

**Web → Etsy: no.**
- A web sale is reserved on the server (web_pending), but Etsy keeps showing the old number. An Etsy buyer could take the same last piece.
- The Etsy connection is read-only (no listings_w). Nothing records "now subtracted on Etsy" today: 0 units ever.

**Square and fair booths: no.**
- square-sync only copies orders into the ledger, and Square tracks no inventory.

**Recommendation: Etsy stays the single source of truth.**
- She already edits there, and most sales happen there.
- Supabase is the mirror plus the web's own adjustments: web sales not yet on Etsy, and 35-minute checkout holds.

**Close the loop by hand, per order (P0):**
- **"Đã trừ trên Etsy" on each paid web order.**
  - The confirm lists what to lower on Etsy.
  - One tap records it for every line of the order.
  - A second tap or a second phone does nothing.
- **"Đã hoàn tiền / Trả lại kho".**
  - If Etsy was not lowered yet: only the web's waiting count goes down. This is a NEW function: the existing shop_pending_written would also lower the Etsy number and log "written to Etsy", which is wrong for a refund.
  - If Etsy was already lowered: she raises Etsy again, and the sync brings the piece back.
  - Either way the order shows "Đã hoàn tiền".
- **Tổng quan:**
  - Etsy data age: amber at 60 minutes, red at 3 hours;
  - "N đơn web chưa trừ trên Etsy";
  - short orders.

**Then the "Món → Tồn kho" screen (P1a)**
- Header: data age, the last sync result in plain Vietnamese, and the orders waiting.
- One row per option:
  - photo, name and option;
  - Etsy number;
  - web sold but not yet on Etsy;
  - held now;
  - free on the web;
  - what buyers see;
  - last change.
- Filters: Hết hàng · Chờ trừ trên Etsy · Sắp hết (ticked pieces only) · Chưa xác nhận số thật.
- Tapping a row shows its history. A per-unit correction button (owner) handles edge cases.
- Staff can read it, with no buttons.

**Why the button matters most for one person**
- If she lowers Etsy but never records it, the next sync lowers the Etsy number while the web's waiting count stays.
- The web then shows one piece fewer than the shelf, for good, and only SQL can fix it.
- The "possible double count" alert asks "Chị đã trừ trên Etsy chưa?".

**Later (P3, optional):** automatic write-back to Etsy, tested on one listing with Elise present.

Q1. "TỒN KHO CÓ NÊN XUẤT HIỆN TRÊN WEB KHÔNG?" (should stock show on the site?)

**Default: show only "Sold out for now"** (the greyed-out "sold out" option, and from P1 a badge on shop cards when every option is out). Turn "Only N left" OFF from launch. Never show exact counts.

**Why**
- Many Etsy quantities are placeholders. Elise said she has 20-200 of each piece, while Etsy shows Woodland at 1 per option and several others at 1-2.
- Checked today: 25 of the 108 options offered on the web (on 9 pieces) would read "Only 1 left" or "Only 2 left", and none is really sold out. That would be an invented fact and fake scarcity.

**Later (P1a)**
- An owner setting "Hiện 'Chỉ còn N'" with two choices: Tắt (recommended), or only pieces she ticks as "số trên Etsy là số thật".
- Threshold 1-2. The words are already approved (G1).

**Important caveat**
- Hiding the text does not change the quantity cap. A buyer still cannot put 2 Woodland of one option in the cart.
- So correcting the placeholder numbers on Etsy matters more than the text switch.

**SEO**
- No `availability` in the static JSON-LD: it is built at deploy time and would go stale.
- Later (P3), rebuild only when a piece flips between in stock and sold out.

**SHORT VIETNAMESE ANSWER**
- Có chỗ đồng bộ không? Có, một chiều: số trên Etsy tự sang web mỗi 30 phút (chạy đều từ 12/12). Web bán thì Etsy chưa tự trừ; hội chợ và Square cũng không. Em thêm nút "Đã trừ trên Etsy" ngay trên mỗi đơn web, và báo khi có gì lệch.
- Có nên hiện không? Chỉ hiện "Hết hàng", tắt "Chỉ còn N", vì nhiều số trên Etsy chưa phải số thật (Woodland ghi 1 mỗi loại). Chị sửa số trên Etsy cho đúng món nào thì món đó mới bật "Chỉ còn 1-2".

## Before launch (02/01/2027)

BEFORE 02/01/2027: stock safety only. Nothing touches the build or the publish path.

## Already done, waiting for "chạy"
- **"Handmade in the USA & Vietnam" everywhere, and the short materials tag line removed** on claude/cart-checkout: 181b8b5, f64488d, plus e82a620 (cream band).
  - Logged as approved (G9, 16/12) in CHU-CHO-DUYET.
  - Deploy from the branch tip. The older snapshot efc654f still says "Handmade in Vietnam".
  - Per-piece origin lines and the "What goes into them" paragraph stay on purpose.

## Hand-offs (no work in this plan)
1. **Shop session: one-line fix, must ship with the launch.**
   - Where: js/cart.js:1170 (still present at e82a620).
   - Problem: syncCards() matches only `product.html?id=…`, but the cards link to `product-<id>.html` since c623bfb. While the shop is open, card prices never switch to the web price and Etsy sale lines stay.
2. **Journal session: G9 leftovers, before its branch merges.**
   - build-journal.js:71 blocks "handmade in the USA". Allow the qualified "USA & Vietnam" / "USA and Vietnam"; keep blocking an unqualified "Made in USA".
   - journal.config.json:11 (description) and :21 (bio) still say Vietnam only. Ask Elise about the bio sentence.
   - Also ask, now, for the shared rules file and the sitemap/robots ownership (see plan E).
3. **Key move first.** Redeploy the 7 functions on the new Supabase keys before 31/12 (task #5). This goes before P0's deploy.

## P0 (17-23/12, about 2-2.5 Claude days, shop and manage code only)
1. **cart.js: never print "Only N left".**
   - The quantity caps stay.
   - "Sold out for now" and the greyed-out "sold out" option stay (G1 words, no new copy).
   - Today this text would show on 25 of 108 offered options, mostly placeholder numbers.
2. **"Đã trừ trên Etsy" on each paid web order (Đơn hàng), owner only, 403 for staff on the server.**
   - A confirm dialog lists the pieces, options and quantities to lower on Etsy.
   - Action `order_etsy_written` → `shop_admin_order_etsy_written(id)`. It calls the written logic for each order_items.unit and stamps orders.etsy_written_at.
   - A second tap, or a second phone, does nothing (idempotent).
   - A unit whose waiting count moved shows "cần Claude".
3. **"Đã hoàn tiền / Trả lại kho" on an order, owner only.**
   - Elise refunds in Stripe as today, then taps this.
   - It asks "Chị đã trừ món này trên Etsy chưa?":
     - **No:** the new `shop_pending_release(unit, n, 'refund')` lowers only web_pending.
     - **Yes:** nothing changes in the database, and the page tells her to raise the number on Etsy again (the sync brings it back).
   - The order's status becomes 'refunded'; the existing pill and filter show it.
   - The migration adds 'refund' to the stock_ledger reason CHECK.
4. **Tổng quan.**
   - The existing "Số liệu Etsy cập nhật lần cuối" turns amber after 60 minutes and red at 3 hours (the shop closes itself). This is data age, not cron status: the 14/12 run left no log line even though cron said it succeeded.
   - "N đơn web chưa trừ trên Etsy".
   - Paid-but-short orders move up to Tổng quan.
5. **Gate.**
   - SQL and server tests pass, browser check at 390/1280, then an independent review.
   - Attended deploy with Elise: migration → shop-admin → cart.js with the branch. Then a live check together, using a test order.
6. **Fallback if the review is not clean by 23/12.**
   - Ship only item 1 (about 0.25 day).
   - Elise messages "đã trừ trên Etsy: đơn #…", and Claude runs the SQL.
   - Items 2-4 move to 05/01.

## Moved out of P0 (to P1a, week of 05/01)
- The full Tồn kho screen and the sync_log alerts.
- The qty_real tick and the stock_hint switch.
- The sold-out badge on shop cards: today no option is sold out, so it would show nothing at launch.

## No-code tasks for Elise before launch
- Turn on Stripe's successful-payment notification on her phone, so each web order reaches her at once.
- Decide on the stock display (decision 1). When she can, fix the placeholder quantities on Etsy:
  - Woodland: 1 per option;
  - sheep: 1;
  - horse and giraffe: 1 per colour;
  - elf: 2;
  - duck, Maine Coon, linen doll and Bennet-Darcy: one option each at 1-2.

  The cart caps quantities at these numbers even with the text off.
- At domain hookup: confirm Cloudflare's AI-bot blocking / managed robots.txt does not block Googlebot, Bingbot, OAI-SearchBot, Claude-SearchBot or PerplexityBot.

## Deliberately NOT before launch
- The content editor, photos, hero, tags, announcement scheduling, popup, layout, blog.
- build-content, build-seo and check-site changes, the Deploy Hook, the build key, the /manage CSP.
- These change the build and customer pages, while launch week already carries the domain, Stripe live and the key rotation.

## After launch

AFTER LAUNCH: phases from 05/01/2027

## P1a (05/01-16/01, about 8.5 Claude days): the stock screen, the foundation and the photo pipeline

**Stock first**
- **"Món → Tồn kho"** (owner has the buttons; staff read it):
  - header: "Etsy đọc lần cuối X phút trước", the last sync result in plain Vietnamese, and "N đơn chờ trừ trên Etsy";
  - one row per option: photo, name and option, Etsy number, web sold but not yet on Etsy, held now, free on the web, what buyers see, last change;
  - filters: Hết hàng · Chờ trừ trên Etsy · Sắp hết (ticked pieces only) · Chưa xác nhận số thật;
  - tap a row for its history;
  - a per-unit correction button (owner only), for edge cases.
- **Alerts** from sync_log: refused or partial sync, to_review, unit_change_pending, pending_on_unused_unit, and a possible double count ("Chị đã trừ trên Etsy chưa?").
- **The display switch:** the qty_real tick per piece, the stock_hint setting, and a `showLeft` flag in the catalog. cart.js prints "Only 1-2 left" only for ticked pieces.
- **The sold-out badge** on shop cards (G1 words).

**Then the foundation, in this order**
1. **Elise's one-time setup**, with a step-by-step guide:
   - create the Deploy Hook "Đăng nội dung" on main;
   - paste its URL into Supabase → Edge Functions → Secrets as DEPLOY_HOOK_URL;
   - make one long random string with her password manager and paste it twice: Supabase secret BUILD_CONTENT_KEY, and Workers Builds production build secret.
   - Preview settings are separate and need nothing; previews build without her content.
2. **build-content.js merged as a no-op** with an empty release; the live site is verified byte-identical.
3. **Schema `site`, the bucket, `site-content`, releases**, Đăng / Lịch sử đăng / Quay lại bản này, the version.json check, and the publish email to the owner.

**Week 1 tests**
- iPhone: WebP or JPEG fallback, HEIC, 48 MP canvas limits, EXIF stripped.
- A preview-branch hook build (the docs say it runs).
- The rate limits under autosave.

**Photo pipeline and Thư viện ảnh**
- C2PA scan of the original, crop or blurred-background fit, variants without upscaling, the 160 px email JPEG, signed upload, server finalize.
- "Lấy từ Etsy": the server copies a synced original into incoming/.
- The /manage detached CSP, together with the check-site change.

## P1b (19/01-30/01, about 8.5 Claude days): galleries, image SEO, the hero banner, live notices

**Photos and image SEO**
- The Ảnh tab per piece: order, cover, Gỡ khỏi web, option mapping, alt, caption, rights, the "ảnh thật" tick; a section preview at 390/1280.
- build-seo and check-site:
  - static gallery <img> with alt, dimensions, srcset and lazy loading;
  - ImageObject;
  - og:image dimensions;
  - image sitemap;
  - alt and dimension checks;
  - email-thumb rules: write a missing thumb, never delete one.

**Banner and live notices**
- Banner trang chủ (hero): photo + focal point, kicker, headline, sub, 2 buttons, through Đăng.
- Dòng thông báo: schedule, style presets, Tắt ngay.
- Popup, with all the rules in plan D, OFF until Elise approves the first one.

**Approvals**
- A minimal "Chờ chị duyệt", plus Claude's alt drafts for the 107 photos ("Duyệt tất cả" is one call).

**Gate:** a security review, rollback rehearsed with Elise, then the first real publish with her watching.

## P2 (02/02-20/02, about 9 Claude days): text, tags, layout, training
- **Chữ trên trang.** The slot registry, `data-slot` markup, brand-line slots, collection blurbs, SEO titles and descriptions; product text with the base_hash warning.
- **Tags:**
  - list and editor;
  - at most 6 per piece;
  - "Gợi ý từ Etsy";
  - shop chips (2 or more pieces);
  - tag-<slug>.html pages (3 or more pieces) with JSON-LD, sitemap and llms.txt;
  - "Ẩn tag" with one 301.
- **Bố cục trang chủ:** sections on/off and order, 4 favorites, collection tile photos.
- **Training:** a Vietnamese "chỗ nào sửa gì" guide with screenshots, a 1-hour session, and a solo rehearsal.
- **Gate:** Elise alone changes the hero, adds 3 photos with alt, creates a tag and schedules an announcement. Claude only watches.
- **Done:** 4 weeks with no "please change this text" requests.

## P3 (March onward, each item optional and separate)
- **Journal in /manage.** Only after the Journal session merges and agrees on:
  - the shared rules file;
  - the tag field;
  - one owner for sitemap and robots;
  - one AI-bot policy.
- **Email alerts** to the owner via pg_cron + Resend: stale data, orders not subtracted on Etsy, short orders, a daily digest.
- **"Thêm món mới từ Etsy":** pick a listing that is not on the web and choose a collection; copy drafts are created.
- **Automatic write-back to Etsy.**
  - Elise re-authorizes with listings_w; the existing written_at guards are used.
  - Tested on one low-risk listing with her present: Etsy replaces the whole inventory and has no sandbox.
- **"Sau hội chợ" helper:** map Square items to pieces and remind her what to lower on Etsy.
- **Rebuild on stock flips:** rebuild only when a piece flips between in stock and sold out. Only then can JSON-LD availability be accurate.
- **Whole-site "Xem thử"** through a preview-branch Deploy Hook. It needs the build key in the preview settings and the branch kept level with main.
- **Palette presets,** only if she still wants them after seeing the layout options.
- **Retire admin/** (the October Sveltia spike) once the editor ships, agreed with the Journal session.

## Habits the system supports but cannot do for her
- After each web order: lower Etsy, then tap "Đã trừ trên Etsy" on the order.
- After a refund: tap "Đã hoàn tiền", and answer the one question.
- After each fair: lower Etsy for booth sales.
- Keep original photos in Google Drive. The site keeps only web-sized copies.

## Why this design (critic review)

VERDICT: keep Design A, "one place". Elise edits in /manage/, the content is saved in Supabase, and "Đăng lên web" rebuilds the static site through a Workers Builds Deploy Hook. The design is right, but the draft had 6 errors, 6 gaps and about 4 days of over-building. All are fixed in the fields below.

## What I checked (read-only)
- **Code.** The snapshot efc654f, the branch tip of claude/cart-checkout (e82a620), and the Journal snapshot 7a774f7.
- **Docs.** CHU-CHO-DUYET, WEB-AUTO-STATE and LAUNCH-PLAN.
- **Live, aggregate-only SQL** (16/12 17:57 UTC):
  - 108 options are offered on the web.
  - 25 of them show only 1-2 left, on 9 pieces. 0 are sold out.
  - web_pending is 0, and no unit has ever been written back to Etsy.
  - sync_source_at is 17:45 UTC, so the Etsy data is fresh.
- **Live catalog.** One GET of the public catalog: 2.9 KB gzipped, so it adds no meaningful egress.
- **Cloudflare docs** (searched today):
  - Under Worker Previews, a Deploy Hook still builds a preview branch ("Manual builds and Deploy Hooks run regardless" of auto_build). That closes an open question.
  - Previews do NOT use production build variables or secrets.

## Confirmed as written
- **Today's request ("Đổi hết sang USA & Vietnam, bỏ dòng chất liệu") is done** on claude/cart-checkout:
  - 181b8b5 and f64488d change the line; e82a620 is the cream band.
  - It is logged as approved (G9, 16/12) in CHU-CHO-DUYET.
  - `git grep` at e82a620 finds no "Handmade in Vietnam" brand line left. Per-piece origin lines (for example Saint Joan, "made in Vietnam and finished in Texas") are kept on purpose.
  - Only the short materials tag list was removed. The "What goes into them" paragraph stays, as approved.
  - Caution: the read-only snapshot (efc654f) is OLDER than these commits and still says "Handmade in Vietnam" on every page. The "chạy" deploy must come from the branch tip.
- **The syncCards bug** is still in e82a620 js/cart.js:1170.
- **Server facts:**
  - the banner reaches the page live, even when the shop is closed (cart.js:1281);
  - ACTIONS carries a staff flag on every action, and a test checks it;
  - MAX_BODY is 4096 bytes;
  - the build already depends on Supabase through the price gate.

## Changed: errors
1. **Refunds.** `shop_pending_written(...,'refund')` was wrong. That function lowers etsy_qty together with web_pending and stamps written_at; it means "this sale is now on Etsy too". A refund made before Etsy was lowered must lower only web_pending.
   - Now: a separate `shop_pending_release(unit, n, 'refund', ref)`.
   - stock_ledger.reason is a CHECK constraint, so the migration must change it.
   - The order is set to status 'refunded'. /manage already has a "Đã hoàn tiền" pill and filter, but nothing ever sets that status.
2. **"Đã trừ trên Etsy" moves to the ORDER, not the stock unit.** It is one tap per web order, which matches her routine.
   - It is idempotent through a new orders.etsy_written_at, so a double tap or a second phone cannot subtract twice. The per-unit version could.
   - It uses order_items.unit. If a unit's waiting count has moved (Etsy changed its option structure), the order says "cần Claude".
3. **"Lấy từ Etsy" contradicted "photos never pass through the function" and the CSP.** The browser cannot read pixels from i.etsystatic.com: connect-src does not allow it, and a canvas needs CORS.
   - Now: shop-admin copies the chosen Etsy original into the private bucket. It takes the URL only from that listing's synced images. The browser then processes the copy like any upload.
   - An Edge Function never resizes images (CPU limits).
4. **The /manage CSP.** A detached CSP alone would fail every build: check-site.js:443 stops the build when more than one _headers rule sets Content-Security-Policy. check-site must learn the `! Content-Security-Policy` detach and allow exactly one extra rule, for /manage/*. That is a security-reviewed change.
5. **Order email photos.** The rule "Option mapping also makes the option email thumbs" would break emails:
   - the email list is compiled into the shop-webhook function (_shared/email-photos.ts);
   - check-site demands assets/img/email/<id>--<option>.jpg for every optPhoto;
   - emails already sent link to those files forever.

   Now:
   - the build writes a missing 160 px thumb, but never deletes a file in assets/img/email/;
   - the email list catches up at Claude's next function deploy; until then the email shows the piece's main photo;
   - check-site remains the gate.
6. **The approval queue came too late.** The 107 alt drafts were due in P1, but "Chờ chị duyệt" was planned for P2. A minimal queue now comes in P1.

## Changed: gaps
7. **"Banner".** In Vietnamese web talk this usually means the big home banner (hero photo, headline, button), not only the thin top line.
   - The hero banner moves into P1, through Đăng; it uses the photo pipeline anyway.
   - The thin announcement line stays live.
   - Elise is asked which one she meant.
8. **Build secrets.** Preview builds do not get production build secrets. BUILD_CONTENT_KEY goes in production only. Previews build with git content plus a warning; Claude's previews are for code anyway.
9. **Rate limits.** ADMIN_LIMITS is 120 requests a minute and 1,500 an hour per person.
   - Autosave runs on blur or after 2 s of no typing.
   - Bulk approve is one call.
   - Each draft carries a version check, because there are 2 owner emails and one could silently overwrite the other.
10. **Photo sizes.** The 107 existing gallery photos are 800 px Etsy squares.
    - Variants never upscale.
    - og:image is 1600 px only when the source is at least that big.
11. **Validator.** It starts from the Journal's broader BANNED list (build-journal.js:66-77), agreed with that session, not from 5 words:
    - safety claims;
    - kids, baby and toddler words;
    - brand names;
    - "magic" and "blessed";
    - "curated", "eco-friendly", "organic";
    - delivery promises;
    - prices;
    - TODO placeholders.

    Alt text for the christening photos must say "little one", not "baby".
12. **Tamper alarm.** Each publish emails the owner addresses through the existing Resend setup, so one person notices a publish she did not make.

## Changed: before launch
13. **P0 is cut from 3.5-4 days to about 2-2.5.** It lands in the domain, Stripe-live and key-rotation week.
    - **Kept:**
      - "Only N left" turned off in cart.js. The quantity caps and the approved sold-out words stay.
      - The per-order "Đã trừ trên Etsy" button.
      - "Đã hoàn tiền / Trả lại kho".
      - Data age in amber or red, and "N đơn chờ trừ" on Tổng quan.
    - **Moved to P1 week 1:**
      - the full Tồn kho screen;
      - the qty_real tick and the stock_hint switch;
      - the sold-out badge on shop cards. Today no option is sold out, so the badge would show nothing.

## Changed: over-building cut (about 4 Claude days)
- **Palette presets** go to P3. They fight the brand canon; she keeps the announcement-style presets and the hero photo.
- **The home promo card.** The hero, announcement line and popup already cover promotions.
- **The full-page preview.** The Node-plus-browser shared renderer is replaced by a section preview with the real css/style.css, plus one-tap undo. A whole-site preview is now cheap in P3, because a hook can build a preview branch.
- **The per-slot slot_versions table.** Releases already hold every published version.
- **Tags lose their 3 groups.** The tag page loses "related Journal posts" until the Journal merges. Deleting a tag becomes "Ẩn tag", with one 301.
- **The weekly export.** The published content/site.json plus originals in Google Drive are the backup.

## Rejected (unchanged)
- Sveltia/Decap.
- A GitHub token as the publish path.
- Edge rendering with a Worker script.
- Deploying the October admin/ spike.

The Journal session decides whether to delete admin/. Once P2 ships, recommend removing it from purrlight-web so nobody mistakes it for the editor.

## Cost and effort
- $0 a month.
- The core is about 28 Claude days: P0 about 2.5, P1 about 17, P2 about 9.
- P1 now honestly ends 30/01, not 23/01.

## Full plan

FINAL PLAN: "Một chỗ" (/manage + Supabase + Đăng lên web), corrected 16/12

## 1. Architecture: one place, two speeds

**Where Elise edits**
- Only /manage/: the same email-code sign-in, Vietnamese, Soft UI.
- No GitHub account, no second app.
- Every new action is in shop-admin's ACTIONS table with staff:true/false. tests/admin.test.mjs fails if one is missing.

**Speed 1, "Hiện ngay"** (about 1 minute, no build)
- Covers: the announcement line, the popup, and what buyers see about stock.
- They ride inside the GET /shop-catalog answer every page already loads: about 3 KB gzipped, 60 s browser cache, shown even while the shop is closed.
- The answer adds a `live` block; the contract bump is additive and `v` stays 1. cart.js readCatalog drops anything malformed.
- Start and end times are checked in SQL, in America/Chicago time.
- Text only. Links come from a picker of the site's own pages. Images only from /assets, so customer pages keep `img-src 'self'`.
- If Supabase is down: no popup, and the normal brand line shows. Nothing else breaks.

**Speed 2, "Đăng lên web"** (about 1-2 minutes)
- Covers: the hero banner, page text, product text, photos with alt and caption, option photos, tags and tag pages, home layout, and later blog posts. All of it must be in the static HTML for Google and for the AI crawlers that do not run JavaScript.
- How it works:
  1. **Drafts.** Edits autosave on blur or after 2 s idle, with a version check, into schema `site` and the private bucket `site-media`. The screen shows "Đã lưu nháp (chưa lên web)". "Bỏ thay đổi" restores the published value.
  2. **Publish.** "Đăng lên web" is owner only; staff get 403 on the server. It:
     - runs the validator;
     - refuses unapproved Claude drafts;
     - writes a release (a full snapshot) and sets it current;
     - POSTs the Deploy Hook (Supabase secret DEPLOY_HOOK_URL), at most once per 60 s; Cloudflare also de-duplicates a queued build;
     - shows a Vietnamese summary ("3 ô chữ, 5 ảnh Maine Coon, 1 tag");
     - emails the owner addresses "Đã đăng lúc …" (tamper alarm).
  3. **Build step.** tools/build-content.js runs after the git copy and before build-seo.js. It:
     - fetches the current release from a new `site-content` function (header key BUILD_CONTENT_KEY; published content only, never drafts; rate-limited);
     - re-validates with the shared rules file;
     - copies photos from the live site by sha256 first, and from Supabase only for new ones;
     - writes content/site.json (the public snapshot) and content/version.json;
     - fills `data-slot` elements with escaped text. The only markup is bold, italic and links to own pages, converted by a whitelist; never raw HTML;
     - appends an override block to the built js/products.js, so the shop, piece pages, Event Desk, /manage and build-seo all see the same data;
     - sets the home section order.

     Then build-seo.js and check-site.js run as today.
  4. **Fail closed.**
     - Any fetch or check error stops the build, and the old site stays live.
     - An empty release is a no-op: verified byte-identical before anything else.
     - On main a missing key stops the build.
     - On preview branches (no production secrets under Worker Previews) the build skips content with a warning.
  5. **"Đã lên web?"** /manage polls /content/version.json (no-store) for up to 5 minutes. It shows "Đã lên web 10:42", or "Chưa thấy lên; web vẫn là bản cũ; nhắn Claude".
  6. **Undo.** "Lịch sử đăng" lists releases. "Quay lại bản này" makes a new release from an old snapshot and rebuilds. A slot's earlier values are read from the releases (no separate history table).

**Unchanged**
- The assets-only Worker, the customer CSP, Etsy as the stock source, and the price gate.
- /manage alone gets a detached CSP (`! Content-Security-Policy` under /manage/*) that adds `blob:` and the Supabase host to img-src. check-site.js (which today fails on a second CSP rule, line 443) is taught to accept exactly this one rule.

**Fallback** (only if building from Supabase proves unreliable in P1)
- shop-admin commits the release files with a repo-scoped token. The screens stay the same.

**Rule of thumb for Elise**
- "Dòng thông báo", "Popup" and "Tồn kho" show within about 1 minute.
- Everything else needs "Đăng", then 1-2 minutes, and one tap undoes it.

## 2. Data

**Schema `site`.** Locked like `shop`: only service_role SECURITY DEFINER `site_*` functions. Claude writes drafts only through `site_claude_draft()` (source=claude).
- **`media`:**
  - id; sha256 (unique); source (upload | etsy:<listing>:<rank> | repo:<path> for the 107 committed photos).
  - variants: 600/1000/1600 px, never upscaled, plus a 160 px email JPEG; each with w, h and bytes.
  - file_slug: from the alt text, set once.
  - alt: required, 10-125 characters.
  - caption ≤140; rights (own | customer | partner); credit; photo_clean tick.
  - created_by: an owner tag, never an email. deleted_at.
- **`product_media`:**
  - product_id, media_id, pos (0 = cover).
  - option_sigs[]: options stored by Etsy value-id signature, so renaming an option cannot break the mapping.
  - At most 10 photos per piece.
- **`product_text`:**
  - short ≤160, desc ≤1200, details ≤8×160.
  - base_hash: warns when Claude later changes the git text under an override.
- **`tags`:** slug (frozen once published), name EN ≤30, note VI (shown in /manage only), intro 60-300, cover, page bool, hidden bool, pos.
- **`product_tags`.**
- **`slots`:**
  - key from the code-owned registry content/slots.json; value; status; source (elise | claude); note_vi; approved_at/by; version.
- **`look`:** home_sections, favorites, hero (photo + focal point), cat_tiles.
- **`live`:** announce, popup. Each holds content, style preset, pages, starts_at, ends_at, version.
- **`releases` + `current`:** snapshot, hash, summary_vi, by, at, kind (publish | rollback).
- **`posts`** (P3).

**Bucket `site-media`**
- Private; 2 MB per file; image/webp and image/jpeg only.
- Server-chosen paths: `u/<uuid>/<w>.<ext>`, plus `incoming/` for Etsy copies.
- No storage policies: uploads only through signed URLs from shop-admin.
- A finalize action re-checks type, size, real dimensions and that no EXIF/XMP is left.

**Stock (shop schema)**
- `orders.etsy_written_at`.
- `shop_admin_order_etsy_written(order_id)`.
- `shop_pending_release(unit, n, reason, ref)`: lowers web_pending only.
- Ledger reason 'refund', which needs a CHECK change.
- `shop_admin_order_refunded(order_id, etsy_already_lowered)`: sets status 'refunded'.
- P1: `shop.products.qty_real`, setting `stock_hint` (off | real_only, default off), `shop_admin_stock()`, `shop_admin_stock_history()`, `shop_admin_sync_status()`.

## 3. /manage screens

**Dock: 5 buttons at 390 px**
- Tổng quan
- Đơn hàng
- Món (Danh sách · Tồn kho; inside a piece: Ảnh · Chữ · Tag)
- Trang web (Banner trang chủ · Chữ trên trang · Dòng thông báo & Popup · Bố cục trang chủ · Tag · Thư viện ảnh · Lịch sử đăng)
- Cài đặt

**Edit bar:** "N thay đổi chưa đăng · [Xem thử] [Đăng lên web]".

**Tổng quan adds:**
- stock and sync alerts;
- "N đơn chờ trừ trên Etsy";
- "Chờ chị duyệt" (Claude drafts with the Vietnamese meaning: Duyệt / Sửa / Bỏ, plus "Duyệt tất cả" as ONE call);
- "Lần đăng gần nhất".

**Xem thử**
- Shows the edited SECTION (hero, a piece's gallery, popup, announcement line, tag page) drawn with the real css/style.css, at 390 or 1280 px width. No full-page renderer.
- Full-page preview is P3, through a preview-branch Deploy Hook. Cloudflare docs confirm hooks build preview branches.

### A. Banner trang chủ (hero, through Đăng)
- Photo with a focal point; kicker ≤40, headline ≤70, sub ≤220, 2 buttons (≤24 + page picker); alt for the photo.
- The H1 stays a real heading in the HTML.
- A seasonal change: swap, Đăng, and later "Quay lại bản này".

### B. Chữ trên trang (through Đăng)
**Brand line**
- `site.brand_line` ("Designed in Pearland, Texas · Handmade in the USA & Vietnam") and `site.brand_line_long`.
- Used by the announcement default, footer, meta descriptions and llms.txt.

**About 25 named slots**, each with a length counter:
- home trust bar 3 × (≤32 / ≤60), story block, gifting block;
- Our Story paragraphs;
- Business intro;
- the 7 collection blurbs;
- SEO title ≤60 and description 70-160 for the main pages;
- product short, desc and details.

**Locked** (Claude plus Elise's approval only): piece names (they feed Stripe, emails and the email photo list), prices and sales, cart and checkout words (G1), emails, policies, the safety line, navigation.

### C. Dòng thông báo (live)
- Text ≤90; link from the picker; start and end; 3-5 contrast-tested style presets ("màu kem" is one).
- The brand line shows when nothing is active.
- "Tắt ngay".
- Hard blocks: banned words, urgency words ("hurry", "last chance", "only today", "selling fast", "don't miss"), prices.

### D. Popup (live, OFF by default, one at a time)
**Content**
- Title ≤50, text ≤200, button ≤24 + page link, optional published photo with alt.
- Start and end dates required, at most 60 days.

**When it shows**
- Never on the first page view of a visit (sessionStorage in try/catch). It shows on a later view, after 8-15 s or 50% scroll.
- Never on cart, order/*, confirm, custom-orders, 404 or /manage, while the cart drawer is open, or while a form field has focus.

**Look**
- Phone: a bottom card ≤35% of the screen; the page stays scrollable.
- Desktop: a 360 px corner card.
- Non-modal role="dialog", a 44 px "Close" button, Esc closes, no motion under reduced-motion.

**How often:** once per popup version per visitor, then quiet for 30 days (localStorage in try/catch).

**Not allowed:** email capture, countdowns. **Kill switch:** "Tắt ngay".

### E. Blog (fits the Journal session; does not take it over)
**Until P3:** the Journal session drafts content/journal/*.md, and Elise approves.

**Hand-off asks to that session before P3:**
- build-public runs build-journal;
- build-seo owns sitemap.xml and robots.txt and merges the Journal's URLs (today both scripts write them);
- a shared rules file starting from build-journal.js BANNED;
- a common tag field: today the Journal has one free `tag` label plus keywords, so using our tag slugs is a schema change in its code;
- one AI-training-bot policy (the Journal blocks training bots; the shop allows all);
- the G9 leftovers fixed: build-journal.js:71 blocks "handmade in the USA"; journal.config.json:11 and :21.

**P3 "Nhật ký" screen**
- Posts are stored in site.posts.
- build-content writes them as content/journal/<slug>.md before build-journal runs, so the same scorecard applies. A slug that collides with a committed post is refused.
- Editor: Markdown-lite (H2/H3, bold, italic, link picker, "Chèn ảnh", "Chèn món").

### F. Tags (P2)
**What a tag is**
- One curated list: an EN name, plus a VI note for Elise only.
- The 7 collections stay the menu and stay Claude-owned.
- A tag may not have exactly the same pieces as a collection (a duplicate page).

**Rules**
- At most 6 tags per piece, picked from the list.
- "Personalizable" and "Made to order" are computed from the data.

**Where tags appear**
- Shop filter chip: only when a tag has 2 or more web pieces.
- tag-<slug>.html (matches ALLOW): only when "page" is on AND it has 3 or more pieces. It holds an H1, an answer-first intro, a static grid with real <img>, and CollectionPage + ItemList + BreadcrumbList JSON-LD. It goes into the sitemap and the llms.txt "Gift guides".

**Names**
- The validator list, plus no baby, kids, toddler or nursery.
- Etsy's 13 tags only appear as "Gợi ý từ Etsy".
- A slug never changes. "Ẩn tag" removes the page and adds one 301 to shop.html in a generated _redirects (none is committed today).

**Starting list:** Claude drafts 8-12 for Elise's approval.

### G. More photos per piece ("Món → [món] → Ảnh", P1)
**The screen**
- The current photos, with the committed ones imported as repo: media.
- Elise can:
  - reorder by drag, or with Lên/Xuống buttons;
  - set "Ảnh bìa";
  - "Gỡ khỏi web" (the file is kept for rollback);
  - "Tải ảnh lên";
  - "Lấy từ Etsy" (the server copies a synced Etsy original into incoming/, then the same pipeline runs).

**Pipeline in the browser**
1. Scan the ORIGINAL file's bytes for C2PA "trainedAlgorithmicMedia" (refused) or "compositeWithTrainedAlgorithmicMedia" (needs a logged tick), the same check as the Journal's journal-image.js. It is client-side only, so it is an honest-use guard, not a lock.
2. Crop: Vuông with pan and zoom, or "Giữ nguyên, nền mờ".
3. Encode WebP, or JPEG where Safari cannot make WebP. JPEG is acceptable for SEO. Make 600/1000/1600 px without upscaling, plus a 160 px email JPEG. Re-encoding drops EXIF/GPS.
4. Upload to signed URLs, then finalize on the server.

**Required:** alt in English, 10-125 characters, not "image of…", not just the name; rights; a credit for a customer's photo; the "Ảnh thật, không có chữ đè" tick.
**Optional:** a caption.

**"Ảnh này cho lựa chọn"**
- Maps a photo to options on the piece page (replaces the hand-written optPhoto).
- The build writes a missing assets/img/email/<id>--<option>.jpg and NEVER deletes or renames a file there, because sent emails link to them.
- The email function's list (_shared/email-photos.ts) catches up at Claude's next function deploy; until then the email shows the piece's main photo.

**Limits:** at most 10 photos per piece; at least 500×500 (the Merchant Center minimum from 31/01/2027, from a search snippet; verify).

**Existing photos:** Claude drafts alt text for the 107 committed gallery photos, with the Vietnamese meaning, into "Chờ chị duyệt". Christening photos say "little one", not "baby".

### H. Image SEO/GEO (the build does it; Elise only writes alt and caption)
- **Gallery in the HTML.** Every gallery photo is a real <img> in product-<id>.html: alt, true width and height, srcset and sizes, loading=lazy. The cover keeps fetchpriority=high. (Today photos 2..n are drawn by JS.)
- **Captions:** <figcaption>.
- **Tile alt:** collection and tag tiles get real alt text. Cards keep alt="" beside the visible name.
- **Product JSON-LD:** image as ImageObject[] (contentUrl, width, height, caption, creditText and copyrightNotice "Purrlight Studio").
- **og:image:** the largest real variant, with width, height and alt.
- **Image sitemap:** <image:image><image:loc> for every gallery photo and tag cover.
- **No stock in JSON-LD:** no `availability` in the static JSON-LD.
- **Bots:** robots.txt stays open to the search and answer bots. Cloudflare's AI-bot setting is checked at domain hookup. llms.txt is kept, but expect nothing from it.

### I. Stock (see stock_answer)
- **P0:**
  - the per-order "Đã trừ trên Etsy" button and "Đã hoàn tiền / Trả lại kho" (owner);
  - Tổng quan: Etsy data age (amber at 60 minutes, red at 3 hours) and the "chờ trừ" count;
  - "Only N left" turned off in cart.js.
- **P1:** the "Món → Tồn kho" screen (staff read-only), sync_log alerts, the qty_real tick, the stock_hint switch plus showLeft, and the sold-out card badge.

### J. Bố cục trang chủ (P2)
- Home sections on/off and order, from a fixed list. The hero and trust bar stay first.
- 4 favorites (QUIET pieces excluded).
- Collection tile photos.
- Not exposed: palettes (P3), fonts, free colours, sizes, layout, custom CSS/HTML/JS, menu, cart and checkout look.

### K. Roles and limits
- **Owner:** everything.
- **Staff:** orders as today, plus read-only Món and Tồn kho. Every content, photo, tag, layout, live, publish and stock-write action returns 403 before any database call.
- **Request size:** a per-action body cap. Photos never pass through the function.
- **Rate limits:** within ADMIN_LIMITS (120 a minute, 1,500 an hour) because autosave is debounced and bulk actions are single calls.

### L. Approving copy
- Text Elise types and publishes counts as approved; the release records "Elise viết, Elise đăng".
- Claude drafts stay source=claude until she approves them; the server refuses to publish an unapproved one.
- CHU-CHO-DUYET.md stays the record for copy in code.
- **The validator** is one code-owned rules file, used by shop-admin (Deno copy) and by the build, with a parity test. It covers:
  - the Journal's banned list;
  - urgency words;
  - unqualified "Made in USA" (the "USA & Vietnam" line is allowed, G9);
  - lengths, alt present, and links from the allow-list.

  A block stops Đăng; a warning is only advice.

## 4. Phases (Claude days; each includes tests, browser checks at 390/1280, one independent review, and an attended deploy)
| Phase | When | Scope | Days |
|---|---|---|---|
| P0 Stock safety | 17-23/12 | cart.js: no "Only N left" 0.25; migration (etsy_written_at, release fn, refund reason, refunded status) + 2 owner actions + tests 1; order-card buttons + Tổng quan data age / chờ trừ 0.5; review + attended deploy 0.5 | 2-2.5 |
| Freeze | 24/12-04/01 | Fixes only; "chạy" from 26/12; launch 02/01 | 0 |
| P1a Stock screen + foundation + photos | 05/01-16/01 | Tồn kho screen, sync alerts, qty_real/stock_hint/showLeft, sold-out badge 2.5; schema site, site-content, build-content no-op (byte-identical), releases, Deploy Hook, version.json, publish email 3; photo pipeline, Thư viện ảnh, Lấy từ Etsy, /manage CSP + check-site change 3 | 8.5 |
| P1b Gallery, image SEO, hero, live | 19/01-30/01 | Ảnh tab + section preview 1.5; build-seo/check-site image upgrades + image sitemap + email-thumb rules 1.5; hero banner 1; announcement schedule + presets + popup + Tắt ngay 2; minimal "Chờ chị duyệt" + 107 alt drafts 1; security review + rollback rehearsal + first publish with Elise 1.5 | 8.5 |
| P2 Text, tags, layout, training | 02/02-20/02 | slots + data-slot + brand line 3; product text + base_hash 1.5; tags end to end 2.5; home layout/favorites/tiles 1; guide + 1 h training + solo rehearsal 1 | 9 |
| P3 By need | March+ | Journal in /manage (after merge) 4-5; email alerts + digest 1; "Thêm món mới từ Etsy" 4-5; Etsy write-back with listings_w 3-4; "Sau hội chợ" 2; rebuild on stock flips 0.5; whole-site preview via preview-branch hook 1; palette presets 2 | 18-21 |

**Totals**
- Core P0-P2: about 28 Claude days, ending about 20/02.
- With all of P3: about 46-49 days.

**Elise's time**
- About 1 h before launch.
- About 2 h in P1: create the Deploy Hook and paste two secrets with a guide; alt approvals; first publish.
- About 2 h in P2.
- Afterwards: about 1 minute per web order, 5-10 minutes per content change.

**Cost: $0 a month**
- Storage about 0.1-0.3 GB of 1 GB.
- Builds about 0.5 min each.
- The catalog stays about 3 KB.

**Gates**
- P1: rollback rehearsed, then one attended production publish.
- P2: Elise alone changes the hero, adds 3 photos with alt, creates a tag and schedules an announcement.
- Done: 4 weeks with no "please change this text" requests.

## 5. Still needs Claude
- New slots, sections, CSS, palettes, menu and collections.
- Prices and sales; cart, checkout, tax and shipping; policy and email copy; the rules file.
- A brand-new piece, until "Thêm món mới từ Etsy".
- Failed builds; Etsy re-authorization; migrations, deploys and keys.
- Refreshing the email photo list.
- Security reviews.
- English drafts for Elise to approve.
- Journal writing.

## 6. Risks and guards
1. **The build depends on Supabase and a key.** Failure means the build stops and the old site stays; /manage says "Chưa thấy lên". content/site.json is the snapshot.
2. **A publish ships the latest main.** main holds reviewed code only, and every push to main already deploys. With 1 concurrent build, a publish can queue behind a Claude push.
3. **Two sources for product text.** Guards: base_hash warning, "chữ của chị (ghi đè)" labels, and the build log lists overrides.
4. **The phone photo pipeline.** Safari WebP, HEIC, iOS canvas size (48 MP photos exceed it) and EXIF stripping are tested on Elise's iPhone in P1a week 1.
5. **Supabase Free.** A pause after 7 quiet days is low risk once the shop has traffic. Originals stay in Google Drive.
6. **A stolen owner session can now change the site.** Guards: the publish email, one-tap rollback, and the existing sign-in limits.
7. **Web → Etsy stock stays manual.** Guards: the button, the alerts, and the optional P3 write-back.
8. **Still unverified:** the Google image facts (search snippets) and whether pg_cron counts as Supabase activity. Both are tested in P1a.
