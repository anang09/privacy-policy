# Kebijakan Privasi — Trade Profit AI

**Nama aplikasi:** Trade Profit AI
**Package:** `com.tradeprofit.ai`
**Versi aplikasi:** 1.6
**Pengembang:** Tech Indonesia
**Email kontak:** techindonesia22@gmail.com
**Tanggal berlaku:** 20 Desember 2026
**Terakhir diperbarui:** 20 Desember 2026

Kebijakan Privasi ini menjelaskan bagaimana aplikasi **Trade Profit AI** ("Aplikasi", "kami") menangani data Anda. Aplikasi ini adalah alat bantu analisis pasar dan trading dengan Mode Demo (simulasi/paper trading) dan Mode Real (menghubungkan akun bursa milik Anda sendiri melalui API key). Dengan menggunakan Aplikasi, Anda menyetujui kebijakan ini.

---

## 1. Ringkasan Singkat

- Aplikasi **tidak mewajibkan pendaftaran akun** dan tidak meminta nama, email, nomor telepon, atau kata sandi akun Aplikasi.
- Kami **tidak memiliki server** yang menerima atau menyimpan data pribadi Anda. Data aplikasi tersimpan **lokal di perangkat Anda**.
- API key bursa yang Anda masukkan **tersimpan terenkripsi di perangkat Anda** dan hanya dikirim langsung ke bursa pilihan Anda (Binance, Bybit, OKX, atau Bitget) untuk menjalankan perintah Anda.
- Aplikasi menampilkan **iklan** melalui Google AdMob serta tautan sponsor, yang dapat menggunakan ID iklan perangkat Anda.
- Aplikasi mengambil **data pasar publik** dari penyedia data pihak ketiga.

## 2. Data yang Kami Kumpulkan

### 2.1 Data yang Anda masukkan sendiri

- **API key bursa (Mode Real):** API key, secret key, dan passphrase (khusus OKX dan Bitget) yang Anda masukkan sendiri untuk menghubungkan akun Binance, Bybit, OKX, atau Bitget milik Anda. Lihat Bagian 4.
- **Pengaturan aplikasi:** pilihan Mode Demo/Real, tema tampilan, pengaturan alert/notifikasi (ambang dekat Stop Loss dan target profit), batas nominal order, dan preferensi sejenis.

### 2.2 Data yang dibuat dan disimpan di perangkat

- Saldo, posisi, dan riwayat **Mode Demo (paper trading)**.
- **Log order Mode Real** (simbol, sisi beli/jual, nominal, waktu, dan status order) yang tersimpan lokal di perangkat.
- Data alert dan riwayat notifikasi di dalam aplikasi.

Data pada Bagian 2.1 dan 2.2 disimpan **hanya di perangkat Anda** (penyimpanan lokal aplikasi) dan tidak dikirim ke server kami, karena kami tidak mengoperasikan server untuk Aplikasi ini.

### 2.3 Data yang dikumpulkan pihak ketiga melalui Aplikasi

- **Google AdMob (iklan):** ID iklan Android (Advertising ID/AD_ID), alamat IP, informasi perangkat dan aplikasi, serta data interaksi iklan, untuk menampilkan dan mengukur iklan Banner dan Interstitial. Lihat Bagian 6.
- **Penyedia data pasar:** saat Aplikasi mengambil harga dan grafik pasar publik, penyedia data dapat menerima alamat IP dan informasi teknis permintaan (misalnya jenis perangkat/browser) sebagaimana lazim pada koneksi internet. Lihat Bagian 7.
- **Bursa kripto (Mode Real):** saat Anda menghubungkan API key, bursa menerima kredensial API dan perintah Anda langsung dari perangkat Anda, serta dapat mencatat alamat IP Anda sesuai kebijakan bursa tersebut.

## 3. Data yang Tidak Kami Kumpulkan

Aplikasi tidak mengumpulkan dan tidak meminta:

- Nama, alamat email, nomor telepon, atau identitas pribadi untuk membuat akun Aplikasi.
- Kata sandi akun bursa Anda (Aplikasi hanya memakai API key yang Anda buat sendiri).
- Data lokasi GPS.
- Kontak, foto, berkas, mikrofon, atau kamera.
- Informasi kartu pembayaran atau rekening bank.
- Data kesehatan atau data biometrik.

Aplikasi tidak menggunakan layanan analitik atau pelacakan perilaku pengguna milik kami sendiri.

## 4. API Key Bursa dan Mode Real

