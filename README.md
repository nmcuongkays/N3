# N3 ドリル — Kanji & Ngữ pháp (web cá nhân)

Web luyện thi JLPT N3: 280 câu Kanji + 89 câu Ngữ pháp, có giải thích chi tiết,
sổ tay tra cứu và nút mở **app Mazii** (scheme `mazii://`). Chạy hoàn toàn tĩnh,
không cần server.

## Nội dung thư mục
- `index.html` — toàn bộ app (dữ liệu nhúng sẵn, chạy offline).
- `manifest.webmanifest`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` — để "Thêm vào Màn hình chính" có icon đẹp.
- `.nojekyll` — báo GitHub Pages phục vụ file tĩnh, không qua Jekyll.

---

## Cách 1 — Up bằng giao diện web GitHub (không cần cài git)

1. Vào https://github.com → **New repository**.
   - Repository name: ví dụ `n3-drill` (hoặc `<tên-user>.github.io` nếu muốn link ngắn).
   - Chọn **Public** → **Create repository**.
2. Ở repo mới, bấm **Add file → Upload files**.
3. Kéo thả **toàn bộ** các file trong thư mục này (kể cả `.nojekyll`) vào, rồi **Commit changes**.
   - Nếu không thấy `.nojekyll` khi kéo thả: bấm **Add file → Create new file**, đặt tên đúng `.nojekyll`, để trống nội dung, Commit.
4. Vào **Settings → Pages**.
   - **Source**: chọn **Deploy from a branch**.
   - **Branch**: `main` — thư mục `/ (root)` → **Save**.
5. Đợi ~1 phút, tải lại trang Pages sẽ hiện link dạng:
   - `https://<tên-user>.github.io/n3-drill/`
   (hoặc `https://<tên-user>.github.io/` nếu repo tên `<tên-user>.github.io`).

## Cách 2 — Up bằng git (dòng lệnh)

```bash
cd n3-site                      # thư mục chứa các file này
git init
git add .
git commit -m "N3 drill web"
git branch -M main
git remote add origin https://github.com/<tên-user>/n3-drill.git
git push -u origin main
```
Rồi bật **Settings → Pages → Deploy from a branch → main / root**.

---

## Dùng trên iPhone (quan trọng)
1. Mở **link GitHub Pages** ở trên bằng **Safari**.
2. Nút **Chia sẻ** (ô vuông có mũi tên) → **Thêm vào Màn hình chính**.
   → Có icon 漢N3, mở toàn màn hình như một app, dùng offline được.
3. Tra từ: **bôi đen chữ tiếng Nhật** → thanh **🔎 Mở Mazii** hiện ở đáy màn hình →
   chạm để mở thẳng **app Mazii** (cần đã cài app; nếu không sẽ có nút Copy để dán vào Mazii).

> Mẹo: nút Mazii dùng scheme `mazii://search?query=...`. Scheme chỉ hoạt động khi trang
> chạy trong trình duyệt thật (Safari qua link GitHub Pages), không chạy trong bản
> xem trước tĩnh của app Files.

## Cập nhật nội dung sau này
Chỉ cần sửa/thay `index.html` rồi upload lại (hoặc `git push`). Pages tự cập nhật.
