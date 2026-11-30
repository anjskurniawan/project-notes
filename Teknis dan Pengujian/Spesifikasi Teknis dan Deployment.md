# Spesifikasi Teknis dan Deployment

[[Teknis dan Pengujian]]

Creative Universe menggunakan frontend dan backend terpisah. Target deployment adalah shared hosting yang pada catatan awal tidak mendukung runtime Node.js.

## Stack yang direncanakan

| Komponen | Pilihan |
| --- | --- |
| Backend | Laravel 11 dengan PHP 8.2, mengikuti batas hosting yang dicatat |
| Frontend | Next.js dengan static export. Versi masih perlu dikunci. |
| Styling | Tailwind CSS |
| Database | Dikelola melalui phpMyAdmin. Konfirmasi engine dan versi database di cPanel. |

Rancangan tabel Main App tersedia di Katalog Skema Database melalui Creative Universe.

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

## Pemeriksaan deployment

| Kondisi | Pemeriksaan |
| --- | --- |
| Versi PHP atau ekstensi tidak cocok | Cocokkan runtime web dan CLI dengan kebutuhan Laravel dan migrasi. |
| URL Sub App menghasilkan 404 saat dibuka langsung | Uji path hasil static export dan konfigurasi routing cPanel. |
| Login berhasil tetapi sesi tidak terbaca | Uji domain cookie, HTTPS, CSRF, dan pengaturan origin apabila API memakai origin berbeda. |
| Akun dummy atau konfigurasi privat terbawa ke produksi | Periksa data awal database dan berkas build sebelum rilis. |
| Hak akses berbeda antara UI dan API | Uji akses langsung ke endpoint dengan role yang diizinkan dan yang ditolak. |

## Catatan akses cPanel

CPANEL = https://103.196.146.185:2083/
USERNAME = creativedoran
PASSWORD = <REDACTED>

## Kontrak Messages lokal tahap awal

Endpoint sesi web yang sudah tersedia: `GET /api/messages/contacts?search=`, `GET /api/messages/conversations`, `POST /api/messages/conversations` dengan `user_id`, dan `GET|POST /api/messages/conversations/{conversation}/messages`. Pengiriman menerima `body` dan `client_send_id`. Semua endpoint memakai autentikasi, pemeriksaan akses akun dan kelengkapan onboarding; backend memeriksa keanggotaan dan pasangan role. Daftar dan riwayat dipaginasi. Pusat Notifikasi tersedia untuk peristiwa Messages dan onboarding; integrasi objek lain belum tersedia. Lampiran privat percakapan langsung sudah tersedia. WebSocket Messages lokal memakai Pusher Channels. Rincian perilaku dan pengujian tercatat di Percakapan Langsung dan Grup Task.

Polling Messages lokal memakai `GET /api/messages/conversations/{conversation}/messages?after_id={id}`: ID harus integer >= 0, respons `data` berurutan menaik maksimal 100 pesan. Permintaan ini menjalani middleware dan pemeriksaan anggota yang sama dengan riwayat. Terminal memeriksa setiap tiga detik dan menyimpan cursor selama percakapan terbuka; skema database tidak berubah.

## Pusher Channels lokal

Messages lokal menggunakan Pusher Channels dengan event privat tanpa isi pesan, otorisasi sesi pada `/broadcasting/auth`, dan pengambilan isi lewat API setelah event. Konfigurasi menggunakan variabel `BROADCAST_DRIVER`, `PUSHER_APP_ID`, `PUSHER_APP_KEY`, `PUSHER_APP_SECRET`, dan `PUSHER_APP_CLUSTER`; nilainya tidak ditulis di vault. Worker terminal membutuhkan Node.js yang menyediakan WebSocket bawaan. Belum ada antrean retry untuk event yang gagal diterbitkan.

Pada pemeriksaan Composer setelah penambahan SDK Pusher, enam advisory dilaporkan untuk `laravel/framework` 10.50.3. Kesesuaian masing-masing advisory dengan konfigurasi dan rencana pembaruan versi Laravel masih harus dianalisis. Versi yang terpasang saat ini berbeda dari target Laravel 11 di catatan ini.

### API pelengkapan Messages lokal

`GET /api/messages/conversations` menerima `search` dan `archived`; respons memuat `unread_count`, `is_archived`, dan `is_muted`. `PATCH /api/messages/conversations/{id}/preferences` mengubah arsip/senyap milik sendiri, `POST /api/messages/conversations/{id}/read` menerima `message_id`. Upload multipart `POST /api/messages/conversations/{id}/attachments` menerima `file`, `client_send_id`, dan `body` opsional. `GET /api/messages/conversations/{id}/media` menampilkan media dan `GET /api/messages/conversations/{id}/attachments/{attachment}` mengunduh file privat. Batas implementasi file 20 MiB masih harus dibandingkan dengan konfigurasi server deployment.

## API Pusat Notifikasi lokal

`GET /api/notifications?unread=1` memuat daftar berpaginasi dan `unread_count`; `POST /api/notifications/{id}/read`, `POST /api/notifications/read-all`, dan `POST /api/notifications/{id}/open` menangani baca serta pemeriksaan target. Semua memakai sesi, status akun dan onboarding. Realtime menggunakan Pusher Channels melalui kanal privat `notifications.{user_id}` dengan payload kosong; backend menyimpan event sebelum siaran. Sinyal gagal dicatat tanpa membatalkan transaksi dan belum punya antrean retry. Kredensial Pusher lama dipakai dari konfigurasi lokal; nilai kredensial tidak didokumentasikan di vault.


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
