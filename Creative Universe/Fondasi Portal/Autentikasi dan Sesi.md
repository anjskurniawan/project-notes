# Autentikasi dan Sesi

[[Fondasi Portal]]

Autentikasi memverifikasi identitas melalui Doran atau akun lokal. Setelah identitas terverifikasi, sistem menentukan apakah pengguna dapat melanjutkan onboarding, melihat status permohonan, atau masuk ke Home. Izin terhadap fitur dan data diperiksa lagi saat pengguna melakukan tindakan.

## Jalur login

| Sumber | Pengguna | Pemeriksaan |
| --- | --- | --- |
| Doran | Pengguna dengan akun perusahaan. | Backend mengirim permintaan verifikasi ke API Doran. Cocokkan respons yang valid menggunakan sumber Doran dan ID karyawan stabil. Username mengikuti sumber. Password Doran tidak disimpan di Creative Universe. |
| Lokal | Admin yang akun loginnya dikelola pemilik aplikasi. | Backend mencari identitas lokal dan memeriksa hash password. Pemilik aplikasi dapat menyiapkan akun Admin lokal untuk pengujian. Akun uji terbatas pada lingkungan pengujian. |

Pengguna perusahaan masuk melalui Doran. Nama dari respons Doran dipakai untuk isian awal onboarding jika tersedia. Kode divisi dari API Doran tidak digunakan untuk menentukan pilihan divisi atau memperbarui katalog Creative Universe secara otomatis. Pada login setelah onboarding selesai, portal memakai nama profil yang tersimpan. Record pengguna Doran di database Creative Universe merujuk ke identitas Doran dan tidak memiliki kredensial login lokal.

Form Login digunakan bersama tanpa pemilih metode. Backend memilih jalur otomatis dari username. Jika username terdaftar sebagai identitas Admin lokal, gunakan autentikasi lokal. Untuk pengguna perusahaan, gunakan Doran. Gangguan API Doran tidak memindahkan pengguna ke jalur lokal secara otomatis. Pengguna yang sudah login dapat tetap memakai portal selama sesi dan aksesnya masih berlaku. Login Doran baru menunggu API dapat memverifikasi kredensial. Untuk pengguna yang resign, jika Doran tidak lagi menerima login, portal tidak membuat sesi baru. Sesi yang sudah aktif mengikuti masa berlaku normal sebelum status Resign berlaku. Begitu status Resign berhasil disimpan di portal, semua sesi dicabut otomatis dan permintaan privat berikutnya ditolak. Status akses portal tetap diperiksa setelah autentikasi Doran. Pada tahap awal, pihak berwenang menetapkan status Resign di Creative Universe melalui Kelola Resign. Kontrak Doran untuk akun resign masih perlu dikonfirmasi. Identitas dari dua sumber menggunakan pencocokan terpisah meskipun username sama.

## Alur autentikasi

1. Pengguna mengisi kredensial dan mengirim formulir melalui koneksi terenkripsi. Backend memvalidasi input dan menerapkan batas percobaan sesuai kebijakan yang disepakati.
2. Backend memverifikasi kredensial ke sumber yang dipilih. Bedakan kredensial ditolak, gangguan integrasi, dan respons sukses yang identitasnya belum bisa dipakai.
3. Jika identitas valid, cari akun berdasarkan sumber dan ID stabil. Untuk login Doran pertama, buat atau cocokkan akun tanpa menggandakan identitas jika dua permintaan tiba bersamaan. Jika ID stabil hilang atau bertentangan, hentikan proses sampai data diperiksa. Rancangan awal mengasumsikan ID Doran per karyawan tetap dan tidak mencakup alur penautan ulang. Field ID yang memenuhi asumsi tersebut masih perlu diverifikasi dengan kontrak API Doran.
4. Periksa kondisi akun dan onboarding. Akses hanya diterbitkan sesuai tahap pengguna. Sesi setelah autentikasi memakai pengenal baru sebagai usulan agar pengenal pra-login tidak dipakai kembali.
5. Tampilkan halaman tujuan. Permintaan privat selanjutnya tetap memeriksa sesi, kondisi akun, role, dan cakupan data sesuai Peran dan Hak Akses.

