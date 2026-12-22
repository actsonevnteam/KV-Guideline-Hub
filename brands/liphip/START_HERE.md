# START HERE — LIPHIP KV guideline v4

Bộ quy chuẩn thiết kế v4 của **LIPHIP** (*My Looks, My Rules*) dành cho AI agent và đội thiết kế: Brand Master, **10 dòng sản phẩm chính thức** (3 Lip, 4 Eye & Brow, 2 Base, 1 Skincare/UV) và **5 Collection / Campaign**.

## Quy trình khi nhận yêu cầu thiết kế
1. **Tìm đúng unit:** tra `agents.json` (`shade_lookup` / `alias_lookup`), `index.json`, hoặc mở `https://actsonevnteam.github.io/KV-Guideline-Hub/liphip/?q=<từ khóa>` (vd `"glossy tint L24"`, `"longlasting matte L05"`, `"blur powder 02"`, `"eyelash serum"`).
2. **Mở `BOARD.webp`** của unit (và của dòng gốc) trước khi dựng để neo bảng màu, chữ cọ, bố cục và phong cách ảnh.
3. **Đọc theo thứ tự kế thừa:** `brand/BRAND.md` → `lines/<id>/LINE.md` → `collections/<id>/COLLECTION.md`. Collection ghi đè dòng; dòng ghi đè Brand Master.
4. **Bám Design Grid 8 px & vị trí logo** trong `FORMATS.md` / `_shared/FORMATS.json`:
   - 9:16 TikTok / Reels: giữ toàn bộ chữ và logo trong hộp an toàn `x 120–888, y 424–1248` (lưới 3:4 `y 240–1680`).
   - 16:9 YouTube: chừa trống góc dưới phải `[1552,896,1920,1080]`.
   - Ảnh chính sàn TMĐT 1:1 (Shopee / Lazada / TikTok Shop): sản phẩm ≥ 70% khung, lockup `OFFICIAL STORE` giữa trên.
5. **Dựng từ template HTML gần nhất** (`templates/*.html`), giữ `html{overflow:hidden;background:<màu nền>}`.
6. **Quy tắc đặc trưng LIPHIP:**
   - **Logo:** luôn dùng vector SVG / WebP alpha gốc từ `liphip_logo_01.ai` (tỉ lệ `2.411:1`, đen `#231F20` / trắng `#FFFFFF` / Berry `#B83B63`); tuyệt đối không gõ lại bằng font.
   - **Slogan & Tên màu:** giữ tiếng Anh `"My Looks, My Rules"` và mã màu `#L00–#L10`, `#L21–#L29`; luôn viết HOA `LIPHIP`.
   - **Bộ font Việt hóa (29 file):** `SFU Baskerville Book` (Editorial Serif) + `SVN-Gilroy` (Display Sans) + `Be Vietnam Pro` (Body & VN Headline) + `Montserrat` + `Roboto Condensed`.
   - **Chứng nhận & Chính tả:** chỉ gắn huy hiệu `EVE VEGAN` cho *Derma Long Active Eyelash Serum*; luôn sửa lỗi typo từ file HQ cũ (`GLOSSY`, `Women's Era`, `Liquid Eyeliner`, `Bronze Gold`).
