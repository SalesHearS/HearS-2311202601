# Báo cáo rà soát & bổ sung ngôn ngữ cho bài viết — HearS

Ngày rà soát: 30/11/2026 · Nguồn: https://github.com/SalesHearS/HearS-2311202601

## 1. Ngôn ngữ trang đang cho người xem lựa chọn

Trang có 4 ngôn ngữ: **EN** (gốc, thư mục gốc) · **VI** (`/vi/`) · **中文 ZH** (`/zh/`) · **日本語 JA** (`/ja/`).

## 2. Kết quả rà soát phần Bài viết (Resources / Insights — Tài nguyên / Bài viết)

Tổng cộng **11 bài viết**. Trước khi sửa:

| # | Bài viết (slug EN) | EN | VI | ZH | JA |
|---|---|---|---|---|---|
| 1 | choosing-electrical-insulation-tape | ✓ | ✓ | ✗ | ✗ |
| 2 | choosing-heat-shrink-tubing | ✓ | ✓ | ✗ | ✗ |
| 3 | from-accurate-weighing-to-trusted-data | ✓ | ✓ | ✗ | ✗ |
| 4 | how-to-specify-tank-weighing | ✓ | ✓ | ✗ | ✗ |
| 5 | hydrostatic-vs-electronic-load-cells | ✓ | ✓ | ✓ | ✓ |
| 6 | hydrostatic-weighing-basics | ✓ | ✓ | ✗ | ✗ |
| 7 | hydrostatic-weighing-for-harsh-environments-in-vietnam | ✓ | ✓ | ✗ | ✗ |
| 8 | what-makes-an-environment-harsh-for-weighing | ✓ | ✓ | ✗ | ✗ |
| 9 | why-electronic-load-cells-fail-in-harsh-environments | ✓ | ✓ | ✗ | ✗ |
| 10 | emery-winslow-437-series-bench-scales | ✗ | ✓ | ✗ | ✗ |
| 11 | emery-winslow-hydrostatic-technology | ✗ | ✓ | ✗ | ✗ |

- EN thiếu 2 bài (chỉ có tiếng Việt), ZH thiếu 10/11, JA thiếu 10/11.
- Chưa có trang mục lục bài viết JA và ZH.
- Ở các bài thiếu bản dịch, nút chọn ZH/JA trỏ sang trang `translation-notice` thay vì bài viết thật.

## 3. Đã làm lại

**Thêm mới 24 trang:**

- 10 bài viết bản **JA** + trang mục lục bài viết JA (`ja/resources/insights/`)
- 10 bài viết bản **ZH** + trang mục lục bài viết ZH (`zh/resources/insights/`)
- 2 bài viết bản **EN** cho 2 bài trước đây chỉ có tiếng Việt:
  `resources/insights/emery-winslow-437-series-bench-scales/` và
  `resources/insights/emery-winslow-hydrostatic-technology/`

Toàn bộ nội dung được dịch đầy đủ từ bản gốc (không tóm tắt, không cắt bớt; giữ nguyên số liệu, thông số, tên riêng Emery Winslow / Hydrostatic™ / HearS), dùng đúng cấu trúc, header, footer và thuật ngữ của các trang JA/ZH/EN hiện có trên trang.

**Cập nhật 26 file hiện có:**

- Cả 44 trang bài viết (11 bài × 4 ngôn ngữ): nút chuyển ngôn ngữ và thẻ `hreflang` đều trỏ đúng sang bài tương ứng ở 3 ngôn ngữ còn lại — không còn trỏ `translation-notice`.
- Mục lục bài viết EN, JA, ZH: bổ sung 2 thẻ bài (437 Series và Emery Winslow Hydrostatic™ Technology) — cả 4 mục lục đều đủ 11 bài.
- Bài `hydrostatic-vs-electronic-load-cells` bản JA/ZH: các link trong bài và link "Technical insights" ở footer nay trỏ sang bản JA/ZH tương ứng.
- `sitemap.xml`: thêm 24 URL mới; mọi URL bài viết có đủ alternate EN/VI/ZH/JA.
- `assets/search-index.json`: thêm 24 mục (216 → 240) để tìm kiếm trên trang thấy đủ các bài mới.

## 4. Kiểm tra sau khi sửa (tự động, trên toàn bộ file)

- 11/11 bài × 4/4 ngôn ngữ đều có trang thật. ✔
- Nút chuyển ngôn ngữ + `hreflang` của 44 trang bài: đủ 4 bản, link sống, không còn `translation-notice`. ✔
- Mọi link trong nội dung các trang mới đều trỏ tới file tồn tại. ✔
- Mục lục 4 ngôn ngữ: mỗi mục lục đủ 11 bài. ✔
- Sitemap và search-index: đủ 44 URL bài viết. ✔

## 5. Lưu ý ngoài phạm vi "bài viết"

Các trang **không thuộc mục Bài viết** — trang sản phẩm (Emery Winslow, vật tư điện), trang giải pháp (HearS Solutions, Weighing Solutions) và trang pháp lý (privacy, terms, warranty…) — hiện vẫn còn **43 trang EN chưa có bản JA/ZH** (bản VI đã có đầy đủ theo slug tiếng Việt). Ở các trang đó, nút ZH/JA vẫn trỏ `translation-notice` như thiết kế hiện tại của trang. Nếu cần, có thể dịch bổ sung các trang này ở đợt tiếp theo.
