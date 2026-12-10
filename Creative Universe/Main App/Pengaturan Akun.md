# Pengaturan Akun

[[Main App]]

Pengguna membuka Pengaturan Akun untuk mengelola profilnya sendiri, melihat aktivitas keamanan, serta memilih bahasa dan tema. User yang memilih divisi di luar Creative dapat langsung membuka Pengaturan Akun setelah onboarding lengkap. Definisi dan sumber atribut ada di Pengelolaan Akun. Pengelolaan akun orang lain dibuka dari dashboard sesuai peran pengelola dan wewenang pada akun target.

## Pembagian view akun (disetujui 10 Desember 2026)

- **My Profile** (/account/): melihat informasi profil sendiri, termasuk identitas, kontak, divisi, role, dan status akun. Tidak menyediakan aksi edit langsung.
- **Settings** (/account/settings/): mengelola atribut profil yang diizinkan, foto profil, divisi, keamanan, sesi perangkat, riwayat login, tema dan bahasa. Divisi tidak memiliki route tersendiri.

Pembagian view ini berlaku untuk rancangan frontend Main App. Aturan sumber atribut, kepemilikan akun, perubahan divisi, role, dan akses tetap mengikuti Pengelolaan Akun. Catatan implementasi terminal dan pengujian terdahulu tetap menjadi riwayat, bukan kontrak routing terbaru. Detail tampilan mengikuti [[View Pengaturan Akun]].

## Profil

Tampilkan nama lengkap, email, nomor WhatsApp, username, divisi, dan foto profil. Username Doran mengikuti API dan hanya dapat dilihat di halaman ini. Untuk atribut lain, server menentukan kolom yang boleh diubah menurut sumber akun. User non-Creative dapat langsung memilih dan menyimpan divisi non-Creative lain dari katalog di Pengaturan Akun. Perannya tetap User. Pilihan Creative tidak tersedia di pemilih ini. Perpindahan ke Creative dilakukan oleh Manajer Creative Production, SPV Creative Designer, atau Admin. Akses Creative langsung aktif saat perpindahan dan peran yang dipilih tersimpan. Koreksi username lokal mengikuti pengelolaan akun Admin. Username Doran tetap mengikuti sumber.

## Keamanan

| Fitur | Alur |
| --- | --- |
| Sesi perangkat | Pengguna boleh tetap login di maksimal empat perangkat sekaligus. Saat login dari perangkat kelima, pengguna memilih sesi yang akan diakhiri pada alur Login. Tampilkan sesi aktif milik pengguna, sesi saat ini, dan waktu aktivitas terakhir jika tersedia. |
| Riwayat login | Tampilkan 90 hari terakhir untuk login yang terkait dengan akun sendiri. Sertakan waktu, sumber login, hasil, dan label perangkat jika tersedia. Tampilkan Perangkat tidak diketahui untuk label kosong. Audit Admin mengikuti kebijakan tersendiri. |
| Keluar dari semua perangkat | Pertahankan tombol ini di bagian Sesi perangkat. Setelah konfirmasi, cabut seluruh sesi Creative Universe milik pengguna, termasuk sesi saat ini, lalu arahkan pengguna kembali ke Login. |
| Ganti password | Tersedia untuk Admin lokal setelah kata sandi saat ini diverifikasi. Setelah kata sandi berubah, sesi perangkat lain dicabut dan sesi perangkat saat ini diperbarui. Perubahan kata sandi Doran mengikuti sistem Doran. |

Detail sumber login, sesi dan audit mengacu ke Autentikasi dan Sesi.

## Tampilan

Gunakan Bahasa Indonesia untuk rancangan awal. Pilihan tema adalah **Gelap**, **Terang**, atau **Auto**. Tema bawaan Auto mengikuti perangkat. Pilihan tema tersimpan pada akun dan berlaku pada perangkat lain ketika preferensi dimuat. Tambahkan bahasa lain setelah antarmukanya lengkap diterjemahkan.

## Foto profil

Pengguna aktif dapat mengunggah, mengganti, atau menghapus foto sendiri. Terima JPEG, PNG, dan WebP sampai 5 MiB. Pratinjau memperlihatkan foto yang dipilih sebelum disimpan. Editor crop ditunda. Setelah penghapusan berhasil, avatar kembali ke inisial. Akses foto mengikuti konteks tempat avatar tampil. Jika unggahan gagal, foto lama tetap berlaku.

## Alur perubahan dan kebutuhan data

