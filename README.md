<p align="center"><img src=".github/assets/banner.png" alt="DailySaku" width="100%"></p>

<p align="center"><a href="https://dailysaku.github.io/DailySaku/"><img src="https://img.shields.io/badge/live-GitHub%20Pages-7c3aed" alt="GitHub Pages"></a> <a href="#"><img src="https://img.shields.io/badge/PWA-installable-4c1d95" alt="PWA"></a> <a href="#lisensi"><img src="https://img.shields.io/badge/license-TBD-lightgrey" alt="License"></a></p>

# DailySaku — Landing Page

Landing page resmi dan halaman legal DailySaku. **Live:** https://dailysaku.github.io/DailySaku-id/ · **Aplikasi:** https://dailysaku.github.io/DailySaku/

<p align="center"><img src=".github/assets/mockup.png" alt="Mockup DailySaku" width="260"></p>


## Isi

- `index.html` — landing page (fitur, cara kerja, keamanan)
- `privacy.html` — Privacy Policy
- `terms.html` — Terms of Service
- `cookie.html` — Cookie Policy
- `contact.html` — kontak (GitHub Issues)

## Menjalankan lokal

```bash
git clone https://github.com/DailySaku/DailySaku-id.git
cd DailySaku-id
python3 -m http.server 8000
```

## Arsitektur

HTML statis tanpa framework dan tanpa script pihak ketiga, di-hosting GitHub Pages. Semua CTA menaut ke aplikasi di repo [DailySaku](https://github.com/DailySaku/DailySaku).

## Roadmap

- [x] Aplikasi web + PWA offline
- [x] Backup Google Drive opsional
- [x] Landing page + halaman legal
- [x] APK Android uji pertama
- [ ] Login Google native di Android
- [ ] Kunci PIN PBKDF2 + enkripsi lokal
- [ ] Rilis Play Store

## Kontribusi

Baca [CONTRIBUTING.md](CONTRIBUTING.md). Laporkan bug lewat Issues, jangan sertakan data keuangan pribadi.

## Lisensi

Lisensi belum dipilih pemilik (placeholder). Seluruh hak dilindungi sampai lisensi resmi ditambahkan.

<p align="center">© 2026 DailySaku Team</p>