## Halaman tujuan dan cakupan sesi

| Kondisi | Tujuan | Cakupan |
| --- | --- | --- |
| Kredensial ditolak atau integrasi gagal | Login | Pengguna dapat membuat tiket khusus kendala login dari layar ini tanpa sesi portal aktif. Gangguan API Doran tidak mencabut sesi portal yang sudah berlaku. |
| Login Doran pertama dan data onboarding belum lengkap | Onboarding | Usulan akses terbatas untuk formulir milik pengguna dan aksi yang diperlukan proses masuk. |
| Permohonan Creative masih menunggu | Menunggu Persetujuan | Akses terbatas untuk status milik pemohon. Endpoint Creative tidak dapat digunakan sebelum persetujuan. |
| Permohonan Creative sebelumnya ditolak | Onboarding saat login berikutnya | Jika pemohon masih di halaman tunggu, pesan penolakan langsung tampil dan tombol **Home** membuka Login. Pada penolakan onboarding pertama, record pengguna Doran di Creative Universe dihapus. Login Doran berikutnya membuat record baru dan membuka formulir tanpa mengambil data pengajuan lama. |
| Onboarding selesai dan akses tersedia, atau akun lokal yang berhak | Home sesuai peran | Sesi aplikasi dapat membuka fitur yang diizinkan. |
| Identitas Doran valid, tetapi akun portal masih berstatus Resign | Login atau informasi status | Sesi baru belum tersedia sampai akun yang sama diaktifkan kembali oleh Manajer Creative Production, SPV Creative Designer, atau Admin. Pengguna kemudian login ulang melalui Doran. |
| Kredensial valid dan akun sedang ditangguhkan | Informasi penangguhan | Tampilkan alasan penangguhan kepada pemilik akun. Jika ada jadwal akhir, tampilkan tanggal dan pukul 08.00 WIB. Portal tidak menerbitkan sesi aktif selagi penangguhan berlaku. Jika kredensial tidak valid, alasan tidak ditampilkan. |
| Akses akun dibatasi atau sesi tidak sah | Login atau informasi status | Permintaan privat ditolak. Pilihan jalur pemulihan mengikuti alasan serta kebijakan pengelolaan akun. |

Perilaku pengajuan dan persetujuan mengacu ke Onboarding dan Persetujuan Creative. Ketika permohonan berubah saat pengguna masih membuka halaman tunggu, status dapat dibaca ulang dari backend. Usulkan pemeriksaan ulang setelah persetujuan sebelum sesi mendapat akses Main App.

## Siklus sesi

