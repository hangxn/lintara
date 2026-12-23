# LINTARA

**Satu feed. Semua lintas.**

LINTARA adalah aplikasi web/PWA satu tempat untuk Facebook, Instagram, Threads, dan X: feed gabungan, filter platform, cerita, jelajah media, notifikasi, profil, dan composer sekali tulis untuk banyak platform.

Live target: https://hangxn.github.io/lintara/

## Status jujur v1

Versi ini adalah front-end yang benar-benar berfungsi dengan **data demo dan penyimpanan lokal** (`localStorage`):

- Like, komentar, simpan, bagikan/salin, pencarian, filter, tema, dan posting lokal berfungsi.
- Composer bisa memilih target Facebook/Instagram/Threads/X dan media bawaan.
- **Tidak ada login palsu, tidak ada scraping, dan LINTARA tidak meminta password.**
- Posting asli dan membaca akun asli membutuhkan integrasi **OAuth/API resmi** masing-masing platform dan persetujuan aplikasinya. Tombol platform saat ini membuka situs resmi di tab baru.

## Fitur

- Feed gabungan 4 platform dengan badge platform
- Filter Semua/Facebook/Instagram/Threads/X + pencarian
- Stories, Jelajah, Notifikasi, Profil hangxn
- Composer multi-platform, hitung karakter, pilih aset media, salin draft
- Like/komentar/share/bookmark persisten lokal
- Tema gelap/terang persisten
- PWA: manifest + service worker offline
- Vanilla HTML/CSS/JS, nol dependensi eksternal/CDN
- Semua aset SVG dibuat khusus untuk LINTARA di folder `assets/`

## Jalankan lokal

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

## Roadmap integrasi asli

1. Daftarkan aplikasi developer dan minta review API tiap platform.
2. Implementasikan OAuth resmi (tanpa pernah menyentuh password pengguna).
3. Sinkronkan feed, posting, dan notifikasi lewat API resmi dengan izin pengguna.
4. Tambahkan backend aman untuk token, antrean posting, dan rate-limit.

Dibangun untuk hangxn.
