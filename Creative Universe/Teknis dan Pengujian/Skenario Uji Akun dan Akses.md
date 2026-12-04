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
| API Doran terganggu saat satu pengguna sudah login dan pengguna lain mencoba masuk | Sesi portal yang sudah berlaku tetap dapat bekerja sesuai izin. Login Doran baru tidak menerbitkan sesi sebelum kredensial berhasil diverifikasi. |
| Pengguna gagal login lalu mengirim tiket melalui Laporkan Kendala Login | Form khusus kendala login dapat dibuka dan dikirim tanpa sesi aktif. Form meminta alamat email dan nomor WhatsApp, tanpa meminta kata sandi. Kontak tersimpan untuk petugas yang berwenang. Setelah tiket diterima, tiket masuk ke antrean Admin untuk penanganan awal dan akses privat pelapor tetap tertahan. |
| Petugas menindaklanjuti tiket kendala login | Petugas menghubungi pelapor secara manual lewat email atau WhatsApp yang diisi. Histori tiket menyimpan kanal, waktu, dan ringkasan tindak lanjut. |
| Admin mengalihkan tiket kendala login ke Manajer atau SPV Design | Tiket tetap memakai ID dan histori yang sama. Penerima menjadi petugas aktif dan dapat memakai kontak tindak lanjut yang diisi pelapor. |
| Pelapor tiket kendala login kemudian berhasil masuk | Tiket tetap tersedia dalam histori petugas berwenang dan tidak muncul di Tiket Saya. Portal tidak menautkan tiket ke akun hanya berdasarkan email atau WhatsApp yang diisi. |
| Pengguna perusahaan atau Admin membuka form Login | Form yang sama menerima username dan kata sandi tanpa pemilih metode. Backend memilih Doran untuk pengguna perusahaan dan jalur lokal untuk identitas Admin lokal. |
| Pengguna menutup semua jendela browser setelah login lalu membuka portal lagi dari profil browser yang sama | Portal tetap mengenali sesi yang masih berlaku. Ulangi dengan sesi yang sudah kedaluwarsa atau dicabut dan pastikan pengguna diarahkan ke Login. |
| Pengguna login di hingga empat perangkat pada akun yang sama | Keempat perangkat dapat membuka portal secara bersamaan. Login sampai perangkat keempat tidak mencabut sesi perangkat lain. |
| Pengguna login dari perangkat kelima saat empat perangkat masih aktif | Setelah kredensial valid, daftar sesi menampilkan nama perangkat dan waktu terakhir aktif. Pengguna memilih sesi miliknya untuk diakhiri. Sesi terpilih berakhir, tiga sesi lain tetap aktif, dan perangkat baru masuk. Jika batal, keempat sesi lama tetap aktif. |
| Pengguna mengakhiri satu sesi perangkat lain dari Pengaturan Akun | Permintaan berikutnya dari perangkat terpilih ditolak. Sesi pada perangkat yang sedang dipakai dan perangkat lain tetap aktif. Pengguna tidak dapat mengakhiri sesi akun lain. |
| Pengguna mengonfirmasi Keluar dari Semua Perangkat di Pengaturan Akun | Seluruh sesi Creative Universe milik pengguna, termasuk perangkat saat ini, dicabut. Perangkat saat ini membuka Login. Permintaan privat berikutnya dari perangkat lain ditolak. |
| Pengguna kembali setelah portal lama tidak dipakai | Pengguna tetap login jika sesi belum dicabut dan batas usia total, jika ditetapkan, belum tercapai. Tidak ada pengalihan ke Login semata-mata karena lama tidak aktif. |
| Doran mengembalikan nama lengkap yang valid saat login untuk onboarding | Form otomatis menampilkan nama dari Doran. Pengguna dapat mengoreksinya dan nama yang dikirim menjadi nama profil. |
| Pengguna mengoreksi nama saat onboarding lalu login lagi dengan nama berbeda dari Doran | Portal tetap menampilkan nama profil yang dikirim pada onboarding. Respons login berikutnya tidak menimpa nama itu. |
| Pengguna yang sudah selesai onboarding mencoba mengubah nama sendiri | User non-Creative dapat menyimpan nama setelah validasi. Anggota Creative hanya melihat nama dan backend menolak perubahan nama sendiri. |
| Pengguna memasukkan nama yang jauh berbeda dari acuan saat onboarding atau edit profil mandiri | Form menampilkan kesalahan pada kolom nama. Backend menolak perubahan. Nama yang sudah tersimpan tetap berlaku, dan pengguna dapat memperbaiki isian. |
| Pengelola berwenang mengoreksi profil User non-Creative setelah perubahan nama resmi | Nama resmi baru dapat disimpan melalui jalur pengelolaan akun meskipun berbeda jauh. Jalur perubahan nama sendiri tetap menolak perubahan dengan perbedaan yang sama. |
| Leader meninjau onboarding lalu mengoreksi profil anggota Creative yang sudah aktif | Persetujuan tidak membutuhkan verifikasi nama. Setelah akun aktif, Leader yang berwenang dapat menyimpan koreksi nama melalui pengelolaan profil Creative tanpa mengisi alasan. Perubahan nama dari Pengaturan Akun sendiri ditolak. |
| Anggota Creative yang sudah aktif mengubah nomor WhatsApp sendiri | Nomor dengan format valid langsung tersimpan tanpa OTP. Nomor berformat salah ditolak dan nomor lama tetap tersimpan. Aksi ini tidak memberi akses edit nama sendiri. |
| Pemilik, pengelola berwenang, dan anggota Creative lain membuka profil anggota | Pemilik dan pengelola yang berwenang dapat melihat nomor WhatsApp. Untuk anggota lain, nomor tidak muncul pada tampilan dan tidak tersedia melalui API profil. |
| Pengguna Creative, non-Creative, atau Admin mengganti foto profil sendiri | Semua pengguna aktif dapat mengganti foto miliknya. Unggahan gagal mempertahankan foto lama. Jalur edit foto sendiri tidak mengizinkan penggantian foto akun lain. |
| Pengguna membuka konteks yang menampilkan avatar pengguna lain | Foto tampil pada konteks yang diizinkan. Pengguna yang tidak berhak membuka konteks tersebut tidak bisa mengambil foto melalui jalur itu. |
| Akun belum memiliki foto profil atau pemilik menghapus fotonya | Avatar menampilkan inisial dari nama profil yang tersimpan. Setelah penghapusan berhasil, avatar tidak lagi menggunakan foto lama. |
| Doran tidak mengembalikan nama lengkap saat login untuk onboarding | Layar awal hanya menampilkan kolom nama lengkap kosong. Setelah nama valid, langkah berikutnya menampilkan pilihan divisi dan kolom nomor WhatsApp. |
| Respons Doran berisi kode divisi yang berbeda dari katalog Creative Universe | Pilihan onboarding tetap berasal dari katalog Creative Universe. Login tidak menambah divisi, mengubah katalog, atau mengganti divisi pengguna berdasarkan kode tersebut. |
| Pengguna Doran mengirim onboarding lengkap dengan divisi di luar Creative | Onboarding selesai, peran User aktif, Home terbuka pada sesi yang sama, dan Pengaturan Akun sendiri dapat dibuka. Tidak ada permohonan persetujuan Creative yang dibuat. |
| User aktif mengganti divisinya sendiri dari satu divisi non-Creative ke divisi non-Creative lain yang aktif | Divisi baru langsung tersimpan tanpa persetujuan. Akun tetap memakai peran User dan tidak memiliki pengajuan onboarding baru. |
| User non-Creative yang sudah aktif membuka pengaturan divisi atau mengirim perubahan ke Creative langsung ke API | Pilihan Creative tidak muncul. Backend menolak perubahan dari jalur sendiri dan mempertahankan divisi serta role yang aktif. |
| Manajer, SPV Design, atau Admin memindahkan User aktif ke Creative dengan role yang diizinkan | Akun yang sama mendapat divisi, keanggotaan, dan peran Creative aktif ketika perubahan tersimpan. Permintaan berikutnya melihat akses baru tanpa pengajuan atau persetujuan kedua. |
| Anggota Creative mencoba pindah sendiri ke divisi lain melalui pengaturan atau API | Perubahan divisi sendiri tidak dapat dilakukan. Divisi, keanggotaan dan peran Creative tetap aktif. |
| Peran utama pengguna diubah saat pengguna masih membuka portal pada sesi terpisah | Pengguna langsung masuk ke Home sesuai peran baru tanpa klik, refresh, atau login ulang selama sesinya masih berlaku. Backend segera memeriksa izin baru, termasuk jika tautan halaman peran lama dibuka ulang. |
| Pihak yang berwenang sesuai hierarki memindahkan anggota Creative ke divisi lain saat anggota masih aktif di Doran | Divisi baru tersimpan, keanggotaan dan peran Creative berakhir, dan peran User langsung aktif pada akun yang sama. Permintaan berikutnya memakai akses User. Histori keanggotaan tetap tersimpan. |
| SPV mencoba memindahkan Manajer atau Admin memindahkan Manajer | SPV ditolak oleh UI dan API. Admin dapat menyimpan perpindahan Manajer dan menetapkan hasil sesuai aturan pindah keluar Creative. |
| Admin, Manajer, atau SPV mencoba menangguhkan akun atau membuka penangguhannya | Untuk User biasa, kedua aksi hanya tersedia bagi Admin. Pada akun Creative, hierarki yang sama berlaku untuk kedua aksi. Admin dapat menangani Manajer, Manajer dapat menangani SPV, dan SPV dapat menangani Creative Agent. API menolak tindakan Manajer atau SPV terhadap User biasa serta peran Creative setara atau lebih tinggi. |
| Pihak berwenang mencoba menangguhkan akun tanpa alasan | UI dan API meminta alasan. Status akun tetap sama sampai alasan valid dikirim. Setelah penangguhan berhasil, alasan tersimpan dalam histori. |
| Pengelola menangguhkan akun dengan atau tanpa jadwal akhir | Jika ada jadwal, form menerima tanggal tanpa isian jam. Penangguhan masih berlaku sebelum pukul 08.00 WIB pada tanggal tersebut dan terbuka otomatis mulai pukul 08.00 WIB, termasuk ketika perangkat pengelola atau pengguna memakai zona waktu lain. Tanpa jadwal, penangguhan tetap berlaku sampai dibuka manual. Pembukaan manual juga tersedia sebelum jadwal berakhir. |
| Pemilik akun yang ditangguhkan mencoba login | Kredensial valid menampilkan alasan penangguhan tanpa membuka akses portal. Jika terjadwal, tampilkan tanggal berakhir dan pukul 08.00 WIB. Jika tanpa jadwal, jangan tampilkan waktu berakhir. Kredensial salah tidak menampilkan status, alasan, atau jadwal penangguhan. |
| Doran tidak lagi menerima login pengguna yang resign | Portal menolak login baru lewat Doran tanpa perlu penangguhan manual. Verifikasi respons akun resign pada kontrak Doran. |
| Pihak berwenang mengelola resign anggota Creative | Kelola Resign mengikuti hierarki peran anggota. Untuk Manajer, hanya Admin yang dapat menetapkan status Resign. UI dan API membatasi aksi sesuai wewenang. Histori anggota tetap tersimpan. |
| Pihak berwenang menyimpan status Resign untuk anggota dengan sesi aktif | Status langsung berlaku setelah penyimpanan berhasil. Masa keanggotaan berakhir pada waktu itu dan semua sesi serta akses portal dicabut otomatis. Permintaan privat berikutnya dari setiap sesi ditolak. |
| Mantan karyawan login dengan identitas Doran yang sama sebelum dan sesudah pengaktifan kembali | Sebelum diaktifkan oleh pihak berwenang, login tidak membuka sesi portal walau autentikasi Doran berhasil. Setelah pihak berwenang memilih ulang divisi dan peran lalu mengaktifkan akun, login ulang memakai akun yang sama dengan akses dari pengaturan baru. Histori tetap tersimpan dan sesi lama yang dicabut tidak berlaku. Jika penetapan baru ke Creative, periode aktif baru dibuat tanpa menimpa periode lama. |
| Manajer atau SPV mencoba mengaktifkan mantan Manajer sebagai User | Backend menolak meskipun peran tujuan adalah User. Admin dapat mengaktifkan akun dengan pilihan divisi dan peran yang valid. |
| SPV, Manajer, atau Admin mencoba mengaktifkan kembali mantan SPV sebagai Creative Agent atau User | Backend menolak aksi SPV. Manajer atau Admin dapat mengaktifkan akun yang sama dengan divisi dan peran tujuan yang diizinkan. |
| SPV mengaktifkan kembali mantan Creative Agent | Uji dua pilihan peran, Creative Agent dan User. Keduanya dapat disimpan dengan divisi yang sesuai. Pilihan peran di luar wewenang SPV ditolak. |
| Anggota mencoba menandai resign pada akunnya sendiri | Pengaturan sendiri tidak menampilkan aksi Kelola Resign. Backend menolak aksi terhadap akun sendiri dan permintaan tanpa wewenang. |
| Pengguna memilih Creative dan belum disetujui | Halaman Menunggu Persetujuan menampilkan status dan arahan untuk memberi tahu Leader tanpa menampilkan nama, jabatan, atau kontak personal. Akses khusus Creative belum diberikan. Pengajuan rutin dapat diproses oleh Manajer atau SPV Design tanpa tindakan Admin. Wewenang sistem Admin tetap tersedia. Lihat Onboarding dan Persetujuan Creative. |
| Pengajuan onboarding Creative baru masuk | Manajer dan SPV Design yang aktif menerima notifikasi di portal. Admin tetap dapat membuka antrean. Pengajuan tidak mengirim pemberitahuan melalui kanal di luar portal. |
| Pemohon salah memilih Creative dan pengajuannya masih menunggu | Halaman menampilkan arahan untuk memberi tahu Leader. Pemohon tidak dapat membatalkan permohonan atau mengganti divisi dari halaman tunggu maupun melalui API. Login ulang selama menunggu membuka permohonan yang sama. |
| Pemeriksa menyetujui permohonan Creative saat halaman tunggu terbuka pada sesi pemohon terpisah | Setelah keputusan dan role tersimpan, halaman pemohon otomatis membuka Home sesuai role baru tanpa refresh atau klik. Halaman tetap menunggu apabila penyimpanan keputusan gagal. |
| Pemeriksa menolak permohonan saat halaman tunggu terbuka pada sesi pemohon | Pesan penolakan muncul tanpa refresh. Klik **Home** membuka formulir Login. Setelah masuk lagi dengan akun yang sama, pemohon kembali ke onboarding. |
| Manajer atau SPV mencoba menetapkan role Manajer atau SPV | Backend menolak penetapan dan permohonan tetap menunggu tindakan Admin. |
| Dua permintaan Admin menetapkan role Manajer atau SPV yang sama saat slot masih kosong | Hanya satu penetapan berhasil. Permohonan lain tetap menunggu karena slot sudah terisi. |
| Pengajuan Creative dari onboarding pertama ditolak | Periksa bahwa record pengguna di Creative Universe, identitas Doran yang tersimpan di portal, status onboarding, pengajuan, dan data isian sudah dihapus. Login Doran berikutnya membuat record pengguna baru dan membuka formulir tanpa data pengajuan lama. Jika nama tersedia dari respons login terbaru, formulir dapat mengisinya otomatis. |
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