| Peristiwa | Perilaku yang diharapkan |
| --- | --- |
| Sesi diterbitkan | Hubungkan sesi ke akun, waktu mulai, aktivitas terakhir, dan waktu kedaluwarsa sesuai kebijakan yang dipilih. |
| Browser ditutup lalu dibuka kembali | Pengguna tetap login pada profil browser yang sama selama sesi masih berlaku dan belum dicabut. |
| Pengguna login dari perangkat lain | Satu akun boleh login bersamaan di maksimal empat perangkat pada rancangan awal. Selama jumlah perangkat aktif masih di bawah batas, login perangkat baru tidak mencabut sesi perangkat lain. |
| Login dari perangkat kelima | Setelah kredensial valid, tampilkan pilihan sesi aktif milik akun. Setiap pilihan menampilkan nama perangkat dan waktu terakhir aktif. Pengguna memilih satu sesi untuk diakhiri sebelum perangkat baru masuk. Jika pengguna batal, login baru tidak dilanjutkan dan sesi yang ada tetap aktif. |
| Portal lama tidak dipakai | Dalam rancangan awal, lama tidak aktif saja tidak mengharuskan login ulang. Pencabutan sesi dan batas usia total sesi, jika ditetapkan, tetap berlaku. |
| Pengguna membuka fitur privat | Periksa sesi dan izin pada backend. Menu yang terlihat dan tautan langsung mengikuti izin yang sama. |
| Pengguna mengelola sesi perangkat | Pengaturan Akun menampilkan sesi miliknya dan menandai perangkat saat ini. Pengguna dapat mengakhiri satu sesi perangkat lain. Sesi saat ini dan sesi lain yang tidak dipilih tetap aktif. |
| Keluar dari perangkat saat ini | Cabut sesi tersebut dan bersihkan sesi browser yang digunakan. Perangkat lain tetap mengikuti kondisi sesinya. |
| Keluar dari semua perangkat | Tombol tersedia di Pengaturan Akun. Setelah konfirmasi, cabut seluruh sesi Creative Universe milik akun, termasuk sesi saat ini, lalu buka Login. |
| Peran utama berubah pada sesi yang masih berlaku | Portal langsung membuka Home sesuai peran baru tanpa refresh manual. Perubahan peran saja tidak mengharuskan login ulang. Backend memakai akses terbaru pada setiap permintaan. |
| Sesi habis atau dicabut saat formulir dikirim | Minta pengguna masuk kembali. Jangan kirim ulang aksi tulis otomatis. Jika hasil sebelumnya belum diketahui, cek status sebelum pengguna mencoba lagi. |

Usulan teknis untuk shared hosting adalah sesi server Laravel dengan cookie aman melalui HTTPS. Tentukan origin frontend dan API serta konfigurasi cookie dan proteksi CSRF sebelum deployment. Output frontend statis hanya memuat konfigurasi publik.

## Pengelolaan kredensial dan audit

- Simpan hash password hanya untuk akun lokal. Perubahan password lokal memeriksa password saat ini. Aturan apakah sesi lain harus dicabut setelah perubahan masih terbuka.
- Tempatkan kredensial integrasi Doran di konfigurasi server. Respons autentikasi yang diteruskan ke frontend hanya berisi data yang dibutuhkan untuk melanjutkan proses masuk.
- Catat hasil dan waktu percobaan login, sumber, kode alasan, ID akun jika diketahui, serta ID permintaan jika diperlukan untuk penelusuran. Jangan mencatat password, API key, token, atau payload lengkap Doran.
- Pisahkan pesan pengguna dari kode alasan internal. Gunakan pesan umum untuk penolakan kredensial dan jelaskan gangguan sementara ketika layanan gagal.
- Pemulihan akun Doran mengikuti jalur IT. Pemulihan akun lokal dan Admin terakhir memerlukan prosedur yang dapat diaudit.

## Kebutuhan data

| Data | Rujukan dan fungsi |
| --- | --- |
| Identitas login | `auth_identities` menyimpan akun, sumber, ID stabil, username, dan hash khusus lokal. Pasangan sumber dan ID sumber unik. |
| Sesi perangkat | `sessions` menyimpan akun, waktu dibuat, aktivitas terakhir, kedaluwarsa, dan pencabutan sesuai mekanisme Laravel yang dipilih. Cakupan akses terbatas perlu dibuktikan oleh pemeriksaan status atau data sesi yang disepakati. |
| Audit autentikasi | `auth_audit_events` menyimpan sumber, hasil, alasan, waktu, dan akun jika diketahui. |
| Status akses | Data onboarding, keanggotaan, dan role diambil dari pemiliknya. Backend memakai kondisi terkini ketika akses diperiksa. |

## Skenario uji

