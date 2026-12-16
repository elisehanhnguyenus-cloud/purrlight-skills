# Stock: two pools plan (16/12/2026)

Elise (16/12): "Chị nghĩ cách tốt nhất cho việc theo dõi tồn kho là có 1 hạn mức riêng cho Etsy khoảng 50 món. hội chợ và website sẽ được nhập chung."
Etsy keeps its own allotment; the website and fairs share one studio pool that she counts in /manage/. This replaces the "Đã trừ trên Etsy" routine in SELF-RUN-PLAN-2026-12-16.md.

Status: plan final (critic pass). Questions sent to Elise 16/12 evening.

## Elise's answers (16/12/2026, evening)
- Verbatim: "1. 50 món của Etsy ok / 2. ok / 3. bán trên web / 4. ok"
- Q1 yes: Etsy's ~50 pieces sit in their own box; Etsy orders ship only from it; counting excludes it.
- Q2 yes: the made-to-order pieces (and maine-coon-cat) use stock_mode 'made' (no count, max 10 per order). Set at the attended deploy.
- Q3 CHANGED: dragon-pattern (PDF download) SHOULD sell on the web. Until digital delivery is built, downloads stay unoffered (the code refuses them); digital delivery is a separate feature after the stock branch merges.
- Q4 yes: Etsy switching an option off or a listing selling out/inactive does not hide the web piece; she uses "Không bán"/"Ẩn" in /manage/.

## Tóm tắt gửi chị

Chị ơi, em làm kho theo đúng ý chị:
- Web và hội chợ dùng chung một "kho studio" do chị đếm. Etsy giữ phần riêng khoảng 50 món. Số trên Etsy không làm web hết hàng nữa.
- Mỗi đơn web, kho tự trừ. Món chưa đếm thì web chưa bán, khách vẫn thấy nút mua trên Etsy như bây giờ, nên an toàn.
- Khoảng 22–23/12 chị ngồi với em chừng 1 tiếng để cập nhật máy chủ. Nếu phần kho chưa xong, ngày 02/01 web vẫn lên nhưng khách mua qua nút Etsy.
- Sau khi chị bảo "chạy" (từ 26/12) đến 31/12: chị vào trang quản lý, bấm "Đếm kho", đếm món trên kệ, kể cả món đã bán trên web mà chưa gửi. Không đếm thùng Etsy. Mất khoảng 30–45 phút.
- Hoàn tiền: chị hoàn trên Stripe rồi bấm "Đã hoàn tiền". Đi hội chợ: trước khi đi và khi về, chị đếm lại các món mang theo.
Chị trả lời em 4 câu nhé:
1. 50 món Etsy chị để riêng một thùng, đơn Etsy chỉ lấy từ thùng đó? (em đề nghị: có)
2. 19 món "làm theo đơn" (custom pet, búp bê theo yêu cầu…) web nhận đơn mà không cần đếm, tối đa 10 món mỗi đơn? Mèo Maine Coon cũng vậy? (em đề nghị: có)
3. Bản tải về dragon-pattern chỉ bán trên Etsy, vì web chưa gửi file được? (em đề nghị: có)
4. Món tắt hay hết hàng trên Etsy, web vẫn bán theo số chị đếm; muốn ngưng thì chị bấm "Ẩn" hoặc "Không bán"? (em đề nghị: đồng ý)

## Questions for Elise

1. **Are Etsy's ~50 pieces kept in their own box or shelf, never sold at fairs or on the web, and are Etsy orders shipped only from that box?**
   - Recommended: yes. Physically separate them before counting.
   - Why it matters: the studio count must not include pieces that Etsy can also sell. If the 50 share the shelf, every count includes Etsy's pieces and both channels sell them. The plan's count instruction "không đếm thùng Etsy" assumed a separate box, and that was never asked.

2. **Can the web take orders for the 19 pieces with the "made to order" badge without counting, up to 10 per order?**
   - The 19 include custom-pet-grand, custom-soccer-doll, angel-portrait-doll, bride-groom-crochet-couple and rosary-charm.
   - Also asked: should maine-coon-cat count as made to order? Its page says it ships from Nha Trang (js/products.js:56).
   - Recommended: yes to both.
   - Why it matters:
     - It decides which pieces sell on 02/01 even if counting is not finished.
     - It cuts her count from about 120 options to about 45.
     - It makes rosary "Set of 2" moot. If rosary is counted instead, Set of 2 is hidden at launch.

3. **Should dragon-pattern (a PDF download) be sold on Etsy only?**
   - Context: it was switched to "Bán" on the web at 18:08 today, but the web cannot deliver a file and would charge US shipping.
   - Recommended: yes, Etsy only. Selling PDFs on the web is a later feature.
   - Why it matters: the server will refuse to offer downloads either way. This answer avoids a surprise and tells us whether download delivery belongs on the roadmap.

4. **When a piece or option is switched off or sold out on Etsy, should the web keep selling it from her studio count?**
   - To stop it on the web, she taps "Ẩn" or "Không bán" in /manage/.
   - Recommended: agree.
   - Why it matters: it sets the sync rule. Etsy's switch no longer hides anything on the web. For made-to-order pieces this means a piece she retires on Etsy keeps selling until she taps "Không bán". Tổng quan will list such pieces.

## Before-launch tasks

The calendar runs from 17/12 to the 22 or 23/12 deploy; total is in Claude days.

| # | Date | Task | Effort |
|---|---|---|---|
| 0 | 17/12, morning | Send Elise the 4 questions (Vietnamese summary). Her answers to Q2 and Q3 are needed by the deploy, not by the code. | 0 |
| 1 | 17/12 | Migration and rollback files (details below). | 1.3 days |
| 2 | 18/12 | Test harness, rewrites and the new pool test file (details below). | 1.25 days |
| 3 | 19/12 | shop-admin actions and admin tests. | 0.4 day |
| 4 | 19-20/12 | manage.js screens, with browser checks at 390 and 1280. | 1.0 day |
| 5 | 20/12 | cart.js text change. | 0.25 day |
| 6 | 21/12 | Docs. | 0.25 day |
| 7 | 21-22/12 | Independent review and fixes. | 0.5 day |
| 8 | 22 or 23/12 | Attended deploy with Elise. | 0.25 day |
| 9 | 26-31/12 | After "chạy": counting and the launch checks. | none |
| | | **Total** | **about 5.2** |

Task #5 (the key move) and the syncCards hand-off (cart.js:1170) are separate and not counted here.

**1. Migration and rollback (17/12)**
- Write server/supabase/migrations/20261217000100_shop_studio_pool.sql:
  - columns; shop.stock_ops; the wider ledger CHECK; the web_pending pre-check;
  - carry-over and pool_hid;
  - shop.available as an explicit CASE (download → null, 'made' → 999, null → null);
  - shop.unshipped(unit, as_of); cfg at 72 hours on greatest(sync_ran_at, sync_source_at);
  - new bodies for shop_catalog, shop_complete, shop_sync_from_etsy, shop_options_list, shop_admin_products, shop_admin_summary (with not_on_etsy) and shop_admin_orders;
  - the 3 new functions (count with seen/op/as_of; mode under the exclusive lock; refund with restock at the tap only);
  - the grants loop.
- Write server/supabase/rollback/20261217_shop_studio_pool_down.sql. It sets mode 'closed' first.

**2. Tests (18/12)**
- Harness:
  - run.sh: add the migration and a rollback mode;
  - db.mjs: fresh() seeds studio_qty = etsy_qty by default; setStock and stockRow move to the pool.
- Rewrites in shop, review, admin, orderemail, webprice and endpoints (lines listed in the plan).
- New pool.sql.test.mjs with the 15 groups. It must include:
  - uncounted shows as absent, not 'out';
  - stale and op;
  - concurrent counts;
  - count vs payment, sync and mode;
  - refund once;
  - rollback.
- Run everything locally with tests/sql/run.sh.

**3. shop-admin (19/12)**
- _shared/admin.ts: stock_count, stock_mode and order_refunded, all owner only.
- Bounds checks in TypeScript; STAFF_MAY.
- admin.test.mjs: SAMPLES, staff 403 and bounds.

**4. manage.js (19-20/12)**
- The Đếm kho screen: grouped per unit, op and as_of kept across retries, confirmation sheet, stale message.
- The options dialog text at :878 and the Etsy-off pill.
- The Món filter and pill; sold_out counts only counted options.
- "Đã hoàn tiền" sheet: whole order, default from shipped.
- Tổng quan: cards, the not-on-Etsy line, data-age colours.
- whyClosed: 3 days.
- Browser checks at 390 and 1280.

**5. cart.js (20/12)**
- Stop printing "Only N left" at :650 and :1138; update the comment at :822-823.
- Re-run logic, handlers and review tests.

**6. Docs (21/12)**
- CONTRACT.md: :4-5, :67-77 (removes P:<pid> at :69), :109, :165-186.
- server/README.md: the deploy step; remove step 9; known limits, 72 hours.

**7. Review and fixes (21-22/12)**
- An independent review of the migration, the RPCs, admin.ts and manage.js, then fixes.
- If it is not clean by 23/12, fall back to P0-min: server, tests and RPCs only (about 3 days); the screens move to 05/01.