## Skenario blueprint Help and Support

| Skenario | Hasil yang diharapkan |
| --- | --- |
| Laporan login dikirim dua kali dari upaya yang sama | Satu ID tiket dikembalikan. Respons tanpa sesi berisi konfirmasi dan nomor tiket. Tidak ada akses detail, kontak, atau daftar tiket bagi publik. |
| Tiket login masuk lalu dialihkan | Hanya Admin melihat tiket baru. Setelah pengalihan, pimpinan yang ditunjuk menjadi satu penanggung jawab aktif dan dapat memakai kontak pelapor. Kontak tidak terlihat bagi pimpinan lain. Nomor dan histori tetap sama. |
| Petugas menghubungi pelapor tiket login | Petugas dapat mencatat kanal, waktu, dan ringkasan kontak serta balasan manual. Tidak ada percakapan portal yang dibuka. Setelah pelapor berhasil login, tiket tetap di histori petugas. |
| Dua petugas mengambil tiket biasa bersamaan atau pembukaan chat gagal | Jika berhasil, tepat satu penanggung jawab dan satu chat tersimpan. Jika pembukaan chat gagal, tiket tetap Masuk. |
| Tiket biasa dialihkan, diselesaikan, lalu dibuka ulang | ID tiket dan ID chat konsisten. Petugas lama kehilangan akses chat saat pengalihan. Chat menjadi baca-saja saat selesai dan aktif kembali setelah Admin membuka ulang. Pelapor tidak melihat alasan internal. |
| Retensi arsip diperiksa | Patokan awal adalah 12 bulan dari penyelesaian terakhir. Tiket aktif atau arsip dengan pengecualian tetap tersimpan. Berkas yang masih dirujuk tidak dihapus. |
| Pengajuan tiket login sedang tidak bisa diproses | Layar menampilkan bahwa tiket belum tersimpan, mempertahankan isian yang aman, dan menyediakan petunjuk bantuan. Tidak ada nomor tiket sebelum penyimpanan berhasil. |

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

