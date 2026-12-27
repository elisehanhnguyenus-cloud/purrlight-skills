# Sổ bàn giao giữa các lượt tự động của website (viết lại mỗi lượt, dưới 80 dòng)

TẠM DỪNG 29/11 theo lời chị: cả 6 lịch tự động đã tắt (không xóa), không việc nền nào chạy. Cập nhật: 12/12/2026 (chị bảo làm phần sau: schema shop ĐÃ lên Supabase, shop đóng; lịch vẫn tắt). Kế hoạch: `docs/LAUNCH-PLAN-2026-11-27.md`. Chữ chờ duyệt:
`docs/CHU-CHO-DUYET.md`.

## Nhánh đang làm (nhánh @ commit đã push)
- purrlight-skills `claude/purrlight-studio-website-kcsuen` @ xem `git log -1` (kế hoạch, sổ này, web cũ trên github.io)
- purrlight-web `claude/cart-checkout` @ xem `git log -1` (16/12: email báo đơn có ảnh, câu giao hàng G8, phần "Why we stitch by hand" G9 nháp, trang quản lý kiểu Soft UI gộp từ `claude/cart-dashboard`). CHỈ deploy từ nhánh này. G9 đã duyệt 16/12.
- purrlight-web `claude/cart-dashboard` (worktree /home/user/pw-dash): trang quản lý kiểu mới, đã gộp vào cart-checkout; không làm tiếp ở đây.
- purrlight-web `claude/cart-server` @ 4245bd8 (máy chủ shop, vòng sửa 2)
- purrlight-web `claude/cart-front` @ 49bf431 (giỏ hàng, build-public.js, _headers, vòng sửa 2)
- Không đụng: `claude/journal-blog` và PR nháp số 1 (phiên Journal).

## Việc theo kế hoạch
| Việc | Trạng thái |
|---|---|
| Giao kèo shop v1.1 | xong 28/11 |
| Kéo dữ liệu món từ Etsy (etsy-catalog, vietdelight.listing_details) | xong, đang chạy trên Supabase từ 28/11 |
| Máy chủ shop (schema shop + 3 hàm) | vòng sửa 2 xong 11/12, đã soát độc lập. 12/12: schema `shop` + 23 hàm ĐÃ lên Supabase (mode closed), đã nạp 31 món, đồng bộ lần đầu: 150 lựa chọn, 11 ẩn. 3 hàm shop-* và etsy-catalog mới CHƯA deploy |
| Giỏ hàng trên web | vòng sửa 2 xong 11/12 và đã có người soát độc lập đọc lại. Bộ thử trình duyệt cũ 165 điểm MẤT (máy mới); chỉ còn bộ nhỏ r2.js cho chỗ vừa sửa. Chưa thử giao diện trang món sau lần đọc lại số liệu |
| Ghép cart-front + cart-server vào claude/cart-checkout | xong 28/11 (8fb20cc); test máy chủ 81 + 78, giỏ hàng 129/129 |
| Lịch chạy shop_sync_from_etsy, đồng bộ Etsy dày hơn | chưa làm; đổi lịch database là việc của lượt có chị |
| Trang quản lý (tồn kho, bật tắt món, banner) | chưa làm (tuần 05–11/12) |
| Trang riêng từng món, canonical, ảnh chia sẻ (SEO) | chưa làm (tuần 05–11/12); địa chỉ web để ở một chỗ cấu hình |
| 3 trang chính sách | có bản nháp (drafts/ trên cart-checkout); chưa dựng thành trang |
| CSP cho mọi trang | chưa làm (cần connect-src cho máy chủ Supabase) |
| Hướng dẫn buổi nối Cloudflare, tên miền, Stripe (docs/CUTOVER-RUNBOOK.md) | chưa làm |
| Vòng soát bảo mật độc lập toàn bộ | tuần 12–18/12 |

## Đã soát độc lập
- Sửa trang xác nhận booth: hai vòng đến 9e371e0; bản ffa8f42 chỉ tự test.
- Shop: vòng 1 xong 28/11 (4 người soát + kiểm lại). Bản sửa afaa5b1 (máy chủ) và 3a89fdc (giỏ hàng) đã có người thứ hai kiểm lại 28/11.
  Kết quả kiểm lại đầy đủ: scratchpad shop-review/fix-result.json của phiên (có thể mất khi máy dọn).

## Chờ chị (hỏi lần đầu)
1. 27/11 — Tài khoản Cloudflare, Stripe; mua tên miền; đăng nhập connector Cloudflare (hạn theo kế hoạch 04/12).
2. 28/11 — Giá web lấy đúng giá Etsy hay giá riêng.
3. 28/11 — Lựa chọn "Custom/Customize" ẩn khỏi giỏ, đi qua Custom Orders.
4. 28/11 — 11 câu trong bảng lựa chọn (Tuxedo "From Your Photo", photo charm tràng hạt, kiểu A/B/C, Saint Joan…).
5. 28/11 — 2 món mới trên Etsy có lên web không.
6. 28/11 — Duyệt chữ G1, G2, G3, G4 trong docs/CHU-CHO-DUYET.md.
7. 28/11 — Ghi chú bàn giao chính sách (phiên Etsy-shop) nói chị chọn thêm ship nhanh $25 và ô "I agree" trước khi
   trả tiền; giao kèo chưa có. Chờ chị xác nhận trong cuộc trò chuyện này rồi mới làm.
8. Đưa schema shop và 3 hàm lên Supabase: làm ở lượt có chị, sau khi soát độc lập.

## Lệch đã biết (không báo lại)
- 12 món vào giỏ được: giá trên web thấp hơn Etsy (đa số lệch $2), chờ chị quyết (28/11). Web khóa tới 25/12.
- Etsy ghi tồn 1–3: Woodland và cừu mỗi loại 1; hươu, ngựa mỗi màu 1; vịt 2; elf mỗi kiểu 2; túi ruy băng 3.
- Listing 4441155057 là phí ship quốc tế, không phải món.

## Chị quyết 12/12 (nguyên văn ý chị)
- GIÁ: giá web thấp hơn Etsy là CỐ Ý ("do phí sàn của Etsy… khách thấy giá web thấp hơn thì sẽ đặt ở web"). Web có giá
  riêng; KHÔNG sửa giá web theo Etsy. Máy chủ hiện thu theo giá Etsy → phải đổi sang giá web TRƯỚC khi mở thử Stripe.
  Còn chờ chị: quy tắc cho từng lựa chọn (trừ đúng khoản chênh của món, hay bảng giá riêng).
- G1 đã duyệt ("ok G1"). Đã có tài khoản Stripe. Chị đồng ý cấp mã Supabase ("ok mã supabase").
- Tên miền: chị nói purrlightstudio.com và studiopurrlight.com "đều đã không còn nữa". Tra RDAP 12/12:
  purrlightstudio.com ĐANG đăng ký ở Hostinger (06/03/2026 → 06/03/2027); studiopurrlight.com, purrlight.studio,
  purrlight.co, purrlightshop.com, shoppurrlight.com có vẻ còn trống; purrlight.com đã có chủ.

## VIỆC KẾ TIẾP cho phiên mới (môi trường "Purrlight web", env_01MiVFh3kYiCA8XsagoctQn8)
Phiên 12/12 quá dài nên khung nhập mã (request_credential) không lưu được. Chị tự thêm mã Supabase trong cài đặt môi
trường "Purrlight web" → Network secrets, host `api.supabase.com` (Authorization: Bearer). Phiên mới làm theo thứ tự:
1. Thử mã: gọi `GET https://api.supabase.com/v1/projects` với header Authorization Bearer là MÃ GIẢ đúng dạng (chữ "sbp" + gạch dưới + 40 số 0)
   (proxy thay mã giả bằng mã thật; không bao giờ in mã). Bị từ chối thì hỏi chị, không tìm đường khác.
2. ĐỔI GIÁ TRƯỚC (chị quyết 12/12: web có giá riêng, thấp hơn Etsy): máy chủ đang lấy `variants.price_cents` = giá Etsy.
   Chờ chị trả lời quy tắc cho từng lựa chọn rồi mới sửa SQL (shop_catalog, shop_reserve) + bài thử + soát độc lập.
3. Deploy 4 hàm từ `purrlight-web` nhánh `claude/cart-checkout`, thư mục `server/` (config.toml giữ verify_jwt=false):
   `SUPABASE_ACCESS_TOKEN=sbp_<40 số 0> npx supabase functions deploy shop-catalog shop-checkout shop-webhook etsy-catalog --project-ref ftjmdqjbxqpcrlgxwkqs --use-api`
   Trước đó `deno check` 4 file index.ts (DENO_NO_PACKAGE_JSON=1). Sau đó gọi shop-catalog: phải trả `open:false`.
