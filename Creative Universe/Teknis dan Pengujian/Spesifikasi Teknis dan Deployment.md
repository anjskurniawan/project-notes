# Spesifikasi Teknis dan Deployment

[[Teknis dan Pengujian]]

Creative Universe menggunakan frontend dan backend terpisah. Target deployment adalah shared hosting yang pada catatan awal tidak mendukung runtime Node.js.

## Baseline reset stack · 5 Desember 2026

Baseline ini disiapkan di branch `refactor/technology-stack-reset` pada [repositori aplikasi](https://github.com/anjskurniawan/creative-universe-app) untuk review. Catatan kontrak dan pengujian backend sebelum reset tetap menjadi referensi historis. Rilis fondasi ini menyediakan runtime, migrasi native, dan jalur integrasi dasar. Implementasi domain mengikuti PRD, ERD, serta catatan modul aktif.

| Komponen | Versi terkunci atau baseline |
| --- | --- |
| PHP dan Composer | PHP 8.5, diuji pada 8.5.7 dengan Composer 2.10.1 |
| Backend | Laravel Framework 13.45.0 dengan constraint ^13.45, skeleton Laravel 13.11.0 |
| Autentikasi dan broadcast | Sanctum 4.5.0 dan Pusher PHP SDK 7.3.0. Broadcast lokal memakai koneksi log. |
| Node.js dan frontend | Node.js 24 LTS, diuji pada 24.16.0. Next.js 16.5.0 App Router, React 19.3.1, TypeScript 6.0.3. |
| UI dan motion | Tailwind CSS 4.3.5, Headless UI 2.2.10, GSAP 3.15.1, @gsap/react 2.1.2, Three.js 0.187.0 |
| Database | SQLite terpisah `database/creative-universe-dev.sqlite` untuk development dan SQLite in-memory untuk tes. Engine dan versi database cPanel diverifikasi pada akun target. |

### Standar UI dan motion

Headless UI menjadi acuan komponen interaktif yang membutuhkan dialog, menu, listbox, atau kontrol kompleks. Tailwind dan CSS statis mengatur layout, tipografi, spacing, tema, dan keadaan visual. GSAP mengendalikan motion melalui JavaScript atau TypeScript. Gunakan `useGSAP` untuk scope dan cleanup React. Hindari keyframes, animation, transition CSS, dan utilitas Tailwind yang mengaktifkannya.

Hormati preferensi reduced motion, termasuk perubahan preferensi saat komponen masih terbuka. Muat GSAP, integrasi React, dan Three.js hanya pada komponen yang membutuhkannya. Bersihkan tween dan listener saat komponen dilepas. Untuk WebGL, hentikan loop render dan lepaskan renderer, geometri, material, tekstur, serta listener.

### Batas deployment cPanel

- Next.js menghasilkan folder `out/` dengan `output: "export"`. Sajikan berkas statis hasil build menggunakan Apache. Rute dinamis frontend mengekspor daftar path yang diketahui saat build. Node.js dipakai pada tahap build.
- Laravel menangani autentikasi, otorisasi, API, dan data. Document root Laravel hanya mengarah ke `backend/public/`. Tempatkan kode aplikasi dan `.env` di luar document root. Salin konfigurasi dari `.env.example` dan simpan kredensial dan kunci Pusher di konfigurasi server.
- Konfirmasi routing halaman statis dan routing ke Laravel untuk `/api/*`, `/sanctum/*`, serta `/up`. Jika domain frontend dan API berbeda, konfigurasi CORS, domain stateful Sanctum, dan cookie sesuai topologi yang dipilih. Verifikasi PHP 8.5, driver PDO, database, HTTPS, dan pengoperasian worker sesuai lingkungan cPanel. [Deployment Laravel 13](https://laravel.com/docs/13.x/deployment) · [Next.js static exports](https://nextjs.org/docs/app/guides/static-exports).

### Referensi frontend lokal · 3 Desember 2026

Catatan sebelum reset mencatat starter dengan Next.js 16.5.0, Tailwind CSS 4.3.3, dan Headless UI 2.2.10. Lint serta build lulus pada Node.js 24.16.0. Static export pada saat itu masih berupa target.

## Pembagian frontend, backend, dan database

1. **Frontend.** Build Next.js menghasilkan berkas statis untuk UI Struktur Portal dan Modul. Browser mengambil data privat dari API setelah autentikasi.
2. **Backend.** Laravel menjalankan Autentikasi dan Sesi, mengelola Pengelolaan Akun, memeriksa Peran dan Hak Akses, dan menyediakan API modul.
3. **Database dan konfigurasi.** Verifikasi engine, versi, dan dukungan menjalankan migrasi pada hosting. Simpan akses database dan kunci API Doran dalam konfigurasi server.

Tentukan apakah frontend dan API dapat memakai origin yang sama. Keputusan ini memengaruhi konfigurasi sesi dan pemeriksaan deployment.

## Standar implementasi

Standar kerja untuk seluruh Creative Universe. Terapkan pola yang sama di Main App dan Sub App. Contoh nama di bawah menunjukkan konvensi, sementara nama tabel dan kolom yang sudah disepakati mengikuti Katalog Skema Database.

### Penamaan

| Bagian | Aturan | Contoh |
| --- | --- | --- |
| Istilah produk | Pertahankan istilah yang sudah dipakai pengguna. Petakan ke istilah teknis sekali dan pakai konsisten di kode, API, serta skema. | Pengorder Kerja → requester, Creative Designer → designer, SPV Design → design supervisor |
| Folder fitur frontend | Gunakan kebab-case dan nama berdasarkan domain. | odcs, retail-store, form, account-settings |
| Komponen React dan tipe TypeScript | Gunakan PascalCase untuk nama komponen dan tipe. Pakai PascalCase untuk file komponen baru jika belum ada konvensi repo yang berlaku. | TaskDetailPanel.tsx, DesignTaskStatus |
| Fungsi, variabel, dan hook | Gunakan camelCase dan nama yang menjelaskan tindakan atau data. Hook React dimulai dengan use. | submitDesignRequest, pendingRatings, useDesignTasks |
| Kelas PHP | Gunakan PascalCase. Model berbentuk tunggal. Gunakan akhiran sesuai tanggung jawab saat dibutuhkan. | RetailStore, SubmitFormRequest, DesignTaskPolicy |
| Database | Gunakan snake_case. Nama tabel berbentuk jamak. FK menyebut entitas atau perannya. | retail_kv_tasks, assignee_user_id, published_at |
| API | Gunakan prefix modul, resource jamak, dan segmen kebab-case. Aksi workflow memakai nama bisnis yang menjelaskan perubahan. | /api/odcs/design-tasks dan /api/odcs/design-tasks/{id}/accept-brief |
| Status dan izin | Gunakan kode stabil yang terpisah dari label UI. Kelompokkan izin berdasarkan modul, resource, dan aksi. | pending_brief_review tampil sebagai Menunggu Pemeriksaan Brief. Contoh izin adalah odcs.design-tasks.accept-brief. |

Jika repo implementasi sudah punya konvensi yang berbeda, ikuti pola yang konsisten di domain yang dikerjakan. Perubahan konvensi lintas repo dilakukan sebagai pekerjaan tersendiri.

### Struktur dan tanggung jawab

1. Kelompokkan fitur berdasarkan pemilik domain. ODCS mengelola task dan workflow. Form mengelola definisi, versi terbit, dan respons. Retail Store memiliki data toko dan tugas KV. Main App menyediakan layanan bersama seperti autentikasi, notifikasi, dan percakapan.
2. Komponen yang hanya dipakai satu halaman atau fitur tetap dekat dengan fitur itu. Pindahkan ke area bersama ketika pemakaian lintas modul sudah jelas dan kontraknya sama.
3. Frontend menangani tampilan, state input, dan umpan balik. Laravel memeriksa izin, memvalidasi data, menjalankan perubahan status, dan menyimpan hasil. Pakai satu sumber aturan bisnis untuk keputusan seperti kuota revisi, slot role, dan validitas respons Form.
4. Tetapkan kontrak API sebelum menghubungkan UI. Catat field wajib dan opsional, tipe, format waktu, arti status, izin, dan hasil gagal. Filter data sesuai izin sebelum dikirim ke browser. Bedakan data kosong, belum tersedia, dan hasil nol.

### Perubahan data dan proses

- Cocokkan model dan migrasi dengan skema catatan. Gunakan kunci unik, foreign key, dan indeks yang sesuai kebutuhan akses. Untuk data yang sudah ada, rencanakan perubahan bertahap dan backfill bila diperlukan.
- Periksa ulang izin dan status ketika pengguna menjalankan tindakan. Gunakan transaksi untuk tindakan yang harus berhasil bersama, seperti menyetujui onboarding dan menetapkan role.
- Antisipasi permintaan ulang dan tindakan bersamaan. Contohnya, submit ulang membuat satu task atau satu respons, dan satu slot SPV tidak dapat terisi oleh dua persetujuan.
- Pertahankan histori yang diperlukan alur. Versi output dan brief, catatan status, rubrik Assessment, serta definisi Form terbit harus dapat ditelusuri dari data yang memakainya.
- Simpan nilai rahasia di konfigurasi server. Berkas frontend statis hanya memuat konfigurasi publik. Pastikan alur privat dapat berjalan melalui API sesuai target shared hosting.

### Sebelum dan sesudah coding

1. Baca spesifikasi fitur, peran, skema, serta skenario gagal terkait. Periksa juga struktur dan konvensi repo yang dipakai.
2. Tentukan bagian yang perlu berubah, dari entry point sampai penyimpanan. Jika keputusan produk belum jelas dan berdampak pada akses, status, atau data, catat sebagai keputusan terbuka.
3. Verifikasi alur normal dan kegagalan yang relevan lewat entry point fitur. Contohnya izin ditolak, data lama tetap terbaca, request berulang, dan proses yang gagal sebagian. Jalankan lint, type check, tes, atau build yang tersedia dan relevan.
4. Jika implementasi mengubah keputusan, kontrak, atau struktur data, perbarui catatan fitur, tabel di Katalog Skema Database, dan skenario uji yang terdampak pada pekerjaan yang sama.

## Repositori aplikasi

Kode aplikasi Creative Universe tersedia di [creative-universe-app](https://github.com/anjskurniawan/creative-universe-app). Folder kerja lokal berada di `C:\laragon\www\creative-universe-new` dan backend Laravel berada di `backend/`.

Pada 30 November 2026, commit awal `b31239c` terverifikasi di branch `main`. Konfigurasi lokal, database SQLite, dependensi terpasang, dan catatan handoff lokal dikecualikan dari repo. Template konfigurasi tersedia di `backend/.env.example`. Pemeriksaan ini mencakup repositori Git. Aplikasi belum diuji atau di-deploy dalam pekerjaan ini.

README aplikasi dan README Guidebook saling menautkan. Kolom Website di About repositori aplikasi mengarah ke [Creative Universe Guidebook](https://github.com/anjskurniawan/creative-universe-guidebook).

## Pemeriksaan deployment

| Kondisi | Pemeriksaan |
| --- | --- |
| Versi PHP atau ekstensi tidak cocok | Cocokkan runtime web dan CLI dengan kebutuhan Laravel dan migrasi. |
| URL Sub App menghasilkan 404 saat dibuka langsung | Uji path hasil static export dan konfigurasi routing cPanel. |
| Login berhasil tetapi sesi tidak terbaca | Uji domain cookie, HTTPS, CSRF, dan pengaturan origin apabila API memakai origin berbeda. Cookie harus dapat bertahan saat browser ditutup selama sesi server masih berlaku. Mekanisme sesi persisten perlu menyesuaikan keputusan bahwa lama tidak aktif saja tidak meminta login ulang. Sesi Laravel lokal masih menghitung masa tidak aktif sesuai konfigurasi implementasinya. |
| Akun dummy atau konfigurasi privat terbawa ke produksi | Periksa data awal database dan berkas build sebelum rilis. |
| Hak akses berbeda antara UI dan API | Uji akses langsung ke endpoint dengan role yang diizinkan dan yang ditolak. |

## Catatan akses cPanel

Akses cPanel dikelola melalui penyimpanan kredensial privat yang diotorisasi. Jangan menyimpan URL akses administratif, username, password, atau token dalam guidebook maupun Git.

## Kontrak Messages lokal tahap awal

Endpoint sesi web yang sudah tersedia: `GET /api/messages/contacts?search=`, `GET /api/messages/conversations`, `POST /api/messages/conversations` dengan `user_id`, dan `GET|POST /api/messages/conversations/{conversation}/messages`. Pengiriman menerima `body` dan `client_send_id`. Semua endpoint memakai autentikasi, pemeriksaan akses akun dan kelengkapan onboarding; backend memeriksa keanggotaan dan pasangan role. Daftar dan riwayat dipaginasi. Pusat Notifikasi tersedia untuk peristiwa Messages dan onboarding; integrasi objek lain belum tersedia. Lampiran privat percakapan langsung sudah tersedia. WebSocket Messages lokal memakai Pusher Channels. Rincian perilaku dan pengujian tercatat di Percakapan Langsung dan Grup Task.

Polling Messages lokal memakai `GET /api/messages/conversations/{conversation}/messages?after_id={id}`: ID harus integer >= 0, respons `data` berurutan menaik maksimal 100 pesan. Permintaan ini menjalani middleware dan pemeriksaan anggota yang sama dengan riwayat. Terminal memeriksa setiap tiga detik dan menyimpan cursor selama percakapan terbuka; skema database tidak berubah.

## Pusher Channels lokal

Messages lokal menggunakan Pusher Channels dengan event privat tanpa isi pesan, otorisasi sesi pada `/broadcasting/auth`, dan pengambilan isi lewat API setelah event. Konfigurasi menggunakan variabel `BROADCAST_DRIVER`, `PUSHER_APP_ID`, `PUSHER_APP_KEY`, `PUSHER_APP_SECRET`, dan `PUSHER_APP_CLUSTER`; nilainya tidak ditulis di vault. Worker terminal membutuhkan Node.js yang menyediakan WebSocket bawaan. Belum ada antrean retry untuk event yang gagal diterbitkan.

Pada pemeriksaan Composer setelah penambahan SDK Pusher, enam advisory dilaporkan untuk `laravel/framework` 10.50.3. Kesesuaian masing-masing advisory dengan konfigurasi dan rencana pembaruan versi Laravel masih harus dianalisis.

### API pelengkapan Messages lokal

`GET /api/messages/conversations` menerima `search` dan `archived`; respons memuat `unread_count`, `is_archived`, dan `is_muted`. `PATCH /api/messages/conversations/{id}/preferences` mengubah arsip/senyap milik sendiri, `POST /api/messages/conversations/{id}/read` menerima `message_id`. Upload multipart `POST /api/messages/conversations/{id}/attachments` menerima `file`, `client_send_id`, dan `body` opsional. `GET /api/messages/conversations/{id}/media` menampilkan media dan `GET /api/messages/conversations/{id}/attachments/{attachment}` mengunduh file privat. Batas implementasi file 20 MiB masih harus dibandingkan dengan konfigurasi server deployment.

## Pembaruan langsung hasil permohonan Creative

Saat halaman Menunggu Persetujuan terbuka, portal otomatis membuka Home setelah backend mengonfirmasi persetujuan dan role aktif. Jika ditolak, panel yang masih terbuka langsung menampilkan pesan penolakan dan tombol **Home** menuju Login. Mekanisme pengiriman sinyal masih terbuka.

Pusher dapat dipertimbangkan untuk memberi sinyal privat kepada pemohon setelah keputusan persetujuan atau penolakan tersimpan. Untuk persetujuan, sinyal dapat memicu pembacaan ulang status dari backend sebelum pengalihan. Untuk penolakan, mekanisme teknis harus bisa menyampaikan hasil ke halaman tunggu walaupun record pengguna dan sesi terkait sudah dihapus atau tidak bisa dipakai lagi. Rancangan penyerahan hasil serta penanganan koneksi terputus masih terbuka.

## API Pusat Notifikasi lokal

`GET /api/notifications?unread=1` memuat daftar berpaginasi dan `unread_count`; `POST /api/notifications/{id}/read`, `POST /api/notifications/read-all`, dan `POST /api/notifications/{id}/open` menangani baca serta pemeriksaan target. Semua memakai sesi, status akun dan onboarding. Realtime menggunakan Pusher Channels melalui kanal privat `notifications.{user_id}` dengan payload kosong; backend menyimpan event sebelum siaran. Sinyal gagal dicatat tanpa membatalkan transaksi dan belum punya antrean retry. Kredensial Pusher lama dipakai dari konfigurasi lokal; nilai kredensial tidak didokumentasikan di vault.


## Kontrak lintas fitur Main App

- Home dan navbar memakai sumber katalog dan akses yang sama. Tujuan setelah login merupakan referensi internal yang divalidasi backend. Percobaan melanjutkan tujuan tidak mengulang operasi tulis.
- API Messages memeriksa akun, peserta, status chat, dan izin konteks pada setiap pengambilan pesan atau file dan setiap pengiriman. Respons tidak memaparkan jalur penyimpanan privat. Percobaan ulang memakai ID pengiriman yang sama.
- Broadcast Messages dan Notifikasi menjadi sinyal pembaruan. Data tersimpan tetap diambil dari API dan dicek ulang setelah reconnect. Indikator di klien tidak memberi hak akses. Gangguan pemasok broadcast tidak membatalkan transaksi sumber.
- Dashboard mengambil status dan agregat dari pemilik data. Gunakan cakupan yang sama saat menghitung ringkasan dan membuka daftar atau detail. Operasi layanan memiliki referensi eksekusi serta prosedur pemulihan. Pemetaan health Doran, scheduler atau worker, origin dan cookie, batas file hosting, dan uji restore tetap diperiksa di lingkungan target.
- Patokan retensi dan aturan arsip ada di catatan fitur. Sebelum mengaktifkan cleanup, verifikasi umur dari peristiwa yang tepat, pengecualian retensi, dan rujukan berkas yang masih aktif.

## API Home lokal

`GET /api/home` memakai sesi web dan pemeriksaan akses akun. Respons memuat `screen`, `onboarding_status`, `name`, `role`, `actions`, dan `summary`. Kode `screen` adalah `onboarding`, `user`, `creative`, `admin`, atau `portal` untuk akun selesai onboarding tanpa role. Ringkasan diambil dari sumber notifikasi dan persetujuan Creative. Kolom ringkasan yang tidak diizinkan tidak dikirim. Nilai `null` berarti sumber gagal dibaca. Izin saat menjalankan setiap tindakan tetap diperiksa di API pemiliknya.


## API Dashboard Admin lokal

`GET /api/admin/dashboard` memerlukan sesi Admin lokal aktif dan mengembalikan `pending_creative_approvals`. Menu Home menampilkan aksi `admin_dashboard` untuk Admin lokal. Tindakan akun, persetujuan, dan riwayat tetap memakai endpoint yang sudah ada dengan pemeriksaan akses masing-masing.


## API Dashboard Pimpinan Creative lokal

`GET /api/creative-leadership/dashboard` memeriksa sesi, akses akun, onboarding, dan role Manajer atau SPV Design yang aktif. Respons berisi `role` dan `pending_creative_approvals`. Home menampilkan aksi `leadership_dashboard` sesuai role, sementara daftar dan keputusan tetap memakai API persetujuan Creative.


### Ringkasan operasional dan log Dashboard Admin

`GET /api/admin/dashboard` juga memuat `accounts`, `services`, dan `checked_at`. Driver database dengan tabel antrean tersedia menghasilkan `queue_pending`; sumber lain memakai nilai null untuk data tersebut. `GET /api/admin/dashboard/activity` memerlukan sesi Admin lokal aktif dan memuat log berpaginasi 25 baris dari sumber audit yang ada. Filter opsional `source`, `actor_id`, `target_id`, `outcome`, `from`, dan `to` memakai ID dan rentang tanggal kalender aplikasi. Tidak diperlukan perubahan skema.

### Pemeriksaan layanan Dashboard Admin

- `GET /api/admin/dashboard/operations` membaca hasil terakhir (`latest`), hingga 10 run (`history`), dan kode layanan tanpa memicu pemeriksaan. `POST` ke path yang sama menjalankan pemeriksaan tanpa input target dan mengembalikan `201` ketika hasil tersimpan, `409` jika masih ada pemeriksaan, `429` jika melewati batas permintaan, atau `503` jika hasil tidak dapat disimpan. Kedua endpoint mensyaratkan sesi Admin lokal aktif. POST menggunakan CSRF. Skema hasil: `service_checks`.
- Dari folder backend, `php artisan creative:check-operations` menjalankan satu pemeriksaan sebagai sumber CLI. Untuk development, `php artisan schedule:work` menjalankan scheduler selama proses tersebut hidup. Hosting perlu memanggil `php artisan schedule:run` setiap menit melalui task scheduler/cron yang disetujui. Job terdaftar setiap jam dan tetap dijadwalkan saat mode maintenance. Untuk menguji event tanpa menunggu jadwal, jalankan `php artisan schedule:test --name="creative:check-operations --scheduled"`.
- Tetapkan `DORAN_HEALTH_URL` hanya setelah IT menyetujui endpoint kesehatan khusus. Pemeriksaan GET HTTPS tanpa autentikasi login, pengalihan, query, atau fragment; timeout koneksi 3 detik, total 5 detik. Respons 2xx dianggap baik. Hasil tidak menyimpan body respons atau URL.
- `OPERATIONS_QUEUE_PENDING_WARNING` opsional, bilangan bulat positif. Untuk driver database, hitung job dengan `reserved_at` kosong, bukan kesehatan worker atau kemampuan memproses job. Status gagal atau peringatan baru muncul di log aplikasi, tanpa kanal notifikasi eksternal. Runner dan web harus berbagi cache lock agar pemeriksaan tidak bertumpang tindih.
- Operator backup dapat menerbitkan `storage/app/operations/backup-status.json` di luar web root, dengan tulis atomik: `status` (`success` atau `failed`), `scope` (`database`, `files`, atau `database_and_files`), `completed_at`, dan opsional `restore_tested_at`. Kedua waktu memakai ISO 8601 hingga detik dengan zona waktu. Jangan taruh nama arsip, lokasi, isi backup, atau rahasia di laporan. Jika tidak ada file, panel melaporkan data tidak tersedia. Ini hanya laporan status, bukan pelaksana atau verifikasi backup/restore.

### Katalog tindakan maintenance lokal

- `GET /api/admin/dashboard/maintenance` memuat keadaan, katalog, dan 20 entri audit terbaru. `GET .../maintenance/{reference}` mengambil satu audit. `POST .../maintenance` menerima `action`, UUID `reference`, dan `confirmed`. Hanya sesi Admin lokal aktif, lingkungan lokal, dan koneksi loopback. POST memerlukan CSRF dan dibatasi lajunya. Jangan mengekspos lingkungan lokal lewat proxy publik.
- `enable_maintenance`, `disable_maintenance`, `enable_local_login`, `disable_local_login`, dan `cleanup_reset_tokens` adalah satu-satunya kode. Hasil `200` untuk aksi selesai, `202` untuk audit yang masih `running`, `409` untuk konflik/prasyarat, dan `503` untuk hasil yang tidak dapat dipastikan. Audit ditulis sebelum aksi; pengulangan referensi yang sama tidak mengeksekusi ulang. Gunakan cache lock yang sama untuk web dan shell.
- Mode maintenance memakai fasilitas Laravel dan tanda kepemilikan dashboard. Jalur pemulihan HTTP terbatas pada seed CSRF, login/logout lokal, dan API maintenance dari loopback. Jalur Admin tetap memeriksa sesi, akses, dan role aktif. Tidak ada pengecualian untuk maintenance yang diaktifkan di luar dashboard. Fitur membatasi permintaan yang melewati Laravel, bukan aset statis yang langsung dilayani web server.
- Dari folder backend, gunakan `php artisan creative:recover-operations maintenance` untuk menonaktifkan maintenance milik dashboard atau `php artisan creative:recover-operations local-login` untuk mengaktifkan kembali login Admin lokal. Butuh akses shell dan penyimpanan audit lokal. Jika database tidak tersedia, pemulihan native Laravel dilakukan operator sesuai prosedur insiden dan dicatat terpisah. Jangan menonaktifkan mode maintenance yang dibuat operator lain.
- `cleanup_reset_tokens` hanya menghapus token broker akun yang timestamp pembuatannya telah lewat konfigurasi `expire`. Penghapusan dan audit sukses satu transaksi. Tidak menjalankan cleanup terjadwal, penghapusan audit, backup, restore, perintah Artisan bebas, atau pekerjaan antrean.

## Kontrak blueprint tiket kendala login

Form pada layar Login dapat membuat tiket kendala login sebelum sesi aktif. Endpoint pengajuan terbatas pada pembuatan tiket. Respons sukses memuat nomor referensi dan konfirmasi penerimaan tanpa data privat tiket. Permintaan memuat uraian kendala, email, WhatsApp, dan referensi pengiriman ulang. Batasi pengiriman berulang dan simpan satu tiket untuk upaya yang sama. Jangan menerima kata sandi sebagai isian form atau menautkan tiket ke akun dengan mencocokkan kontak yang belum terverifikasi.

Tiket baru masuk ke antrean Admin. Baca, klaim, catat tindak lanjut, alihkan, dan selesaikan lewat jalur petugas terautentikasi dengan izin jenis tiket dan penugasan yang sesuai. Pengalihan dan pembukaan ulang memakai ID tiket yang sama. Kontak hanya tersedia bagi Admin dan pimpinan yang sedang ditugaskan. Tiket login tidak membuat percakapan atau notifikasi pelapor di portal. Jika layanan pengajuan tidak tersedia, form menyampaikan bahwa tiket belum dibuat dan layar Login tetap menyediakan petunjuk bantuan.

Tiket dari dalam portal tetap memakai API privat dan percakapan tertaut. Perubahan status dan penugasan harus konsisten saat permintaan berulang atau terjadi bersamaan. Saat menerapkan retensi, gunakan waktu penyelesaian terakhir dan periksa referensi berkas sebelum membersihkan paket tiket.

## API Help and Support lokal

- `GET /api/support/tickets?scope=own|queue&status=...` memuat tiket secara paginasi 25 per halaman. Scope antrean hanya untuk Admin, Manajer, dan SPV. `GET /api/support/tickets/{id}` memuat detail, histori publik, dan tanda izin tindakan. Pengguna di luar cakupan menerima 404 pada detail.
- `POST /api/support/tickets` menerima `client_request_id` UUID, `module_code`, `summary`, `description`, dan `reproduction_steps` opsional. Kiriman baru menerima 201. UUID yang sama dengan data yang sama mendapat 200 tanpa tiket kedua. Isi berbeda mendapat 409.
- `POST /api/support/tickets/{id}/claim` menetapkan petugas selain pelapor dan membuat chat dalam transaksi yang sama. Pengulangan oleh penanggung jawab mengembalikan ID chat yang sama. Klaim oleh petugas lain setelah tiket diambil mendapat 409.
- `POST /api/support/tickets/{id}/transitions` menerima `action` (`request_information`, `resume`, atau `resolve`), `client_request_id` UUID, dan `note` yang wajib untuk permintaan informasi serta penyelesaian. Urutan status diperiksa server. Pengulangan dengan UUID yang sama mengembalikan status terkini tanpa peristiwa kedua.
- Semua route memakai sesi web, pemeriksaan akses akun dan onboarding, serta CSRF untuk POST. Dashboard membagikan `open_support_tickets`. Activity Log Admin menerima `source=support` dan menyertakan `ticket_id` pada hasil. Filter langsung berdasarkan `ticket_id` belum diterapkan pada controller yang diperiksa 1 Desember 2026. Saat maintenance Laravel, endpoint tiket mengikuti pembatasan portal.
- Paginasi Messages menyertakan `kind` dan `support_ticket_id` pada daftar percakapan serta `conversation_status` pada riwayat. Kanal privat dan tautan dari notifikasi memeriksa cakupan peserta.

## API panel Dashboard Pimpinan lokal

- `GET /api/creative-leadership/dashboard` mempertahankan `role`, `pending_creative_approvals`, dan `open_support_tickets`, serta menambah `support_tickets` per status, `active_creative_agents`, dan `work_activity`.
- `GET /api/creative-leadership/members?search=...` mencari nama literal dalam Creative Agent aktif yang berada di cakupan role. Hasil berpaginasi 25 per halaman dan memuat ID, nama, dan role.
- `GET /api/creative-leadership/members/{id}/history?month=YYYY-MM` memuat identitas yang diizinkan, rentang keanggotaan yang beririsan dengan bulan, serta status sumber pekerjaan. ID di luar cakupan mendapat 404. Riwayat keanggotaan berpaginasi 25 per halaman.
- `GET /api/creative-leadership/assessment?month=YYYY-MM` mengembalikan pratinjau anggota aktif dalam `candidates` dan `candidate_scope=current_members_only`. Tidak ada kontrak mutasi Assessment. Bulan default adalah bulan berjalan dan bulan mendatang ditolak.
- Sumber aktivitas kerja yang belum terhubung mengembalikan `status=unavailable` dan `metrics=null`. Hitungan tiket merujuk status sesungguhnya dan memakai cakupan Help and Support yang sama untuk kedua role. Semua endpoint panel memakai sesi, akses akun, onboarding, dan pengecekan role aktif. Tidak ada perubahan skema.

Daftar tiket juga menerima scope=assigned untuk petugas aktif dan search untuk nomor tiket atau teks literal dalam ringkasan. Filter status dan pencarian tetap dibatasi cakupan sebelum paginasi. Suite SQLite lulus 59 tes dan 626 assertion pada pemeriksaan ini.

## Pengalihan dan pembukaan ulang tiket · 30 November 2026

POST /api/support/tickets/{id}/handoffs menerima request_transfer, transfer, atau reopen, UUID, alasan, ringkasan, dan ID petugas untuk aksi Admin. GET daftar tiket menerima attention=transfer_requested atau reopened. Dashboard Pimpinan memakai kedua filter ini. Suite SQLite lulus 60 tes dan 658 assertion.

## Lampiran tiket dan kelompok notifikasi

POST tiket menerima multipart attachment opsional hingga 20 MiB. GET /api/support/tickets/{id}/attachment memeriksa izin tiket. GET /api/notifications?grouped=1 menambah item_count dan group_unread_count. Buka notifikasi pesan mengembalikan message_id setelah pemeriksaan izin. GET /api/messages/conversations/{id}/messages/{message} memeriksa akses percakapan dan relasi pesan.

## Pemulihan sinyal dan popup terminal

Migrasi 000017 menambah penyimpanan kegagalan sinyal. Scheduler menjalankan creative:retry-notification-broadcasts setiap menit. Endpoint GET /api/notifications/realtime menerima after dan active_conversation, lalu mengembalikan cursor, unread_count, serta popup. Respons realtime menjaga isi notifikasi tetap privat.

## Referensi Messages dan status operasional lokal

POST Messages menerima reference opsional dengan target_type dan target_id. GET /api/messages/conversations/{id}/messages/{message}/reference memeriksa akses. Jalankan creative:backup-local-database untuk snapshot SQLite privat dan verifikasi restore terisolasi. Cakupan backup adalah database. creative:preview-cleanup --days=90 menghitung kandidat tanpa menghapus data.

## Checkpoint eksekusi Main App · 30 November 2026

Task CreativeUniverse-MainApp menjalankan scripts/run-windows-scheduler.ps1 dengan PHP Laragon 8.2.31 setiap menit. Bukti lokal berada di storage/app/operations/scheduler-status.json dan scheduler-last-output.log. Jalankan python scripts/verify-main-app-terminal.py dari backend untuk mengulang uji bernomor dengan fixture Doran dan SQLite terisolasi.

## Konteks tiket dan jalur bantuan API · 30 November 2026

POST tiket menerima object_type conversation atau creative_approval bersama object_id. GET /api/support/tickets/{id}/object memeriksa izin saat dibuka. Daftar tiket menerima attention=waiting_for_reporter atau reporter_replied. GET /api/support/guides?search=... membutuhkan sesi yang berhak. GET /api/support/status bersifat umum dan tetap tersedia saat maintenance.

## Pemulihan sinyal percakapan dan insiden broadcast

Perintah creative:retry-notification-broadcasts yang sudah dijadwalkan juga menguras antrean conversation_broadcasts. Sinyal percakapan mendapat maksimal empat kegagalan tercatat. Lease pengiriman dapat diambil kembali setelah lima menit. Pengiriman ulang ke Pusher bersifat at-least-once dan klien menyinkronkan pesan melalui cursor.

## Paket backup SQLite dan berkas privat

creative:backup-local-database membangun paket privat dengan database.sqlite, manifest.json, dan berkas relatif di files/. Perintah menguji restore sebelum menerbitkan paket. Opsi --restore=<id> mengekstrak paket terverifikasi ke direktori terisolasi, tanpa mengganti database dan storage aplikasi. Berkas foto dihitung hash dari snapshot berkas, lampiran diperiksa juga terhadap hash tersimpan di database. Bila perubahan berkas bersamaan membuat referensi hilang, backup gagal dan dapat diulang.

## Bukti worker dan simulasi retensi terperinci

creative:probe-queue-worker mengirim job unik ke antrean default database, Redis, SQS, atau Beanstalkd. Worker dan aplikasi harus berbagi cache. Bukti habis setelah 15 menit, dan probe dijadwalkan tiap lima menit. Pengujian aktif memakai SQLite database queue. Lingkungan lokal tetap sync. Simulasi creative:preview-cleanup --days=90 adalah hitungan baca-saja terhadap paket tiket selesai, notifikasi lama yang sudah dibaca, jejak audit, job gagal, sinyal selesai atau exhausted, dan berkas privat lama yang belum dirujuk. Simulasi bukan kebijakan penghapusan.

## Pengalihan Home saat peran utama berubah

Setelah perubahan peran tersimpan, browser pada sesi yang masih berlaku harus langsung membuka Home berdasarkan peran terbaru. Sinyal pembaruan dapat mengikuti mekanisme yang dipilih untuk status onboarding. Sinyal memicu pembacaan ulang status dari backend. Backend memeriksa izin terkini meskipun browser belum menerima sinyal.

## Katalog dan kelanjutan tujuan Home API

GET /api/home menambah modules berupa code, name, kind, status dan actions, serta resume bila target_type dan target_id dikirim. Jenis target awal conversation, support_ticket, creative_approval, notification. Pasangan direkonstruksi klien setelah login. Hanya path relatif yang ditetapkan backend dikembalikan. Resolusi notifikasi baca-saja, tetapi aksi buka tetap POST ber-CSRF. Integrasi Sub App menunggu API pemilik dan tidak mengaktifkan akses berdasarkan katalog.

## Pemulihan sinyal pertama notifikasi

Pembacaan ulang pada checkpoint menunjukkan task Windows CreativeUniverse-MainApp Disabled. Status task dipertahankan. Perintah recovery broadcast berhasil diuji secara manual. Scheduler produksi dan restart terjadwal tetap memerlukan konfirmasi lingkungan tujuan.

## Verifikasi backend pada staging terisolasi

1. Konfirmasikan host staging dan jalur akses operator. Buat konfigurasi, database, penyimpanan berkas privat, cache, dan antrean yang terpisah. Gunakan data fixture untuk pemeriksaan, dan simpan snapshot lingkungan staging sebelum menjalankan migrasi.
2. Verifikasi Laravel 13, PHP 8.5, dan ekstensi sesuai driver target. Jalankan migrasi dan cocokkan statusnya. Document root mengarah ke public. Uji HTTPS, CSRF, sesi login, logout, serta permintaan privat dari akun dengan dan tanpa izin. Ambil bukti berupa metode, status, dan hasil sanitasi.
3. Dengan akun uji yang telah disetujui IT, periksa login Doran melalui portal, GET /api/auth/me, GET /api/home, dan logout. Jalankan creative:check-operations setelah URL health terpisah diberikan IT. Jika gagal, gunakan reason_code dari audit tanpa menyalin payload, kredensial, atau URL berkunci.
4. Verifikasi scheduler dan, bila driver persisten dipakai, jalankan probe hingga worker menghasilkan bukti baru. Catat waktu eksekusi dan hasil. Uji API tiket, unduhan privat, serta status bantuan saat maintenance pada staging.
5. Buat backup database dan penyimpanan privat melalui prosedur driver staging. Restore ke basis data dan direktori terisolasi. Jika memakai SQLite, gunakan creative:backup-local-database dan opsi restore paket. Verifikasi integrity, checksum, akses unduh yang diizinkan, dan penolakan akses yang tidak sah. Catat perbedaan driver serta link ke bukti uji yang disanitasi.

## Skema antrean database

Gunakan migrasi 000023 sebelum mengaktifkan QUEUE_CONNECTION=database. Aplikasi dan worker memakai antrean default dan cache bersama. Bila lingkungan tujuan sudah memiliki tabel jobs yang dibuat manual, verifikasi kesesuaian skema dan rekonsiliasi riwayat migrasi sebelum menjalankannya. Scheduler dan worker perlu dibuktikan di lingkungan target.

## Pengembangan frontend Next.js

Frontend lokal berada di C:\laragon\www\creative-universe-new\frontend. Pakai Node.js 24. Jalankan Laravel pada 127.0.0.1:8000 dan Next.js pada 127.0.0.1:3001. Rewrite Next.js untuk /api/* dan /sanctum/csrf-cookie menyediakan origin yang sama di development. CREATIVE_UNIVERSE_BACKEND_URL dapat menunjuk ke origin Laravel lain sesuai lingkungan lokal.

Antarmuka uji Main App memakai HTML polos dan mengambil data dari Laravel dengan cookie sesi web. Aksi tulis menyiapkan cookie CSRF sebelum permintaan. Home memberikan actions untuk menentukan menu, sedangkan izin tiap tindakan tetap diperiksa oleh backend. Respons menampilkan status HTTP dan data atau unduhan.

Build Next.js menghasilkan ekspor statis di out/. Web server deployment perlu menyajikan aset statis dan meneruskan API dan CSRF melalui origin yang sama. Routing, HTTPS, dan cookie shared hosting masih perlu diverifikasi.

### Ekspor beberapa halaman

Next.js membuat out/index.html untuk Home dan index.html dalam folder masing-masing untuk rute utama lainnya. Daftarnya ada di [[Tampilan Main App#Rute frontend Main App]]. Konfigurasi ekspor menggunakan trailing slash. Hosting perlu menyajikan index.html per direktori dan meneruskan URL API serta CSRF ke Laravel. Aplikasi memeriksa sesi dari browser saat membuka URL privat langsung.

### Gangguan API Doran

Saat API Doran tidak dapat memverifikasi login, portal menahan login Doran baru dan menampilkan status gangguan. Sesi portal yang sudah berlaku tetap dapat dipakai sesuai status akun dan izin yang berlaku di Creative Universe. Gangguan Doran tidak menjadi alasan mencabut sesi portal.

### Endpoint login web

POST /api/auth/login memakai sesi web, CSRF dan field username serta password. Laravel merutekan username ke autentikasi yang sudah tersedia sesuai [[Autentikasi dan Sesi#Pemilihan sumber login web]]. Batas lima upaya per menit dibagi dengan endpoint eksplisit sumber yang sama. Respons autentikasi dan status onboarding mengikuti controller sumber.

### Tailwind untuk perancangan frontend

Tailwind CSS 4.3.3 diproses oleh loader Turbopack pada development dan build statis. Stylesheet utama memuat tema dan utility dengan Preflight dinonaktifkan. Halaman HTML polos memakai tampilan bawaan browser selama komponen tidak diberi class desain. Prototipe LoginForm.tsx lama dikecualikan dari pemindaian utility sampai dipakai oleh halaman aktif.

### Tampilan fitur dan pemeriksaan endpoint

Halaman normal memakai daftar, detail dan formulir dari data Laravel. Pilihan dari daftar mengikat pengenal pada permintaan berikutnya. /backend-checks/ memuat pemilih endpoint dan respons mentah berdasarkan actions pada API Home. Laravel tetap memeriksa izin setiap permintaan. Operasi lanjutan seperti tindakan maintenance manual dan serah terima tiket tetap tersedia di panel pemeriksaan.
