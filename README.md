# Sahabat Orang Samaria

Aplikasi web (PWA) cerita Alkitab untuk anak: 64 cerita Perjanjian Baru, ayat emas, dan kuis.
Bisa dipasang di layar utama HP dan dipakai tanpa internet.

## Isi repo
- `index.html`: seluruh aplikasi (cerita, ayat, kuis, tampilan)
- `sw.js`: service worker untuk mode offline
- `manifest.webmanifest` dan `icon-*.png`: pengaturan dan ikon aplikasi
- `.github/workflows/pages.yml`: menerbitkan otomatis ke GitHub Pages

## Cara menerbitkan
1. Unggah semua berkas ke repo (cabang `main`).
2. Buka **Settings → Pages**, pada **Source** pilih **GitHub Actions**.
3. Buka tab **Actions** dan tunggu "Terbitkan ke GitHub Pages" selesai (tanda centang hijau).
4. Alamat aplikasi: `https://NAMA-GITHUB.github.io/NAMA-REPO/`

Setiap kali berkas diubah dan di-commit ke `main`, aplikasi terbit ulang sendiri.
Versi cache di `sw.js` diganti otomatis oleh workflow, jadi tidak perlu diubah manual.

## Catatan isi
Teks cerita dan ayat ditulis ulang dengan bahasa anak (parafrase), bukan kutipan persis
terjemahan Alkitab. Sebaiknya dicek oleh guru atau orang yang paham isi Alkitab sebelum dipakai mengajar.
