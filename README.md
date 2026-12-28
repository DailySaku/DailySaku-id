<p align="center"><img src=".github/assets/banner.png" alt="DailySaku — patokan jatah harian dari sisa uang tercatatmu" width="100%"></p>

<p align="center"><a href="https://github.com/DailySaku/DailySaku-id/actions/workflows/ci.yml"><img src="https://github.com/DailySaku/DailySaku-id/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <a href="https://dailysaku.github.io/DailySaku-id/"><img src="https://img.shields.io/badge/live-GitHub%20Pages-6D28D9" alt="Landing page di GitHub Pages"></a> <a href="https://dailysaku.github.io/DailySaku/"><img src="https://img.shields.io/badge/aplikasi-PWA-5B21B6" alt="Buka aplikasi DailySaku (PWA)"></a> <a href="#lisensi"><img src="https://img.shields.io/badge/license-MIT-6D28D9" alt="License"></a></p>

# DailySaku — Landing Page

Landing page resmi dan halaman legal DailySaku. **Live:** https://dailysaku.github.io/DailySaku-id/ · **Aplikasi:** https://dailysaku.github.io/DailySaku/

## Unduh aplikasi Android

[![Unduh APK DailySaku v1.0.2](https://img.shields.io/badge/Unduh%20APK-Android%20v1.0.2-6D28D9?style=for-the-badge&logo=android&logoColor=white)](https://github.com/DailySaku/DailySaku-app/releases/download/v1.0.2/DailySaku-v1.0.2.apk)

**[⬇ Unduh APK langsung (rilis resmi v1.0.2)](https://github.com/DailySaku/DailySaku-app/releases/download/v1.0.2/DailySaku-v1.0.2.apk)** · [Lihat halaman rilis](https://github.com/DailySaku/DailySaku-app/releases/tag/v1.0.2)

> APK rilis resmi bertanda tangan (signed) dengan login Google native untuk backup Drive, dibagikan di luar Play Store. Android 8+, izinkan instal dari sumber ini bila diminta; unduh hanya dari rilis GitHub resmi DailySaku.

<p align="center"><img src="https://github.com/DailySaku/DailySaku/raw/HEAD/.github/assets/mockup.png" alt="Mockup contoh ilustrasi DailySaku, angka contoh bukan data nyata" width="260"></p>

<p align="center"><em>Mockup contoh ilustrasi — angka bukan data nyata. Jatah aman adalah perkiraan patokan dari sisa uang tercatat, bukan jaminan uang cukup sampai akhir bulan; setoran tabungan tercatat sebagai pengeluaran.</em></p>


## Isi

- `index.html` — landing page (fitur, cara kerja, keamanan data)
- `privacy.html` — Kebijakan Privasi
- `terms.html` — Syarat Layanan
- `cookie.html` — Kebijakan Cookie
- `contact.html` — Kontak (GitHub Issues)

## Menjalankan lokal

```bash
git clone https://github.com/DailySaku/DailySaku-id.git
cd DailySaku-id
python3 -m http.server 8000
```

## Arsitektur

HTML statis tanpa framework dan tanpa script pihak ketiga, di-hosting GitHub Pages. Font Plus Jakarta Sans tertanam lokal (subset sama seperti aplikasi) dan tiap halaman memasang CSP meta ketat. CTA utama menaut ke aplikasi di repo [DailySaku](https://github.com/DailySaku/DailySaku); tautan APK Android  menaut ke Releases repo [DailySaku-app](https://github.com/DailySaku/DailySaku-app/releases).

## Roadmap (repo landing & legal)

- [x] Landing page + halaman legal (privasi, syarat, cookie, kontak)
- [x] Font tertanam lokal + CSP meta di semua halaman
- [ ] Gambar Open Graph khusus landing
- [ ] Halaman panduan pasang PWA & APK Android
- [ ] Tangkapan layar aplikasi asli menggantikan mockup contoh

## Kontribusi

Baca [CONTRIBUTING.md](CONTRIBUTING.md). Laporkan bug lewat Issues, jangan sertakan data keuangan pribadi.

## Lisensi

Proyek ini berlisensi [MIT](LICENSE). Nama dan logo DailySaku adalah milik DailySaku Team.

<p align="center">© 2026 DailySaku Team</p>