4. Áp `server/supabase/migrations/20261129000100_shop_etsy_catalog_job.sql` (lịch kéo Etsy phút 15 và 45).
5. Secrets: SHOP_RATE_SALT (tự sinh, không in), SHOP_ORIGINS / SHOP_TEST_ORIGINS (chờ tên miền); khóa Stripe do CHỊ tự
   dán trong Supabase Dashboard → Edge Functions → Secrets (không qua chat). Rồi README "Deploy" bước 6–9.
- 12/12 (cuối phiên): chị ĐÃ lưu mã Supabase (Network secret, host api.supabase.com). Bước 1 đã thử: trả 200, thấy dự án.
  Mã dùng được ngay cả trong phiên cũ. `deno check` 4 hàm qua (chạy từ bản sao ngoài `server/`, vì `server/package.json`
  làm deno đòi node_modules). CLI supabase 3.6.0 đòi `--yes` cho việc ghi (đặt secret, deploy) và yêu cầu hỏi chị trước:
  deploy + SHOP_RATE_SALT CHƯA chạy, chờ chị bấm cho phép. Secrets hiện có: ETSY_API_KEYSTRING, ETSY_SHARED_SECRET,
  SQUARE_ACCESS_TOKEN (+ các biến SUPABASE_*). Không có CRON_SECRET: etsy-catalog dùng hàm vault `vietdelight_cron_secret_ok`.
  etsy-catalog đang chạy là bản 4; muốn quay lại thì lấy thân hàm qua `GET /v1/projects/<ref>/functions/etsy-catalog/body` TRƯỚC khi deploy.
- 12/12 02:10Z: chị cho phép → ĐÃ đặt SHOP_RATE_SALT và deploy 4 hàm (CLI `--use-api --yes`, từ cart-checkout 7a3aee4):
  shop-catalog v1, shop-checkout v1, shop-webhook v1, etsy-catalog v6. Thử: shop-catalog trả `open:false` (31 món),
  shop-webhook 503 closed, shop-checkout từ chối, etsy-catalog không có secret → 403. etsy-sync / etsy-connect /
  square-sync giữ nguyên mã băm (số bản tăng 1 chỉ vì đặt secret).
- 12/12 02:13Z: ĐÃ áp migration `shop_etsy_catalog_job` (hai job `shop-etsy-catalog-15`, `-45`). Xem `vietdelight.sync_log`.
- 12/12 02:15Z: lượt kéo Etsy đầu tiên theo lịch CHẠY TỐT: listings=35 saved=35; shop sync OK new=0 off=0 qty_changed=9
  to_review=0; `sync_source_at` mới; mode vẫn closed; 150 lựa chọn, 11 ẩn. 4 listing Etsy chưa có món trên web:
  4586213623 (Saint Doll + Rosary Gift Box), 4623608345 (Photo Ornament Wreath), 4629264650 (Teddy Bear Keychain, MỚI),
  4441155057 ("International shipping service", không phải món bán). Hỏi chị có đưa 3 món lên web không.
- CÒN LẠI: (a) quy tắc giá web cho từng lựa chọn (chờ chị) → sửa SQL thu theo giá web; (b) tên miền → SHOP_ORIGINS /
  SHOP_TEST_ORIGINS; (c) chị dán khóa thử Stripe + webhook secret trong Supabase; (d) README Deploy bước 6–9.
- 12/12 03:00–03:40Z (chị: "1. ok" giá web, "4. ok đưa lên luôn" 3 món, rồi "ok đưa lên"):
  * GIÁ WEB: migration `20261212000100_shop_web_price.sql` ĐÃ ÁP lên Supabase (qua API, đúng từng byte; md5 thân 5 hàm
    khớp file). `products.web_off_cents` = 12 món ($2, Linen Pocket Doll $4) từ `server/catalog/web-prices.json`.
    Soát độc lập xong, đã sửa các điểm "should fix" (danh sách không ghi số thì GIỮ số cũ; tool chặn file sai).
    check-site --catalog-url: 28 giá khớp. Không cần deploy lại Edge Functions.
  * 3 MÓN MỚI: saint-rosary-gift-box ($47, bán), photo-ornament-wreath ($11, KHÔNG bán trong giỏ: ảnh khách → Etsy),
    beret-bear-bag-charm (from $20, bán). Ảnh Etsy của chị cắt vuông. Đã vào máy chủ (34 món, 165 lựa chọn, 12 ẩn:
    thêm "Personalize name" của gấu). Chữ chờ chị duyệt: CHU-CHO-DUYET G5.
  * "ok đưa lên" KHÔNG phải lệnh "chạy": web vẫn khóa tới 25/12 (DEPLOY-HOLD); web mới cần tên miền + Cloudflare trước.
  * Nhánh: cart-server 3ae37ed, cart-front 2dc662d, cart-checkout a8c9582 (đã push). Bài thử 97/97 và 113/113.
- 12/12: chị báo purrlightstudio.com đã có người khác mua (RDAP: đăng ký ở Hostinger 06/03/2026, không phải của chị).
  Chị chọn studiopurrlight.com (RDAP 12/12: chưa ai đăng ký). Em đề nghị mua thẳng ở Cloudflare Registrar. Khi có:
  SHOP_ORIGINS = https://studiopurrlight.com,https://www.studiopurrlight.com; dựng Cloudflare Pages từ `public/`.
- 12/12: Cloudflare không bán mới được studiopurrlight.com → chị mua ở Hostinger (1 năm $5.99, KHÔNG Domain Shield,
  bật auto-renew + 2FA), rồi đổi nameserver sang Cloudflare. Chị CHẮC CHẮN chuyển hẳn sang Cloudflare Registrar.
  Lịch Google của chị: 11/02/2027 "Chuyển tên miền… sang Cloudflare"; 12/11/2027 "Hạn chót…" (hết hạn 11/12/2027).
  RDAP: đăng ký 2026-12-12T03:59Z (= 11/12 tối giờ Texas), hết hạn 2027-12-12T03:59Z (Hostinger ghi 2027-12-11),
  trạng thái clientTransferProhibited, nameserver vẫn là aurora/nebula.dns-parking.com (của Hostinger).
  Chị đã xác minh email, bật 2FA Hostinger, bật Auto-renew; Privacy protection bật; Domain Shield không mua.
  Connector Cloudflare: đăng nhập cũ bị từ chối 12/12 → chị phải đăng nhập lại trong claude.ai Connectors.
- 12/12 04:25Z: chị thêm studiopurrlight.com vào Cloudflare (gói Free, account id 838ea65b1624ca9c89d085d97a7cc64e) và
  đổi nameserver ở Hostinger. RDAP: KAREEM.NS.CLOUDFLARE.COM, VITA.NS.CLOUDFLARE.COM; DNSSEC tắt. Bảng DNS giữ bản quét:
  A @ 2.57.91.91 + CNAME www (trang chờ Hostinger, sẽ thay khi nối web), MX "." + SPF -all + DMARC reject (giữ).
  Connector "Cloudflare Developer Platform" là bản cũ (chỉ D1/KV/R2/xem Workers) → không thêm zone, DNS hay Pages được.
  Cách làm: chị tạo Account API token (Pages Edit + DNS Edit cho studiopurrlight.com), lưu làm network secret cho
  api.cloudflare.com (host đã có trong allowlist). Wrangler 4.173.1 cài ở scratchpad; dùng CLOUDFLARE_API_TOKEN giả.
  `node tools/build-public.js --catalog-url …` (ra public/ ở gốc repo) qua: 199 file, 15 MB, 28 giá khớp.
  Kế hoạch: chỉ đưa bản xem thử (--branch, địa chỉ *.pages.dev); KHÔNG đưa bản production, KHÔNG nối tên miền trước
  "chạy" (DEPLOY-HOLD).
