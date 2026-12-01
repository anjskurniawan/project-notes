# Skenario Uji Akun dan Akses

[[Teknis dan Pengujian]]

Bagian dari Creative Universe. Catatan ini merangkum pemeriksaan yang melibatkan login, status akun, role, dan akses modul dalam satu alur. Rincian alur dan skema tetap ada di catatan masing-masing.

## Alur yang perlu diuji

| Skenario | Hasil yang diharapkan | Rincian |
| --- | --- | --- |
| Akun lokal aktif masuk dengan kredensial sah | Sesi diterbitkan dan modul tampil sesuai izin. Akun dummy hanya tersedia selama development. | Autentikasi dan Sesi · Pengelolaan Akun |
| Karyawan masuk melalui Doran untuk pertama kali | ID karyawan dipakai untuk mencocokkan akun, lalu pengguna menyelesaikan onboarding. | Autentikasi dan Sesi · Pengelolaan Akun |
| Dua permintaan masuk pertama tiba bersamaan | Transaksi dan constraint identitas menjaga satu identitas tetap terhubung ke satu akun. | Autentikasi dan Sesi |
| Izin hilang atau akun dinonaktifkan saat sesi berjalan | Permintaan berikutnya ditolak sesuai status atau izin terbaru. Penonaktifan mencabut sesi akun. | Pengelolaan Akun · Peran dan Hak Akses |
| Pengguna membuka URL langsung atau mengganti ID data | Backend memeriksa izin aksi dan cakupan data. | Peran dan Hak Akses · Struktur Portal dan Modul |
| Sesi habis ketika formulir dikirim | Pengguna diminta login ulang. Aksi tulis tidak dikirim ulang otomatis. Jika hasil sebelumnya belum diketahui, cek status sebelum mencoba lagi. | Autentikasi dan Sesi |
| Pengguna masuk di shared hosting lalu membuka ulang URL Sub App | Sesi tetap terbaca sesuai konfigurasi, dan URL langsung menampilkan halaman yang sesuai. | Spesifikasi Teknis (Spesifikasi Teknis dan Deployment) |

## Skenario lintas fitur Main App

| Skenario | Hasil yang diharapkan |
| --- | --- |
| Pengguna luar Creative selesai onboarding | Akses umum diberikan otomatis dan Home tampil sesuai perannya. Permintaan kerja dimulai dari Sub App yang dapat diakses. |
| Pengguna memilih Creative dan belum disetujui | Pengguna dapat melihat status onboarding. Akses khusus Creative belum diberikan. Admin, Manajer, dan SPV dapat meninjau semua permohonan. Lihat Onboarding dan Persetujuan Creative. |
| Pemeriksa menyetujui permohonan Creative | Persetujuan hanya berhasil setelah role dipilih. Setelah disetujui, pengguna masuk ke Home sesuai role. |
| Manajer atau SPV mencoba menetapkan role Manajer atau SPV | Backend menolak penetapan dan permohonan tetap menunggu tindakan Admin. |
| Dua permintaan Admin menetapkan role Manajer atau SPV yang sama saat slot masih kosong | Hanya satu penetapan berhasil. Permohonan lain tetap menunggu karena slot sudah terisi. |
| Pemohon Creative ditolak karena salah memilih divisi atau posisi | Pada login berikutnya, pemohon mengulang onboarding dengan identitas Doran yang sama. Permohonan yang ditolak dihapus. |
| Dua petugas mengambil tiket yang sama | Satu penanggung jawab tercatat. Percobaan kedua tidak membuat penugasan atau percakapan ganda. |
| Pelapor membuka pemberitahuan bahwa tiket mulai diproses | Tujuan mengarah ke tiket atau percakapan terkait sesuai izin. Akun lain tidak mendapat akses hanya dengan mengetahui URL. |
| Pusher gagal saat pesan atau perubahan tiket dibuat | Tindakan utama tetap tersimpan. Pemberitahuan tersedia saat daftar dimuat ulang dan percobaan ulang tidak membuat duplikat. |
| Izin pencakupan tiket atau chat dicabut saat sesi masih aktif | Permintaan berikutnya ke data tersebut ditolak. Pemberitahuan lama tidak memberikan izin tambahan. |
| Anggota keluar dari Creative | Hak Creative ditinjau dan dicabut ketika keanggotaan berakhir. Kebijakan akses umum setelah perubahan mengikuti Pengelolaan Akun. |
| Operator tanpa izin mencoba maintenance atau persetujuan Creative | Backend menolak perubahan, termasuk melalui permintaan langsung. |

Rincian perilaku ada di Help and Support, Pusat Notifikasi, dan Dashboard Admin dan Operasional.

## Verifikasi sesi Admin lokal

Backend baru diuji pada 26 November 2026 melalui tes otomatis SQLite dan HTTP localhost dengan akun fixture. Login menghasilkan 200 dengan profil Admin. GET /api/auth/me menghasilkan 401 sebelum login dan setelah logout. Kata sandi salah menghasilkan 401. Login tanpa CSRF menghasilkan 419, dan logout sah menghasilkan 204. Tes otomatis juga mencakup pembatasan request dan pencabutan role saat sesi aktif.


## Penelusuran hasil

Kaitkan audit autentikasi dan perubahan akses dengan waktu, hasil, serta ID permintaan jika tersedia. Untuk perubahan akses, simpan pelaku dan akun yang terdampak. Simpan alasan kegagalan dalam bentuk kode agar penelusuran dapat dilakukan tanpa mencatat password, API key, atau token sesi.

## Prasyarat uji

- Kontrak Doran dan cara mengenali akun yang sudah tidak aktif telah dikonfirmasi. Autentikasi dan Sesi
- Status akun serta pihak yang memberi akses awal sudah ditetapkan. Pengelolaan Akun
- Izin dan cakupan data per modul sudah diisi. Peran dan Hak Akses
- Lingkungan uji memakai konfigurasi routing, HTTPS, dan sesi yang akan digunakan saat rilis. Spesifikasi Teknis (Spesifikasi Teknis dan Deployment)

## Implementasi onboarding awal

Pada 26 November 2026, tes API dengan identitas Doran simulasi mencakup pengajuan ganda, validasi role, pembatasan pemeriksa, penolakan dan pengajuan ulang, serta akses umum non-Creative. Suite backend lulus dengan 12 tes dan 93 assertion. Integrasi Doran nyata belum diuji.

## Integrasi login Doran

Tes DoranSessionTest memakai HTTP fake untuk menguji login dan akses onboarding, perubahan username dengan ID sama, pengabaian role dari provider, serta penolakan bila konfigurasi atau ID stabil belum tersedia. Suite lulus 14 tes. Login ke layanan Doran nyata belum diuji.

## Detail pemeriksaan onboarding

GET /api/auth/creative-approvals/{id} menyediakan detail permohonan bagi Admin, Manajer, dan SPV. Untuk permohonan menunggu, sertakan pilihan role sesuai izin pemeriksa dan penanda ketersediaan slot. Hanya Admin melihat pilihan Manajer dan SPV. Permohonan yang sudah diproses mengembalikan daftar pilihan kosong. Backend memeriksa ulang izin, status, dan slot saat keputusan dikirim.

## Data dummy untuk menu terminal

SQLite lokal memuat dummy-creative dengan permohonan #1 berstatus pending saat dibuat, serta dummy-non-creative dengan onboarding completed dan role user. Divisi Non-Creative (Dummy) adalah data uji. Kedua akun menyimulasikan identitas Doran dan tidak memiliki kredensial login. Gunakan Admin lokal melalui php artisan onboarding:review untuk meninjau permohonan Creative. Akun non-Creative langsung memperoleh akses umum dan tidak masuk antrean persetujuan.

## Uji login Doran dari terminal

Terminal menyediakan pilihan Admin lokal dan Doran. Sesi Doran dapat membuka Sesi saya, Onboarding saya, dan Keluar. Pada lingkungan lokal DORAN_SUBJECT_FIELD memakai id untuk pengujian. Login Doran nyata, baca onboarding, dan logout sudah diuji melalui HTTP dengan salinan SQLite. Stabilitas id dan katalog divisi resmi masih perlu dikonfirmasi sebelum produksi.

## Pemilihan divisi dari terminal

Menu terminal memakai kunci pilihan divisi-<id> (misalnya divisi-1). Backend menerima ID angka dari pilihan itu. Verifikasi mencakup dua entri katalog dan regresi HTTP 422 karena nama divisi sebelumnya terbaca sebagai ID 0.

## Status akses akun

Admin lokal dapat menangguhkan atau mengaktifkan kembali akun lain dari Detail akun melalui PATCH /api/auth/local/accounts/{id}/access. Kirim access_status dan reason. Aksi memerlukan konfirmasi di terminal. Perubahan dicatat secara atomik dan status onboarding serta role dipertahankan. Sesi lama ditolak pada permintaan berikutnya dan pengguna perlu login kembali setelah pengaktifan.

Menu terminal mendukung Pindah divisi untuk pengguna Doran dan dari Detail akun oleh Admin lokal. Creative membuat permohonan menunggu persetujuan serta mengakhiri role aktif. Divisi non-Creative menetapkan role User. Jika ada permohonan menunggu, perubahan ditolak. Selesaikan penanganan penugasan aktif sebelum integrasi modul kerja.

## Pengelolaan akun melalui terminal

Admin lokal dapat mengelola role, mencabut semua sesi, memberi atau mencabut izin assessment.hrd untuk role User, mereset password identitas lokal, mengoreksi nama/email/WhatsApp atau username lokal, serta membaca riwayat tindakan dari Detail akun. Semua perubahan meminta alasan. Username Doran mengikuti sumber. Pencarian daftar akun mendukung nama/username dan filter akses, role, onboarding, serta divisi. Creative memerlukan persetujuan sebelum role Creative diberikan. Admin sendiri dan role Admin dilindungi dari perubahan role atau reset melalui jalur ini.

## Izin Sub App

Pengelolaan izin tambahan di terminal berada di Detail akun → Izin Sub App → Creative Space → Assessment HRD. Pemberian dan pencabutan tetap memakai permission assessment.hrd pada user_permissions. Izin ini hanya untuk akun dengan role User dan tidak mengubah role utama. Pilihan izin Sub App lain ditambahkan setelah kebutuhannya ditetapkan.

## Atribut yang mengikuti Doran

Keputusan terbaru: untuk akun dengan identitas Doran, username, password, dan email mengikuti Doran dan tidak dapat diubah pengguna maupun Admin melalui Creative Universe. Password Doran tidak disimpan. Saat login berhasil, username dan email valid diperbarui dari respons Doran; jika email bentrok dengan akun lain, nilai sebelumnya dipertahankan dan akun tidak digabung. Nama dan WhatsApp tetap dapat dikelola sesuai izin. Akun yang juga memiliki identitas lokal tetap mengikuti pembatasan atribut Doran.

## Hierarki perubahan role

Perubahan atau pencabutan role setelah onboarding mengikuti hierarki. Admin dapat mengelola role akun lain, termasuk Admin lokal. Manajer dapat mengelola SPV, Creative Agent, dan User. SPV dapat mengelola Creative Agent dan User. Setiap pemeriksa hanya memilih role di bawah wewenangnya, kecuali Admin yang dapat mengelola Admin lain. Role diri sendiri tidak diubah melalui jalur ini. Role Creative tetap memerlukan persetujuan onboarding dan slot Manajer/SPV tetap diperiksa. Penetapan awal Manajer atau SPV saat persetujuan onboarding tetap dilakukan Admin.

## Profil dan sesi pengguna

Menu terminal menyediakan Profil saya untuk melihat nama, username, email, WhatsApp, divisi, role, status akun, dan status onboarding. Pengguna dapat memperbarui nama dan WhatsApp setelah onboarding selesai. Endpoint GET dan PATCH /api/auth/account memakai sesi sendiri. POST /api/auth/logout-all mencabut seluruh sesi dan token Creative Universe, termasuk sesi saat ini. Password, username, dan email Doran tetap mengikuti sumber. Pindah divisi tetap memakai alur persetujuan Creative yang sudah ada.

## Pengaturan akun tambahan

Pengaturan akun menyediakan foto profil privat JPEG/PNG/WebP maksimal 5 MB, tema light/dark/auto dan bahasa id yang tersimpan per akun, serta perubahan kata sandi lokal dengan pemeriksaan kata sandi saat ini. Sesi lain dan token dicabut setelah perubahan password lokal. Akun dengan identitas Doran tidak dapat mengubah password melalui Creative Universe. Nilai bawaan id dan auto serta batas foto merupakan pilihan awal untuk review. Terminal menerima path foto dan tidak menyediakan crop. Daftar perangkat aktif, pencabutan per perangkat, dan riwayat login sudah tersedia.

## Perangkat dan riwayat login

Menu Pengaturan akun menyediakan Perangkat aktif dan Riwayat login. Pengguna dapat mencabut sesi perangkat lain berdasarkan ID. Logout tetap dipakai untuk perangkat saat ini. Backend menyimpan metadata di account_device_sessions dan peristiwa autentikasi di auth_audit_events. Riwayat pengguna hanya berisi peristiwa yang dapat dikaitkan dengan akun. Kegagalan Doran yang belum diketahui pemiliknya disimpan tanpa user_id dan tidak tampil pada riwayat pribadi. Sesi sebelumnya didaftarkan saat permintaan privat berikutnya. Batas tidak aktif mengikuti session.lifetime. Retensi audit masih keputusan terbuka.

## Verifikasi navigasi terminal

- `node --test tests/Terminal/terminal-menu.test.cjs`: dua tes lulus untuk navigasi, pemilihan, pembatalan, dan pemulihan mode input. `php artisan test` dengan SQLite terisolasi: 44 tes dan 410 assertion lulus.
- Smoke test `creative:terminal` pada ConPTY Windows dan SQLite sementara: login Admin uji, Home → Dashboard Admin → Status operasional, kembali, daftar Messages kosong, penggantian filter notifikasi, dan Ctrl+C. Jalur angka pada prompt login juga lulus ketika input tidak menggunakan TTY.
- Pemeriksaan ini tidak menggunakan akun pengguna atau koneksi Pusher aktif. Alur chat dua akun, unggah file, serta dashboard dengan sesi Doran tidak dicoba secara interaktif. Tidak ada perubahan kontrak API, izin, atau skema.

## Verifikasi pemeriksaan Status Operasional

- `OperationalOverviewTest`: akses tanpa sesi dan bukan Admin lokal ditolak; GET tidak membuat run; POST menautkan hasil dengan Admin; hasil lama ditandai; run ganda ditolak; ambang antrean dan metadata backup tampil tanpa membuka lokasi; respons DORAN simulasi gagal tanpa pengiriman kredensial. Suite Laravel SQLite: 48 tes dan 446 assertion lulus.
- ConPTY Windows dan SQLite terisolasi: pilih Status operasional, lihat keadaan belum diperiksa, pilih Jalankan pemeriksaan sekarang, lihat hasil tersimpan, buka detail riwayat, lalu kembali. Migrasi lokal dan satu event jadwal juga terverifikasi dengan hasil sumber `scheduled` yang dibaca kembali dari SQLite lokal.
- Belum diuji dengan endpoint DORAN nyata, laporan backup operator, atau runner permanen Windows/hosting. Uji ini tidak menjalankan migrasi selain migrasi lokal `service_checks`, tidak mengubah maintenance, dan tidak menjalankan backup atau restore.

## Verifikasi tindakan maintenance lokal

- `OperationalMaintenanceTest` memeriksa penolakan akses tanpa sesi/non-Admin/non-loopback, aksi tak dikenal, konfirmasi, pemulihan, keunikan referensi, konflik lock, dan cleanup tanpa menghapus token yang masih berlaku. Mode maintenance eksternal tidak mendapat jalur override. Suite Laravel lulus 54 tes dan 490 assertion; dua tes navigasi Node juga lulus.
- ConPTY Windows pada salinan backend tanpa konfigurasi privat, SQLite dan storage terisolasi: pembatalan tidak mengubah sistem, maintenance aktif, Admin dapat login kembali ke panel pemulihan, maintenance dinonaktifkan, login baru dinonaktifkan, lalu dipulihkan via CLI. Empat entri audit berhasil diverifikasi.
- Probe awal dengan pengalihan storage melalui variabel lingkungan sempat menulis marker maintenance ke workspace aktif. Marker buatan uji dipulihkan, lalu pengujian diulang pada salinan backend terpisah. Pemeriksaan akhir SQLite aktif: migrasi operasional diterapkan, maintenance nonaktif, login lokal aktif, dan audit uji tidak masuk ke database aktif. Tidak ada pengujian penulisan pada hosting.

## Skenario Help and Support lokal

| Kondisi | Hasil |
| --- | --- |
| Pelapor mengirim form valid dan mengulangi pengiriman | Satu tiket Masuk dan satu peristiwa pembuatan. UUID sama dengan isi berbeda ditolak. |
| User lain membuka detail atau antrean | Detail ditolak dengan 404 dan antrean ditolak dengan 403. |
| Tiga role petugas membuka antrean yang sama | Semua dapat melihat tiket. Petugas pertama mengambil satu penugasan dan satu chat. Klaim petugas lain ditolak. |
| Penyimpanan percakapan gagal saat klaim | Status kembali Masuk dan histori penugasan tidak tercatat. Tiket yang sama dapat diambil setelah pemulihan. |
| Petugas meminta informasi, pelapor membalas, petugas melanjutkan dan menyelesaikan | Status dan catatan tercatat. Pengulangan UUID tidak menggandakan peristiwa atau mengembalikan tiket ke status lebih lama. |
| Petugas lain atau petugas yang kehilangan role mencoba membaca chat | Isi chat tidak tersedia. Setelah tiket selesai, peserta yang masih berwenang bisa membaca arsip dan pengiriman baru ditolak. |
| Pelapor membuka notifikasi tiket | Server memeriksa akses dan membuka detail tiket yang sama. |

## Skenario panel Dashboard Pimpinan

- Manajer melihat daftar Creative Agent dalam cakupannya. SPV hanya dapat melihat Designer pada daftar, hitungan, detail, dan pratinjau Assessment. Jumlah tiket bantuan berlaku sama untuk kedua role.
- ID anggota di luar cakupan atau dengan role dicabut mendapat 404. Akun yang bukan Manajer atau SPV tidak dapat membuka panel.
- Pencarian nama memperlakukan karakter wildcard sebagai teks literal. Data anggota tidak memuat kontak atau skor.
- Periode tanpa rentang keanggotaan mengembalikan daftar kosong. Sumber aktivitas yang belum terhubung mengembalikan status tidak tersedia. Periode tidak valid atau mendatang ditolak.

## Checkpoint uji terminal Dashboard Pimpinan · 30 November 2026

Hasil terminal lokal dengan SQLite terisolasi lulus untuk kedua role. Cakupan uji meliputi persetujuan, antrean bersama, klaim Manajer dan penolakan aksi atau chat bagi SPV yang bukan petugas, pencarian dan riwayat, pembatasan histori Video, sumber Sub App, dan pratinjau Assessment. Doran memakai respons fixture dan Pusher dinonaktifkan pada salinan uji.

## Pengalihan dan pembukaan ulang tiket · 30 November 2026

Uji otomatis pengalihan mencakup permintaan berulang, penolakan pengalihan oleh petugas biasa, penggantian petugas ditangguhkan, pencabutan akses chat sebelumnya, pembukaan ulang dengan satu percakapan, filter antrean, dan penyembunyian catatan internal dari pelapor.

## Uji lampiran laporan dan notifikasi terkait

Tes mencakup unggahan ulang identik, perubahan atau penghilangan lampiran pada UUID yang sama, unduhan berizin, dan penolakan pihak luar. Notifikasi dikelompokkan per target, pesan terbaru dapat dibuka persis, dan status baca berlaku per item. Suite lulus 62 tes dan 692 assertion.

## Pemulihan sinyal dan popup terminal

Tes mencakup broadcast gagal lalu pulih tanpa notifikasi ganda, serta popup chat terbuka yang ditahan sementara status belum dibaca tetap tersedia. Suite lulus 64 tes dan 717 assertion di SQLite. Pusher nyata masih perlu diuji.

## Referensi Messages dan status operasional lokal

Referensi tiket dan persetujuan, ID pengiriman berulang, otorisasi objek saat membaca, serta riwayat status operasional diuji otomatis. Suite lulus 66 tes dan 739 assertion. Backup nyata lokal lolos integrity_check, foreign_key_check, dan pembandingan jumlah user serta migrasi. Doran health berstatus belum dikonfigurasi.

## Checkpoint eksekusi Main App · 30 November 2026

Skrip scripts/verify-main-app-terminal.py menjalankan dua sesi terminal Manajer dan SPV di salinan terisolasi. Kedua petugas mengirim klaim pada tiket yang sama, satu klaim berhasil, dan hanya satu percakapan terbentuk. Setelah role pemenang dicabut, permintaan riwayat chat dari sesi terminal yang masih terbuka mendapat 404. Tes Laravel juga memaksa broadcast gagal, menjalankan retry, dan memeriksa bahwa notifikasi tidak ganda.

## Pemulihan kredensial Admin lokal terakhir · 30 November 2026

Fixture SQLite memverifikasi penolakan ID target lain, kata sandi lama ditolak dan kata sandi baru bekerja melalui API login. Sesi lama ditolak, catatan perangkat dicabut, token dihapus, dan audit menyimpan target, sumber CLI serta hasil tanpa kredensial.

## Konteks tiket dan jalur bantuan API · 30 November 2026

Verifikasi mencakup penolakan referensi tanpa izin, pencabutan akses objek, filter sebelum dan sesudah balasan pelapor, pencarian panduan, serta status umum saat tiket terblokir oleh maintenance. Suite lulus 71 tes dan 808 assertion. Migrasi 000020 diterapkan secara lokal.

## Pemulihan sinyal percakapan dan insiden broadcast

Uji fixture menunda pengiriman pertama sampai scheduler dijalankan, menguji pengulangan tanpa pesan, notifikasi, atau pekerjaan duplikat, lalu memaksa batas retry dan memastikan dua kegagalan membentuk satu insiden yang hanya dapat dibaca Admin. Suite lulus 73 tes dan 834 assertion.

## Paket backup SQLite dan berkas privat

Suite SQLite lulus 74 tes dan 850 assertion. Fixture mencakup foto profil, bukti tiket, dan lampiran chat. Ketiganya terbaca sesuai izin melalui API setelah restore. File yang dirujuk tetapi hilang memblokir backup. Perubahan isi paket memblokir restore. Percobaan pada DB lokal aktif berhasil dengan nol berkas yang dirujuk. Tidak ada restore ke database aplikasi aktif.

## Bukti worker dan simulasi retensi terperinci

Suite lulus 76 tes dan 885 assertion. Worker queue:work --once pada SQLite memproses probe dan mengubah bukti dari unobserved ke observed. Bukti lama menjadi stale. Driver sync menjadi not_applicable. Simulasi retensi membedakan berkas lama yang masih dirujuk dari berkas yatim dan tidak menghapus keduanya.

## Katalog dan kelanjutan tujuan Home API

Uji Home mencakup sesi sebelum onboarding selesai, Assessment HRD tanpa perubahan Home User, perbedaan akses katalog SPV, penolakan jenis tujuan berupa URL, akses dinilai ulang sesudah kepemilikan tiket berpindah, serta resolusi notifikasi yang tidak mengubah status baca. Suite saat ini 77 tes dan 909 assertion.

## Pemulihan sinyal pertama notifikasi

78 tes dan 921 assertion lulus. Simulasi proses berhenti sebelum sinyal pertama mencatat satu pekerjaan dan satu penerima. Percobaan ulang command mengirim sinyal tepat sekali pada fixture. Scheduler Windows sedang Disabled saat audit terbaru.

## Diagnosis integrasi login Doran

Suite 80 tes dan 929 assertion lulus. Fixture membedakan timeout dari HTTP 503 upstream. Keduanya tetap mengembalikan pesan 503 yang aman. Uji nyata melalui API lokal dan database terisolasi menghasilkan HTTP 401 dengan kode audit invalid_credentials. TLS ke host Doran lolos.

## Verifikasi katalog Home dan sesi database

Pada Laravel 10.50.3 dengan SQLite terisolasi, 84 tes dan 978 assertion lulus. Tes katalog mencakup perubahan visibilitas, status nonaktif tanpa aksi buka, penolakan akses endpoint Admin meski entri katalog diberi izin tampil, dan Home tetap tersedia saat katalog gagal dibaca. Tes driver database mencakup login, baca Home menggunakan sesi tersimpan yang dienkripsi, logout, serta penolakan sesi lama. Uji terminal Manajer/SPV dan klaim tiket bersamaan lulus dengan Doran simulasi dan Pusher nonaktif.

## Verifikasi frontend HTML polos · 1 Desember 2026

Chrome melalui Playwright menguji portal lokal dengan SQLite dan sesi database terisolasi. Login Admin dengan kata sandi salah menghasilkan 401, login yang benar menghasilkan 200, sesi bertahan setelah muat ulang, dan akses Home kembali 401 sesudah logout. Login Doran memakai respons provider fixture. Form onboarding menghasilkan status pending, persetujuan Admin mengaktifkan role, dan dashboard Pimpinan dapat dibaca setelah memuat ulang Home.

Verifikasi browser juga mencakup dashboard Admin, simpan dan baca ulang preferensi, kirim pesan dan buka notifikasi dari akun penerima, buat dan baca tiket, serta unggah dan unduh lampiran dengan isi yang sama. Pusher nonaktif pada lingkungan ini. Pencocokan metode dan path mengonfirmasi 66 tindakan pada menu. Suite Laravel lulus 84 tes dan 978 assertion. Lint, TypeScript, dan build statis lulus. Hasil build tidak memuat file CSS.

Login Doran dengan kredensial perusahaan, penerimaan event Pusher, seluruh kombinasi role di browser, dan shared hosting masih memerlukan verifikasi langsung. Uji browser yang menulis data memakai database fixture.

## Verifikasi frontend dengan rute terpisah · 1 Desember 2026

Lint, TypeScript, dan build Next.js lulus. Ekspor menghasilkan 14 halaman HTML portal dan tidak menghasilkan CSS. Chrome melalui Playwright membuka hasil ekspor lewat server berkas statis dengan API Laravel pada origin yang sama. Browser memverifikasi tautan langsung, muat ulang, Back dan Forward, sesi lintas halaman, pengalihan login, pemulihan tujuan setelah onboarding dan persetujuan, penolakan dashboard Admin untuk akun Creative, serta logout. Pengujian memakai SQLite terisolasi dan provider Doran fixture. Konfigurasi shared hosting belum diperiksa.

## Verifikasi login web otomatis · 1 Desember 2026

Suite Laravel lulus 86 tes dan 997 assertion. Pengujian baru mencakup pemilihan sumber dari username, penolakan akun lokal yang ditangguhkan tanpa kontak ke Doran, batas percobaan bersama dengan endpoint lokal eksplisit, dan login Doran fixture yang membuka onboarding. Pengujian Chrome pada ekspor statis memeriksa dua langkah, panel footer, pesan sandi keliru, pengubahan username, login lokal ke Home, dan login PastiSukses simulasi ke onboarding. Pengujian HTTP pada server pengembangan memverifikasi penolakan permintaan login tanpa CSRF.

## Evaluasi halaman fitur tanpa respons mentah · 1 Desember 2026

Build dan lint lulus. Chrome dengan SQLite terisolasi memeriksa profil dan prefill, penyimpanan preferensi, panduan bantuan, pembuatan dan detail tiket, pemilihan akun dari direktori, pengajuan onboarding dan keputusan yang tersimpan di Dashboard Admin, pembukaan notifikasi, Dashboard Pimpinan, pemilihan departemen, dan respons teknis dari halaman Pemeriksaan backend. Home, Profil, Pengaturan akun, Notifikasi, Bantuan, Dashboard Admin, dan Direktori akun diperiksa pada viewport 390 piksel tanpa overflow horizontal.