## Skenario lintas fitur blueprint Main App

| Skenario | Hasil yang diharapkan |
| --- | --- |
| Pengguna membuka daftar aplikasi di Home dan menu Aplikasi dari halaman lain | Daftar memakai katalog dan izin yang sama. Modul yang dinonaktifkan tidak dapat dibuka. Modul yang belum dirilis atau di luar izin disembunyikan. |
| Pengguna membuka tautan privat sebelum login | Setelah login, tujuan dibuka hanya jika onboarding selesai dan izin masih berlaku. Tujuan hilang mengarah ke Home dengan penjelasan. Operasi tulis tidak dikirim ulang. |
| User non-Creative mencoba membuka chat baru atau membalas chat yang sah | Pembukaan chat baru ditolak. Balasan pada chat yang sah berhasil jika izin dan status percakapan masih berlaku. |
| Dua peserta membuka chat yang sama dan salah satunya mengulang pengiriman | Hanya ada satu percakapan per pasangan. ID pengiriman ulang menghasilkan satu pesan. |
| Pengguna mengarsipkan atau membisukan chat | Preferensi berlaku pada pengguna tersebut. Pesan baru yang sah membawa chat kembali dari arsip. Percakapan senyap tetap mencatat notifikasi tanpa popup. |
| Izin pengguna atas percakapan atau lampiran hilang | Pesan dan unduhan diperiksa ulang pada permintaan berikutnya. Data yang sudah di luar cakupan tidak dapat diambil. |
| Koneksi realtime terputus setelah pesan tersimpan | Klien memuat pembaruan dari API setelah reconnect. Pesan dan notifikasi tidak berlipat. |
| Pengguna menandai satu item atau semua notifikasi dibaca | Hanya status baca miliknya yang berubah. Badge tetap memakai total belum dibaca dan dapat diperbarui dari API. |
| Pengguna membuka notifikasi yang objeknya tidak tersedia | Tampilkan keterangan dan navigasi kembali. Detail dari objek yang sudah di luar izin tidak ikut ditampilkan. |
| Pengguna menyimpan tema lalu membuka portal dari perangkat lain | Perangkat lain memuat preferensi akun. Tema Auto menyesuaikan pengaturan perangkat yang dipakai. |
| Admin lokal mengganti kata sandi atau pengguna Doran mencari aksi yang sama | Admin dapat mengganti setelah kata sandi lama valid. Sesi saat ini diperbarui, sesi lain dicabut. Perubahan kata sandi akun Doran mengikuti sistem Doran. |
| Manajer atau SPV membuka panel dan detail yang berada di luar cakupan | Ringkasan dan detail sama-sama mengikuti izin. Data yang belum tersedia tidak tampil sebagai nilai nol. |
| Admin menjalankan aksi operasional lalu respons terputus | Referensi aksi menampilkan dampak dan hasil yang dapat ditelusuri. Percobaan ulang tidak membuat perubahan ganda. Aksi yang memutus jalur pemulihan ditolak. |
| Retensi notifikasi dan audit diperiksa | Notifikasi yang telah dibaca memakai umur sejak waktu dibaca. Penerima lain, data di bawah pengecualian retensi, serta berkas yang masih dirujuk tetap dipertahankan. |