- 12/12 05:40Z — ĐỔI CÁCH: web chạy trên Cloudflare **Workers Builds** nối GitHub (không dùng Pages, không wrangler tay).
  Lý do: proxy gắn mã Cloudflare vào MỌI đường dẫn api.cloudflare.com (kể cả khi có path prefix? chưa đặt được: ô
  "Prefix" trong khung Replace secret là chữ trước mã, phải là `Bearer`; 3 lần đầu hỏng vì em chỉ nhầm ô) → đè "vé"
  JWT tải file của Pages/Workers (lỗi 8000013). Mã giờ hoạt động (Bearer, Pages Write) nhưng không dùng để deploy.
  * Worker `studiopurrlight`, repo purrlight-web (app GitHub chỉ được đọc repo này). Production branch = `main`
    (main cũ không có build-public.js → build hỏng, không có gì lên: ĐÚNG ý, main chỉ deploy khi chị nói "chạy").
    Nhánh khác → preview build (`npx wrangler preview`). Build command:
    `node tools/build-public.js --catalog-url https://ftjmdqjbxqpcrlgxwkqs.supabase.co/functions/v1/shop-catalog`.
  * `wrangler.jsonc` ở gốc purrlight-web (commit 533fcb4 + 231ba45): assets ./public, 404-page, workers_dev,
    preview_urls, `"previews": {}` (thiếu khối này thì wrangler preview báo lỗi).
  * Bản xem thử: https://claude-cart-checkout-studiopurrlight.purrlightstudiollc.workers.dev (Domains → Preview bật,
    Production TẮT). Đã kiểm bằng trình duyệt: 5 trang 200, CSP có, 404 đúng, 0 lỗi console, 34 giá trên trang Shop.
    Host này đã thêm vào allowlist môi trường. Xem trạng thái build: `gh api repos/…/commits/<sha>/check-runs`
    (log chi tiết chỉ có trong dashboard; mã không có quyền Workers).
  * Dự án Pages trống `studiopurrlight` (Direct Upload) đã XÓA để lấy tên.
  * Supabase secrets đã đặt: SHOP_TEST_ORIGINS = địa chỉ xem thử ở trên; SHOP_ORIGINS =
    https://studiopurrlight.com,https://www.studiopurrlight.com. Shop vẫn "closed".
  * 12/12 Stripe thử: chị tự tạo khóa hạn chế rk_test_ (Checkout Sessions Write, Products Read, Prices Read) và webhook
    test (đích "inspiring-voyage", 4 sự kiện, địa chỉ shop-webhook) rồi dán STRIPE_SECRET_KEY + STRIPE_WEBHOOK_SECRET vào
    Supabase. Em đặt mode "test" (shop_settings_set). Kiểm: catalog open=true CHỈ với địa chỉ xem thử (studiopurrlight.com,
    evil.example, không Origin đều open=false); 1 lần POST shop-checkout (white-cat) ra phiên cs_test_ hợp lệ.
    Còn: chị trả thử trên địa chỉ xem thử bằng thẻ 4242, em kiểm đơn test trong DB (chỉ cột không phải thông tin khách).
    Sau thử: đặt mode về "closed" (trừ khi chị muốn để test mở cho riêng địa chỉ xem thử).
- Script cài đặt của môi trường (`npm install -g deno || true`) chưa được thử trên máy mới.
- Mạng của môi trường là danh sách giới hạn (20 host); thiếu host nào thì đề nghị thêm bằng update_environment.

## Supabase 12/12 (bước 1, 3, 4, 5 của server/README "Deploy")
- Schema lên qua 6 migration tên shop_1_tables … shop_5_admin_functions (+ shop_3b_lock_functions), là file
  20261128_shop.sql bỏ dòng chú thích (bản bỏ chú thích qua 101/101 bài thử). Đối chiếu: mã md5 gộp của 23 hàm, cột,
  ràng buộc, index, RLS, danh sách ẩn trên Supabase = bản local (59a3b332…). Danh sách món: md5 khớp (a483faa9…).
- Dữ liệu Etsy trong listing_details là của 28/11 (etsy-catalog không có lịch chạy), nên shop tự đóng (quá 3 giờ).
- `vietdelight_token_get()` trả refresh_token, expires_at, updated_at, KHÔNG có access_token: code dùng lại token chưa
  có tác dụng (vẫn đổi token mỗi lần, như cũ, an toàn). Muốn dùng lại thật thì hàm đó phải trả thêm access_token.
- Deno đã cài được (npm i -g deno): `deno check` 4 hàm qua.
- CHƯA làm: deploy shop-catalog/shop-checkout/shop-webhook + etsy-catalog mới, migration lịch 30 phút, secrets, Stripe.
  Deploy hàm phải đúng từng byte: cần mã truy cập Supabase qua khung nhập an toàn (request_credential, host
  api.supabase.com) rồi dùng `supabase functions deploy --use-api`; không gõ lại 130KB code qua công cụ chat.
- 12 món giá web khác Etsy (số 28/11): christening 89→91, maine-coon 55→57, linen-pocket 22→26, anne-shirley 35→37,
  ginger-tabby 55→57, rosary 25→27, woodland 16→18, cat-pouch 28→30, corduroy-bag 55→57, elf 45→47, calico 55→57,
  tuxedo 55→57. (Dashwood 40.99 khớp; số 7 là lựa chọn "Tipping" đã ẩn.)

## Còn lại sau vòng sửa 2 (đã biết, chưa sửa)
- Máy chủ: chưa kiểm kiểu dữ liệu Deno (máy không có deno). Hàm `vietdelight_token_get` không nằm trong kho: trước khi
  đưa lên, xem tên khóa của nó (README, mục token). Ô `sync_source_at` lấy giờ mới nhất của listing_details: nếu có việc
  khác (etsy-sync ban đêm) cũng ghi vào đó thì "dữ liệu mới" có thể là tín hiệu giả (chưa kiểm).
- Máy chủ: giá trị lựa chọn gõ lại trên Etsy → đơn chờ ở lại chỗ cũ; giữ chỗ lúc thử còn khóa hàng 35 phút sau khi mở;
  `cf-connecting-ip` giả được (đã ghi trong README).
- Giỏ hàng: khách đã trả nhưng không về trang cảm ơn vẫn thấy món là còn bán tới 35 phút; thử CSP với popup Tally trên
  trình duyệt thật; trang món chỉ theo số liệu mới khi danh sách lựa chọn không đổi.
- Việc chị quyết trước khi mở: 12 giá trên web thấp hơn Etsy (cổng giá sẽ chặn đưa lên tới khi sửa).
- Sveltia CMS của trang admin ghim 0.233.0 (chưa thấy cảnh báo bảo mật).

## Lịch tự động (bắn vào chính cuộc trò chuyện này)
- trig_014hhZnxwbDv7DSSDrLgcGCg ca đêm 03:07 rạng sáng thứ Hai, Ba, Sáu, Bảy (lần đầu 28/11)
- trig_01NCH3gkDjDrfEDkr8vE8Yrd soát bảo mật 03:07 rạng sáng thứ Năm (lần đầu 03/12)
- trig_01LTe1ppfw8xwwkeRvvWdmTV báo cáo tuần 06:47 sáng thứ Hai (lần đầu 30/11)
- trig_018aryJjVv3DESTfr5jiVYog một lần 19/12 06:45 · trig_01RFVy2sQdW3GmtEfVZhJHu9 một lần 26/12 06:45
- trig_01LWkQan85V8dUWaxCFVpeDh một lần 02/01/2027 06:45
- Lượt tự động: Supabase chỉ đọc, không đưa gì lên, không đụng main. Chị nhắn "tạm dừng lịch đêm" để dừng.

## 12/12 ảnh nhiều tấm + nút lựa chọn (xem thử, chưa lên web thật)
- purrlight-web `claude/cart-checkout` (d83d735, a2a0108): 30 món có 2–6 ảnh phụ (107 ảnh Etsy, vuông 800px, nền mờ, không cắt),
  danh sách `gallery` trong `js/products.js`, dải ảnh nhỏ vẽ bởi `js/main.js`. Ô thả xuống của lựa chọn → nút radio trong
  `js/cart.js` (≤4 lựa chọn: hàng ngang; 5–11: lưới 2 cột; hết hàng: mờ + "sold out"). CSS trong `css/cart.css`.
- Đã thử trên địa chỉ xem thử (máy tính và điện thoại 390px): ảnh đổi khi bấm, chọn nút cập nhật giá, phím mũi tên chọn tiếp,
  0 lỗi console, không tràn ngang. 4 món đã thử: knitted-woodland-garden (11 lựa chọn), white-cat, christening-gown-set, beret-bear.
- Chị OK ảnh có em bé (12/12): christening-gown-set (5 ảnh em bé) và knitted-giraffe (em bé ôm hươu) đã thêm. Ảnh có mặt người lớn,
  ảnh quảng cáo/chữ "Free…", ảnh giống ảnh dựng AI vẫn loại. Không thêm: calico (bé cắn thú bông), dragon-pattern, white-cat,
  british-shorthair (không có ảnh phù hợp) → các món này vẫn 1 ảnh.
- Chữ mới cho khách: mục G6 trong CHU-CHO-DUYET.md (chữ cho người đọc màn hình).
- 12/12 (sau): bấm lựa chọn → ảnh đổi theo (`optPhoto` trong `js/products.js`, tên lựa chọn → vị trí trong gallery; `showOptPhoto` trong
  `js/cart.js`). Mới có 3 món: knitted-woodland-garden (Pear, Carrot, Oak tree, Collection), christmas-elf (boy/girl/set),
  beret-bear-bag-charm (Cocoa/Yuki/Caramel/sets). Thử trên địa chỉ xem thử: đúng ảnh, 0 lỗi. Các món còn lại chưa có ảnh riêng cho từng lựa chọn;
  dữ liệu Etsy trong Supabase (`vietdelight.listing_details.variations`) có mã giá trị lựa chọn nhưng KHÔNG có ảnh gắn với lựa chọn
  (Etsy trả ảnh–lựa chọn ở endpoint riêng, chưa lấy).