| Skenario | Hasil yang diharapkan |
| --- | --- |
| Kredensial tidak valid atau percobaan login berulang | Akses tidak diberikan. Pesan untuk pengguna tetap umum dan batas percobaan diterapkan. |
| API Doran timeout atau mengembalikan respons tidak lengkap | Tampilkan kondisi sesuai jenis kegagalan. Jangan membuat sesi aplikasi penuh, mengganti jalur login, atau menggandakan akun. |
| Nama atau username Doran berubah dengan ID karyawan yang sama | Akun tetap sama dan riwayatnya tetap terhubung. |
| Dua login pertama tiba bersamaan | Hanya satu identitas Doran terdaftar untuk ID sumber tersebut. |
| Pemohon menunggu mencoba membuka API Creative | Akses ditolak meski sesi terbatas masih hidup. Halaman status tetap dapat diakses. |
| Pengguna keluar dari satu perangkat atau seluruh perangkat | Hanya sesi yang ditargetkan dicabut. Permintaan privat berikutnya dari sesi yang dicabut ditolak. |
| Izin berubah saat sesi masih aktif | Izin terkini dipakai untuk permintaan berikutnya. Situs lama dan tautan lama tidak memberi akses tambahan. |
| Permintaan tulis putus di tengah karena sesi kedaluwarsa | Status operasi dapat diperiksa sebelum pengguna mencoba lagi. |

## Keputusan terbuka untuk review Fondasi Portal

- Kontrak permintaan dan respons Doran, field ID karyawan, kode kesalahan, batas percobaan, serta cara mengetahui perubahan status karyawan.
- Batas usia total sesi serta kapan cabut sesi saat password atau hak akses berubah. Rancangan awal tidak mewajibkan login ulang hanya karena tidak aktif.
- Mekanisme akses terbatas pada onboarding, pergantian sesi setelah persetujuan, origin frontend dan API, serta konfigurasi deployment.
- Informasi perangkat yang dapat diperlihatkan, masa retensi audit, dan prosedur pemulihan akun lokal serta Admin terakhir.

## Usulan dari review Fondasi Portal

Rangkuman berikut masih berstatus usulan. Gunakan ID di Daftar Pertanyaan Fondasi Portal untuk meninjau jawabannya.

- **AUT-01** — Doran sebagai login utama. Sediakan jalur lokal terpisah untuk Admin yang berwenang, dengan dummy hanya di development. Gangguan Doran tidak mengalihkan pengguna ke login lokal.
- **AUT-02** — Gunakan kontrak resmi IT. Minta contoh permintaan dan respons yang disamarkan, metode autentikasi integrasi, field ID karyawan stabil, dan arti kesalahan. Bentuk payload dan nama field menunggu konfirmasi.
- **AUT-03** — Bedakan kegagalan kredensial, identitas tidak lengkap, timeout, dan layanan bermasalah di audit. Kandidat untuk diuji adalah 5 kegagalan per 15 menit per identitas dan sumber jaringan serta timeout 10 detik. Hindari retry otomatis yang menggandakan percobaan.
- **AUT-04** — Periksa saat login dan gunakan pembaruan berkala atau sinyal IT bila tersedia. Admin dapat membatasi akses dan mencabut sesi jika perubahan harus berlaku segera. Kemampuan mendeteksi perubahan tanpa login bergantung pada kontrak IT.
- **AUT-05** — Untuk rancangan awal, tidak ada timeout karena lama tidak aktif. Batas usia total sesi masih terbuka. Batas awal adalah empat perangkat aktif per akun. Cabut sesi saat akun ditangguhkan atau kata sandi lokal direset. Perubahan peran utama mengalihkan pengguna dengan sesi yang masih berlaku ke Home sesuai peran baru. Backend menerapkan izin terbaru.
- **AUT-06** — Berikan sesi terbatas setelah Doran terverifikasi untuk formulir, status sendiri, dan logout. Periksa status pada permintaan privat. Setelah akses disetujui, ganti pengenal sesi sebelum membuka akses Main App. Lihat ONB-02.
- **AUT-07** — Usulkan frontend dan API satu origin jika hosting mendukung. Gunakan HTTPS, cookie sesi Secure dan HttpOnly, serta proteksi CSRF untuk aksi yang mengubah data. Uji konfigurasi di hosting.
- **AUT-08** — Tampilkan waktu, provider, hasil, dan label perangkat atau browser jika tersedia. Kandidat awal retensi 90 hari. Batasi audit detail kepada Admin berwenang. Password, token, dan payload Doran mentah tidak termasuk data riwayat.
- **AUT-09** — Admin berwenang mereset akun lokal lewat prosedur yang diaudit. Siapkan jalur pemulihan khusus Admin terakhir. Akun Doran dirujuk ke IT. Logout semua perangkat mencabut sesi Creative Universe. Pengaruh ke aplikasi Doran lain mengikuti kontrak IT.

