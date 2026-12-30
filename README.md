# Finora

Aplikasi pencatat keuangan pribadi untuk Android. Dibangun sebagai PWA lalu dibungkus jadi APK menggunakan WebView.

Web app: https://kamunanay.github.io/Finora/
APK: unduh dari tab [Releases](../../releases)

---

## Fitur

- Catat pemasukan dan pengeluaran dengan kategori dan catatan
- Multi akun (pribadi, usaha, tabungan, dll)
- Target tabungan dengan progress bar dan riwayat setoran
- Anggaran bulanan per kategori
- Statistik pengeluaran dan arus kas 7 hari terakhir
- Kalender transaksi harian
- Scan struk via kamera atau upload gambar (OCR)
- Export data ke JSON dan CSV
- 10 tema warna, 5 pilihan font
- Dark mode mengikuti sistem Android
- Fullscreen edge-to-edge, adaptif terhadap notch
- Adaptive icon (mengikuti bentuk launcher HP)

---

## Cara Install

1. Buka tab [Releases](../../releases)
2. Unduh file `app-debug.apk`
3. Di HP: Settings → Security → izinkan "Install unknown apps" untuk File Manager atau browser
4. Buka file APK → Install

Minimal Android 7.0 (API 24).

---

## Yang Perlu Diketahui

- Semua data disimpan di perangkat (localStorage). Tidak ada server database.
- Menghapus data aplikasi atau uninstall akan menghilangkan semua data. Gunakan fitur Export JSON untuk backup.
- Scan struk membutuhkan koneksi internet karena memanggil OCR.space API.
- Hasil OCR bisa keliru membaca angka. Selalu periksa nominal sebelum menyimpan.
- Belum ada sinkronisasi antar perangkat.
- Belum ada login. Ini disengaja agar data tetap lokal.

---

## Teknologi

| Komponen | Keterangan |
|----------|------------|
| Frontend | HTML, CSS, vanilla JavaScript |
| Storage | localStorage dengan signature verifikasi |
| OCR Proxy | Cloudflare Worker |
| OCR Engine | OCR.space API |
| Wrapper | Android WebView |
| Build | Gradle + GitHub Actions |

---

## Build Sendiri

Prasyarat: Git, Python 3.8+, akun GitHub.

```bash
git clone https://github.com/kamunanay/FinoraAPK.git
cd FinoraAPK

pip install pillow
python make_icons.py
python add_adaptive_icons.py

git add .
git commit -m "update"
git push