- 12/12 SEO (kiểm trên địa chỉ xem thử): trang chủ có title/description/canonical/OG + JSON-LD Organization, NHƯNG canonical và og trỏ github.io;
  `product.html` là một trang chung, chữ món do JS vẽ (HTML gốc: title "Product — Purrlight Studio", h1 rỗng, không JSON-LD Product);
  shop.html không có link món trong HTML gốc; chưa có sitemap.xml, llms.txt; robots.txt của repo chưa có (xem thử đang dùng bản Cloudflare chỉ có chú thích).
  Đề nghị chờ chị duyệt: dựng sẵn mỗi món một trang HTML lúc build (title/description/canonical/OG/JSON-LD Product) + sitemap.xml + robots.txt + llms.txt
  + đổi canonical sang studiopurrlight.com lúc "chạy".
- 12/12 thuế: chị đồng ý bật Stripe Tax (chưa bật). Code đã sẵn (tax_behavior exclusive, tax_code goods/shipping). Việc còn: chị cài Stripe Tax trong
  Sandbox (địa chỉ gốc Pearland TX, đăng ký Texas), rồi em đặt `shop.settings.automatic_tax=true` (attended) và thử Texas/bang khác.
  `vietdelight.orders` (Supabase) đã có 160 đơn Etsy (07/2025–12/2026) + 70 đơn Square, KHÔNG lưu bang giao hàng; muốn theo dõi ngưỡng thuế theo bang
  cần lưu thêm `ship_state` (chỉ bang) cho đơn web (webhook) và đơn Etsy (sync) — chờ chị duyệt.
- 12/12 dashboard riêng: chị hỏi; repo chỉ có `admin/` (Decap CMS cho nội dung, chưa dùng). Đề xuất bên dưới trong câu trả lời, chờ chị chọn.
- 12/12 SEO XONG trên địa chỉ xem thử (purrlight-web `claude/cart-checkout`, các commit 5583c79,55ff878,c623bfb): `tools/build-seo.js` (gọi từ `build-public.js`) dựng
  `product-<id>.html` cho 34 món (title, description, canonical `https://studiopurrlight.com/product-<id>`, og/twitter, JSON-LD Product + BreadcrumbList, chữ/giá/ảnh có sẵn
  trong HTML gốc), danh sách món trong `<noscript>` của shop.html, `sitemap.xml` (40 địa chỉ), `robots.txt`, `llms.txt`. `product.html` (trang chung) là noindex;
  link cũ `product?id=…` tự chuyển sang `product-<id>`. Các trang khác đã đổi canonical/og sang studiopurrlight.com.
  Kiểm bằng trình duyệt (máy tính 1280 + điện thoại 390): h1/title đúng, JSON-LD hợp lệ, ảnh đổi theo lựa chọn, Add to Cart bật, link cũ chuyển đúng, 34 thẻ ở shop, 0 lỗi, không tràn ngang.
  Địa chỉ xem thử luôn có `x-robots-tag: noindex` nên Google không lấy bản này. Link thẻ món dùng `.html` (để chạy được cả trên GitHub Pages cũ); Cloudflare chuyển 307 sang địa chỉ không đuôi.
  LÚC "CHẠY": nộp sitemap.xml trong Google Search Console; Cloudflare có thể thêm khối robots.txt riêng (chặn AI) khi gắn tên miền — kiểm lại; không ai bảo đảm thứ hạng.
- 12/12 dashboard: chị nhớ đã yêu cầu — đúng. Đã có: `docs/ADMIN-DASHBOARD-PLAN-2026-10-20.md` (trang sửa nội dung bằng CMS, đã bỏ phương án Supabase lúc đó),
  `docs/ADMIN-SPIKE-0A-HUONG-DAN.md`, commit 62485de, `admin/` trong purrlight-web (chưa bao giờ đưa lên), và mục "Dashboard của chị" trong LAUNCH-PLAN-2026-11-27.md
  (tiền/đơn = Stripe Dashboard; tồn kho, ẩn/hiện, banner = trang quản lý riêng, đăng nhập bằng email của chị, có Cloudflare Access chắn trước; hẹn tuần 05–11/12, chưa làm).
  Chị đã duyệt làm (12/12). Việc đầu tiên: kiểm `auth.users` và cấu hình Auth của Supabase trước khi chọn cách đăng nhập (không làm hỏng ứng dụng khác dùng chung dự án).
- 12–13/12 TRANG QUẢN LÝ (đã code + thử, CHƯA đưa lên Supabase; purrlight-web `claude/cart-checkout`, các commit "Management page, part 1–3" và "contract section"):
  `/manage/` (manage/index.html, manage.js, manage.css; noindex, no-store, không link từ web) + Edge Function `shop-admin` (`_shared/admin.ts`, `runtime.ts: adminDepsFromEnv`)
  + migration `20261213000100_shop_admin.sql` (cột `orders.fulfillment` new/making/shipped, `shop_admin_orders/products/summary`, `shop_order_fulfillment_set`; chỉ service_role gọi được).
  Đăng nhập qua chính hàm đó (send_code / verify_code / refresh): mã 6 số gửi email, chỉ tới địa chỉ trong secret `SHOP_ADMIN_EMAILS`; trang không giữ khóa Supabase nào.
  Auth của dự án trước khi làm: 0 user, 0 session (không ứng dụng nào khác dùng Supabase Auth), signup đang MỞ, site_url localhost, chưa có SMTP riêng (mặc định: 2 email/giờ, chỉ gửi tới thành viên tổ chức Supabase).
  Kiểm: `npm test` 124/124, `npm run test:sql` 122/122, build + check-site OK, trình duyệt (điện thoại 390 + máy tính) với câu trả lời giả: đăng nhập, 3 tab, đổi chế độ, trạng thái đơn, ẩn/hiện lựa chọn, bán/không bán, 0 lỗi, không tràn ngang.
  Đang chờ: soát độc lập (sub-agent) → sửa → mới ĐƯA LÊN. Khi đưa lên (có chị ở đó, mỗi bước một lần):
    1. apply_migration `20261213000100_shop_admin.sql`; 2. secret `SHOP_ADMIN_EMAILS` = email chị chọn (phải là thành viên tổ chức Supabase vì SMTP mặc định);
    3. Auth config (Management API PATCH /config/auth): `disable_signup: true`, mẫu thư magic_link có `{{ .Token }}` (+ tiêu đề), `site_url` = địa chỉ xem thử;
    4. deploy `shop-admin` với verify_jwt=false (file `_shared/*.ts` đi cùng); 5. thử đăng nhập thật trên `…workers.dev/manage/` cùng chị.
  Chưa làm (v2): ghi nhận "đã sửa số trên Etsy" (shop_pending_written), lưu bang giao hàng cho ngưỡng thuế, thông báo khi có đơn, Cloudflare Access chắn thêm trước /manage.
  Sai sót đã sửa: commit nhầm `server/supabase/.temp/` (chỉ tên dự án/tổ chức, không có khóa) → đã gỡ khỏi git và thêm vào .gitignore (còn trong lịch sử nhánh).

## 13/12/2026: trang quản lý, sau vòng người kiểm độc lập
- Người kiểm độc lập (chỉ đọc) kết luận: người lạ không có đường nào vào. Em sửa 8 điểm: dấu `app_metadata.shop_admin` bắt buộc thêm vào danh sách email; giới hạn chung chỉ tính cho email của chị (người lạ có giỏ riêng); mail mã gửi sau khi trả lời (ai cũng nhận cùng một câu trả lời, cùng tốc độ); đăng xuất cũng hủy phiên ở máy chủ; phiên lưu theo tab (`sessionStorage`); lỗi mạng thoáng qua không đá chị ra; đơn đang chờ làm xếp trước; nhãn lựa chọn trống bị từ chối; robots.txt không nhắc tới `/manage/`.
- Thử lại: máy chủ 125/125, cơ sở dữ liệu 123/123, trình duyệt (số liệu giả, điện thoại và máy tính): vào được, các nút chạy, tải lại trang vẫn còn phiên, đăng xuất xóa phiên và có gọi `signout`.
- CHƯA đưa gì lên Supabase: chưa áp migration `20261213000100_shop_admin.sql`, chưa đặt `SHOP_ADMIN_EMAILS`, chưa deploy `shop-admin`, chưa đổi cài đặt Auth. Làm cùng chị khi chị chọn email.
- Thứ tự deploy và cài đặt Auth bắt buộc: `server/README.md` (phần sau bước 2) và `server/CONTRACT.md` mục "Management page" điểm 3.
- HẠN CHÓT 31/12/2026: khóa cũ `anon`/`service_role` của Supabase ngừng chạy. `shop-admin` đã đọc được khóa mới; bốn hàm còn lại (`depsFromEnv` trong `_shared/runtime.ts`) vẫn dùng `SUPABASE_SERVICE_ROLE_KEY`, phải đổi và thử lại trước ngày đó.
- Chờ chị: email đăng nhập trang quản lý (phải là thành viên tổ chức Supabase), "xong thuế", "ok G5", có hạ $2 cho 3 món mới không, có lưu bang giao hàng (`ship_state`) không.

