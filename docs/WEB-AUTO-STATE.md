# Sổ bàn giao giữa các lượt tự động của website (viết lại mỗi lượt, dưới 80 dòng)

TẠM DỪNG 29/11 theo lời chị: cả 6 lịch tự động đã tắt (không xóa), không việc nền nào chạy. Cập nhật: 28/11/2026 07:00 giờ Texas (ca đêm; máy khởi động lại 2 lần, hết giờ trước khi làm vòng sửa 2). Kế hoạch: `docs/LAUNCH-PLAN-2026-11-27.md`. Chữ chờ duyệt:
`docs/CHU-CHO-DUYET.md`.

## Nhánh đang làm (nhánh @ commit đã push)
- purrlight-skills `claude/purrlight-studio-website-kcsuen` @ xem `git log -1` (kế hoạch, sổ này, web cũ trên github.io)
- purrlight-web `claude/cart-checkout` @ 7d851df (đã ghép máy chủ + giỏ hàng; giao kèo v1.2 sau vòng soát độc lập 28/11)
- purrlight-web `claude/cart-server` @ afaa5b1 (máy chủ shop v1.2, đã soát lại 28/11; còn điểm chưa sửa ở dưới)
- purrlight-web `claude/cart-front` @ 3a89fdc (giỏ hàng v1.2, build-public.js, _headers; đã soát lại 28/11)
- `claude/cart-checkout` CHƯA ghép hai nhánh trên (ghép sau vòng sửa 2).
- Không đụng: `claude/journal-blog` và PR nháp số 1 (phiên Journal).

## Việc theo kế hoạch
| Việc | Trạng thái |
|---|---|
| Giao kèo shop v1.1 | xong 28/11 |
| Kéo dữ liệu món từ Etsy (etsy-catalog, vietdelight.listing_details) | xong, đang chạy trên Supabase từ 28/11 |
| Máy chủ shop (schema shop + 3 hàm) | v1.2 xong và soát lại 28/11: test 93/93 + 99/99; người soát thấy 7 điểm mới (mục dưới). Vòng sửa 2 CHƯA làm. CHƯA đưa lên Supabase |
| Giỏ hàng trên web | v1.2 xong và soát lại 28/11: 165/165 cả hai cỡ màn hình; 8 điểm mới (mục dưới). Vòng sửa 2 CHƯA làm |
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

## Phát hiện bảo mật chưa sửa (shop: từ lần kiểm lại 28/11, sửa ở vòng 2)
- Máy chủ N1 (vừa): Etsy đổi cách tính tồn khi còn đơn web chưa ghi về Etsy → có thể bán dư. Hướng sửa: món đó ngưng
  bán trên web tới khi ghi xong. N3 (thấp, cùng hướng): giá trị lựa chọn gõ lại trên Etsy → đơn chờ ở lại chỗ cũ.
- Máy chủ N2 (thấp–vừa): đồng bộ Etsy hỏng liên tục thì shop vẫn mở trên số cũ → đóng khi dữ liệu quá 3 giờ.
- Máy chủ thấp: N5 README thiếu ghi chú cf-connecting-ip; N6 giữ chỗ lúc thử còn khóa hàng 35 phút sau khi mở;
  N7 etsy-catalog đổi token Etsy 46 lần/ngày (dùng lại token còn hạn); N4 bước soát tay trước khi mở là bắt buộc.
- Giỏ hàng N1 (thấp–vừa): báo "together" khi lựa chọn thật sự hết (cần catalog báo nhóm tồn `u`).
- Giỏ hàng N6 (vừa trước khi có Cloudflare): deploy-pages.sh và README chưa chạy build-public --catalog-url.
- Giỏ hàng thấp: N2 hết 35 phút giữ chỗ thì Checkout bỏ món không báo; N3 phí ship sau 409; N7 build lấy file
  chưa commit; N8 thử CSP với popup Tally trên trình duyệt thật; 404.html dùng đường dẫn /purrlight-skills/.
- CSP: đã có trong _headers (nhánh cart-front), chưa lên đâu.
- Sveltia CMS của trang admin ghim 0.233.0 (chưa thấy cảnh báo bảo mật).

## Lịch tự động (bắn vào chính cuộc trò chuyện này)
- trig_014hhZnxwbDv7DSSDrLgcGCg ca đêm 03:07 rạng sáng thứ Hai, Ba, Sáu, Bảy (lần đầu 28/11)
- trig_01NCH3gkDjDrfEDkr8vE8Yrd soát bảo mật 03:07 rạng sáng thứ Năm (lần đầu 03/12)
- trig_01LTe1ppfw8xwwkeRvvWdmTV báo cáo tuần 06:47 sáng thứ Hai (lần đầu 30/11)
- trig_018aryJjVv3DESTfr5jiVYog một lần 19/12 06:45 · trig_01RFVy2sQdW3GmtEfVZhJHu9 một lần 26/12 06:45
- trig_01LWkQan85V8dUWaxCFVpeDh một lần 02/01/2027 06:45
- Lượt tự động: Supabase chỉ đọc, không đưa gì lên, không đụng main. Chị nhắn "tạm dừng lịch đêm" để dừng.
