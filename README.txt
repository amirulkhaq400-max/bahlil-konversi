================================================
  TEMPCONVERT - PWA PACKAGE
  Panduan Cepat Jadikan APK
================================================

Paket ini berisi semua file yang kamu butuhkan untuk
menjadikan aplikasi konversi suhu ini sebagai APK
yang bisa di-install di HP Android.

ISI FOLDER:
-----------
- index.html          (aplikasi utama)
- manifest.json       (konfigurasi PWA)
- service-worker.js   (bikin bisa jalan offline)
- icon-192.png        (icon aplikasi kecil)
- icon-512.png        (icon aplikasi besar)
- README.txt          (file ini)


=================================
LANGKAH 1: UPLOAD KE NETLIFY (GRATIS, 2 MENIT)
=================================

Netlify lebih gampang dari GitHub Pages, tinggal drag & drop.

1. Buka: https://app.netlify.com/drop
2. Drag folder "tempconvert-app" ini ke halaman tersebut
   (atau klik "browse to upload" dan pilih semua file)
3. Tunggu sebentar, Netlify akan kasih URL, contoh:
   https://random-name-12345.netlify.app
4. SIMPAN URL ini, kita butuh di langkah berikutnya.

TIPS: Kamu bisa buat akun gratis (opsional) biar
URL-nya tidak hilang. Tanpa akun pun tetap jalan.


=================================
LANGKAH 2: TEST DI HP DULU (OPSIONAL TAPI DISARANKAN)
=================================

1. Buka URL Netlify tadi di browser Chrome HP kamu
2. Aplikasi harus muncul dan jalan normal
3. Tap menu (titik 3) di Chrome → "Add to Home screen"
4. Icon akan muncul di home screen HP kamu
5. Coba buka - harusnya seperti aplikasi asli

Kalau di tahap ini sudah jalan, lanjut ke step 3
untuk dapat file APK asli.


=================================
LANGKAH 3: GENERATE APK PAKAI PWA BUILDER
=================================

1. Buka: https://www.pwabuilder.com
2. Paste URL Netlify kamu di kolom input
3. Klik tombol "Start"
4. Tunggu scanning selesai (harusnya skor tinggi semua)
5. Klik tombol "Package For Stores" di kanan atas
6. Pilih kotak "Android"
7. Klik "Generate Package"
8. Di form yang muncul:
   - Package ID: com.tempconvert.app (atau bebas)
   - App name: TempConvert
   - Signing key: pilih "None" atau "New" (yang None
     lebih cepat, tapi APK tidak ter-sign)
9. Klik "Download"
10. Kamu dapat file ZIP. Ekstrak.
11. Cari file berekstensi .apk di dalamnya


=================================
LANGKAH 4: INSTALL APK DI HP
=================================

1. Transfer file .apk ke HP via:
   - WhatsApp (kirim ke diri sendiri)
   - Google Drive
   - Kabel USB
   - Bluetooth

2. Di HP, buka File Manager, cari file .apk tadi

3. Tap file APK tersebut

4. Kalau muncul "Install blocked":
   Settings → Security → Install unknown apps →
   pilih aplikasi tempat kamu buka APK (misal
   File Manager atau Chrome) → izinkan

5. Tap "Install" → Tunggu → Selesai!

6. Icon TempConvert sudah muncul di home screen HP 🎉


=================================
CATATAN PENTING
=================================

- APK ini unsigned/signed dengan test key, jadi cuma
  bisa untuk pemakaian pribadi. Tidak bisa langsung
  upload ke Google Play Store.

- Untuk Play Store perlu proses tambahan:
  bikin keystore sendiri + upload ke Play Console
  (ada biaya developer $25 sekali bayar).

- Aplikasi sudah bisa jalan OFFLINE setelah dibuka
  sekali (berkat service-worker.js).

- Kalau mau edit tampilan, tinggal edit index.html,
  upload ulang ke Netlify, APK nanti akan auto-update
  saat user buka aplikasi (asal ada internet).


=================================
KALAU ADA MASALAH
=================================

- PWA Builder error "Manifest not found":
  Pastikan file manifest.json ikut ter-upload ke Netlify.

- Icon tidak muncul:
  Pastikan icon-192.png dan icon-512.png ada di folder
  yang sama dengan index.html.

- Install APK ditolak:
  Aktifkan "Install unknown apps" di Settings HP kamu.

- Aplikasi blank putih:
  Coba buka URL Netlify di browser dulu untuk
  memastikan web versi PWA-nya jalan normal.


Selamat mencoba! 🚀
