# HIA_LayoutPlan

Trang xem **Kế hoạch level L61–300** của Hunt It All (Hole Em All): 240 màn, 15 chương, kèm phác layout, goal, bom và đường đi tối ưu ước tính.

## Cấu trúc
| File | Vai trò |
|---|---|
| `index.html` | Trang xem (HTML + CSS + JS trong một file, không cần build) |
| `data.json` | Dữ liệu 240 màn, sinh từ `Level_Story_Plan_L61-300_v26.csv` |
| `img/atlas.webp`, `img/atlas.json` | Ảnh object (goal, đồ phụ) lấy từ Object Catalog, gộp một tấm, ô 96 px, kèm chỉ mục ID → ô |
| `CHANGELOG.md` | Nhật ký thay đổi, hiện ở nút "Nhật ký thay đổi" trên trang |
| `.nojekyll` | Để GitHub Pages phục vụ nguyên file |

## Bật GitHub Pages
1. Push repo lên GitHub.
2. Vào **Settings → Pages**.
3. Source: **Deploy from a branch**, branch `main`, thư mục `/ (root)`.
4. Trang sẽ ở `https://<user>.github.io/HIA_LayoutPlan/`.

## Xem trên máy
Trang đọc `data.json` bằng `fetch`, nên không mở trực tiếp bằng `file://` được. Chạy:
```
python3 -m http.server 8000
```
rồi mở `http://localhost:8000`.

## Cập nhật
Khi có bản mới: thay `index.html` / `data.json`, ghi thêm mục mới ở đầu `CHANGELOG.md` (dạng `## [x.y.z] — YYYY-MM-DD`), rồi commit và push.