## 15/12/2026: thuế, 2 email chủ, đổi khóa Supabase
- Stripe Tax (Sandbox): chị đã đặt địa chỉ, loại hàng mặc định "General - Tangible Goods", đăng ký thử Texas. Em đã bật `shop.settings.automatic_tax = true` (shop vẫn ở chế độ test). Một phiên Checkout thử được Stripe nhận (đã giữ 1 Americana Bag Charm tới khi phiên hết hạn). Chờ chị đặt thử: Texas (phải có thuế), bang khác ($0).
- G5 đã duyệt, 3 món mới giữ giá bằng Etsy (không hạ $2).
- Email chủ trang quản lý: elisehanhnguyenus@gmail.com và purrlightstudiollc@gmail.com (toàn quyền). Chưa biết purrlightstudiollc có là thành viên tổ chức Supabase không (token không có quyền organizations_read): nếu không nhận mã thì mời vào Team hoặc làm mail riêng. Chị muốn thêm email thứ 3 quyền "Nhân viên" (đề xuất: xem/đổi trạng thái đơn, xem món; không mở/đóng shop, phí ship, thuế, ẩn/hiện) — chờ chị cho biết người và quyền; cần mail riêng (SMTP) chứ không mời nhân viên vào Supabase.
- Người kiểm độc lập vòng 2: không còn gì chặn deploy. Đã sửa thêm: giới hạn theo từng email chủ, người lạ 30/giờ, 408/429 không còn đá ra, log ghi tag chủ, đăng xuất qua đường có làm mới phiên. Máy chủ 126/126.
- KHÓA SUPABASE: tài liệu Supabase hiện ghi "early 2027" (không có ngày), thông báo cũ ghi "late 2026". Cả 7 hàm đang chạy (shop-catalog/checkout/webhook, etsy-catalog, etsy-connect, etsy-sync, square-sync) dùng SUPABASE_SERVICE_ROLE_KEY. Lịch cron chỉ gửi x-cron-secret, trang web không gửi khóa: không cần sửa. Mã đang chạy của etsy-connect/etsy-sync/square-sync đã tải về kho (commit c27f0af, nguyên văn), rồi sửa đọc SUPABASE_SECRET_KEYS trước (9e08b6a). config.toml thêm verify_jwt=false cho 3 hàm đó. deno check 8 hàm OK, test Deno 3/3.
- CHỈ deploy từ nhánh claude/cart-checkout (cart-server/cart-front còn code khóa cũ).
- Còn lại (làm cùng chị): deploy trang quản lý (migration, SHOP_ADMIN_EMAILS, cài đặt Auth, hàm shop-admin, đăng nhập thử); redeploy 7 hàm khi khóa cũ còn bật, kiểm tra; rồi tắt khóa cũ lúc vắng khách (bật lại được).

