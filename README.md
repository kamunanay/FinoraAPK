<div align="center">

<img src="icon.png" alt="Finora Logo" width="120" height="120"/>

# Finora

**Catat keuangan, raih target.**

Aplikasi keuangan pribadi berbasis web (PWA) yang dibungkus jadi APK Android native dengan WebView, fullscreen edge-to-edge, splash screen, dark mode otomatis, dan OCR struk via kamera.

[![Build Finora APK](https://github.com/kamunanay/FinoraAPK/actions/workflows/build.yml/badge.svg)](https://github.com/kamunanay/FinoraAPK/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Android](https://img.shields.io/badge/Android-7.0%2B-green.svg)](https://developer.android.com)
[![Web](https://img.shields.io/badge/Web-PWA-007aff.svg)](https://kamunanay.github.io/Finora/)

[🌐 Coba Web App](https://kamunanay.github.io/Finora/) · [📦 Download APK](https://github.com/kamunanay/FinoraAPK/releases) · [🐛 Report Bug](https://github.com/kamunanay/FinoraAPK/issues)

</div>

---

## ✨ Fitur

### 📊 Keuangan
- **Catat transaksi** — pemasukan & pengeluaran dengan kategori dan catatan
- **Multi akun** — kelola beberapa akun (pribadi, keluarga, bisnis) dalam satu app
- **Target tabungan** — buat target dengan tenggat, setor berkala, lihat progres
- **Anggaran bulanan** — batas pengeluaran per bulan dengan progress bar
- **Statistik** — grafik pengeluaran per kategori & arus kas 7 hari terakhir
- **Kalender** — lihat transaksi per tanggal seperti buku kas harian
- **Multi mata uang** — format Rupiah dengan pemisah ribuan

### 📷 Scan Struk (OCR)
- **Scan kamera langsung** — arahkan kamera ke struk belanja / slip gaji
- **Upload gambar** — pilih dari galeri / screenshot
- **Auto-fill form** — nominal, kategori, dan catatan terisi otomatis dari teks struk
- **Deteksi tipe** — slip gaji → pemasukan, struk belanja → pengeluaran
- **Kategori otomatis** — berdasarkan kata kunci (makan, bensin, listrik, dll)

### 🎨 Tampilan
- **10 tema warna** — Blue, Indigo, Teal, Green, Amber, Rose, Graphite, Midnight, Obsidian, Neutral
- **5 pilihan font** — System, Serif, Monospace, Rounded, Condensed
- **Dark mode otomatis** — ikut pengaturan Android
- **Fullscreen edge-to-edge** — konten sampai tepi layar termasuk notch
- **Immersive mode** — status bar tersembunyi, swipe dari atas untuk muncul
- **Splash screen** — logo + tagline dengan animasi fade

### 🔒 Keamanan & Data
- **100% lokal** — semua data tersimpan di perangkat, tidak ada server database
- **Signature verification** — data lokal ditandatangani, anti-tamper
- **Export JSON** — backup penuh kapan saja
- **Export CSV** — buka di Excel / Google Sheets
- **Privacy-first** — tidak ada analytics, tidak ada tracking

### 📱 Android
- **Adaptive icon** — otomatis mengikuti bentuk launcher HP (circle, squircle, dll)
- **Kamera native** — permission otomatis
- **File picker native** — pilih gambar via galeri Android
- **Back button handler** — kembali ke halaman sebelumnya / keluar
- **Portrait lock** — tidak rotate
- **No zoom** — UI stabil, tidak bisa pinch zoom
- **No overscroll** — tidak ada glow saat scroll mentok

---

## 🏗️ Arsitektur