1. Saat halaman dibuka, backend mengambil profil, sesi, riwayat login, dan preferensi milik pengguna yang sedang login.
2. Saat perubahan disimpan, backend memeriksa kepemilikan akun, kolom yang dapat diubah, dan validitas nilai. UI menampilkan hasil simpan untuk bagian yang diubah.
3. Gunakan atribut profil yang sudah dirinci di Pengelolaan Akun. Untuk preferensi, usulkan satu baris per user_id dengan kode_bahasa, tema, dan diperbarui_pada. Gunakan data sesi dan audit yang sudah dirinci di Autentikasi dan Sesi.

## Skenario gagal dan penerimaan

- Jika akun Doran mencoba mengubah username melalui permintaan langsung ke API, sistem menolak perubahan dan username tetap sama.
- Jika foto gagal diunggah, foto lama tetap tampil dan pengguna dapat mencoba lagi.
- Jika satu sesi perangkat dicabut, permintaan berikutnya dari perangkat itu memerlukan login ulang. Jika Keluar dari Semua Perangkat berhasil, aturan itu berlaku untuk semua sesi portal.
- Jika penyimpanan bahasa atau tema gagal, tampilkan status gagal dan pertahankan preferensi terakhir yang tersimpan.

## Alur perubahan profil sendiri

1. Muat profil dan sumber atribut. Tampilkan mana yang bisa disunting dan alasan untuk atribut baca saja seperti username Doran.
2. Validasi nama, kontak dan foto sesuai Pengelolaan Akun. Kembalikan hasil per bagian agar penyimpanan tema atau bahasa tidak menggagalkan perubahan profil yang terpisah.
3. Usulan pergantian foto adalah menahan foto lama sampai unggahan dan perubahan referensi berhasil. Jika gagal, pertahankan foto sebelumnya. Tentukan batas ukuran, format, dan penyimpanan foto lama.
4. Usulan perubahan divisi yang mengubah keanggotaan atau role diproses melalui jalur yang berwenang. Jangan menetapkan akses dari perubahan atribut UI.

## Sesi dan keamanan perangkat

| Bagian | Data dan perilaku |
| --- | --- |
| Perangkat aktif | Tampilkan sesi saat ini, waktu aktivitas, dan label perangkat yang tersedia. Pengguna dapat mengakhiri satu sesi perangkat lain tanpa keluar dari perangkat yang sedang dipakai. |
| Riwayat login | Tampilkan waktu, provider, dan hasil yang aman untuk pengguna. Rincian audit internal mengikuti Autentikasi dan Sesi. |
| Keluar dari semua perangkat | Konfirmasi cakupan, lalu cabut seluruh sesi Creative Universe. Tampilkan halaman login setelah berhasil. Jika gagal, status sesi tidak boleh diklaim berubah. |
| Password lokal | Verifikasi password saat ini, validasi password baru, dan terapkan kebijakan sesi setelah perubahan. Akun Doran mengikuti jalur IT. |
| Tema dan bahasa | Usulan satu preferensi per akun. Auto mengikuti perangkat. Jika preferensi belum dimuat, pakai nilai bawaan dan perbarui setelah penyimpanan berhasil. |

## Pemeriksaan tambahan

Uji penyimpanan dari sesi yang telah dicabut, percobaan mengubah atribut read-only lewat API, unggahan gagal di tengah, penyimpanan preferensi dari dua perangkat, dan permintaan keluar semua perangkat yang diulang. Identitas, preferensi, sesi, dan audit merujuk ke tabel sumber masing-masing.

## Riwayat usulan review Main App

Dasar keputusan berlaku sesuai jawaban pengguna. Catatan usulan berikut berasal dari tahap review sebelumnya. Gunakan aturan profil, keamanan, dan tampilan di atas sebagai acuan.