## Implementasi sesi Admin lokal

Backend baru menyediakan GET /sanctum/csrf-cookie, POST /api/auth/local/login, GET /api/auth/me, dan POST /api/auth/logout. Permintaan memakai sesi web Laravel. Kedua aksi POST memeriksa CSRF.

Login mencocokkan username sumber local dan hash kata sandi, serta memeriksa role Admin aktif. Login sah meregenerasi sesi dan mengembalikan id, name, username, dan role. Kredensial tidak valid menghasilkan 401. Payload tidak valid menghasilkan 422. Login dibatasi 5 permintaan per menit.

Pemeriksaan sesi tanpa akun menghasilkan 401. Jika role Admin dicabut, pemeriksaan berikutnya menghasilkan 403 dan mengakhiri sesi. Logout berhasil menghasilkan 204 serta membatalkan sesi dan meregenerasi token CSRF.

Verifikasi pada 26 November 2026 meliputi tes otomatis di SQLite in-memory dan permintaan HTTP localhost dengan database uji terpisah. Uji HTTP mencakup penolakan 419 tanpa CSRF, 401 untuk kata sandi salah, login dan profil berhasil, serta 401 setelah logout. Doran dan onboarding masih direncanakan.


## Catatan konfigurasi API Doran

DORAN_API_URL=https://api.doran.id/api/dorangroup/login
DORAN_API_KEY=<diatur di environment privat>

## Implementasi onboarding awal

GET /api/auth/me juga mendukung sesi pemohon Doran pada pengujian. Respons menyertakan onboarding_status dan role hanya setelah onboarding selesai. Saat sesi pertama kali membaca role yang tersedia, pengenal sesi diperbarui. Penerbitan sesi Doran nyata menunggu kontrak integrasi.

## Integrasi login Doran

POST /api/auth/doran/login telah tersedia. URL HTTPS dan kunci API diatur di environment lokal. DORAN_SUBJECT_FIELD masih menunggu konfirmasi path field ID karyawan stabil dalam respons sukses. Endpoint mengembalikan 503 selama konfigurasi ini belum lengkap dan 502 bila respons sukses tidak memuat ID valid. Verifikasi sejauh ini menggunakan respons simulasi.

### Verifikasi langsung Doran · 26 November 2026

Login dengan akun uji Doran ke provider menghasilkan HTTP 200 dan status berhasil. Satu respons sukses memuat status (boolean), message, id, username, password, email, dan kodedivisi (string). Nilai respons tidak dicatat. Field id adalah kandidat provider_subject. Konfirmasi bahwa nilainya stabil dan unik per karyawan sebelum memasangnya pada DORAN_SUBJECT_FIELD. Backend tidak menggunakan, menyimpan, atau meneruskan field password dari respons. Pemeriksaan dilakukan langsung terhadap provider, sehingga sesi Creative Universe dan onboarding nyata masih belum teruji.

## Uji login Doran dari terminal

Terminal menyediakan pilihan Admin lokal dan Doran. Sesi Doran dapat membuka Sesi saya, Onboarding saya, dan Keluar. Pada lingkungan lokal DORAN_SUBJECT_FIELD memakai id untuk pengujian. Login Doran nyata, baca onboarding, dan logout sudah diuji melalui HTTP dengan salinan SQLite. Stabilitas id dan katalog divisi resmi masih perlu dikonfirmasi sebelum produksi.

