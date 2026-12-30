# Finora

Aplikasi catatan keuangan pribadi. Dibuat karena males buka Excel tiap mau nyatet pengeluaran.

Web-nya di [kamunanay.github.io/Finora](https://kamunanay.github.io/Finora/), APK-nya di tab [Releases](../../releases).

---

## Kenapa bikin ini

Awalnya cuma iseng bikin web app buat nyatet jajan harian. Lama-lama kepikiran buat bungkus jadi APK biar bisa dibuka kayak aplikasi biasa, bukan buka browser dulu. Sekalian belajar bikin WebView wrapper + GitHub Actions.

Kalau ada yang kepake, silakan. Kalau nemu bug, kabarin aja.

---

## Fitur

Yang udah jalan:

- Catat pemasukan & pengeluaran, ada kategori + catatan
- Bisa punya beberapa akun (misal: pribadi, usaha, tabungan)
- Target tabungan dengan progress bar
- Anggaran bulanan
- Statistik pengeluaran per kategori + arus kas 7 hari terakhir
- Kalender buat lihat transaksi per tanggal
- Export JSON (backup) dan CSV (buat Excel)

Yang agak "wah":

- **Scan struk pake kamera**. Foto struk belanja atau slip gaji, nanti otomatis keisi nominal + catatan + kategorinya. Ini pake OCR.space di belakang layar.
- **Tema ada 10**, dari terang sampe item. Bisa ganti font juga.
- **Dark mode** ikut settingan Android.
- **Fullscreen**. Status bar transparan, konten sampe ke pinggir layar.

---

## Yang belum / catatan

- Data cuma disimpan di HP (localStorage). Kalau clear data app atau uninstall, data ilang. Makanya ada tombol Export JSON — pake itu buat backup.
- Scan struk butuh internet (karena manggil OCR.space). Kalau offline, input manual aja.
- OCR kadang salah baca angka. Selalu cek ulang nominal sebelum simpan.
- Belum ada sync antar device. Rencana nanti kalau sempet.
- Belum ada login. Ini emang sengaja — biar simpel dan data tetep di tangan user.

---

## Install APK

Belum ada di Play Store. Install manual:

1. Buka tab [Releases](../../releases)
2. Download `app-debug.apk`
3. Di HP: Settings → Security → **Install unknown apps** → izinin buat File Manager atau Chrome
4. Tap file APK-nya → Install
5. Buka app-nya

Butuh Android 7 ke atas. Kalau HP-nya Android 8+, icon app bakal otomatis ikut bentuk launcher HP (bulat, kotak tumpul, dll — namanya adaptive icon).

---

## Yang dipake buat bikin ini

- **HTML + CSS + vanilla JS** buat web-nya. Gak pake framework biar enteng.
- **Cloudflare Worker** buat proxy OCR.space, sekaligus rotasi API key biar gak gampang kena limit.
- **OCR.space** sebagai OCR engine (gratisan, 25rb request/bulan per key).
- **Android WebView** buat wrapper APK-nya.
- **GitHub Actions** buat build APK otomatis tiap push ke `main`.

---

## Build sendiri

Kalau mau modif atau build ulang:

```bash
git clone https://github.com/kamunanay/FinoraAPK.git
cd FinoraAPK

# butuh Python + Pillow buat generate ikon
pip install pillow
python make_icons.py
python add_adaptive_icons.py

git add .
git commit -m "update"
git push
