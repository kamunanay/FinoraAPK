<div align="center">

<img src="icon.png" alt="Finora" width="120" height="120"/>

# Finora

**Catat keuangan, raih target.**

PWA keuangan pribadi yang dibungkus jadi APK Android pakai WebView.

[![Build](https://github.com/kamunanay/FinoraAPK/actions/workflows/build.yml/badge.svg)](https://github.com/kamunanay/FinoraAPK/actions/workflows/build.yml)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Android](https://img.shields.io/badge/Android-7.0%2B-green.svg)](https://developer.android.com)
[![Web](https://img.shields.io/badge/Web-PWA-007aff.svg)](https://kamunanay.github.io/Finora/)

[Web App](https://kamunanay.github.io/Finora/) · [Download APK](../../releases) · [Issues](../../issues)

</div>

---

## Tentang

Awalnya cuma web app buat nyatet pengeluaran harian. Lama-lama pengen bisa dibuka tanpa buka browser dulu, jadi dibungkus jadi APK. Sekalian belajar bikin WebView wrapper sama GitHub Actions.

Semua data disimpan di HP. Gak ada server, gak ada login, gak ada tracking.

---

## Fitur

**Keuangan**
- Catat pemasukan & pengeluaran, ada kategori + catatan
- Beberapa akun dalam satu app (pribadi, usaha, dll)
- Target tabungan dengan progress bar dan riwayat setor
- Anggaran bulanan
- Statistik: pengeluaran per kategori + arus kas 7 hari terakhir
- Kalender transaksi harian
- Export JSON (backup) dan CSV (buat Excel)

**Scan struk**
- Foto struk atau slip gaji pakai kamera, atau upload dari galeri
- Nominal, kategori, dan catatan keisi otomatis dari hasil OCR
- Slip gaji kedeteksi sebagai pemasukan, struk belanja sebagai pengeluaran

**Tampilan**
- 10 tema warna
- 5 pilihan font
- Dark mode ikut settingan Android
- Fullscreen edge-to-edge, aman di notch
- Splash screen
- Adaptive icon (bentuk ikon ikut launcher HP)

**Android**
- Tombol back berfungsi (kembali / keluar)
- Kamera & file picker native
- Terkunci portrait, gak bisa zoom
- Gak ada overscroll glow

---

## Install APK

1. Buka tab [Releases](../../releases)
2. Unduh `app-debug.apk`
3. Di HP: Settings → Security → izinkan install dari File Manager / browser
4. Tap APK → Install

Minimal Android 7.0. Adaptive icon butuh Android 8+, dark mode otomatis butuh Android 10+.

---

## Yang perlu diketahui

- Data cuma ada di HP. Uninstall atau clear data = hilang. Backup pakai Export JSON.
- Scan struk butuh internet (manggil OCR.space).
- OCR kadang salah baca angka. Cek ulang nominal sebelum simpan.
- Belum ada sync antar perangkat.
- Belum ada login — ini sengaja, biar simpel.

---

## Tech stack

| Bagian | Pakai apa |
|--------|-----------|
| Frontend | HTML, CSS, vanilla JS |
| Storage | localStorage + signature |
| OCR proxy | Cloudflare Worker |
| OCR engine | OCR.space API |
| Wrapper | Android WebView |
| Build | Gradle + GitHub Actions |

Alurnya:
