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