## Skenario blueprint Home User

| Skenario | Hasil yang diharapkan |
| --- | --- |
| User membuka Home tanpa tindakan yang menunggu | Sapaan dan pintasan yang diizinkan tersedia. Panel Perlu Ditindaklanjuti tidak muncul setelah sumber berhasil dimuat. |
| Tiket bantuan milik User membutuhkan balasan | Home menampilkan tindakan yang jelas. Tautannya membuka detail tiket setelah izin diperiksa. |
| Sumber tindakan pada Home gagal dimuat | Home tetap bisa dipakai. Kegagalan dibedakan dari kondisi tanpa tindakan. |

## Skenario blueprint Home Creative Agent

| Skenario | Hasil yang diharapkan |
| --- | --- |
| Creative Agent punya pekerjaan aktif | Home menampilkan pekerjaan dalam cakupan peran dan penugasan, dengan judul, status, dan tindakan berikutnya jika ada. Tautan membuka pekerjaan setelah izin diperiksa. |
| Pekerjaan aktif juga memerlukan aksi yang sama | Home tidak menggandakan item dengan tindakan yang sama pada kedua panel. |
| Creative Agent ingin melihat performa pribadi | Home tetap berfokus pada pekerjaan. Informasi performa tersedia pada halaman detail sesuai izin. |

## Skenario blueprint Home pimpinan Creative

| Skenario | Hasil yang diharapkan |
| --- | --- |
| Manajer dan SPV membuka Home | Keduanya melihat susunan Home ringkas dengan pintasan Dashboard Pimpinan. Jika ada pengajuan Creative yang menunggu, tampilkan indikator singkat. Rincian antrean dan kerja tim dibuka dari dashboard sesuai izin peran. |

## Skenario blueprint Home Admin

| Skenario | Hasil yang diharapkan |
| --- | --- |
| Admin membuka Home saat salah satu layanan sedang terganggu | Home memberi pintasan ke Dashboard Admin. Status gangguan tersedia di dashboard sesuai izin operasional. |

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