### Perbandingan aplikasi rujukan Doran · 30 November 2026

Backend `C:\laragon\www\apps` dan backend baru memakai endpoint HTTPS, API key, dan kontrak POST JSON yang sama. API key dikirim pada query dan payload, dengan `from=creative`. Uji langsung melalui layanan `DoranLogin` aplikasi rujukan memberi HTTP 200 dan `status: false`. Backend baru sebelumnya menerima penolakan yang sama dan mengembalikan HTTP 401. Respons uji ini belum mencapai pemeriksaan ID karyawan atau penerbitan sesi. Status akun perlu dikonfirmasi melalui IT.

## Status akses akun

Admin lokal dapat menangguhkan atau mengaktifkan kembali akun lain dari Detail akun melalui PATCH /api/auth/local/accounts/{id}/access. Kirim access_status dan reason. Aksi memerlukan konfirmasi di terminal. Perubahan dicatat secara atomik dan status onboarding serta role dipertahankan. Sesi lama ditolak pada permintaan berikutnya dan pengguna perlu login kembali setelah pengaktifan.

## Atribut yang mengikuti Doran

Keputusan terbaru: untuk akun dengan identitas Doran, username, password, dan email mengikuti Doran dan tidak dapat diubah pengguna maupun Admin melalui Creative Universe. Password Doran tidak disimpan. Saat login berhasil, username dan email valid diperbarui dari respons Doran; jika email bentrok dengan akun lain, nilai sebelumnya dipertahankan dan akun tidak digabung. Nama dan WhatsApp tetap dapat dikelola sesuai izin. Akun yang juga memiliki identitas lokal tetap mengikuti pembatasan atribut Doran.

## Profil dan sesi pengguna

Menu terminal menyediakan Profil saya untuk melihat nama, username, email, WhatsApp, divisi, role, status akun, dan status onboarding. Pengguna dapat memperbarui nama dan WhatsApp setelah onboarding selesai. Endpoint GET dan PATCH /api/auth/account memakai sesi sendiri. POST /api/auth/logout-all mencabut seluruh sesi dan token Creative Universe, termasuk sesi saat ini. Password, username, dan email Doran tetap mengikuti sumber. Pindah divisi tetap memakai alur persetujuan Creative yang sudah ada.

## Pengaturan akun tambahan

Pengaturan akun menyediakan foto profil privat JPEG/PNG/WebP maksimal 5 MB, tema light/dark/auto dan bahasa id yang tersimpan per akun, serta perubahan kata sandi lokal dengan pemeriksaan kata sandi saat ini. Sesi lain dan token dicabut setelah perubahan password lokal. Akun dengan identitas Doran tidak dapat mengubah password melalui Creative Universe. Nilai bawaan id dan auto serta batas foto merupakan pilihan awal untuk review. Terminal menerima path foto dan tidak menyediakan crop. Daftar perangkat aktif, pencabutan per perangkat, dan riwayat login sudah tersedia.

## Perangkat dan riwayat login

Menu Pengaturan akun menyediakan Perangkat aktif dan Riwayat login. Pengguna dapat mencabut sesi perangkat lain berdasarkan ID. Logout tetap dipakai untuk perangkat saat ini. Backend menyimpan metadata di account_device_sessions dan peristiwa autentikasi di auth_audit_events. Riwayat pengguna hanya berisi peristiwa yang dapat dikaitkan dengan akun. Kegagalan Doran yang belum diketahui pemiliknya disimpan tanpa user_id dan tidak tampil pada riwayat pribadi. Sesi sebelumnya didaftarkan saat permintaan privat berikutnya. Batas tidak aktif mengikuti session.lifetime. Retensi audit masih keputusan terbuka.