- **SET-01** — Dasar keputusan: username Doran mengikuti sumber. Setelah onboarding, hanya User non-Creative yang dapat mengubah nama sendiri. Nama anggota Creative tampil sebagai informasi di Pengaturan Akun. Leader dapat mengubahnya melalui pengelolaan profil Creative. Anggota Creative dapat mengubah nomor WhatsApp sendiri. Nomor hanya terlihat oleh pemilik akun dan pengelola yang berwenang atas akun tersebut. Saat menyimpan perubahan nomor, portal memeriksa format tanpa meminta OTP. Semua pengguna aktif boleh mengganti foto profil sendiri dari Pengaturan Akun. Email akun Doran mengikuti sumber. Perubahan divisi mengikuti SET-07. Koreksi username lokal diproses Admin sesuai izin.
- **SET-02** — **Usulan.** Usulan dari Fondasi Portal: email opsional dan WhatsApp dinormalisasi ke format internasional. Mulai dengan validasi format. Pertimbangkan verifikasi jika kontak dipakai untuk pemulihan. Kontak terlihat oleh pemilik dan petugas yang memerlukannya.
- **SET-03** — **Usulan.** terima JPEG, PNG, dan WebP hingga 5 MB sebagai kandidat awal. Avatar bawaan memakai inisial nama profil jika pengguna belum memasang foto. Pengguna dapat menghapus foto sendiri dan kembali memakai avatar inisial. Pratinjau crop masih berupa usulan. Hapus file lama setelah penggantian berhasil dan saat tidak lagi diperlukan. Foto dapat terlihat pengguna lain di tempat yang relevan sesuai izin konteks. Penempatan avatar mengikuti spesifikasi masing-masing fitur.
- **SET-04** — **Usulan.** Usulan dari Fondasi Portal: tampilkan waktu, provider, hasil login, dan label browser atau perangkat jika tersedia. Gunakan label Perangkat tidak diketahui ketika data hilang. Retensi 90 hari masih kandidat yang perlu diperiksa.
- **SET-05** — **Usulan.** pengguna dapat mencabut sesi lain miliknya setelah konfirmasi. Ganti password lokal memerlukan password saat ini. Setelah berhasil, cabut sesi lain dan perbarui sesi yang digunakan, atau minta login ulang jika kebijakan keamanan mengharuskannya.
- **SET-06** — **Usulan.** Bahasa Indonesia sebagai default. Tambahkan bahasa lain jika antarmuka sudah diterjemahkan lengkap. Tema bawaan Auto mengikuti perangkat. Bahasa dan pilihan tema tersimpan lintas perangkat untuk akun yang sama.
- **SET-07** — Setelah onboarding non-Creative, pilihan Creative tidak tersedia di pengaturan divisi sendiri. Manajer Creative Production dan SPV Creative Designer menangani perpindahan ke Creative. Admin tetap berwenang. Perpindahan keluar dari Creative mengikuti hierarki peran anggota. Khusus Manajer, hanya Admin yang dapat memindahkannya. Anggota Creative tidak dapat mengubah sendiri divisinya ke divisi lain. User dapat langsung menyimpan perpindahan antar-divisi non-Creative tanpa persetujuan.

## Atribut yang mengikuti Doran

Keputusan terbaru: untuk akun dengan identitas Doran, username, password, dan email mengikuti Doran dan tidak dapat diubah pengguna maupun Admin melalui Creative Universe. Password Doran tidak disimpan. Saat login berhasil, username dan email valid diperbarui dari respons Doran; jika email bentrok dengan akun lain, nilai sebelumnya dipertahankan dan akun tidak digabung. Nama dan WhatsApp tetap dapat dikelola sesuai izin. Akun yang juga memiliki identitas lokal tetap mengikuti pembatasan atribut Doran.

## Profil dan sesi pengguna

Menu terminal menyediakan Profil saya untuk melihat nama, username, email, WhatsApp, divisi, role, status akun, dan status onboarding. Pengguna dapat memperbarui nama dan WhatsApp setelah onboarding selesai. Endpoint GET dan PATCH /api/auth/account memakai sesi sendiri. POST /api/auth/logout-all mencabut seluruh sesi dan token Creative Universe, termasuk sesi saat ini. Password, username, dan email Doran tetap mengikuti sumber. Pindah divisi tetap memakai alur persetujuan Creative yang sudah ada.

## Pengaturan akun tambahan

Pengaturan akun menyediakan foto profil privat JPEG/PNG/WebP maksimal 5 MB, tema light/dark/auto dan bahasa id yang tersimpan per akun, serta perubahan kata sandi lokal dengan pemeriksaan kata sandi saat ini. Sesi lain dan token dicabut setelah perubahan password lokal. Akun dengan identitas Doran tidak dapat mengubah password melalui Creative Universe. Nilai bawaan id dan auto serta batas foto merupakan pilihan awal untuk review. Terminal menerima path foto dan tidak menyediakan crop. Daftar perangkat aktif, pencabutan per perangkat, dan riwayat login sudah tersedia.

## Perangkat dan riwayat login

Menu Pengaturan akun menyediakan Perangkat aktif dan Riwayat login. Pengguna dapat mencabut sesi perangkat lain berdasarkan ID. Logout tetap dipakai untuk perangkat saat ini. Backend menyimpan metadata di account_device_sessions dan peristiwa autentikasi di auth_audit_events. Riwayat pengguna hanya berisi peristiwa yang dapat dikaitkan dengan akun. Kegagalan Doran yang belum diketahui pemiliknya disimpan tanpa user_id dan tidak tampil pada riwayat pribadi. Sesi sebelumnya didaftarkan saat permintaan privat berikutnya. Batas tidak aktif mengikuti session.lifetime. Retensi audit masih keputusan terbuka.