- Mode Real **mati secara bawaan** dan hanya aktif setelah Anda memasukkan API key dan menyetujui peringatan risiko.
- API key, secret key, dan passphrase **tersimpan terenkripsi di perangkat Anda** menggunakan Android Keystore (AES-GCM). Kunci tidak ditampilkan lagi setelah disimpan dan **tidak pernah dikirim ke server kami atau pihak lain** selain bursa yang Anda pilih, melalui koneksi HTTPS langsung dari perangkat Anda ke host resmi bursa tersebut.
- Tanda tangan (signature) permintaan API dibuat di perangkat Anda.
- Anda dapat **menghapus API key kapan saja** dari panel API Key di dalam Aplikasi. Menghapus aplikasi juga menghapus data lokal termasuk API key tersimpan.
- Demi keamanan, buatlah API key khusus untuk Aplikasi ini dengan izin **Spot trading saja**, **matikan izin penarikan (withdraw)**, batasi alamat IP bila bursa mendukung, dan jangan pernah membagikan API key/secret Anda kepada siapa pun, termasuk kepada kami. Kami tidak akan pernah meminta API key Anda melalui email, chat, atau media lain.
- Cadangan (backup) data aplikasi ke cloud Android dimatikan untuk Aplikasi ini agar API key tidak ikut tersalin keluar perangkat.

## 5. Data Trading

- **Mode Demo** adalah simulasi dengan saldo virtual. Posisi dan riwayat Demo hanya tersimpan di perangkat dan tidak berhubungan dengan uang asli.
- **Mode Real:** order yang Anda konfirmasi dikirim langsung ke akun bursa Anda. Saldo, posisi, dan riwayat resmi berada di bursa tersebut dan tunduk pada syarat serta kebijakan privasi bursa. Aplikasi hanya menyimpan log order lokal di perangkat Anda.
- Setiap order real memerlukan konfirmasi Anda di dalam Aplikasi. Aplikasi tidak menjalankan order real otomatis tanpa konfirmasi Anda.

## 6. Iklan dan ID Iklan

Aplikasi mengandung iklan:

- **Google AdMob** (Banner dan Interstitial). Google dan mitra iklannya dapat mengumpulkan dan menggunakan ID iklan Android (AD_ID), alamat IP, informasi perangkat, dan data interaksi iklan untuk menampilkan iklan yang relevan, membatasi frekuensi, serta mengukur kinerja iklan, sesuai [Kebijakan Privasi Google](https://policies.google.com/privacy) dan [cara Google menggunakan data dari aplikasi mitra](https://policies.google.com/technologies/partner-sites).
- **Tautan sponsor**, termasuk tombol "Iklan / Sponsor" dan tombol "Buy Me a Coffee" di bagian bawah aplikasi. Tautan ini hanya terbuka di browser eksternal **bila Anda mengekliknya**, dan halaman tujuan dapat menggunakan cookie/teknologi pelacakan sesuai kebijakan penyedia iklan tersebut. Klik bersifat sukarela sebagai bentuk dukungan (tips) dan tidak memberikan keuntungan apa pun di dalam Aplikasi.

Anda dapat mengatur ulang atau menghapus ID iklan, serta membatasi personalisasi iklan, melalui **Pengaturan Android → Privasi → Iklan** (nama menu dapat berbeda menurut perangkat).

## 7. Layanan dan Tautan Pihak Ketiga

Aplikasi terhubung ke layanan pihak ketiga berikut untuk berfungsi. Masing-masing memiliki kebijakan privasi sendiri:

- **Bursa kripto (Mode Real):** Binance, Bybit, OKX, Bitget — koneksi API langsung dari perangkat Anda.
- **Data pasar publik:** Binance (data publik), Yahoo Finance, TradingView (grafik), dan Alternative.me (indeks Fear & Greed), untuk harga, grafik, dan sentimen pasar.
- **Google AdMob** untuk iklan.
- **Penyedia tautan sponsor** untuk tombol sponsor dan "Buy Me a Coffee".

Kami tidak bertanggung jawab atas praktik privasi layanan pihak ketiga tersebut. Kami menyarankan Anda membaca kebijakan privasi mereka sebelum menggunakannya.

## 8. Izin Aplikasi

Aplikasi meminta izin berikut dan hanya menggunakannya untuk fungsi terkait:

- **Internet** — mengambil data pasar, menghubungi bursa, dan memuat iklan.
- **Status jaringan** — memeriksa koneksi internet.
- **Notifikasi** — menampilkan alert saat posisi mendekati Stop Loss atau target profit (diminta saat fitur alert dinyalakan).
- **Getar** — getaran pada alert.
- **ID iklan (AD_ID dan layanan iklan Android)** — digunakan Google AdMob untuk iklan.

Aplikasi tidak meminta izin lokasi, kontak, kamera, mikrofon, atau penyimpanan berkas pribadi.

## 9. Penyimpanan, Keamanan, dan Retensi

- Data aplikasi disimpan lokal di perangkat Anda. API key disimpan terenkripsi dengan Android Keystore.
- Komunikasi dengan bursa dan penyedia data menggunakan HTTPS; lalu lintas teks biasa (cleartext) dimatikan.
- Data lokal dipertahankan selama Aplikasi terpasang, sampai Anda menghapusnya di dalam Aplikasi (misalnya menghapus API key, mereset Mode Demo, atau menghapus log) atau menghapus (uninstall) Aplikasi.
- Karena data berada di perangkat Anda, keamanan perangkat Anda (kunci layar, pembaruan sistem, tidak memasang aplikasi dari sumber tidak tepercaya) sangat penting untuk melindungi data tersebut.

## 10. Hak Anda

Anda dapat setiap saat:

- Melihat dan mengubah pengaturan serta data lokal di dalam Aplikasi.
- Menghapus API key dari panel API Key.
- Mereset data Mode Demo dan menghapus log order lokal.
- Mengatur ulang/menghapus ID iklan dan membatasi personalisasi iklan di Pengaturan Android.
- Menghapus seluruh data Aplikasi dengan menghapus (uninstall) Aplikasi.
- Menghubungi kami melalui techindonesia22@gmail.com untuk pertanyaan tentang kebijakan ini. Karena kami tidak menyimpan data pribadi Anda di server, permintaan akses/penghapusan data pada dasarnya Anda lakukan langsung di perangkat Anda; untuk data di bursa atau Google, hubungi penyedia tersebut.

## 11. Anak-Anak

Aplikasi ini ditujukan untuk pengguna dewasa dan **tidak ditujukan untuk anak di bawah 18 tahun** atau di bawah usia legal untuk trading di wilayah Anda. Kami tidak dengan sengaja mengumpulkan data pribadi anak. Trading kripto berisiko tinggi dan dapat dilarang bagi anak di bawah umur menurut hukum yang berlaku.

## 12. Perubahan Kebijakan

Kami dapat memperbarui Kebijakan Privasi ini dari waktu ke waktu, misalnya bila fitur atau layanan pihak ketiga berubah. Versi terbaru akan diterbitkan pada halaman kebijakan ini dengan tanggal berlaku yang diperbarui. Perubahan penting akan diupayakan untuk diberitahukan melalui Aplikasi atau halaman listing toko aplikasi. Penggunaan Aplikasi setelah perubahan berarti Anda menyetujui kebijakan yang diperbarui.

## 13. Disclaimer Trading — Bukan Nasihat Keuangan

- Aplikasi ini adalah **alat bantu analisis dan eksekusi**, bukan penasihat keuangan, bukan manajer investasi, dan tidak memberikan nasihat keuangan, investasi, pajak, atau hukum.
- Sinyal, skor, strategi, dan analisis di dalam Aplikasi bersifat informasional dan probabilistik. **Tidak ada jaminan profit.** Kinerja masa lalu atau hasil Mode Demo tidak menjamin hasil di masa depan.
- Trading kripto dan aset berisiko tinggi dapat menyebabkan **kerugian sebagian atau seluruh modal Anda**. Harga sangat fluktuatif. Anda bertanggung jawab penuh atas setiap keputusan dan order, termasuk order yang dikirim melalui API key Anda.
- Pastikan penggunaan Aplikasi dan trading sesuai hukum dan peraturan di negara/wilayah Anda. Lakukan riset sendiri (DYOR) dan pertimbangkan berkonsultasi dengan penasihat keuangan berlisensi.

## 14. Kontak

Pertanyaan tentang Kebijakan Privasi ini dapat dikirim ke:

**Tech Indonesia**
Email: techindonesia22@gmail.com

---

## Lampiran: Deklarasi Keamanan Data (Data Safety) Google Play

Bagian ini adalah panduan pengisian formulir **Data Safety** di Google Play Console agar sesuai dengan kebijakan di atas. Bagian ini boleh dihapus dari halaman publik bila diinginkan.

- **Apakah aplikasi mengumpulkan atau membagikan data pengguna yang diwajibkan?** Ya (melalui SDK iklan dan koneksi ke bursa/penyedia data).
- **Jenis data:**
  - *ID perangkat atau ID lainnya (Advertising ID)* — dikumpulkan dan dibagikan ke Google AdMob untuk iklan/pemasaran dan pengukuran; tidak dapat dihapus oleh pengguna dari dalam aplikasi, tetapi dapat diatur ulang/dihapus di Pengaturan Android.
  - *Info keuangan / aktivitas aplikasi terkait trading* — API key dan perintah order dikirim langsung dari perangkat ke bursa pilihan pengguna atas tindakan pengguna sendiri; tidak dikumpulkan oleh pengembang dan tidak disimpan di server pengembang. Nyatakan sesuai petunjuk formulir Play Console saat pengajuan, termasuk pengecualian transfer yang dimulai pengguna (user-initiated transfer) bila berlaku.
  - *Alamat IP dan info teknis permintaan* — dapat diterima penyedia data pasar, bursa, dan jaringan iklan sebagai bagian koneksi internet.
- **Apakah data dienkripsi saat transit?** Ya, melalui HTTPS.
- **Apakah pengguna dapat meminta penghapusan data?** Data lokal dapat dihapus di dalam aplikasi atau dengan uninstall; tidak ada akun dan tidak ada data di server pengembang. Sediakan email kontak pada listing.
- **Mengandung iklan?** Ya — deklarasikan "Contains ads" pada listing Play Store, APKPure, dan Uptodown.
- **Target audiens:** dewasa (18+), bukan anak-anak/keluarga.
