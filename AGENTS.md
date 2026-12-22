# KV.ARCHIVE — Unified Multi-Brand KV & Design Guideline Console (Astro 7 + Svelte 5 + TypeScript)

## Phạm vi & kiến trúc
- Project web độc lập tại `/Users/nguyenle/Documents/Code App/actsone-production/apps/kv-guideline-hub`, tách biệt khỏi workspace sản xuất (đồng bộ một chiều dữ liệu nguồn vào `public/brands/<slug>/` qua `npm run sync`, không ghi ngược lại thư mục sản xuất).
- **Astro 7 Static Site Generation (SSG):** Build 100% trang HTML tĩnh (`/<brand>/`, `/<brand>/catalog/`, `/<brand>/formats/`, `/<brand>/ai-guide/`, `/<brand>/<unit>/`) kèm Semantic HTML, JSON-LD và `<script type="application/json" id="unit-data-json">` cho AI Agent không chạy JS.
- **Cô lập ngữ cảnh AI theo từng brand:** `/brands.json` & `/llms.txt` ở gốc liệt kê các brand; toàn bộ dữ liệu máy đọc của từng brand nằm tách biệt tại `/brands/<slug>/{llms.txt, llms-full.txt, agents.json, index.json, START_HERE.md, FORMATS.md, brand/, lines/, collections/, _i18n/}`.
- **Svelte 5 Islands (`client:load`):** Header logo switcher (`hince` / `BBIA` / `LIPHIP`), chế độ **Daylight Paper ↔ Midnight Darkroom** (`T`), **Studio Console Drawer** (`` ` ``), Command Palette (`⌘K` / `/` hỗ trợ `↑↓ Enter`), 3 ngôn ngữ (`VI / EN / 한국어`), Live Typography Tester, Design Grid 8 px hover-sync, Safe-Zone SVG Overlay cho 4 dạng Thumbnail Cover 1-Size, Visual-First SNS Giveaway và Lightbox.

## Khi chỉ tra guideline
Đọc `public/brands.json` nếu chưa biết slug, sau đó chọn đúng unit từ `public/brands/<slug>/index.json`. Không cần build, sync hoặc nạp llms-full. Chỉ đồng bộ khi cập nhật dữ liệu và đã kiểm tra đủ nguồn kit4 của các brand.

## Lệnh vận hành
- `npm run sync` — đồng bộ dữ liệu `kit4` + `_i18n` mới nhất vào `public/brands/` và sinh `brands.json` / `llms.txt`.
- `npm run check` — kiểm tra kiểu TypeScript & Astro/Svelte (`0 errors, 0 warnings, 0 hints`).
- `npm run build` — build tĩnh các trang theo catalog vào `dist/`.
- `npm run verify` — chạy toàn bộ kiểm toán Zero-JS SSR, các route trên Chrome headless, kiểm tồn tại asset trên đĩa, privacy scan, parity `find.ts` vs `find.py`, AI Brief và responsive overflow.

## Mở rộng thương hiệu mới
1. Đặt gói dữ liệu vào `public/brands/<new_slug>/` (hoặc thêm vào `BRAND_DEFS` trong `scripts/sync-brands.mjs`).
2. Khai báo metadata brand tại `src/lib/brands.ts` và thêm `BrandSlug` trong `src/lib/types.ts`.
3. Thêm CSS tokens `[data-brand="<new_slug>"]` (Daylight & Midnight) trong `src/styles/app.css`, sau đó chạy `npm run check && npm run build && npm run verify`.