**8. Attended deploy (22 or 23/12, after task #5)**
- Window: hh:20-hh:40 UTC.
- Read-only pre-checks.
- Apply the migration; post-checks.
- Show Elise the pool_hid list and un-hide what she wants.
- Wait for "shop sync OK".
- Deploy shop-admin.
- Set the 'made' pieces (Q2) and dragon-pattern (Q3).
- Count 2-3 options.
- Smoke tests: hold and release; a test payment leaves the count alone; a test refund.
- Keep the rollback ladder ready.

**9. After "chạy" (26-31/12)**
- Elise counts in /manage/. If "chạy" slips, she sends a list and Claude enters it by SQL with her present.
- 30/12 gate: if the server part is not live, launch on 02/01 with checkout closed.
- 02/01: mode open, then check the first real order (web_sale row, studio_qty −1).

## Critic corrections

Read-only critic pass. Nothing was edited, deployed or written. I re-opened every file:line the plan relies on in /tmp/claude-0/s/246072367654/scratchpad/stock-src (a098e76); paths below are relative to it. I also re-ran aggregate SQL at 19:42 UTC on 16/12. Live state: mode test; web_pending 0; 0 live holds; 0 real orders and 5 test orders; 0 non-paid orders; 0 shipped orders.

Live check of the options that are switched off on Etsy but not hidden:
- There are 12, and all 12 are present in Etsy's inventory: americana-doll-bag-charm 3 (not sold), anne-shirley-set 4, christening-gown-set 1, crochet-feelings-faces 3, linen-pocket-doll 1. So 9 are on pieces sold on the web.
- rosary-charm has 4 enabled options sharing L:4592186429.
- dragon-pattern has sell_by_hand=true and etsy_type 'download'. There is no download-delivery code anywhere; grep "download" finds only the etsy_type comment, 20261128_shop.sql:34.

**Confirmed as written**
- shop.available, 20261128_shop.sql:235-242.
- cfg's 3 hours, :224-226.
- shop_complete: idempotent at :623-627 and :677-680; shared lock and row locks at :693-697; v_have at :708; web_sale ref = session at :715.
- Sync: exclusive lock :915; partial_source :917-925; the stamp :930; v_want covers non-live listings (the src CTE has no live filter); step 3 upsert; step 6 :1083-1086; step 7 :1088-1098, which touches etsy_qty only.
- shop_reserve: coalesce to 0 at off_web.sql:183; offered at :171-172; per-caller cap 10 at :159.
- shop_catalog filter, off_web.sql:65.
- The cart builds option chips only from the catalog (cart.js:343-361), so an option that is not offered simply disappears from the page.
- allOut switches to "See it on Etsy" at cart.js:1140.
- Every stock read outside SQL is just manage.js:878 (grep of functions, js, manage and tools).

**What I changed, and why**

1. **Test harness (would break almost every SQL test).** fresh() (tests/sql/db.mjs:154-168) builds the world through the sync. After the migration every studio_qty is null, so every piece reads {sell:false} and every reserve answers 409. The plan's "expected to pass unchanged" list holds only if fresh() seeds `studio_qty = etsy_qty` after its sync. Make that the default, with an option to stay uncounted.
   - run.sh:21-22 hard-codes the later_migrations list. The new file must be added, plus a mode that applies the rollback file.
   - Missing from the rewrite list: orderemail.sql.test.mjs (:22, :219, :235, :241, :263, :279) and admin.sql.test.mjs:129. Both use etsy_qty or stockRow {etsy, pending}.

2. **Postgres GREATEST ignores NULL.** `greatest(null − holds, 0)` returns 0, not null.
   - A naive edit of shop.available (:239) or v_have (:708) would show uncounted options as 'out' ("Sold out for now") instead of hiding them, and would pay them short.
   - Require an explicit CASE, and test "uncounted → absent, not out".

3. **Two owners, or a stale screen.** An absolute "set" is last-writer-wins.
   - Add `stock.count_ver`. It is bumped only by counts, not by sales.
   - Each line sends the `seen` version it loaded. The version is checked after the row locks are taken. A mismatch refuses the batch and names the units.
   - Add an `op` uuid stored in a new shop.stock_ops table. A retried batch then returns its first result instead of failing as stale.

4. **The plan's accepted "shipped during the count window" overcount is fixable.**
   - `shop.unshipped(unit, as_of)` counts orders with `fulfillment <> 'shipped' OR fulfillment_at > as_of`. `as_of` is when the screen was opened, clamped to at most 6 hours ago.
   - Every remaining error then undersells.
   - Note that staff can mark an order shipped (admin.ts order_status is staff:true).

5. **Double count on a later refund restock.** The plan's "Trả về kho stays available later" adds the piece twice if Elise recounts between the refund and the later tap.
   - Before launch: restock is decided only at the refund tap, for the whole order. A partial refund means she recounts the piece.
   - Restocking later moves to P1a as "+ Nhập thêm · khách trả hàng".
   - Restock skips a unit whose studio_qty is null.

6. **Lock order.** Under the shared lock, stock_mode (product, then units) and stock_count (units, then mode check) can race or deadlock.
   - stock_mode takes the EXCLUSIVE 4159001. It is a rare owner action.
   - stock_count reads modes after its locks.
   - The refund takes the shared 4159001 first, then the order row, then the units in unit order.

7. **Shared units.** rosary-charm's 4 options share one L unit.
   - The count screen shows one box per unit, with the labels joined.
   - The RPC refuses duplicate units in one batch.

8. **Downloads.** The plan's deploy step "set dragon-pattern to Không bán" silently overrides an owner's choice made at 18:08 today.
   - Instead, shop.available returns null for any piece whose etsy_type is not 'physical'. stock_count and stock_mode('made') refuse download pieces.
   - So a PDF can never be sold with shipping and no file, whatever is switched.
   - Ask Elise (Q3).

9. **Etsy timing.**
   - The rule "do NOT lower Etsy before 22-23/12" is unnecessary. Before the deploy the shop is test-only. A partial_source refusal only stalls test mode, and the migration removes that refusal.
   - What does matter: the migration hides whatever is switched off on Etsy at deploy time. So the attended deploy must show Elise that list (12 today) and un-hide what she wants.

10. **The rollback file itself sets mode 'closed'.** After rollback the old code would sell Etsy's ~50 allotment numbers on the web, so closing must not depend on remembering step R0.

11. **Over-building trimmed (about −0.4 day, reinvested in 1, 3 and 4).**
    - The Đếm / Làm theo đơn switch UI moves to P1a. Modes are set through the RPC at the attended deploy, with her present.
    - The Etsy-mirror text ("Etsy 5") and the "dùng chung số với" pill come out of the pre-launch dialog. The etsy_unit and etsy_on columns stay.

12. **Added: a small Tổng quan signal**, "N món web đang bán nhưng không còn đăng trên Etsy" (summary `not_on_etsy`). Made-to-order pieces have no count to stop them, so before P1a's Etsy view this is the only signal that one Elise retired on Etsy still sells.

13. **Kept greatest(sync_ran_at, sync_source_at), now justified.**
    - etsy-catalog calls the sync only after a successful read and save (index.ts:206-228).
    - If every Etsy listing is sold out or inactive, it saves 0 rows but still syncs. sync_source_at (max fetched_at) then freezes, so it alone would close the web shop after 72 hours for no reason.

14. **Ledger.** The sync keeps writing etsy_sync rows for mirror changes into the same stock_ledger.
    - P1a history and drift must filter by reason.
    - Update the comment at :152.

15. **Line references.**
    - manage.js: the "còn N" text is :878, not :874.
    - cart.js: "Only N left" is printed at :650 and :1138 (:1137 hides the box).
    - shop_complete locks are at :693-697.
    - The stale P:<pid> is at CONTRACT.md:69.

16. **Questions cut to 4.**
    - New: does the Etsy ~50 sit in a physically separate box? The plan's count text "Không đếm thùng Etsy" assumed it. If the 50 share the shelf, every count includes Etsy's pieces and both channels sell them.
    - Kept: made-to-order list, dragon-pattern, Etsy-off rule.
    - Dropped:
      - stale close: an engineering default, 72 hours;
      - Set of 2: rosary-charm has the made-to-order badge (js/products.js:138), so it is moot if made to order; if counted, hide "Set of 2" at launch;
      - who enters: owner only, consistent with her earlier approval;
      - fairs: P1a.

17. **Accepted, cosmetic.**
    - Between the deploy and "chạy", the old live manage.js loses its "tắt trên Etsy" tag (enabled is now true for every option still in Etsy's inventory) and still words whyClosed as 3 hours.
    - The public catalog still sends `left` 1-3 even though the cart stops printing it.

## Final plan

TWO-POOL STOCK: CORRECTED PLAN (critic pass, 16/12/2026)

Code root: /tmp/claude-0/s/246072367654/scratchpad/stock-src (a098e76); paths below are relative to it. Read-only so far.

## Model

1. **Studio pool.**
   - `shop.stock.studio_qty`, kept on each existing stock unit, is the shared web + fair count. It is the only number the web sells from.
   - Null means "not counted": not offered, and the piece keeps its Etsy button.
   - Etsy keeps its own ~50 allotment. `etsy_qty` becomes a read-only mirror.
2. **Units are fixed at first sight.**
   - The sync no longer moves an option's unit.
   - 119 of the 123 offered units are single-option, so in practice the pool is per option.
   - Shared units are shown as one box.
3. **Làm theo đơn (stock_mode 'made').**
   - A made piece is always 'in' and is never short.
   - The existing caps apply: 10 per line and 10 per buyer (off_web.sql:124 and :159).
   - It has no count.
4. **Etsy no longer gates the web.**
   - No stock, no hiding when sold out, inactive or gone, no hiding by Etsy's option switch, no partial_source refusal.
   - Catalog, options, labels and prices still come from Etsy every 30 minutes.
   - An option deleted from Etsy's inventory is still switched off (sync step 6).
5. **Downloads are never offered.** `shop.available` is null for any piece whose etsy_type ≠ 'physical'.

## Safety properties

- **No oversell.**
  - The sale lowers studio_qty inside shop_complete under the existing shared 4159001 lock and unit-ordered row locks (20261128_shop.sql:693-697).
  - Holds subtract in available().
  - "First payment wins" plus `short` is unchanged (:594-597, :718-723).
- **No double count.**
  - A count subtracts the paid, non-test web_sale rows of orders not shipped as of the screen-open time.
  - Restock happens only once, at the refund tap, under the order-row lock and only while restocked_at is null.
  - Webhook duplicates are already caught by event id and session id (:623-627, :677-680).
- **Concurrency.**
  - Counts use per-unit `count_ver` plus an `op` id.
  - Mode switches take the exclusive 4159001.
  - The sync keeps the exclusive 4159001, so a count and a sync never interleave.
- **What buyers see.**
  - Uncounted: the Etsy button, as today.
  - Counted 0: "Sold out for now" and "See it on Etsy".
  - Made to order: 'in'.
  - Not yet counted at launch: only made-to-order pieces sell. That is safe.
- **Hard rule.** Never open on Etsy numbers. If the server part is not live by 30/12, open on 02/01 with checkout closed (Etsy buttons only).

====================================================
## 1. BEFORE LAUNCH (freeze 23/12, attended deploy 22 or 23/12 after the key move, task #5)
====================================================

### 1.1 Migration server/supabase/migrations/20261217000100_shop_studio_pool.sql

One transaction. The first statement is `alter table shop.stock add column studio_qty …`, so a second application stops at "already exists".

**Pre-check**
- Raise if `sum(web_pending) > 0`.

**Schema**
- **shop.stock**
  - `studio_qty int null check (0..100000)`
  - `studio_at timestamptz`
  - `count_ver int not null default 0`
- **shop.products**
  - `stock_mode text not null default 'count' check (in ('count','made'))`
- **shop.variants**
  - `etsy_unit text`
  - `etsy_on boolean`
- **shop.orders**
  - `refunded_at timestamptz`
  - `restocked_at timestamptz` ('refunded' is already allowed, :132)
- **shop.stock_ops** (new table)
  - Columns: `op uuid primary key`, `at timestamptz default now()`, `result jsonb not null`.
  - Revoke from public, anon and authenticated.
- **stock_ledger_reason_check**
  - Drop it and re-add it with: web_sale, etsy_sync, manual, etsy_push, count, refund, fair, to_etsy, from_etsy, restock, damaged, adjust.

**Carry-over**
- Set `etsy_unit = unit` and `etsy_on = enabled`.
- In a DO block guarded by `to_regclass('vietdelight.listing_details')`:
  - set `hidden = true` on every option with `enabled = false and not hidden` whose listing is live;
  - record their sigs in settings `pool_hid`. Today that is 12 options, 9 of them on pieces sold on the web.

**Helpers**
- **shop.available(unit)**, written as an explicit CASE (GREATEST ignores NULL):
  - the piece's etsy_type ≠ 'physical' → null;
  - stock_mode 'made' → 999;
  - studio_qty is null → null;
  - otherwise `greatest(studio_qty − live holds, 0)`.
- **shop.unshipped(unit, as_of timestamptz default now())**
  - The sum of −delta of `web_sale` rows whose ref is the stripe_session_id of an order that is status 'paid' and not test, and either `fulfillment <> 'shipped'` or `fulfillment_at > as_of`.
- **shop.cfg()**
  - 'closed' when `greatest(sync_ran_at, sync_source_at)` is more than **72 hours** old. Replaces :224-226.

**Bodies replaced**
- **shop_catalog** (off_web.sql:39-75)
  - Offered additionally requires `shop.available(v.unit) is not null`.
  - Wire format unchanged.
- **shop_reserve**: unchanged. Null becomes 0 through coalesce, giving a 409 with left 0 (off_web.sql:183).
- **shop_complete** (:707-716)
  - Test payments still skip stock.
  - 'made': take the full qty, no write, no ledger.
  - studio_qty null: take 0, so the line is short.
  - Otherwise `take = least(studio_qty, qty)`, `studio_qty −= take`, and a web_sale row (ref = session).
- **shop_sync_from_etsy** (:880-1138)
  - Delete the refusal at :917-925. Keep `p_force` as an ignored parameter and report refreshed/on_sale.
  - Stamp settings `sync_ran_at = now()` next to :930.
  - In v_want, `'enabled', true` plus `'etsy_on', on_etsy and live`.
  - The variants upsert (:1063) no longer sets `unit`. It sets `etsy_unit = excluded.unit` and `etsy_on`. A new option inserts with `unit = etsy_unit = w.unit`.
  - Steps 3, 6 and 7 are unchanged; 3 and 7 touch etsy_qty only.
  - Update the comments at :152 and :860-879.
- **shop_options_list** (web_price.sql:283-293) adds:
  - studio_qty, studio_at, count_ver;
  - held (live holds), unshipped, available;
  - etsy_on, etsy_qty via etsy_unit;
  - listing_live, stock_mode, etsy_type.
- **shop_admin_products** (off_web.sql:308-321)
  - `sold_out` counts only counted options with available 0.
  - Adds `uncounted` and `stock_mode`.
- **shop_admin_summary** (admin.sql:75-88) adds:
  - etsy_run_at;
  - stock_uncounted and stock_out (offered-eligible options);
  - not_on_etsy: pieces sold on the web whose listing is not live.
- **shop_admin_orders** (order_email.sql:111) adds refunded_at, restocked_at and restocked (the sum of 'refund' rows).
- **Unchanged:** shop_reserve, shop_release, shop_release_ref, shop_release_prev, shop_prev_hold, shop_sync_products, shop_pending_written (dormant).

**New functions** (public, security definer, service_role only; covered by the grants loop)

1. **shop_admin_stock_count(p_op uuid, p_as_of timestamptz, p_lines jsonb)**
   - **Validate:**
     - 1..300 lines of {unit (regex :47), counted int 0..100000, seen int ≥0};
     - no duplicate unit.
   - **Before any lock:** if the op exists in stock_ops, return its stored result with duplicate:true.
   - **Clamp:** `as_of = least(greatest(coalesce(p_as_of, now()), now() − 6 h), now())`.
   - **Locks:** shared 4159001, then the stock rows in unit order. Then check the op again.
   - **Refuse the whole batch, writing nothing,** if a unit:
     - is unknown;
     - has no option;
     - belongs to a 'made' or non-physical piece;
     - or has `count_ver ≠ seen`. The answer is {ok:false, error:'stale', units:[{unit, studio_at}]}.
   - **Per line:**
     - `new = greatest(counted − shop.unshipped(unit, as_of), 0)`;
     - set studio_qty = new, studio_at = now(), count_ver + 1;
     - write a 'count' ledger row with `new − coalesce(old, 0)` (ref = op), unless old is not null and the delta is 0.
   - **Finish:** insert the stock_ops row with the result [{unit, was, now, unshipped}].
2. **shop_admin_stock_mode(p_id, p_mode)**
   - Takes the EXCLUSIVE 4159001.
   - Refuses 'made' for a non-physical piece.
   - Switching to 'count' sets studio_qty = null and count_ver + 1 on its units, so the piece must be counted again.
   - Switching to 'made' leaves the number, ignored.
3. **shop_admin_order_refunded(p_id bigint, p_restock boolean)**
   - Takes the shared 4159001, then locks the order row.
   - An unknown or canceled order returns not_found. An order already 'refunded' returns {ok, already:true} and does no restock.
   - If 'paid': set status 'refunded' and refunded_at = now().
   - Then, if p_restock is true and the order is not a test, lock this order's web_sale units in unit order. For each unit with studio_qty not null, add back exactly −sum(delta), write a 'refund' row (ref = session) and bump nothing else.
   - Skip units that are null or 'made', and report them.
   - Stamp restocked_at.
   - A second tap, or a second phone, changes nothing.

**Rollback file server/supabase/rollback/20261217_shop_studio_pool_down.sql**
- First sets settings mode 'closed'.
- Restores the previous bodies (from 20261128, 20261212, 20261213, 20261215, 20261216).
- Drops the 3 new functions.
- Un-hides the `pool_hid` sigs.
- Leaves the columns, stock_ops and the wider CHECK in place.
- It is tested through run.sh.

### 1.2 shop-admin (_shared/admin.ts ACTIONS :200-290; STAFF_MAY :293-295)

All three actions are owner only. Staff get 403 before any RPC. Input is checked in TypeScript, then again in SQL.

| Action | Input | RPC |
|---|---|---|
| `stock_count` | op is a uuid; as_of is ISO and ≤ now; lines 1..300 of {unit, counted, seen} | shop_admin_stock_count |
| `stock_mode` | id matching `^[a-z0-9-]{1,64}$`; mode 'count' or 'made' | shop_admin_stock_mode |
| `order_refunded` | integer id ≥1; restock a boolean | shop_admin_order_refunded |

- The UI for `stock_mode` is P1a; until then Claude calls the RPC with her present.
- Each action logs `by` and the outcome, as the existing actions do.
- No other function changes.

### 1.3 manage/manage.js (Vietnamese; staff unchanged)

**"Đếm kho" screen** (owner; reached from Món and Tổng quan)
- Lists pieces sold on the web in mode 'count' and physical, grouped by piece, with one number box per unit (shared labels joined).
- Each box shows a hint: "Kho: N (đếm dd/mm)" or "chưa có số", plus "chờ gửi M".
- Blank means skip.
- The text reads: "Đếm mọi món trên kệ studio, kể cả món đã bán trên web đã gói chờ gửi. Không đếm thùng Etsy."
- The op uuid and as_of are made when the screen opens and are kept across retries.
- Sticky footer "Lưu N số". A confirmation sheet lists each change, including "trừ 2 món của đơn web chưa gửi", then one call.
- When the server answers stale: "Số của … vừa được cập nhật lúc hh:mm — em tải lại, chị xem rồi lưu lại."

**Options dialog** (:864-878)
- The :878 text becomes "Kho: N · đang giữ H · chờ gửi U", or "chưa có số — web chưa bán", or "làm theo đơn".
- An info pill "tắt trên Etsy" comes from etsy_on.

**Món list**
- A filter "Chưa có số kho" (PSTATS :777).
- A pill "N chưa có số".
- "N hết hàng" (:852) counts counted options only.

**Đơn hàng: "Đã hoàn tiền"** (owner)
- The sheet carries a tick box "Đã hoàn toàn bộ trên Stripe".
- It asks "Món về lại kệ không?":
  - the default comes from fulfillment: shipped means Không;
  - the help text: "chỉ chọn Có nếu món đang trên kệ và chị chưa đếm lại".
- A test order gets no question.
- Result pill: "Đã hoàn tiền · đã trả N món về kho".
- For a partial refund, the text says: do not tap, recount the piece.

**Tổng quan**
- Cards: "N lựa chọn chưa có số kho" and "N lựa chọn hết hàng".
- A line: "N món web đang bán nhưng không còn đăng trên Etsy".
- The data-age line (:632) turns amber at 60 minutes and red at 3 hours, with the note "Web vẫn bán theo kho studio; giá và lựa chọn mới trên Etsy chưa sang web".
- Short orders move up here.

**whyClosed** (:452): "Không đọc được Etsy đã quá 3 ngày".

### 1.4 js/cart.js
- Stop printing T.onlyLeft at :650 and :1138; :1137 keeps the box hidden.
- Update the comment at :822-823.
- The wire is unchanged. Re-run logic, handlers and review tests.
- Separate hand-off that must also ship at launch: the syncCards fix at cart.js:1170 (SELF-RUN-PLAN hand-off 1).

### 1.5 Tests (server/tests)

**Harness**
- run.sh:21-22: add the migration, plus a rollback mode.
- `fresh()` (db.mjs:154): after its sync, seed `studio_qty = etsy_qty` and `count_ver = 0` by default (`pool:'mirror'`); `pool:'none'` leaves everything uncounted.
- `setStock(unit, n)` sets studio_qty and mirrors etsy_qty. `stockRow` returns {studio, etsy, pending}.

**Expected unchanged once seeded**
- shop.sql.test.mjs: :58, :76, :88, :224, :234, :250, :269-337, :770, :936.
- endpoints.sql.test.mjs: :116, :131, :147.
- offweb.sql.test.mjs.

**Rewrite**
- shop.sql.test.mjs:
  - :160: hidden or not sold gives left 0; switched off on Etsy but counted is offered.
  - :363 and :387: a sale lowers studio_qty, writes web_sale, and web_pending stays 0.
  - :477: short against the studio count.
  - :592: the storm's books on studio plus ledger.
  - :636: the CHECKs.
  - :654: etsy_unit and etsy_on; enabled is true.
  - :725: the sync never touches studio_qty, unit or hidden.
  - :797: a missing listing keeps selling, etsy_on false, mirror 0.
  - :820: no refusal; sync_ran_at is stamped.
  - :908: an L↔S switch moves only etsy_unit.
  - :877: keep.
- review.sql.test.mjs:
  - :151 and :520: no unit switch any more.
  - :207: a gone listing keeps its count, and a hold on it pays in full.
  - :259 and :274: on studio_qty.
  - :505: 72 hours.
- admin.sql.test.mjs: :104 (72 hours), :113 (sold_out, uncounted), :129 (studio 0).
- orderemail.sql.test.mjs: :22, :219, :235, :241, :263, :279.
- webprice.sql.test.mjs:80-82 and endpoints.sql.test.mjs:99: an Etsy-off option stays; hidden or uncounted gives 409 with left 0.

**New tests/sql/pool.sql.test.mjs**
1. Fresh migration: everything is null, sell:false, and reserve answers 409 with 0. Uncounted is absent, not 'out'.
2. First count: the ledger row carries the full number.
3. unshipped():
   - it subtracts a paid, unshipped order;
   - it ignores shipped, refunded and test orders;
   - an order shipped after as_of is still subtracted;
   - it floors at 0.
4. Validation:
   - out-of-range number, unknown unit, unit with no option, 'made' piece, download piece, duplicate unit: the whole batch is refused with nothing written;
   - stale `seen` is refused and lists the units;
   - the same op twice returns the first result.
5. Two concurrent counts on the same unit with the same `seen`: one wins, one is stale, no deadlock.
6. Count vs payment: two connections, both orders of arrival; final number right.
7. Count vs sync: serialized; the sync never changes studio_qty.
8. Count vs mode switch: no deadlock.
9. Sale and short:
   - a sale lowers the count;
   - at 0 the option is 'out';
   - uncounted at payment makes the order short;
   - a late payment takes without counting other holds (unchanged).
10. Made to order:
    - reads 'in';
    - reserve accepts up to 10;
    - payment writes nothing and is never short;
    - switching to count nulls the number and the option disappears;
    - a download refuses 'made'.
11. Refund:
    - restock adds back exactly what was taken, including for a short order;
    - two sessions restock once;
    - 'already' on a second call does no restock;
    - a test order and restock=false change no stock;
    - a null unit is skipped;
    - unknown or canceled returns not_found.
12. Sync:
    - an option removed from the inventory is switched off and absent;
    - a new option starts hidden.
13. cfg: open at 71 hours, closed at 73 hours, on greatest(sync_ran_at, sync_source_at). sync_ran_at keeps it open when Etsy returns 0 listings.
14. Migration:
    - it hides exactly the live Etsy-off options and records them in pool_hid;
    - it refuses when web_pending > 0;
    - re-applying it stops at "already exists".
15. Rollback:
    - the old tests pass;
    - pool_hid is un-hidden;
    - mode is 'closed'.

**admin.test.mjs**
- STAFF_MAY and SAMPLES for the 3 actions.
- Staff get 403 on each.
- Input bounds.

**Browser check at 390 and 1280:** Đếm kho (including the stale path), the options dialog, the refund sheet, Tổng quan, and the cart without "Only N left".

### 1.6 Docs
- **CONTRACT.md**
  - :4-5: stock is no longer pulled from Etsy.
  - :67-77: two pools, null means not offered, units fixed at first sight, downloads never offered. This removes P:<pid> at :69.
  - :99 note, :109, :165-186.
- **server/README.md**
  - The deploy step.
  - Remove step 9 (shop_pending_written).
  - Known limits (:295-305): "a retyped or re-listed option is new, hidden and uncounted", "an option deleted from Etsy's inventory leaves the web", and 72 hours.

### 1.7 Attended deploy (22 or 23/12, after the key move)

Timing: hh:20-hh:40 UTC, never 23:00-23:40.

1. **Read-only pre-checks**
   - mode 'test';
   - sum(web_pending) = 0;
   - 0 live holds;
   - 0 real orders;
   - the last sync line OK, or REFUSED partial_source (both are fine; the migration removes the refusal);
   - SHOP_TEST_ORIGINS includes the preview: unknown today.
2. **Apply the migration.** Post-checks:
   - 0 null etsy_unit;
   - 0 counted units;
   - catalog all {sell:false}.

   Then show Elise the `pool_hid` list (piece · option) and un-hide whatever she wants. Wait for the next cron run: it must say "shop sync OK".
3. **Deploy shop-admin:** `supabase functions deploy shop-admin --no-verify-jwt --project-ref ftjmdqjbxqpcrlgxwkqs`.
4. **With her present**
   - Set 'made' on the pieces she confirmed (Q2) through shop_admin_stock_mode.
   - Set dragon-pattern per Q3.
   - Count 2-3 options through the RPC.
   - A test checkout holds stock and releases it.
   - A test payment does not change the count (:707).
   - "Đã hoàn tiền" on a test order sets refunded with 0 restocked.
5. **Rollback ladder**
   - R0: mode ĐÓNG.
   - R1: the rollback file, which closes the shop itself.
   - R2: redeploy shop-admin from a098e76.
   - R3: revert the manage.js and cart.js commits. They are independent.
6. **02/01: mode open.** Check the first real count-mode order: one web_sale row and studio_qty −1.

The new manage.js and cart.js reach the live site only at "chạy" (from 26/12). Until then counts go through Claude by SQL, with her present.

**P0-min fallback (about 3 days)** if the review is not clean by 23/12:
- migration, SQL tests, the 3 RPCs and actions, review and deploy;
- Elise sends counts and refunds as messages;
- the /manage/ screens move to 05/01.

====================================================
## 2. AFTER LAUNCH
====================================================

**P1a (05/01-16/01, about 6 days)**
- **stock_adjust** (owner, ±). Reasons: fair_sale, to_etsy, from_etsy, restock, damaged, adjust, plus "khách trả hàng" (the later restock). Uses op ids and never goes below 0. *0.75 day.*
- **Đếm / Làm theo đơn switch in the dialog.** *0.25 day.*
- **Fair trips "Mang đi / Mang về":** shop.fairs and shop.fair_lines; an alert when "Mang về" is 2 days overdue. *1.5 days.*
- **Etsy view:** mirror numbers against ~50, "không thấy trên Etsy từ dd/mm", "tắt trên Etsy nhưng web vẫn bán". *1 day.*
- **New-option review:** "đếm mới / dùng chung số". Re-points variants.unit under the exclusive lock. *0.75 day.*
- **History and drift per option**, filtering etsy_sync rows; staff read-only stock. *0.5 day.*
- **showLeft flag** after 2-4 weeks of trusted counts. *0.5 day.*
- **Review and deploy.** *0.5 day.*

**P1b / P2 (each optional)**
- Etsy top-up detection.
- A daily dry-run Square reminder.
- A Stripe `charge.refunded` prompt.
- Hide the Etsy link when the listing is not live.
- Cleanup after 30 stable days: web_pending, written_at, the 5-minute guard, shop_pending_written, the unit-change hold, etsy_push.
- Email digest.
- A live sold_out/inactive fetch test, with Elise.

**Not recommended**
- A Square item mapping: 68 of 70 booth lines are "Custom amount", and cash and Zelle never reach Square.
- Writing back to Etsy.
- Staff "Bán nhanh", unless staff work the booth.

====================================================
## 3. ELISE'S ROUTINE
====================================================

**Before launch**
- Answer Q1-Q4.
- Physically separate the Etsy box (if Q1 is yes) before counting.
- Change Etsy quantities whenever she likes.
- Sit in for about 60 minutes on 22 or 23/12.
- After "chạy", and by 31/12: Đếm kho for the Đếm pieces, about 45 options, 30-45 minutes.
- Turn on Stripe payment notifications.

**After launch**
- **Web order:** nothing for stock; mark "Đã gửi".
- **Etsy order:** ship only from the Etsy box.
- **Refund:** refund in Stripe, then tap "Đã hoàn tiền".
- **New pieces, or moving pieces to Etsy:** recount those.
- **Fair, before 05/01:** recount the pieces she takes, before leaving and after returning.
- **Monthly:** a full recount.

## 4. Unknowns (not guessed)
- Whether the Etsy ~50 is a separate physical box (Q1).
- How Etsy reports a 0-quantity option inside an active listing.
- The January fair dates.
- Which owner switched on 5 pieces at 18:08 today.
- Whether the preview origin is in SHOP_TEST_ORIGINS.
- The effect of Etsy vacation mode on state=active.

## Research: code impact map

STUDIO-POOL IMPACT MAP: read-only. I edited, deployed and wrote nothing.

**Scope of what I checked**
- Code snapshot: /tmp/claude-0/s/246072367654/scratchpad/stock-src (a098e76). Every path below is relative to it.
- Live checks: aggregate SQL on ftjmdqjbxqpcrlgxwkqs at 2026-12-16 19:13–19:20 UTC, plus one Square catalog read (items only). No customer data was read.

**Numbers in the brief that are now stale**
- At 18:08–18:09 UTC today, 5 pieces were switched on by hand (`sell_by_hand=true`): custom-soccer-doll, custom-pet-grand, dragon-pattern, bride-groom-crochet-couple, angel-portrait-doll.
- The live catalog now sells **30 pieces with 124 offered options**, not 25 with 108.
- dragon-pattern is an Etsy *download*: etsy_type=download, Etsy quantity 991.

## 1. Every place the stock numbers are computed or read

### SQL: tables
- `shop.stock` (20261128_shop.sql:46-52)
  - Columns: `unit` PK, whose CHECK regex allows only `L:`/`S:` shapes (:47); `etsy_qty` (:48); `web_pending` (:49); `written_at` (:50).
- `shop.variants`
  - `unit` FK to `stock` (:63).
  - `enabled` means "switched on on Etsy at the last sync" (:64). This is the gate for "offered on the web".
- `shop.reservations`
  - `unit` moves with its option (:104).
  - Index `reservations_unit_live` (:115).
- `shop.order_items.unit` (:146).
- `shop.stock_ledger`
  - FK to `stock(unit)` (:156).
  - Reason CHECK allows only `web_sale|etsy_sync|manual|etsy_push` (:158).
- `shop.settings` key `sync_source_at`, written by the sync (:930).

### SQL: helpers
- `shop.cfg()` (:212-231). Mode becomes 'closed' when `sync_source_at` is more than 3 hours old (:224-226).
- `shop.available(unit)` = `greatest(etsy_qty − web_pending − live holds, 0)` (:235-242). It is the single stock formula behind everything below.
- `shop.sells(…, off_web)` (20261215000100_shop_off_web.sql:29-35). It does not depend on stock.

### SQL: functions in force (latest definitions)
- **`shop_catalog`** (off_web.sql:39-75)
  - Option state: avail ≤0 gives 'out', ≤3 gives 'low'+`left`, anything else gives 'in' (:59-61). It uses `shop.available` (:64).
  - An option is offered only when `v.enabled and not v.hidden and v.k is not null and web price ≥50` (:65).
  - A piece with no offered option, or not sold, reads `{sell:false}` (:49-50).
  - Older copies: 20261128_shop.sql:320-356 and 20261212000100_shop_web_price.sql:32-68.
- **`shop_reserve`** (off_web.sql:77-222)
  - Locks `shop.stock` rows in unit order (:164-166).
  - `offered` = enabled ∧ ¬hidden ∧ price ≥50 ∧ sells (:171-172). A line that is not offered gives `left` 0 (:179-181).
  - `v_rem` = `shop.available` (:183). Short: `left = least(v_rem,3)` (:185).
  - The hold is inserted with `v.unit` (:205-209).
- **`shop_complete`** (20261128_shop.sql:599-729)
  - `v_have = etsy_qty − web_pending` (:708).
  - `web_pending += take` and a `web_sale` ledger row (:714-715).
  - Short orders (:718-723). Test payments skip stock (:707). Late payment documented (:594-597).
- **Holds only, no stock formula:**
  - `shop_release` (:732-754)
  - `shop_release_ref` (:533-543)
  - `shop_release_prev` (:571-586)
  - `shop_prev_hold` (:550-568)
- **`shop_sync_from_etsy`** (:880-1138)
  - Partial-source refusal (:917-925). It returns before the `sync_source_at` stamp at :930.
  - `live` = state 'active' and fetched within 15 minutes of the newest row (:936).
  - Unit key: L/S (:977-978).
  - `enabled = on_etsy ∧ live` (:985).
  - `etsy_qty`: 0 if not live, the listing quantity for `L`, the option quantity for `S` (:987).
  - Unit-change hold, which forces `etsy_qty` to 0 when old units carry `web_pending` (:992-1016).
  - Quantity upsert with the `written_at`/5-minute guard, plus ledger (:1018-1043).
  - pid reassignment (:1045-1048). Option upsert, new options hidden (:1050-1069).
  - Holds follow their unit (:1077-1081). Options missing from the run are switched off (:1083-1086).
  - Unused units zeroed (:1088-1098).
  - Reports: `pieces_not_in_latest_run` (:1115-1117), `pending_on_unused_unit` (:1122-1124), `unit_change_pending` (:1136).
- **`shop_pending_written`** (:1213-1236). It lowers `web_pending` and `etsy_qty` together and stamps `written_at`. Only tests call it; it is obsolete under a studio pool.
- **`shop_options_list`** (shop_web_price.sql:283-293): returns `unit`, `enabled` and `available`.
- **`shop_admin_products`** (off_web.sql:308-321): `sold_out` = enabled, not hidden, available = 0 (:318).
- **`shop_admin_summary`** (20261213000100_shop_admin.sql:75-88): `cfg` and `etsy_data_at` = `sync_source_at` (:80-82).
- **`shop_admin_orders`** (20261216000100_shop_order_email.sql:111; earlier copy admin.sql:22-41): passes `short` through.
- **`shop_sync_products`** (off_web.sql:224-293): when a piece points to another listing, its old options are disabled (:254-258). Their units, and any pool keyed on them, would be orphaned.
- **Source table:** `vietdelight_listing_details_put` (20261128033222_etsy_listing_details_extra.sql:6-33).
  - Upsert only. `fetched_at=now()` is set only for listings in the payload (:28, :33).
  - Rows are never deleted, so a listing that drops out keeps its old row and old `state` value.

### Edge Functions
- **`etsy-catalog/index.ts`**
  - `state=active` only, with `includes=Images,Inventory` (:188).
  - Per option it keeps `quantity` and `enabled` (:114-115). It keeps the listing's `quantity` (:124) and `quantity_on_property` (:134).
  - `state` defaults to 'active' (:122). It calls the shop sync (:220-228).
- **`etsy-catalog/shop-sync.ts`**: the log line names `qty_changed`, `unit_change_pending` and `pending_on_unused_unit` (:38-40). The OK/not-OK rule is at :49.
- **`etsy-sync/index.ts`** (nightly snapshots): also `state=active` only (:250).
- **`_shared/catalog.ts`**
  - Wire types `state` in/low/out and `left` (:6-9).
  - `safeOption`: `left` passes only for 1-3 (:39-52). A piece with no options reads `sell:false` (:74).
- **`_shared/handlers.ts`**
  - `MAX_LEFT_SHOWN=3` (:47-48).
  - 409 stock: `left` clamped (:206-209). Catalog cached 60 s (:76).
  - Webhook calls `shop_complete` (:345-351) and `shop_release` (:320-324).
- **`_shared/stripe.ts:8`**: `RESERVE_MINUTES=35`.
- **`_shared/admin.ts`**
  - `products` (staff allowed) (:231-234).
  - `options` (owner only; the list with `available`) (:235-244).
  - `summary` (:215-222).
  - No stock-write action exists. `STAFF_MAY` is at :293-295 and is mirrored in tests/admin.test.mjs.

### Front end
- **js/cart.js**
  - `avail()`: cap/left from state and left, `MAX_QTY` 10 (:291-305).
  - `readOpts`: state and left validation (:343-345).
  - `sell!==true` → the piece keeps its Etsy button (:358-360).
  - `settle()`: lowers quantities to the cap (:379-391).
  - Cart line "sold out" and "Only N left" (:634-650).
  - 409 handling: `left` 0, 1-2, or 3 meaning "3 or more" (:819-849). The comment at :822-823 explains it by Etsy's shared count.
  - `checkout()` caps (:869-876).
  - Piece page: option chips, `allOut` and "Only N left" (:1107-1158).
  - Copy strings (:48-51, :72, :77).
  - The cart does **not** need a wire change: the server can keep sending in/low/out and `left` ≤3 computed from a pool.
- **manage/manage.js**
  - `whyClosed`: "số liệu Etsy đã quá 3 giờ" (:452).
  - "Số liệu Etsy cập nhật lần cuối" (:632).
  - "thiếu hàng … kiểm tra ngay" from `short` (:654).
  - "Có lựa chọn hết hàng" filter and pill, from `sold_out` (:777, :804, :852).
  - Options dialog "còn N" (`available`) and "tắt trên Etsy" (:864-878).
  - There is no count-entry UI.
- **js/event-desk.js**
  - Orders live in localStorage or an optional remote store only (:8-10). It does not touch stock.
  - Lines carry `pid` (the products.js id) but **no option**: options are free text or a typed price (:768, :872, :1009).
  - So booth sales cannot lower a per-option pool without changes.
- **Square**
  - The catalog has 2 items, both food (Saigon broken rice, spring rolls). None are crochet pieces.
  - In the ledger, 68 of the 70 Square lines are "Custom amount".
  - Square cannot drive the pool; fair sales must be entered by hand.

### Tests that pin the current behaviour (server/tests)
- **Helpers:** `stockRow` and `setStock` write `etsy_qty`/`web_pending` directly (sql/db.mjs:183-184). Most stock tests are built on them.
- **sql/shop.sql.test.mjs**
  - Catalog states and holds: :58, :76, :88.
  - Reserve and stock: :160, :224, :234, :250.
  - Concurrency on stock rows: :269-337.
  - `web_pending` on sale: :363, :387.
  - Late and short: :477.
  - Storm: :592.
  - Non-negative numbers: :636.
  - Sync units and quantities (exact `L:`/`S:` and `etsy_qty`): :654.
  - Sync never touches `web_pending`: :725.
  - Option leaves Etsy: :770.
  - Listing not in run → `{sell:false}`: :797.
  - `partial_source`: :820.
  - `pending_written`: :877.
  - Unit change: :908.
  - Sync vs checkout: :936.
- **sql/review.sql.test.mjs**
  - Real-data units: :32.
  - pid-keyed units: :122.
  - Unit change: :151.
  - Stale after written: :178.
  - Gone listing → `etsy_qty` 0 and short: :207.
  - `left` ≤3: :232.
  - Test payments never touch stock: :259.
  - Late payment: :274.
  - **3-hour close: :505.**
  - Unit switch blocks holds: :520.
- **sql/admin.sql.test.mjs**: summary closed when Etsy data is old (:104); `sold_out` (:113).
- **sql/endpoints.sql.test.mjs**: :99, :116, :131, :147.
- **sql/webprice.sql.test.mjs**: :80.
- **logic.test.mjs**: :474, :483.
- **handlers.test.mjs**: :321.
- **review.test.mjs**: :119, :254.

### Docs to update
- CONTRACT.md:4-5 ("stock … pulled from Etsy").
- CONTRACT.md:67-77. It is also stale: it still says `P:<pid>`, while the code uses `S:`.
- CONTRACT.md:99, :109, :165-186.
- README.md:50-57, :67, :234-235, :295-305.

## 2. What happens today when an Etsy listing sells out or is deactivated

**Fetch.** etsy-catalog asks Etsy only for `state=active` (index.ts:188). A sold-out or inactive listing is simply absent from the run. Its `listing_details` row stays with its old `fetched_at` and `state='active'`.

**Sync.** That row is older than the newest by more than 15 minutes, so `live=false` (shop.sql:936). Then:
- Every option gets `enabled=false` (:985) and `etsy_qty=0` (:987).
- The piece is listed in `pieces_not_in_latest_run`.

**Web result.** Every option is off, so `shop_catalog` gives `{sell:false}` (off_web.sql:49-50, :65).
- The page drops it from the cart and shows only the Etsy button (cart.js:358-360). The button points at a listing that is sold out on Etsy.
- `shop_reserve` answers 409 with `left` 0 (off_web.sql:179-181).
- Pinned by shop.sql.test.mjs:797 and review.sql.test.mjs:207.
- It comes back when the listing is active again.

**A single option switched off on Etsy** (`is_enabled=false`): `enabled=false`, so the option vanishes from the web. It is not shown as a sold-out chip.
- If Etsy instead reports an enabled option with quantity 0, it reads `state` 'out'.
- Live today: 152 enabled options all have quantity > 0, and the 14 disabled ones also have quantity > 0. So how Etsy reports a sold-out option inside an active listing is **unknown** from our data.

**Can the web keep selling from its own pool when Etsy's allotment hits 0?** No, not with this code. Being offered requires `v.enabled`, which requires the listing to be active on Etsy and the option enabled there (shop.sql:985; off_web.sql:65, :171).

**Extra risk once Etsy holds only about 50 pieces.**
- If more than half of the on-sale listings drop out of one run (at least 4 on sale), the sync refuses with `partial_source` (shop.sql:917-925).
- A refusing sync does not stamp `sync_source_at` (stamp at :930), so 3 hours later `cfg()` closes the whole web shop (:224-226).
- Gradual sell-outs pass the guard, because the count shrinks as listings switch off.
- Live: 218 "shop sync OK" lines, 0 REFUSED, 0 ERROR.

**Is fetching sold-out listings possible with the current read scope?**
- etsy-connect already asks for `listings_r` (etsy-connect/index.ts:28).
- From my knowledge of Etsy Open API v3, `getListingsByShop` accepts `state` = active, inactive, sold_out, draft or expired under `listings_r`. I could not confirm this here: developers.etsy.com is blocked by this session's network settings.
- Whether `includes=Inventory` returns inventory for sold_out listings: **unknown**.
- Fallback: `getListingInventory` per listing (`listings_r`). Whether it works for sold_out listings is also **unknown**.
- Any live test has to avoid running at the same time as etsy-catalog or etsy-sync, because the refresh token rotates (index.ts:8-9, :166-177).
- If sold_out listings are fetched, shop.sql:936 and :1117 also need changing, since they treat any state other than 'active' as gone.

## 3. How stock units are keyed, and whether that key suits a studio pool

**The key today** (shop.sql:42-45, :977-978):
- `L:<listing>` when Etsy's `quantity_on_property` is empty: one shared count per listing.
- Otherwise `S:<listing>:<sorted value ids of the quantity properties>`.
- Options are keyed separately by `sig = <listing>:<all value ids>` (:13-18). The `sig` survives a new Etsy product id (`k`/pid), which changes on every inventory save.

**Live shape**
- 146 units in total: 7 L, 139 S.
- No S unit is shared by more than one option, so every S unit is one option. 3 L units are shared across options.
- 7 listings have 2 properties, with quantity on both, so there is one unit per combination.
- Among sellable pieces, only rosary-charm (L, 2 options "Single" and "Set of 2") shares a unit across options.

**Why L/S is a poor key for a studio pool**
1. It follows an Etsy setting that Elise changes for Etsy's allotment, not for her shelf.
   - If she switches a listing to a shared quantity on Etsy to manage the ~50, every S unit collapses into one L unit.
   - The sync moves options and holds to the new unit (:1077-1081). It only refuses the switch while `web_pending > 0` (`unit_change_pending`, :992-1016; README:295-297).
   - Pool counts stored on the old units would be stranded and the web would show the piece as out.
2. Retyping an option value on Etsy creates a new value id, so a new `sig` and a new unit.
   - The new option starts hidden and goes to "to_review" (:1053).
   - Its count is lost (`pending_on_unused_unit` today, README:298-300).
3. Re-listing a piece (new `listing_id`) changes every `sig` and unit. `shop_sync_products` disables the old options (off_web.sql:254-258).
4. L does not express "Set of 2 uses 2 pieces": a sale lowers the unit by `qty` only (shop_complete :708-715).

**What fits better** (a design suggestion, not built):
- Key the pool by `sig`, or by an explicit pool-item id that one or more `sig`s map to.
- Elise decides the grouping. Default: one option, one count.
- Allow "not counted" for made-to-order or digital pieces, e.g. dragon-pattern (download, Etsy 991). Possibly custom-pet-grand, whose name suggests custom work; unverified.
- When a new option appears, the review step should also ask "which count does this use?"
- `etsy_qty` stays only as a mirror of Etsy's allotment, for display.

**Machinery that becomes obsolete for web stock:**
- `web_pending`
- `written_at` and the 5-minute guard (:1028)
- `shop_pending_written`
- the `unit_change_pending` hold
- the `pending_on_unused_unit` report
- the `etsy_push` reason

The earlier P0 items `order_etsy_written` and `shop_pending_release` are superseded. A refund now needs to return the piece to the pool.

## 4. The 3-hour stale-Etsy safety close

**What it is.**
- `shop.cfg()` reads 'closed' when `sync_source_at` (the newest `fetched_at`) is more than 3 hours old (shop.sql:224-226).
- `shop_reserve` refuses to hold anything (off_web.sql:105-108). The catalog then reads closed.
- It shows in /manage/ (manage.js:452, :632). Tests: review.sql.test.mjs:505, admin.sql.test.mjs:104. README:304-305.

**What it protects.** Mainly the stock numbers: today Etsy is their only source, and stale numbers mean overselling against Etsy sales. As side effects it also covers:
- stale prices (the web price is Etsy's price minus a fixed amount)
- options or pieces switched off or removed on Etsy that would keep selling on the web.

**Under a studio pool.** The main reason is gone, because web stock no longer depends on fresh Etsy data. What a stale catalog still risks:
- old prices (the buyer still pays the price shown)
- a piece Elise withdrew on Etsy keeps selling while its pool count is above 0
- new options or pieces appear late.

**Downside if it stays.** A lost Etsy token, an Etsy outage, or a `partial_source` refusal streak (for example many Etsy listings selling out at once) would close the whole web shop after 3 hours, even with studio stock on hand.

**Recommendation:** replace the close with an alert: amber at 60 minutes, red at 3 hours in Tổng quan, plus an email later. If any hard stop is kept, make it much longer (24-72 hours, Elise's call), and stamp `sync_source_at` independently of `partial_source`.

## 5. Live aggregates (read-only, 19:13–19:20 UTC)

**Settings**
- Mode: set = effective = test.
- `sync_source_at`: 18:45 UTC. 35 listings, all active and fresh.
- Last log line: "shop sync OK … qty_changed=1 … unit_change_pending=0 pending_on_unused_unit=0".

**Catalog**
- 34 pieces in the catalog, 3 kept off the web.
- `shop_catalog`: 30 pieces `sell:true`, 124 offered options. States: 93 in, 31 low (all with `left` 1 or 2), 0 out.

**Options and units**
- Variants: 165 in total, 151 enabled on Etsy, 12 hidden, 0 unreviewed, 0 without a pid (`k`).
- Units: 146 (7 L, 139 S). 11 units have no enabled option. Unit sharing: 3 L units shared; 0 S units shared.

**`web_pending`, holds and orders**

| Item | Count |
|---|---|
| `web_pending` in total | 0 |
| Units ever written back (`written_at`) | 0 |
| Live holds | 0 |
| Hold rows of any age | 0 |
| Orders | 5, all test |
| `stock_ledger` rows | 159, all `etsy_sync` |

**`etsy_qty` across all 146 units**

| Quantity | Units |
|---|---|
| 1 | 21 |
| 2 | 13 |
| 3 | 2 |
| 4-5 | 26 |
| 6-10 | 61 |
| 12-20 | 10 |
| 48-50 | 5 |
| 96-100 | 7 |
| 991 | 1 |
| 0 | 0 |

Listing-level Etsy quantities sum to 2,718.

**Per sellable piece**

Columns: offered options / units / L / S / Etsy min-max / sum over units / options showing 1-2 left.

| Piece | Opts | Units | L | S | Etsy min-max | Sum | Low |
|---|---|---|---|---|---|---|---|
| angel-portrait-doll | 6 | 6 | 0 | 6 | 5-5 | 30 | 0 |
| anne-shirley-set | 8 | 8 | 0 | 8 | 5-10 | 61 | 0 |
| bennet-darcy-set | 3 | 3 | 0 | 3 | 2-10 | 21 | 1 |
| beret-bear-bag-charm | 5 | 5 | 0 | 5 | 9-10 | 48 | 0 |
| bride-groom-crochet-couple | 1 | 1 | 1 | 0 | 100 | 100 | 0 |
| british-shorthair-cat | 2 | 2 | 0 | 2 | 8-10 | 18 | 0 |
| calico-crochet-cat | 2 | 2 | 0 | 2 | 8-9 | 17 | 0 |
| christening-gown-set | 3 | 3 | 0 | 3 | 4-8 | 19 | 0 |
| christmas-elf | 3 | 3 | 0 | 3 | 2 | 6 | 3 |
| crochet-animal-friends-set | 10 | 10 | 0 | 10 | 9-100 | 189 | 0 |
| crochet-feelings-faces | 6 | 6 | 0 | 6 | 16-20 | 111 | 0 |
| custom-pet-grand | 6 | 6 | 0 | 6 | 2 | 12 | 6 |
| custom-soccer-doll | 2 | 2 | 0 | 2 | 99-100 | 199 | 0 |
| dashwood-ferrars-set | 3 | 3 | 0 | 3 | 8-10 | 28 | 0 |
| dragon-pattern | 1 | 1 | 1 | 0 | 991 | 991 | 0 |
| george-washington-doll | 8 | 8 | 0 | 8 | 7-10 | 75 | 0 |
| ginger-tabby-cat | 2 | 2 | 0 | 2 | 5-10 | 15 | 0 |
| horse-companion | 2 | 2 | 0 | 2 | 1 | 2 | 2 |
| knitted-daisy-duck | 1 | 1 | 1 | 0 | 2 | 2 | 1 |
| knitted-giraffe | 2 | 2 | 0 | 2 | 1 | 2 | 2 |
| knitted-sheep | 3 | 3 | 0 | 3 | 1 | 3 | 3 |
| knitted-woodland-garden | 11 | 11 | 0 | 11 | 1 | 11 | 11 |
| linen-pocket-doll | 8 | 8 | 0 | 8 | 2-49 | 141 | 1 |
| maine-coon-cat | 5 | 5 | 0 | 5 | 2-12 | 38 | 1 |
| rosary-charm | 2 | 1 | 1 | 0 | 100 | 100 | 0 |
| saint-joan-of-arc-doll | 3 | 3 | 0 | 3 | 10 | 30 | 0 |
| saint-rosary-gift-box | 8 | 8 | 0 | 8 | 5 | 40 | 0 |
| siamese-cat | 3 | 3 | 0 | 3 | 5 | 15 | 0 |
| tuxedo-cat | 2 | 2 | 0 | 2 | 7-9 | 16 | 0 |
| white-cat | 3 | 3 | 0 | 3 | 8 | 24 | 0 |
| **Total** | **124** | **123** | **4** | **119** | | **2,364** | **31** |

- The 31 low options sit on 10 pieces.
- If launched as is, custom-pet-grand would show "Only 2 left" on all 6 of its options.

**Other history**
- `inventory_snapshots`: 1,891 rows over 58 days (2026-08-02 to 2026-12-15), active listings only.
- Square ledger: 70 orders, 70 lines. 68 are "Custom amount"; 2 carry an SKU or listing.

## Open questions for Elise (unknowns, not guesses)
1. Is "khoảng 50 món" 50 in total on Etsy, or about 50 per listing or option?
2. When she tops up Etsy's allotment, should the studio pool go down by the same amount ("chuyển sang Etsy")?
3. Should a listing that is sold out or deactivated on Etsy stay for sale on the web from the pool? Sold out is probably yes; deactivated is uncertain.
4. Which pieces are made to order or digital, and so have no count?
5. Does "Set of 2" use 2 pieces from the pool?
6. Who enters fair sales and counts: owner only, or staff at the booth?

**Material for the next step** (scratch files):
- /tmp/claude-0/s/246072367654/scratchpad/shop_tail.txt holds shop.sql:880-1295 with line numbers.
- /tmp/claude-0/s/246072367654/scratchpad/q.py is the read-only SQL helper.

## Research: fairs and Square

FAIR (BOOTH) SALES AND SQUARE: CAN THEY REDUCE THE SHARED STUDIO POOL?

Read-only work. I edited, deployed and wrote nothing.
- Code: /tmp/claude-0/s/246072367654/scratchpad/stock-src (a098e76). Paths below are relative to it.
- Live checks: aggregate SQL on ftjmdqjbxqpcrlgxwkqs at about 19:15 UTC, 16/12. Square MCP read tools only (catalog, locations, and one order search that returned entries only).
- I read no customer names, emails, phones or addresses.

**Short answer:** today, fair sales cannot be subtracted automatically.
- The Square catalog holds no crochet piece.
- 68 of the 70 booth lines in the ledger are a bare "Custom amount".
- Every Square sale is card. Cash and Zelle never reach Square.
- So "Sau hội chợ" must come from Elise (an entry or a recount), or from a new tap per sale. The earlier assumption that "the Square ledger has the items" is wrong (see §1).

## Corrections to the task's "known facts"

**Sellable pieces are now 30, not 25.**
- At 18:08 UTC today, 5 pieces were switched on by hand (sell_by_hand = true): angel-portrait-doll, bride-groom-crochet-couple, custom-pet-grand, custom-soccer-doll and dragon-pattern.
  - dragon-pattern is a PDF download (etsy_type 'download', one L unit at qty 991).
  - Who switched them: an owner login (staff cannot use product_sell, _shared/admin.ts:254-255); which owner is unknown.
- Live `shop_catalog()` gives 30 pieces with sell:true, 124 offered options and 123 offered units.
- Totals are unchanged: 146 stock units (7 L / 139 S), web_pending 0, 0 live holds, mode test. sync_source_at is 19:15 UTC.
- Side flag: I did not check whether checkout and fulfilment handle a download piece.

**19 of the 30 sellable pieces carry the "made-to-order" badge** (js/products.js badge lines; rendered at js/main.js:126). Their details say they ship from the Vietnam workshop, or are crafted 1-4 weeks after the order.
- The 11 others: christening-gown-set, maine-coon-cat, linen-pocket-doll, dragon-pattern (PDF), horse-companion, knitted-giraffe, knitted-woodland-garden, knitted-daisy-duck, knitted-sheep, saint-rosary-gift-box, beret-bear-bag-charm.
- Not counting the PDF, they have 48 options: 3+5+8+2+2+11+1+3+8+5.
- maine-coon-cat's details say "Ships from our studio in Nha Trang, Vietnam" (js/products.js:56), so it may not be on the Pearland shelf at all.
- Open question for Elise: do made-to-order pieces need a counted pool at all? If not, the list she maintains drops from 123 units to about 48 options on 10 pieces.

## 1. What square-sync stores

**Function:** server/supabase/functions/square-sync/index.ts.
- **Read-only on Square** (:1-11). It calls GET locations, POST orders/search, orders/batch-retrieve, GET payments and catalog/batch-retrieve.
- **Dry run by default.** It writes only when the body has "write": true (:166, :311-317). The token is the secret SQUARE_ACCESS_TOKEN (:27).
- **Window:** 45 days by default (:30), in Texas time (:32).
- **What it reads:**
  - COMPLETED orders by closed_at (:68-88).
  - Payments over a window 2 days wider (:90-102).
  - Orders that were paid but are not COMPLETED, minus CANCELED ones (:187-198).
  - Return orders (no line items) are skipped (:201-202).
- **Per line item** (:246-260):
  - transaction_id = order:uid
  - listing_id = Square catalog_object_id (null for a custom amount)
  - sku, from catalog batch-retrieve, including deleted objects (:116-126)
  - title = item name, or "Custom amount", plus " - variation" unless the variation is "Regular"
  - quantity, unit_price = base_price_money (before tax), variations
- **Per order** (:262-269):
  - external_order_id, order_date (closed_at or created_at)
  - subtotal, tax, discount and total, all net of refunds
  - status 'delivered'; exception 'refunded' when fully refunded
  - raw: location id and name, source name, tenders, gross, tip, refunded, fee, payment count
- **Fees:** Square processing fees go to fees_ledger as `sq:<payment>:<i>` (:235-243).
- **No customer data.** It stores no names, emails or cards (:10). The ledger has buyer_name and buyer_email columns, but square-sync never fills them.
- **Log:** one line in vietdelight.sync_log, source 'edge:square-sync' (:134-136, :316).

**Live SQL function `public.vietdelight_ingest_square`** (live pg_proc, 3,656 characters; not in this repo's migrations):
1. It upserts vietdelight.orders on (channel, external_order_id) and overwrites the amounts and exception.
2. It upserts vietdelight.order_items on (channel, external_transaction_id), never deletes, and keeps an old sku or listing_id if a later pull returns null.
3. It inserts only new fees_ledger rows ('sq:%').
4. It writes the sum of Square fees into orders.etsy_fees (the column name was kept).
5. It does nothing with shop.stock, the Etsy listings or inventory.

**Schedule:**
- cron job 2, `vietdelight-square-sync-2x-month`, runs `30 23 1,16 * *` with the body {"write": true, "days": 120}. The secret comes from Vault.
- cron.job_run_details shows 0 runs, so the first scheduled run is tonight (16/12, 23:30 UTC). server/README.md:24 and :184 describe it.
- The only sync_log line is a run on 12/12 at 01:16 UTC, ok, window 2026-01-01..2026-12-12, 70 orders and 70 fees. That was a manual backfill.
- A read-only Square order search (entries only) finds 0 completed orders between 07/12 and 16/12, so the ledger is complete to today.

**What the earlier research said** (stock-research-16-12.md §3):
- square-sync only copies orders into the ledger, and the SQL function has no stock words. Still true.
- Square tracks no inventory; inventory.batchGetcounts was empty. Still true.
- The ledger has 163 Etsy and 70 Square orders. Still true.
- Booth sales lower the shelf, but nothing updates Etsy or the web. Still true.
- Event Desk records do not touch stock. Still true.
- **Wrong:** its alert 7 (line 180) says "the Square ledger has the items". It does not.
- **Not feasible as written:** SELF-RUN-PLAN:317 ("Sau hội chợ helper: map Square items to pieces"), and the P3 estimate of 2 days (plan :720).
- **Superseded by her decision:** "After each fair: lower Etsy for booth sales" (plan :45 and :326).

## 2. Square catalog against the web pieces

**Square account (read-only):**
- One location, "Viet Delight", type MOBILE, America/Chicago, MCC 5812 (restaurant).
- Catalog: 2 ITEMs, each with one variation "Regular", plus 3 food CATEGORYs (Vietnamese Steam Rice, Noodles, Lunchbox).
- 0 ITEM_OPTION and 0 MODIFIER_LIST, and no deleted items returned.
- The catalog's latest change is 2026-11-12.

| Square item / ledger title | Variation | Web piece or option (js/products.js, shop.variants) | Match | Confidence |
|---|---|---|---|---|
| Saigon broken rice with grilled pork and egg (food, track_inventory false) | Regular | none | none | certain |
| Vietnamese Fresh spring rolls (food) | Regular | none | none | certain |
| Ledger "Custom amount": 68 lines, 68 units, $3-$72 | none | cannot be known: no name, no SKU | none | certain |
| Ledger "Crochet Baby Hat And Tail Deposit" (catalog object not in today's catalog, SKU Z291999, Payment Link, 27/09, $10) | none | no baby hat piece in products.js; a custom deposit | none | high |
| Ledger "CTDA0022" (SKU 224628R, 2 × $80, Payment Link, 28/09) | none | possibly a custom doll: Classic doll is $80 on the booth grid (js/event-desk.js:48-61) | fuzzy | low |

- Neither SKU exists in vietdelight.listings (Etsy: 37 listings, only 5 with an SKU), in products_cogs or in Etsy order_items.

**Matching by price does not work either:**
- Every Square order has exactly one line (70 orders, 70 lines). So one custom amount is a whole sale, and may cover several pieces.
- 26 of the 68 amounts are below $14, the cheapest physical web option, so they are things not on the web or not pieces.
- The median amount is $15. 61 of 68 are $36 or less.
- Exact coincidences ($18 ×7, $20 ×4, $25 ×3, $55 ×2…) are ambiguous across many options.
- Confidence for any piece or option mapping from Square today: **none**.

**Event Desk lines map to pieces exactly, but never to options.**
- Each line carries `pid` (js/event-desk.js:1002-1010).
- There is no option picker. A piece whose price depends on its option only asks for a typed price (:818-828). products.js has no `addons` (js/products.js:24-25).

## 3. Live aggregates from the ledger (channel 'square')

**Totals:**
- 70 orders, 70 lines, 71 units.
- First sale 2026-05-30 16:06 UTC, last 2026-12-06 23:01 UTC.
- 13 distinct Texas dates.
- 0 refunded.

**Sources and payment:**
- 62 orders come from "Point of Sale", 6 have no source (May-July), 2 are "Payment Links".
- All 70 are CARD. 0 CASH, 0 other.
- All 68 booth-type orders have tax > 0.

**Per Texas day (orders = lines):**

| Date | Sales |
|---|---|
| 05-30 (Sat) | 3 |
| 06-06 (Sat) | 2 |
| 07-03 (Fri) | 1 |
| 09-26 (Sat) | 6 |
| 09-27 (Sun) | 6 (5 at the booth + 1 Payment Link) |
| 09-28 (Mon) | 1 (Payment Link, not a fair) |
| 10-17 (Sat) | 3 |
| 10-31 (Sat) | 7 |
| 11-08 (Sun) | 5 |
| 11-21 (Sat) | 1 |
| 12-04 (Fri) | 4 |
| 12-05 (Sat) | 7 |
| 12-06 (Sun) | 24 (12:06-17:01) |

**Fairs (inferred, not confirmed):** grouping consecutive booth days gives about 9 fair events: 5/30, 6/6, 7/3, 9/26-27, 10/17, 10/31, 11/8, 11/21 and 12/4-6. That each date was a fair is unknown; it is inferred from weekend card activity at the booth.

**Card sales per fair:**
- Per fair event: 1-35, median 3, mean about 7.6. The largest was 12/4-6 with 35.
- Per fair day: 1-24, median 4.5.

**Pieces per fair: unknown.** One card sale is one custom-amount line, not one piece. Cash and Zelle sales are not in Square at all.

**For scale (other channels):** Etsy had 16 orders in the last 30 days and 37 in the last 90. The web is not launched (5 test orders).

## 4. What js/event-desk.js is today

**It is not a POS and does not take payment.** It is a booth console that records each sale and writes the customer's message. event.html (noindex, :8) loads products.js, a QR library and event-desk.js (:245-247).

**Two flows:** THANKS (took it home) and ORDER (made to order or shipped) (:1-17; README.md:115-131).
- Each produces a thank-you or an order confirmation, sent by Email, Text, Copy, Print or QR.
- Payment happens elsewhere: the "Card (Square)", Cash and Zelle chips are only labels (:40). The customer page says "It can't take a payment" (:177).

**Prices on the desk:**
- The custom grid for cats and dolls (:48-61). gridListings ring up at grid prices (:68-71).
- products.js prices for catalog chips. A typed price for pieces whose price depends on the option (:813-832).
- "Catnip ball" with no price (:122).
- Tax 8.25% added (:37); a discount cap warning at 15%.
- Its picker shows all 34 PRODUCTS, including the fair-only and business pieces. It calls the custom grid "the booth's real business" (:811).

**It does not collect what the stock pool would need:**
- Every save needs a customer's first name (:1087). That is too slow for a quick $12 cash sale.
- A saved order (:1128-1146) holds event, staff, device, customer, items (pid, name, qty, unit price), paid amount and pay method. It holds no Etsy option.
- Order ids `E<yymmdd>-<device>-<seq>` are unique across phones (:328-329).

**Storage and outputs:**
- localStorage on each device only (:263-309). The optional `window.PurrlightRemoteStore` is defined nowhere in the repository, so nothing reaches the server.
- There is a "Today: N orders · collected $X (by method)" box (:1306-1318), CSV export (:1373-1394) and a JSON backup (:1395-1401).
- It touches no stock.
- How many booth sales actually go through it: unknown. Its data lives only on the booth phone or phones.

## 5. Options for taking fair sales out of the studio pool

**Prerequisite for every option:** the studio pool itself.
- A new count per unit or option.
- etsy-catalog keeps catalog, options and prices but stops being the web's stock.
- `shop.available` becomes pool − unshipped web sales − holds, instead of the Etsy number (20261128_shop.sql:235-242).
- shop_complete's `short` check (:693-721) and the cart cap move to the pool.
- shop.stock_ledger's reason CHECK allows only web_sale, etsy_sync, manual and etsy_push (:158). New reasons (fair, recount, restock, to_etsy) need a migration.
- Granularity: today's L/S units follow how Etsy counts (for example, rosary-charm Single and Set of 2 share one L unit). Elise should decide per piece or per option.
- Etsy's "about 50" allotment (per listing or in total: unknown) also means a "moved to Etsy" (pool −n) entry.

**(a) Manual "Sau hội chợ" entry (sold per option)**
- **Effort:** about 1-1.5 Claude days on top of the pool.
  - Owner-only action, e.g. shop_pool_adjust(sig, −n, 'fair', fair name).
  - A list grouped by piece with −/+ steppers, a filter "only pieces I took", and a summary to confirm.
  - Her time: 5-15 minutes per fair, *if she knows what sold*.
- **Error modes:** she usually will not know. Square has no item names, and cash and Zelle are not in Square. So the entry is from memory: missed or double entries, the wrong option (colour or size), or forgetting entirely. Then the web oversells, silently.
- **What she would actually do:** guess, or skip after a tiring weekend. Only reliable if paired with a count of what came back.

**(b) Recount**
- **Effort:** about 0.5 day more than (a): the same screen with "set to N".
  - The server sets pool = counted − paid-but-unshipped web orders − live holds.
  - "Unshipped" comes from the existing fulfilment status (new / making / shipped, shop_order_fulfillment_set, admin.ts:280-281).
  - Her time: about 10-20 minutes for a partial recount of only the pieces she took; 30-90 minutes for a full count (about 48 ready options, or 123 units).
- **Error modes:**
  - Miscounts.
  - Boxes still in the car.
  - Counting a piece already set aside for a web order (that is a double subtract), unless the rule is "count only what is free on the shelf".
  - A web sale while she types: stamp the count time and apply later web sales on top.
- **What she would actually do:** a partial recount of the fair pieces after each fair, plus a monthly full count. This is the most robust choice for one person.

**(c) Automatic from Square through a mapping table**
- **Effort:** about 3-4 Claude days plus her setup and her habit change.
  - Code: a table shop.square_map (Square variation id → sig), a /manage/ mapping screen, and square-sync writing stock movements. Lines are idempotent on external_transaction_id; return orders are skipped today (:201-202), so returns need handling.
  - Runs: every 15-30 minutes during fairs, or a Square webhook (a new public endpoint with signature checks).
  - Her side: build about 48-124 variations in Square; tap items instead of custom amount (today 68 of 70 lines are custom amount); ring cash through Square too; keep Square in step with every Etsy option change (Etsy retyped options become new sigs, README:295-303).
  - The account is the "Viet Delight" restaurant location (MCC 5812) with food items.
- **Error modes:** silent misses (a custom amount in a rush, cash or Zelle, an unmapped or renamed variation). It looks automatic and isn't, which is the worst kind.
- **What she would actually do:** not keep it up at a busy booth (24 sales on 12/6). Not recommended now.

**(d) Staff phone entry during the fair**
- **Effort:** about 2-3 Claude days.
  - A "Bán nhanh" mode (tap piece → option → done, no name), with an offline queue that syncs when online.
  - Either inside /manage/ (staff sign-in exists: 3 logins, 2 owners and 1 staff; a new action marked staff:true), or Event Desk with a sign-in added.
  - Today Event Desk needs a name (:1087), has no option picker, is local only, and event.html has no login.
- **Error modes:** taps skipped when busy, double work with ringing Square, the wrong option, an offline queue lost on a cleared phone (Safari can clear a site left unused for 7 days; :764-765 asks for persistent storage), duplicates on retry (avoided with the E-ids).
- **What she would actually do:** use it if the same tap also writes the thank-you; otherwise skip it at rush. Its advantage: it closes the oversell window in real time.

**Not one of the listed options, my suggestion — (e) "Mang đi / Mang về" (pack-out, bring-back):**
- Before the fair, she enters what she packs (pool −n; the list can start from the last fair's). After it, she enters what came back (pool +n). The difference is the fair's sales.
- Effort: about the same as (a) (same screen, used twice).
- Error mode: forgetting "mang về" leaves the pool too low, which undersells (the safe direction). An alert after 2 days catches it.
- This is the only option that removes the fair-weekend oversell entirely without a tap per sale. Whether she packs set quantities (her Booth Kit) or takes "all of piece X" is unknown; ask her.

## The web overselling during a fair weekend

**Window:** from the first booth sale until she enters the sales. With (a) or (b), that is the fair (1-3 days) plus however long until she sits down, so realistically 2-5 days. (Etsy is its own allotment, so it does not hit the pool if the stock is physically separate.)

**Size of the risk (estimate):**
- Small for pieces she really holds 20-200 of.
- Real for pieces whose true count is 3 or fewer (unknown which).
- Today's Etsy numbers, now irrelevant for the web, put woodland, horse, giraffe and sheep at 1 per option, and duck and elf at 2.
- Fair volume is 1-35 card sales; web volume is unknown (Etsy runs at about 0.5 orders a day).

**Mitigations:**
1. **Per-piece buffer:** web available = pool − buffer (1-2) − unshipped − holds, global or per piece. About 0.25 day. Cost: a piece with pool ≤ buffer shows "Sold out for now".
2. **"Đang đi hội chợ" mode** with start and end dates (auto-off): during it, pieces with pool ≤ N (say 3) are paused or capped at 1. About 0.5 day. Risk: forgetting to set the dates, so let her enter the fair calendar ahead.
3. **Pack-out** (e) above: no booth stock is visible on the web while it is away.
4. **Square auto-sync more often:** useless for stock (no item identity, card only). It is useful only as a reminder: a daily dry-run count of booth card sales could show "Hôm qua có N giao dịch Square — chị nhập 'Sau hội chợ' chưa?". The current schedule (1st and 16th, 23:30 UTC) is too slow even for that.
5. **Fallback:** keep the `short` flag on payment (shop_complete) and /manage/'s "thiếu hàng … kiểm tra ngay" (manage.js:654), checked against the pool. A short made-to-order piece just takes longer; a short ready piece means a refund or a substitute.

**Recommendation for a one-person owner:**
- The pool, plus (e) or (b) partial recount after each fair, plus mitigation 2 (fair mode) and the Square reminder.
- A full recount monthly.
- Defer (c). Consider (d) only if staff work the booth.
- Ask Elise:
  1. Is "50 for Etsy" per listing or in total?
  2. Do made-to-order or Vietnam-shipped pieces need a pool count?
  3. Does she pack set quantities for fairs?
  4. Are cash and Zelle sales common?

**Vietnamese draft for Elise:**
- Square hiện không biết món nào đã bán: 68/70 lần quẹt thẻ ở hội chợ là "Custom amount", không có tên món; tiền mặt và Zelle không vào Square. Nên không thể tự trừ kho từ Square.
- Cách nhẹ nhất cho chị: trước hội chợ ghi "mang đi" bao nhiêu, về nhà ghi "mang về" bao nhiêu (hoặc đếm lại những món đã mang đi). Web tự tính phần đã bán.
- Trong những ngày đi hội chợ, web tạm khoá những món chỉ còn ít.