## Temuan verifikasi backend · 30 November 2026

Probe SQLite membuktikan akses Main App langsung terbuka setelah status onboarding completed, sementara penanda peningkatan sesi masih kosong. Pengenal sesi baru diregenerasi melalui /api/auth/me atau Home. Selaraskan semua jalur masuk dengan AUT-06.

## Pembaruan sesi dan audit divisi · 30 November 2026

Middleware akses sekarang meregenerasi sesi Doran saat permintaan pertama setelah onboarding selesai. Sesi sebelumnya dihapus dan revisi onboarding disimpan pada sesi baru. Akses ke API Notifikasi ikut diuji sebelum dan sesudah persetujuan.

## Pemulihan kredensial Admin lokal terakhir · 30 November 2026

Jika kata sandi Admin lokal terakhir tidak dapat digunakan, operator Windows yang sudah berwenang menjalankan php artisan account:recover-last-local-admin <id> dari backend lokal. Perintah meminta konfirmasi target dan dua kali kata sandi lewat input tersembunyi. Hanya satu Admin lokal aktif tanpa identitas campuran Doran yang memenuhi syarat. Pemulihan mencabut sesi dan token, lalu menyimpan referensi audit. Bila login lokal dimatikan atau portal sedang maintenance, gunakan jalur pemulihan operasional yang sudah ada. Konfirmasi dengan login baru.

## Verifikasi eksternal dan status scheduler · 30 November 2026

Satu percobaan login Doran nyata dikirim melalui API lokal dan akun uji yang diizinkan pada SQLite terisolasi. API login mengembalikan HTTP 503 sehingga identitas, sesi Doran nyata, Home, dan logout belum bisa diverifikasi. Endpoint login terkonfigurasi menggunakan HTTPS, DNS dapat menyelesaikan nama, dan port dapat dijangkau lewat TCP. Pemeriksaan tersebut belum menentukan penyebab 503 pada jalur layanan. Kredensial tidak dicatat.

## Diagnosis integrasi login Doran

Pemeriksaan TLS PHP ke host Doran berhasil dengan verifikasi sertifikat dan hostname. Percobaan ulang login nyata pada SQLite terisolasi menghasilkan HTTP 401 dengan reason_code invalid_credentials dari Creative Universe. Perilaku ini mencakup respons Doran yang tidak memenuhi kriteria login sukses. Akun, sesi, dan Home belum tervalidasi melalui layanan nyata. Backend kini membedakan kegagalan konfigurasi, DNS, TLS, timeout, transport, dan status HTTP gangguan layanan melalui kode audit yang tidak memuat payload atau kredensial.

## Opsi driver sesi database

Migrasi `2026_12_01_000025_create_sessions_table` menyediakan penyimpanan sesi Laravel. `SESSION_DRIVER=file` tetap default. Dengan `SESSION_DRIVER=database`, payload dienkripsi default dan masa tidak aktif tetap mengikuti `SESSION_LIFETIME`. Metadata perangkat dan pencabutan tetap dikelola melalui `account_device_sessions` serta versi sesi akun. Mengganti driver bukan migrasi sesi lama; pengguna perlu login lagi saat perpindahan. Konfigurasi dan kebijakan pemulihan sesi di hosting belum diverifikasi.

## Pemilihan sumber login web

Form web mengirim username dan kata sandi ke POST /api/auth/login. Laravel memakai jalur lokal jika username yang dinormalisasi terdaftar sebagai identitas lokal. Username lain diperiksa melalui Doran untuk akun PastiSukses. Penolakan atau gangguan dari sumber yang dipilih mengakhiri upaya tersebut. Jalur eksplisit tetap digunakan oleh integrasi dan alat operator. Jika username dipakai di kedua sumber, formulir web memilih identitas lokal dan kedua identitas tetap terpisah. Pemeriksaan database pengembangan pada 1 Desember 2026 tidak menemukan benturan tersebut.
