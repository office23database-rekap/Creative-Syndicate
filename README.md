# Outlet 23 Creative Report (GitHub Pages)

Tampilan aplikasi Creative Report Outlet 23 × Creative Syndicate. Data tetap disimpan di Google Sheet lewat Google Apps Script.

## Isi folder
| File | Fungsi |
|---|---|
| `index.html` | Tampilan aplikasi |
| `config.js` | **Satu-satunya file yang perlu diedit**: alamat web app Apps Script |
| `manifest.json` | Nama dan ikon aplikasi saat di-install di HP/laptop |
| `sw.js` | Membuat aplikasi bisa di-install dan cepat dibuka |
| `icons/` | Ikon aplikasi |

## Langkah singkat
1. Di Apps Script: tempel **Code.gs** versi terbaru → Terapkan → Kelola deployment → Edit → Versi baru → Terapkan. Salin URL `.../exec`.
2. Upload semua file ini ke repository GitHub (termasuk folder `icons`).
3. Edit `config.js`, tempel URL `.../exec`.
4. Settings → Pages → Branch `main` / `(root)` → Save.
5. Buka `https://USERNAME.github.io/NAMA-REPO/`, lalu install ke HP.

## Update tampilan
Ganti `index.html` dengan versi baru, lalu di `sw.js` naikkan versi `outlet23-v1` menjadi `outlet23-v2` (dan seterusnya), supaya HP mengambil versi terbaru.