## 15/12/2026 (chiều): nhóm hàng theo ý chị, trang For Business, SEO
- Chị chốt: gộp Storybook + Heritage thành "Storybook & Heritage"; nhóm mới "Custom & Personalized" (6 món làm theo ảnh/tên); "Mascot Brand" là trang giới thiệu + hỏi giá; Americana Doll Bag Charm chỉ cho doanh nghiệp (hỏi giá); túi mèo chần bông và túi corduroy bỏ khỏi web (chỉ bán hội chợ). Thứ tự ưu tiên: Merlin, Storybook & Heritage, Faith, Little Things, rồi các nhóm khác.
- Code (purrlight-web 2439c47, 29daa96): `js/products.js` có `FAIR_ONLY`, `BUSINESS_ONLY`, `WEB_PRODUCTS` (31 món); 7 nhóm có `slug` + `blurb`. `tools/build-seo.js` dựng `collection-<slug>.html` (title, mô tả, canonical, JSON-LD CollectionPage/ItemList/Breadcrumb, danh sách noscript), sitemap 45 địa chỉ, llms.txt theo thứ tự nhóm. Trang mới `business.html` (#mascot, #gift-shops, nút mailto). Menu trên: bỏ "Partners" (còn ở chân trang), nhãn ngắn "Storybook" để vừa 1200 px.
- `server/catalog/web-prices.json` còn 10 khoản trừ giá. `tools/shop-sync-catalog.js` đặt sell=false cho FAIR_ONLY/BUSINESS_ONLY — CHƯA chạy `--sql` lên Supabase (cần chị có mặt): trong lúc đó 2 túi và Americana vẫn bán được trong giỏ của bản xem thử nếu ai gõ đúng mã món.
- Thử: máy chủ 128/128, cơ sở dữ liệu 123/123, check-site OK; trình duyệt trên bản xem thử (máy tính, màn rộng, điện thoại): 31 món, 8 nút nhóm, trang nhóm đúng, link `?cat=` cũ tự chuyển, trang For Business, không cuộn ngang, 0 lỗi.
- Chữ mới chờ duyệt: mục G7 trong `docs/CHU-CHO-DUYET.md`.
- Người kiểm độc lập (wf_225a25ea-cba) rồi sửa + kiểm lại 2 vòng (wf_8d23a7b3-2bf, wf_bf171747-dc4). Web: a2aca01 (link `?cat=` cũ của Storybook/Heritage tự chuyển, mỗi trang chỉ một link "đang ở đây", 3 câu giới thiệu nhóm đúng với món, For Business ghi "For shops and brands", chân trang Custom Orders có For business + Partner program). Máy chủ: bc42cf0.
- MIGRATION MỚI chưa áp: `20261215000100_shop_off_web.sql` (cột `off_web`, `shop.sells` 5 tham số; món chỉ bán hội chợ/doanh nghiệp không bao giờ bán trên web dù công tắc tay). Thứ tự deploy: 20261213 shop_admin → 20261215 off_web → chạy lại `node tools/shop-sync-catalog.js --sql` (phải thấy off_web 3) → deploy các hàm. Trước khi áp 20261215, chạy trên Supabase: `select oid::regprocedure from pg_proc where prosrc ~ 'sells\('` để chắc không còn hàm nào gọi sells 4 tham số. Người kiểm đã so 5 hàm thay thế với bản đang chạy thật (pg_get_functiondef): chỉ khác cờ off_web.
- Trang quản lý: mã 8 số (máy chủ từ chối mã khác 8 số, nên Auth PHẢI đặt `mailer_otp_length = 8`, `mailer_otp_exp = 600`); mỗi email chỉ gửi 1 mã mỗi 10 phút (gửi lỗi thì 60 giây sau gửi lại được); mỗi email 5 lần thử mỗi 5 phút, 200 mỗi giờ; thử mà Auth không trả lời thì được trả lại lượt; người lạ không biết email chủ thì không chặn được ai. Còn lại (đã ghi README "Known limits"): ai biết email chủ có thể giữ trang ở "Máy chủ đang bận" với khoảng 6 máy; khi riêng /verify của Auth lỗi, mỗi phút có thể lộ một lần email nào là chủ.
- 15/12 tối, chị quyết: thêm email phụ 2vietdelightgiftshop@gmail.com. Em làm quyền "Nhân viên" (45d3c56): xem đơn, đổi trạng thái đơn, xem món; máy chủ trả 403 cho mọi việc khác. Email đặt trong secret `SHOP_STAFF_EMAILS` (không ghi vào kho code), CHỈ đặt sau khi trang và hàm shop-admin mới đã lên. Nếu chị muốn email này toàn quyền thì chuyển sang `SHOP_ADMIN_EMAILS`, không cần sửa code.
- Email chủ: elisehanhnguyenus@gmail.com, purrlightstudiollc@gmail.com (công khai trên web nên chỉ thêm khi có SMTP riêng). Chị sẽ mua email theo tên miền: em gợi ý Google Workspace Business Starter (khoảng $7/tháng trả năm) hoặc Zoho Mail Lite (khoảng $1), và Resend (miễn phí) làm SMTP gửi mã cho Supabase. Chờ chị chọn. Cần thêm bản ghi DNS trên Cloudflare (mã Cloudflare hiện chỉ có quyền Pages).
- Supabase thật (đọc lúc 15/12): 3 món off-web vẫn `sells = true` (sell_default true; 2 túi còn web_off_cents 200). Shop đang chế độ test nên khách thật không mua được; PHẢI áp 20261215 + chạy lại sync trước khi mở shop.

## 16/12/2026: G7 duyệt, trang quản lý lên được một nửa
- G7 ĐÃ DUYỆT với chữ chị sửa (purrlight-web 06b6cc4). Các trang khác vẫn ghi "Handmade in Vietnam"; riêng mô tả Google của For Business ghi "made by hand in the USA and Vietnam" (chị viết). Chờ chị nói có đổi hết không.
- Supabase (chị có mặt, đã cho phép đưa trang quản lý lên): ĐÃ áp migration `shop_admin` (20261216025936) và `shop_off_web`; chỉ shop_catalog/shop_reserve gọi sells (đã thay). ĐÃ chạy sync: off_web 3, below_etsy 10; catalog không còn 2 túi + Americana (25 món bán). ĐÃ đặt secret SHOP_ADMIN_EMAILS = elisehanhnguyenus@gmail.com. Auth: disable_signup = true, mailer_otp_exp = 600, otp length 8 (không có RLS/hàm nào dùng Auth, kể cả phần ký gửi của phiên khác; auth.users = 0).
- BỊ CHẶN: Supabase gói Free không cho sửa mẫu thư (lỗi `auth.email_templates`, cần custom SMTP). Thư mặc định là link, không có mã 8 số, nên trang quản lý CHƯA dùng được. CHƯA deploy hàm `shop-admin` (để không gửi thư link lạ). Khi chị có SMTP (Resend): đặt mẫu Magic Link chỉ có `{{ .Token }}` (tiêu đề "Mã đăng nhập trang quản lý Purrlight"), rate limit email ≥ 23, deploy `shop-admin --no-verify-jwt --use-api`, rồi chị đăng nhập thử trên /manage/ của bản xem thử. Sau đó mới thêm purrlightstudiollc (chủ) và 2vietdelightgiftshop (SHOP_STAFF_EMAILS).
- Chị chọn Google Workspace cho 1–2 hộp thư; muốn dùng Resend cho cả email báo đơn thành công gửi khách (chưa làm, chờ chị đồng ý + duyệt chữ).
- 16/12 thử thuế (Sandbox, chị chụp màn hình trước khi bấm Pay): Texas (Pearland, Austin) $44 + ship $5.99 → Sales Tax $4.12 = 8.25% tính cả phí ship; Florida $28 + $5.99 → Tax $0.00. Stripe Tax chạy đúng. Chị hỏi tính thuế chỗ có chỗ không có công bằng không, và vì sao Etsy đơn nào cũng thu (đã giải thích: nexus/ngưỡng từng bang; Etsy là marketplace facilitator). Chị hỏi đăng ký Resend bằng 2vietdelightgiftshop@gmail.com: được (tài khoản đăng nhập), thư vẫn gửi từ @studiopurrlight.com.
- 16/12 "xong Resend": chị tạo Resend (đăng nhập bằng 2vietdelightgiftshop), tên miền studiopurrlight.com Verified (Resend tự thêm DNS qua Cloudflare). Supabase: Custom SMTP smtp.resend.com:465 user resend, người gửi no-reply@studiopurrlight.com "Purrlight Studio", rate limit email 30/giờ; secret RESEND_API_KEY có (cùng mã). Em đặt mẫu Magic Link chỉ có `{{ .Token }}` (tiêu đề "Mã đăng nhập trang quản lý Purrlight"), mã 8 số 600 giây. ĐÃ deploy `shop-admin` v1 (--no-verify-jwt, --use-api) từ worktree sạch ở 06b6cc4 (thư mục làm việc đang có code email dở). Kiểm: summary không token 401, mã 6 số 400, origin lạ 403, /manage/ trên bản xem thử 200. Secrets: SHOP_ADMIN_EMAILS = elisehanhnguyenus + purrlightstudiollc, SHOP_STAFF_EMAILS = 2vietdelightgiftshop (auth.users = 0 trước khi đặt). Chờ chị đăng nhập thử.
- Email báo đơn cho khách: chị đồng ý làm. Đang làm (workflow wf_090daebd-157) trong thư mục làm việc purrlight-web, CHƯA commit. Chữ email sẽ thành G8 chờ duyệt.

## 16–17/12/2026: nhánh kho 2 kho xong, chờ deploy có chị
- purrlight-web `claude/cart-stock` (đã push; worktree /home/user/pw-stock): migration 20261217000100_shop_studio_pool.sql + rollback server/supabase/rollback/20261217_shop_studio_pool_down.sql, shop-admin (stock_count, stock_mode, order_refunded — chỉ chủ shop), manage.js (Đếm kho, Đã hoàn tiền, thẻ Tổng quan), cart.js thôi in "Only N left". Đã gộp claude/cart-checkout (sửa giá). Kiểm: SQL 169/169, rollback 143/143, node 201/201, deno ok, check-site OK, trình duyệt 243/243 (mock). 2 người kiểm độc lập, đã sửa 8 điểm.
- CHƯA deploy gì lên Supabase. CHƯA gộp vào claude/cart-checkout (gộp sau khi deploy máy chủ, vì manage.js mới gọi action mới).
- HẸN: 22/12/2026 10:00–11:00 giờ Texas (16:00 UTC). Lịch Google của chị đã có (event i2vh7ervto40b0vfdpqpcncqvo). Lời nhắc vào phiên này lúc 09:00 giờ Texas (trig_013fPaYgTyV43YWaS8vTZuNf) để chuẩn bị trước, chỉ đọc.
- Deploy có chị (22/12, sau task #5 đổi khóa Supabase): xem các bước trong docs/STOCK-TWO-POOLS-PLAN-2026-12-16.md mục "Before-launch tasks" bước 8. Đặt stock_mode 'made' cho các món làm theo đơn + maine-coon-cat (câu 2). dragon-pattern: để nguyên (code không bán hàng tải về) — bán PDF làm sau theo docs/DIGITAL-PATTERN-PLAN-2026-12-16.md.
- claude/cart-checkout a68bd33: js/products.js custom-pet-grand "from $120" (Etsy: Orange · Chenille Velvet $120, màu khác $150–180) và angel-portrait-doll "from $80" cho khớp catalog; trước đó check-site chặn mọi build vì 5 món bật bán tay lúc 18:08 UTC 16/12.

## 16/12/2026 (tối): kế hoạch tự vận hành + sửa giá thẻ món
- Kế hoạch tính năng tự vận hành (sửa chữ/banner/popup/blog, tag, ảnh, SEO ảnh, tồn kho, bố cục) đã soạn xong: docs/SELF-RUN-PLAN-2026-12-16.md. CHƯA làm gì. Chị trả lời 16/12 tối: câu 3, 4, 5 ok; tồn kho ĐỔI sang 2 kho: Etsy có hạn mức riêng (~50 món), web + hội chợ dùng chung 1 kho chị tự nhập. Câu 2 ("Đã trừ trên Etsy") bỏ. Thiết kế 2 kho xong: docs/STOCK-TWO-POOLS-PLAN-2026-12-16.md. Chị trả lời: 1 ok (thùng Etsy riêng), 2 ok (món làm theo đơn + Maine Coon không cần đếm), 3 MUỐN BÁN dragon-pattern (PDF) trên web → cần tính năng giao file, làm sau khi gộp nhánh kho, 4 ok. Kế hoạch bán PDF: docs/DIGITAL-PATTERN-PLAN-2026-12-16.md (làm 19–23/01 sau khi nhánh kho đã lên; nếu nhánh kho CHƯA lên trước khi mở shop thì đặt dragon-pattern "Không bán"). Đang làm trên nhánh purrlight-web claude/cart-stock (worktree /home/user/pw-stock). Deploy có chị ngồi cùng 22–23/12.
- Trước 02/01 chỉ làm phần tồn kho (P0): tắt "Only N left", nút "Đã trừ trên Etsy" trên mỗi đơn web, nút "Đã hoàn tiền / Trả lại kho", tuổi dữ liệu Etsy trên Tổng quan. Mọi thứ đổi build/trang khách để sau ngày chạy.
- purrlight-web claude/cart-checkout a098e76: syncCards() trong js/cart.js giờ khớp link product-<id>.html (trước chỉ khớp product.html?id=), nên khi shop mở thẻ món hiện giá web, ẩn dòng sale Etsy. Kiểm trên bản xem thử: 25/25 thẻ món bán trên web khớp giá web, 0 lỗi JS.
- G9 (USA & Vietnam, bỏ dòng chất liệu, nền kem) ĐÃ DUYỆT và có trên nhánh; bản efc654f cũ vẫn ghi "Handmade in Vietnam", nên deploy từ đầu nhánh.
- Việc của phiên Journal (không sửa ở đây): build-journal.js:71 chặn "handmade in the USA"; journal.config.json :11/:21 còn ghi chỉ Vietnam.

## 16/12/2026 (chiều): email có ảnh, trang quản lý kiểu mới, phần "Why we stitch by hand"
- Email báo đơn: shop-webhook v10 có ảnh từng món (assets/img/email/, 160px JPEG), câu giao hàng giống web (G8). Chị đặt đơn thử, "email có ảnh rồi".
- 15/12 21:56 giờ Texas: shop bị đặt "Đóng" từ /manage/ (chắc bấm nhầm) nên trang món chỉ còn nút Etsy; em đặt lại "Thử". Trang quản lý mới hỏi lại trước MỌI lần đổi chế độ shop.
- Trang quản lý kiểu Soft UI (chị gửi bộ mẫu DL_SoftUI_Dashboard của drakele.com, không rõ giấy phép: chỉ học kiểu, không chép code/ảnh). Geist (OFL) tự host, biểu tượng Lucide (ISC). 3 vòng kiểm độc lập; bộ thử trình duyệt 285 + 229 điểm qua hết. Ảnh chụp số liệu giả: scratchpad/dash/final/.
- Phần "Why we stitch by hand" (ý từ trang mytinyworldtoys chị gửi, chữ tự viết, mỗi câu có nguồn trên web): dải mới trên Our Story thay "What we believe", trang chủ thêm link chữ cạnh "Read Our Full Story". Chữ ở G9 trong CHU-CHO-DUYET, chờ chị: (1) dòng nơi làm "USA and Vietnam" hay giữ "Handmade in Vietnam" (và có đổi dải chữ trên cùng + chân trang mọi trang không), (2) giữ hay bỏ dòng chữ ngắn về chất liệu.

- 18/12/2026 (FAQ + quy trình, task #14): sửa theo người kiểm độc lập, commit 6283afa trên `claude/cart-checkout`, đã gộp vào `claude/cart-stock` (f8c6be0). Bản xem thử dựng thành công. `tools/check-site.js` giờ: số ở mọi hệ chữ, phân số và chữ thời gian trần (days/weeks…) tính là con số; data-nums-of so cả cụm "10–14 days", "$5.99", chữ số ("two weeks") với bản gốc; "U.S." không còn bị coi là hết câu (cả bản kiểm Custom Orders); data-ship phải là giá dạng $5.99 và bỏ qua khi catalog không có số; câu hỏi .qa-q cũng bị kiểm số. Chữ data-pending chỉ qua được khi nhánh có tên và khác main (WORKERS_CI_BRANCH / CF_PAGES_BRANCH), khi kiểm tại máy (không --published, không CI), hoặc ALLOW_PENDING=1. 17 bài cố tình làm sai đều bị bắt (script ở scratchpad, không lưu repo). G10 đã cập nhật, kèm câu hỏi mở về đổi trả món làm theo đơn không cá nhân hoá.
- 18/12/2026 (đánh giá Etsy, task #13): máy chủ xong trên `claude/cart-reviews` (5325102, đã push, CHƯA deploy): bảng shop.reviews, hàm etsy-reviews (chỉ API key, cần x-cron-secret), hàm công khai GET /shop-reviews, cron 10:35 UTC hằng ngày; README bước 12 ghi cách deploy (làm trong buổi 22/12). Đang có người kiểm độc lập soát. Phần hiện trên web: `js/reviews.js` + khung trên trang chủ và trang món (c07981f trên `claude/cart-checkout`), tự ẩn khi máy chủ chưa trả 200; đã thử bằng dữ liệu mẫu (hiện đúng, chữ có thẻ HTML chỉ hiện như chữ, lỗi/rỗng/hỏng đều ẩn). Chữ chờ duyệt G11. Không gắn Review/AggregateRating của Google.
- 18/12/2026 (đánh giá Etsy, tiếp): người kiểm độc lập soát 5325102 — không lỗi nghiêm trọng, 12 điểm làm chắc. Đã sửa hết trong commit ab756bf trên `claude/cart-reviews` (chặn thẻ HTML trong chữ, món off_web không có link, lần chạy bị cắt ngắn không bao giờ xoá, bỏ ký tự NUL/emoji gãy, chờ 60 s + giới hạn 3 s khi DB lỗi, giữ số liệu cũ khi Etsy thiếu, giới hạn 100 s mỗi lần chạy, khoá chống hai lần chạy chồng nhau). npm test 227/227, SQL 188/188, rollback 142/142, deno 15/15. ab756bf đã push 18/12 sau khi chị cho phép ("ok lưu lên GitHub đi"). Web: dc8465e (giới hạn độ dài không cắt đôi emoji).
- 18/12/2026: chị duyệt G10 → bỏ hết dấu data-pending="G10" (3ecc227 trên `claude/cart-checkout`, đã gộp vào `claude/cart-stock` 406bf0a). Chị quyết "Món theo đơn ko hoàn ko hủy": thêm dòng #ret-web-mto ở Shipping & returns, chép lại ở FAQ và trên 20 trang món made-to-order (build-seo bỏ `hidden`; main.js làm cho link cũ). Chữ mới chờ G12. Còn chờ: G11 (khung đánh giá), G12, và câu hỏi: quy định huỷ của Custom Orders (huỷ trước 5 ngày được hoàn) có giữ không.
- 18/12/2026: chị duyệt G11 và G12; Custom Orders giữ quy định huỷ trước 5 ngày được hoàn. Đã bỏ hết dấu data-pending (be43dba trên `claude/cart-checkout`, gộp vào `claude/cart-stock` 9734b8d). check-site ở chế độ nhánh main giờ qua: không còn chữ chờ duyệt.

### 18/12/2026 — trang chính sách (G14 chờ duyệt)
- purrlight-web `claude/cart-checkout` 32b875e: privacy.html, terms.html (data-pending="G14"), link Privacy/Terms ở chân mọi trang (trừ event.html, manage, admin), dòng đồng ý dưới Checkout (js/cart.js, dấu `pending-words: G14`; check-site giờ đếm cả dấu này trong file JS), dòng #ret-web-cancel ở Shipping & returns (Terms chép lại).
- Commit tiếp: giỏ hàng hiện ảnh đúng lựa chọn (optPhoto), như trang món và email. Đã merge cả hai vào `claude/cart-stock` (14c28b2).
- Khi lên web thật: Tally form M1KOkY còn chuyển hướng về địa chỉ github.io cũ và tên form cũ; drafts/ có file chính sách cũ (không đưa lên web).
- Sau này nếu muốn ô tích "đồng ý" ngay trên trang Stripe: Stripe consent_collection (máy chủ), làm sau.

### 18/12/2026 — bớt chữ (G15): câu trả lời của chị
- Chị lo bớt chữ ảnh hưởng SEO; chị chọn: thêm "See more" để khách vẫn đọc hết mà trang không ngộp. Cách làm: mô tả món giữ nguyên toàn bộ trong HTML (Google vẫn đọc), chỉ hiện ~3 dòng + nút "See more". Các câu lặp ở trang khác (A2–A21) vẫn bỏ.
- Chị chọn thêm: gập truyện Merlin ở Our Story (B1), bỏ câu lặp ở Custom Orders (B2–B5), ẩn tên danh mục lặp trên thẻ món (B8). Không ẩn "Coming soon" thìa xà cừ, không bỏ cả bảng "Three ways to buy".
- Maine Coon: ghi chung "pick a colorway", bỏ chữ Ragdoll. Thanh cam kết trang chủ: đổi theo câu giao hàng đã duyệt (Pearland, Texas, và xưởng Việt Nam).
- Đang làm trên nhánh `claude/cart-textcut`; G15 chưa duyệt (chị hỏi SEO trước).
- Nhánh PDF `claude/cart-downloads` (4 commit, chưa push) bị ngắt khi container khởi động lại; đang chạy tiếp: README Tests, chạy hết bài thử, đưa G13-WORDS.md ra khỏi repo.

### 18/12/2026 — bán PDF: nhánh `claude/cart-downloads` đã push (926f008)
- 6 commit trên cart-stock 9734b8d (chưa gộp 4 commit mới của cart-stock: trang chính sách, dòng đồng ý, ảnh lựa chọn; merge-tree không xung đột, chưa thử chung).
- Bài thử: npm test 241/241, SQL 185/185, rollback 143/143 và downloads 166/166, deno check OK, test:deno 12/12, check-site OK.
- Chữ chờ duyệt G13 (C1–C12 + dòng "For personal use only…"): /tmp/claude-0/s/246072367654/scratchpad/pdf/G13-WORDS.md (chưa ghi vào CHU-CHO-DUYET).
- CÂU HỎI QUAN TRỌNG cho chị: listing Etsy ghi "Pattern by Anna_Crochet – Sleeping Dragon" → chị có quyền bán lại file PDF này trên web riêng không? Listing Etsy còn cho phép bán thành phẩm, trái với câu chị chọn "chỉ dùng riêng".
- Chưa có người kiểm độc lập (review bảo mật link tải) — làm sau khi chị trả lời câu quyền bán.
- Các bước deploy: README bước 12 trên nhánh (sau 02/01, sau khi cart-stock chạy thật). Nếu cart-stock chưa chạy trước 02/01: để dragon-pattern "Không bán".

### 18/12/2026 — G15 đã duyệt
- Chị nhắn "Duyệt G15". `claude/cart-textcut` 96c2620 (bỏ dấu G15) gộp thẳng vào `claude/cart-checkout` (fast-forward) và vào `claude/cart-stock` (21a11e2; npm test 201/201, check-site OK). Bản xem thử đã dựng xong, See more / truyện gập / thanh cam kết chạy đúng.
- Còn chờ duyệt: G14 (trang chính sách), G13 (chữ bán PDF, sau câu hỏi quyền bán mẫu con rồng).
- G14 đã duyệt ("Duyệt G14"): e70bf9d trên cart-checkout, gộp vào cart-stock 43c9b9b. check-site chế độ main giờ qua (0 chữ chờ duyệt trên cart-checkout). Còn chờ: G13 (PDF, sau câu hỏi quyền bán mẫu con rồng).
- 18/12: chị xác nhận mẫu Sleeping Dragon do chị làm ("Đây là do chị làm") → được bán PDF trên web. G13 đã ghi vào CHU-CHO-DUYET (chờ duyệt). cart-downloads gộp cart-stock mới nhất (e0b650b, đã push): npm test 241/241, deno check OK, check-site OK.
- Listing Etsy con rồng: PERMISSIONS vẫn cho bán thành phẩm, ghi "Pattern by Anna_Crochet"; web ghi "chỉ dùng riêng". Đã nhắc chị sửa listing nếu muốn giống web.
- 18/12: người kiểm độc lập soát nhánh PDF: không lỗi nghiêm trọng, 7 lỗi nhỏ + 2 nit → đã sửa (42ed741), thêm 18a486f (câu "Questions while you crochet? Write to us…" đúng cho cả khách Etsy). Đã push. Bài thử: npm test 243, SQL 188, rollback 166/143, deno 14, check-site OK.
- Khi deploy PDF (README bước 12): bucket `downloads` phải private; setting `downloads_in_test` mặc định false (đơn thử không tải file thật); trang quản lý báo đỏ nếu bucket để công khai.
- 18/12: G13 đã duyệt ("ok duyệt lên") → 89f687f trên cart-downloads (đã push). Không còn chữ nào chờ duyệt. PDF vẫn chỉ mở bán sau 02/01 (README bước 12, sau khi cart-stock chạy thật; cần chị gửi file PDF qua Drive, không bật chia sẻ công khai).

### 19/12/2026 — bản thử "vintage" (chỉ bản thử, CHƯA vào repo web)
- Elise gửi themonnacocollection.com làm cảm hứng ("màu sắc thiết kế rất vintage"). Không chép chữ, ảnh hay bố cục của trang đó.
- Bản thử dựng trong scratchpad (`taste/vintage/css/vintage.css`, nạp sau style.css; có thể mất khi máy làm việc bị thu hồi). Đã gửi Elise 3 ảnh trước/sau, đang chờ chị chọn.
- Thay đổi: chữ EB Garamond 400 (OFL, @fontsource 5.3.1) cho tiêu đề và đoạn văn, Figtree giữ cho nhãn/nút; góc 2px mọi nơi; nút vuông chữ in hoa giãn chữ (nút chính vẫn màu cam đào); bỏ bóng và nhấc thẻ; ảnh món và danh mục đặt trên "passe-partout" màu (linen #F1E8D8, beret-soft #F4E6CC, sage-soft #E6ECE1, blush-soft #F7E6DF) đệm 8–9%; giá màu mực (berry chỉ còn cho giá sale); nhãn nhỏ màu đồng #7A5A22 (5.9:1); mực #2F2A25, mực nhạt #5C564F; thanh thông báo màu ô liu #4F5A3A (ba lô Merlin); trên điện thoại giảm giãn chữ.
- Giữ: nền kem, cam đào, logo, ảnh thật của Merlin (tròn), mọi câu chữ và câu ký tên.
- Inspector của taste-skill: 8 FAIL, phần lớn là thứ Elise thích hoặc phải giữ (nhãn in hoa nhỏ, câu "Sketched by Merlin…", ✦, đường kẻ mảnh); chưa làm lớp chuyển động. Đã chạy: ảnh chụp 1440/390, không lỗi trang, không cuộn ngang. Chưa chạy: 360px, reduced motion, check-site.
- Nếu Elise chọn: tự host font (woff2 + OFL trong css/fonts.css), áp cho mọi trang khách, chạy đủ kiểm tra HOUSE-RULES B10.
- **Elise 19/12: "Dùng bản cũ đi em. Mẫu kiểu sau ko hợp chị."** Giữ thiết kế hiện tại (Fraunces/Figtree, bo tròn, giá berry). Không áp bản vintage; đừng đề xuất lại kiểu này.

### 23/12/2026 — buổi deploy 22/12 BỊ LỠ; đã chuẩn bị xong (chỉ đọc)
- Lời nhắc 09:00 ngày 22/12 có chạy, nhưng máy làm việc khởi động lại giữa chừng nên em không nhắn chị lúc 9:45 và buổi 10:00 không diễn ra. Chưa ghi gì lên Supabase. Cần hẹn lại với chị.
- Nhánh: cart-checkout e70bf9d đã nằm trong cart-stock 43c9b9b (không có commit mới). cart-stock: npm test 201/201, SQL 169/169, rollback 143/143, deno check OK, check-site OK.
- Supabase (23/12 ~18:00 UTC, chỉ đọc): mode test, web_pending 0, 0 giữ hàng còn hạn, 0 đơn thật (5 đơn thử), sync_source_at 2026-12-23 17:45 UTC.
- pool_hid dự kiến (12 lựa chọn đang tắt trên Etsy sẽ bị ẩn): americana-doll-bag-charm ×3 (giá sỉ), anne-shirley-set ×4, christening-gown-set "embroidery name · White", crochet-feelings-faces ×3 (1 ball…), linen-pocket-doll "E".
- Khóa Supabase (task #5): đã chạy code khóa mới: square-sync (15/12 20:56), shop-admin (16/12 03:53), shop-webhook (16/12 06:18). CÒN 5 hàm deploy lại: etsy-connect (canary, 302), etsy-sync, etsy-catalog, shop-catalog, shop-checkout. README server bước "Key migration".
- Món 'made' (câu 2): 20 món badge made-to-order (anne-shirley-set, dashwood-ferrars-set, bennet-darcy-set, ginger-tabby-cat, rosary-charm, george-washington-doll, custom-pet-grand, british-shorthair-cat, crochet-feelings-faces, tuxedo-cat, siamese-cat, crochet-animal-friends-set, saint-joan-of-arc-doll, bride-groom-crochet-couple, white-cat, custom-soccer-doll, angel-portrait-doll, christmas-elf, calico-crochet-cat, photo-ornament-wreath) + maine-coon-cat.
- Thứ tự buổi (cửa sổ hh:20–hh:40 UTC, tránh job Etsy :15/:45): (1) deploy 5 hàm khóa mới, kiểm 302/403/catalog; (2) chạy lại pre-check; (3) migration 20261217000100 + post-check; (4) cho chị xem pool_hid, bỏ ẩn món chị muốn; (5) chờ dòng "shop sync OK"; (6) deploy shop-admin; (7) đặt 'made' 21 món; (8) đếm thử 2–3 lựa chọn; (9) thử giữ hàng, thanh toán thử, hoàn tiền thử; (10) gộp cart-stock vào cart-checkout. Thang rollback R0–R3 như plan 1.7.

- Hẹn lại: thứ Sáu 25/12/2026 10:20–11:20 giờ Texas (16:20 UTC). Lịch Google đã dời; lời nhắc chuẩn bị 09:40 giờ Texas (trig_011BE7RkbErsDdN3RhzZZEs6). Hẹn 24/12 đã huỷ (chị bận).
- 27/12/2026: buổi 25/12 10:20 cũng KHÔNG diễn ra: lời nhắc 09:40 có chạy nhưng máy làm việc lại khởi động lại giữa chừng, em không nhắn được chị (chị cũng không nhắn). Pre-check 27/12 17:20 UTC (chỉ đọc): mode test, web_pending 0, 0 giữ hàng, 0 đơn thật, sync_source_at 2026-12-27 17:15 UTC, pool_hid dự kiến 13 lựa chọn. cart-checkout e70bf9d vẫn nằm trong cart-stock. Chưa ghi gì lên Supabase. Hạn chót theo plan: 30/12 (chưa lên kịp thì mở 02/01 với thanh toán đóng).
