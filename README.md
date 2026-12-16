# Panduan Website Commission (VS Code + GitHub Pages)

## Isi Folder
- `index.html` — Halaman website publik yang akan tampil untuk pengunjung.
- `cek-gambar.html` — Alat bantu lokal (buka di browser laptop saja) untuk mengecek ukuran file dan resolusi gambar sebelum dimasukkan ke folder `images/`.
- `images/` — Tempat menyimpan foto profil, wallpaper, dan karya portofolio.

## Cara Edit di VS Code
1. Buka folder ini di **VS Code**.
2. Buka file `index.html`, lalu cari bagian **`KONFIGURASI WEBSITE`** di dalam tag `<script>`.
3. Ubah bagian berikut sesuai punyamu:
   - `penName`, `handle`, `tagline`, `bio`
   - `isCommissionOpen: true` (ubah ke `false` jika sedang tutup)
   - `wallpaperUrl: 'images/wallpaper.jpg'` (jika ingin pakai wallpaper)
   - `googleFormUrl` & `waitlistFormUrl` dengan link Google Form aslimu
   - `CATALOG_TIERS`, `TRACKER_ITEMS`, `PORTFOLIO_ITEMS`, `MERCH_ITEMS`, `WAITLIST_ITEMS`, dan `SOCIAL_LINKS`.

## Cara Publikasi ke GitHub Pages (Gratis)
1. Buat akun GitHub dengan username sesuai *pen name*-mu.
2. Buat repository baru bernama **`penname.github.io`** (ganti `penname` dengan username GitHub-mu), pilih **Public**.
3. Upload isi folder ini (`index.html` dan folder `images/`) ke repository tersebut lewat Git di VS Code atau tombol **Add file → Upload files** di GitHub.
4. Buka menu **Settings → Pages** di repository, pastikan Source diset ke **Deploy from a branch (`main`)**.
5. Tunggu 1–2 menit, dan websitemu sudah aktif di `https://penname.github.io`!
