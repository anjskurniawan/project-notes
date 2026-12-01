# Percakapan Langsung dan Grup Task

[[Main App]]

Messages adalah fitur Main App untuk percakapan langsung, grup task ODCS, dan percakapan tiket. Izin berasal dari jenis percakapan dan objek yang ditautkan.

## Jenis percakapan

| Jenis | Peserta | Siklus |
| --- | --- | --- |
| Percakapan langsung | Dua akun dengan pasangan peran yang diizinkan | Dibuka melalui Messages. Aturan mengakhiri atau mengarsipkan percakapan langsung belum ditetapkan. |
| Grup task ODCS Design | Pengorder Kerja dan Designer yang ditugaskan mengirim pesan. Admin, Manajer, dan SPV Design mengawasi dengan akses baca. | Grup terbuka saat Designer mulai mengerjakan task dan tersedia melalui riwayat task setelah selesai. |

## Hak akses

Pasangan yang dicatat adalah **Creative–User**, **Admin–User**, **Creative–Creative**, dan **Admin–Creative**. User di sini merujuk pada akun di luar Creative. Percakapan langsung antar-User luar Creative tidak diizinkan.

User luar Creative hanya boleh membalas percakapan langsung yang dibuka untuknya. Untuk Messages, Admin manajerial berarti Admin, Manajer, dan SPV. Peserta yang berhak dapat membaca, mengirim, serta mengunduh sesuai aturan percakapan. Batas memulai chat tetap diperiksa menurut peran.

## Alur yang diusulkan

1. **Percakapan langsung.** Pengguna memilih lawan bicara. Sistem memeriksa hak memulai sebelum membuka atau membuat percakapan.
2. **Grup task.** Untuk ODCS Design, grup dibuka saat Creative Designer mulai mengerjakan task. Pengorder Kerja dan Designer yang ditugaskan dapat mengobrol. Admin, Manajer, dan SPV Design dapat membaca sebagai pengawas untuk task Design. Alur Video masih terbuka. Usulan saat alih tugas: Designer lama kehilangan hak kirim serta berhenti menerima pembaruan baru. Akses historinya diperiksa terpisah. Jika task dibuka kembali, gunakan grup yang sama sebagai usulan.
3. **Kirim pesan.** Backend memeriksa keanggotaan, hak kirim, dan status percakapan, lalu menyimpan pesan. Pesan baru dapat menjadi pemicu Pusat Notifikasi jika aturan penerimanya disetujui.
4. **Arsip task.** Saat task ditandai selesai, percakapan keluar dari daftar Messages. Riwayat tetap dapat dibuka melalui ODCS sesuai hak akses. Aturan untuk task yang dibuka kembali masih perlu ditentukan.

## Fitur dalam percakapan

| Fitur | Kebutuhan dan detail terbuka |
| --- | --- |
| Lampiran | Mendukung gambar, dokumen, video, dan tautan. Tentukan format, batas ukuran, serta cara lihat atau unduh. |
| Pratinjau tautan | Tampilkan thumbnail bila metadata tersedia. Jika pratinjau gagal, tautan tetap bisa dibuka. |
| Referensi internal | Sertakan referensi dari Creative Universe, misalnya mention proyek yang sedang berjalan. Pengguna harus memiliki izin untuk membuka tujuannya. |
| Calendar | Mendukung penjadwalan atau perencanaan. Tentukan apakah pengguna membuat jadwal dari chat atau menautkan agenda yang sudah ada. |
| Voice Message | Kirim dan putar rekaman suara. Tentukan durasi, ukuran, dan alur ketika perekaman gagal. |
| Media per chat | Sediakan tempat untuk menelusuri lampiran berdasarkan percakapan. Tentukan kategori, retensi, dan izin unduh. |

## Data yang dibutuhkan

| Data | Usulan kolom dan aturan |
| --- | --- |
| Percakapan | id, jenis, task_odcs_id opsional, status, dibuat_pada, diarsipkan_pada. Untuk grup task, task_odcs_id unik. |
| Peserta | percakapan_id, user_id, masuk_pada, keluar_pada opsional. Sumber peserta grup adalah penugasan ODCS. |
| Pesan | id, percakapan_id, pengirim_id, isi opsional jika ada lampiran, jenis, dikirim_pada, id_pengiriman_klien untuk mencegah duplikasi saat retry. |
| Lampiran | id, pesan_id, tipe, nama, ukuran, referensi penyimpanan atau URL, referensi thumbnail opsional. Akses mengikuti izin percakapan. |
| Referensi internal | pesan_id, jenis_objek, objek_id. Isi setelah format referensi proyek atau Calendar ditetapkan. |

## Skenario gagal dan kriteria penerimaan

| Kondisi | Hasil yang dapat diperiksa |
| --- | --- |
| Dua User luar Creative membuka percakapan langsung | Backend menolak pembuatan percakapan. |
| Pengguna membuka pesan atau media chat yang bukan miliknya | Backend menolak akses ke pesan dan lampiran. |
| Pengiriman diulang karena koneksi terputus | Satu pengiriman yang sama menghasilkan satu pesan. |
| Unggahan lampiran gagal | Pengguna dapat mencoba lagi. Pesan tidak tampil sebagai terkirim jika lampiran yang menyertainya belum siap. |
| Task diselesaikan saat pesan sedang dikirim | Sistem memeriksa status terbaru. Pesan yang sudah tersimpan tetap ada di arsip, dan pengiriman setelah penutupan ditolak menurut usulan alur. |
| Peserta berubah atau task dibuka kembali | Akses lama, akses arsip, dan perilaku percakapan ditentukan oleh aturan ODCS yang disepakati. |

## Siklus per jenis percakapan

| Jenis | Pemicu dan perubahan akses |
| --- | --- |
| Langsung | Periksa apakah pasangan peran dan tindakan memulai diizinkan. Usulkan satu percakapan aktif per pasangan. Untuk User luar Creative, kemampuan membalas percakapan yang dibuka pihak berwenang tetap berupa usulan. |
| Grup task ODCS Design | Dibuka sekali saat Designer mulai mengerjakan. Pengorder Kerja dan Designer yang ditugaskan dapat mengirim. Leader berwenang membaca sebagai pengawas. Saat task selesai, arsip tetap dapat dibuka dari histori ODCS sesuai izin. |
| Grup produksi Video dan Foto | Pemicu, peserta, dan kondisi baca atau kirim belum diputuskan. |
| Percakapan tiket | Dibuka saat petugas mengambil tiket melalui Proses kendala. Hubungkan ke satu tiket. Saat tiket dialihkan atau selesai, akses mengikuti aturan Help and Support. |

## Pengiriman dan pengelolaan media

1. Pengguna membuka percakapan yang diizinkan, mengambil riwayat secara bertahap, dan menyusun pesan. Usulan awal: pesan berupa teks atau lampiran dengan informasi tipe dan ukuran sebelum dikirim.
2. Backend memeriksa status percakapan, izin pengirim, kepemilikan lampiran, dan ID pengiriman klien. Setelah tersimpan, pesan muncul di riwayat. Jika browser kehilangan respons, cek hasil menggunakan ID pengiriman yang sama untuk mencegah duplikat.
3. Gunakan status tampil **mengirim**, **terkirim**, dan **gagal** sebagai usulan awal. Perilaku pesan telah dibaca, indikator mengetik, dan pengiriman realtime perlu dipilih tersendiri. Badge notifikasi dan status baca chat bisa memakai aturan berbeda yang perlu dijelaskan.
4. Lampiran, Voice Message, referensi internal, dan tautan web mengikuti izin baca percakapan. Pratinjau yang gagal tetap menyisakan tautan. Usulkan pratinjau menggunakan metadata yang dibatasi dan file privat diunduh melalui jalur yang memeriksa izin.
5. Saat pergantian peserta, arsip, atau tiket ditutup, cek izin lagi untuk membaca, mengirim, dan mengunduh. Pertahankan histori sesuai kebijakan retensi.

## Pemeriksaan tambahan

- Dua orang membuka chat langsung bersamaan atau dua petugas mengambil tiket yang sama. Percakapan tidak terduplikasi sesuai keunikan konteksnya.
- Leader pengawas membuka arsip atau mencoba mengirim langsung melalui API. Aksi yang diizinkan tetap mengikuti cakupan.
- Designer yang diganti masih memegang URL file. Akses diperiksa ulang menurut kebijakan peserta lama.
- Riwayat gagal dimuat, lampiran belum selesai diunggah, atau tautan preview tidak tersedia. Pertahankan isi yang dapat dipulihkan dan tampilkan status yang benar.
- Usulan skema rujukan: conversations, conversation_members, messages, message_attachments, dan message_references. Aturan izin pembacaan arsip mengikuti sumber task atau tiket.

## Hasil review Main App

Dasar keputusan berlaku sesuai jawaban pengguna. Bagian berlabel usulan dan detail yang masih menunggu desain belum ditetapkan sebagai aturan final.

- **MSG-01** — Dasar keputusan: User luar Creative hanya bisa membalas. Admin manajerial adalah Admin, Manajer, dan SPV. Usulan: pengguna Creative dan Admin manajerial memulai percakapan menurut pasangan yang sudah dicatat. Hak baca, kirim, dan unduh tetap mengikuti percakapan yang boleh diakses.
- **MSG-02** — **Usulan.** satu chat langsung per pasangan akun. Setiap peserta boleh membisukan atau mengarsipkan chat untuk dirinya. Mengarsipkan chat tidak menutup percakapan bagi peserta lain. Pesan baru yang sah dapat memunculkannya kembali.
- **MSG-03** — **Usulan.** Usulan untuk review produksi: grup dibuka saat pekerjaan mulai dan ditutup saat task selesai. Pengorder Kerja atau PIC Request serta pelaksana yang ditugaskan dapat berkirim pesan. Manajer dan Admin dapat mengawasi sesuai cakupan. Pembagian akses tim produksi mengikuti konsultasi Video Analyst.
- **MSG-04** — Dasar keputusan: Admin, Manajer, dan SPV Design dapat mengawasi grup Design. Setelah task selesai, chat keluar dari daftar aktif dan riwayat tetap per task. Usulan: Designer lama berhenti menerima dan mengirim pesan setelah alih tugas. Akses historinya hanya jika diperlukan dan diberi izin. Task dibuka kembali memakai grup yang sama.
- **MSG-05** — **Usulan.** satu petugas aktif dan pelapor dapat mengirim selama tiket diproses. Setelah dialihkan, petugas lama kehilangan hak kirim, dan akses histori mengikuti izin penanganan. Setelah ditutup, percakapan baca saja bagi pihak yang berhak.
- **MSG-06** — **Usulan.** siapkan pencarian percakapan, indikator belum dibaca, dan status terkirim atau gagal. Read receipt, indikator mengetik, reaksi, edit, dan hapus bisa dirinci setelah alur inti. Jika edit atau hapus diizinkan, histori tetap dapat diaudit sesuai izin.
- **MSG-07** — **Usulan.** mulai dari gambar, dokumen, dan tautan. Video besar dapat memakai tautan. Unduhan mengikuti izin percakapan. Batas ukuran, jumlah, dan retensi mengikuti kapasitas hosting. Voice Message dipertahankan sebagai kebutuhan dan format, durasi, serta tempat penyimpanannya diputuskan kemudian.
- **MSG-08** — **Usulan.** preview link bersifat opsional dan hanya untuk tautan web yang memenuhi aturan. Jika gagal, tautan tetap terlihat. Referensi internal awal mencakup task ODCS dan tiket Help and Support dengan pemeriksaan izin ketika dibuka.
- **MSG-09** — **Usulan.** chat dapat menautkan agenda yang sudah dibuat di modul pemilik. Pembuatan agenda langsung dari chat menunggu aturan Calendar agar jadwal tetap punya satu sumber.

## Implementasi lokal: percakapan langsung teks

Pada proyek `C:/laragon/www/creative-universe-new/backend`, tahap awal menyediakan pencarian nama calon penerima, pembukaan percakapan, daftar dan riwayat, serta pengiriman dan balasan teks lewat API dan `php artisan creative:terminal`. Migrasi lokal `2026_11_26_000009_create_direct_messages` telah diterapkan.

- Dasar kerja implementasi: satu percakapan langsung untuk satu pasangan akun; penyimpanan memakai kunci pasangan unik agar pembukaan bersamaan tidak menggandakan percakapan. Ini menerapkan usulan MSG-02 untuk tahap awal, bukan menetapkan aturan arsip atau bisukan.
- Yang dapat memulai adalah Admin atau anggota Creative dengan role aktif; pengguna luar Creative hanya membalas. Akun penerima harus aktif dan memiliki role yang sesuai; selain Admin lokal, onboarding harus selesai. Pengecekan role dan status kedua akun diulang saat mengirim. Anggota masih dapat membaca riwayat percakapan miliknya selama sesi dan onboarding memenuhi syarat; pengiriman ditolak jika pasangan tidak lagi memenuhi syarat.
- Pesan teks wajib berisi teks hingga 10.000 karakter; pesan lampiran dapat tanpa teks. API menerima `client_send_id`; pengulangan dengan ID dan isi sama menghasilkan pesan yang sama, sedangkan ID sama dengan isi berbeda ditolak. Terminal membuat ID setiap kali mengirim; percobaan ulang manual setelah koneksi gagal belum mempertahankan ID sebelumnya.
- Endpoint: `GET /api/messages/contacts?search=`, `GET|POST /api/messages/conversations`, `GET|POST /api/messages/conversations/{id}/messages`. Daftar dan riwayat API menggunakan pagination 30 item; terminal mendukung pindah halaman dengan petunjuk pada menu.
- Notifikasi pesan baru sudah terhubung ke Pusat Notifikasi. Read receipt untuk lawan bicara, grup ODCS, dan percakapan tiket belum diimplementasikan. Ketersediaan histori saat role atau divisi berubah masih perlu dipastikan sebagai kebijakan produk.
- Verifikasi: suite Laravel di lingkungan pengujian SQLite lulus 33 tes, 290 assertion, termasuk larangan akses pihak ketiga, pembatasan inisiasi, balasan, duplikasi pengiriman, dan pencabutan role. Pengujian interaktif menggunakan dua akun nyata belum dilakukan.

## Polling terminal lokal — riwayat implementasi

Polling tiga detik berikut sudah diganti oleh Pusher Channels di terminal. Endpoint berbasis cursor tetap dipakai untuk mengejar pesan yang terlewat setelah koneksi kembali.

Ketika pengguna membuka percakapan langsung, terminal mengambil pesan baru setiap tiga detik melalui API. Pengambilan memakai ID pesan terakhir dan urutan menaik, maksimal 100 pesan per permintaan; jika ada lebih dari 100, proses langsung mengambil sisanya. Setiap permintaan tetap memeriksa sesi dan keanggotaan. Saat koneksi gagal, polling mencoba lagi dari ID terakhir; polling berhenti jika sesi atau akses tidak tersedia. Proses dihentikan saat keluar dari percakapan.

Pesan masuk dapat muncul di tengah baris terminal ketika pengguna sedang mengetik; teks yang sedang diketik tidak dikelola ulang oleh fitur ini dan tampilan dapat bergeser. Polling hanya aktif saat percakapan tersebut terbuka; daftar percakapan, notifikasi, dan chat lain tidak diperbarui otomatis. Ini bukan WebSocket.

Verifikasi: suite Laravel SQLite lulus 34 tes dan 297 assertion; pemeriksaan API mencakup cursor, data kosong, validasi dan penolakan pihak ketiga. Proses polling diuji terhadap server HTTP tiruan. Uji dua akun secara interaktif di Git Bash belum dilakukan.

## Pusher Channels untuk Messages lokal

Terminal menggunakan WebSocket Pusher Channels pada percakapan yang sedang dibuka. Backend mengirim event `conversation.updated` ke channel privat setelah pesan baru berhasil disimpan. Event tidak memuat isi pesan; penerima mengambil pesan baru dari API, yang memeriksa sesi dan keanggotaan. Autentikasi channel menggunakan sesi dan CSRF serta pemeriksaan anggota. Kredensial berada di konfigurasi lokal backend, bukan vault.

Ketika tersambung kembali, terminal mengambil pesan sesudah ID terakhir. Jika pengiriman event dari backend gagal, pesan tetap tersimpan dan kegagalan dicatat; event tersebut belum memiliki antrean atau percobaan ulang, sehingga penerima dapat melihatnya ketika koneksi dibuat ulang atau event lain memicu sinkronisasi. Terminal memerlukan Node.js dengan dukungan WebSocket bawaan; pesan masuk saat mengetik dapat menggeser tampilan. Akses ke channel privat diperiksa saat subscribe; isi pesan diperiksa kembali oleh API setiap kali diambil.

Verifikasi: koneksi Pusher, subscribe channel privat diagnostik, dan kirim-terima event diagnostik berhasil; 36 tes Laravel dan 305 assertion lulus, termasuk otorisasi anggota dan event tunggal saat retry. Uji ujung ke ujung dua akun melalui terminal belum dilakukan.

## Pelengkapan percakapan langsung lokal

- Daftar mendukung pencarian nama, urutan pesan terbaru, jumlah pesan belum dibaca, serta filter arsip pribadi. Aksi membaca memperbarui penanda hingga ID pesan yang benar-benar diterima. Arsip dan senyap disimpan per peserta; pesan baru membuka arsip bagi kedua peserta. Senyap menahan sinyal popup pesan baru; notifikasi tetap disimpan di Pusat Notifikasi.
- Pengiriman mendukung satu file per pesan dan teks opsional. Dasar kerja sementara: maksimal 20 MiB; tipe JPEG, PNG, WebP, PDF, TXT, DOC/DOCX, XLS/XLSX, MP4, MOV, MP3, WAV, OGG, dan WebM. Batas hosting tetap dapat lebih kecil. File disimpan privat dan hanya peserta yang dapat membuka daftar media atau mengunduh. Upload ulang dengan ID yang sama dan isi identik tidak menggandakan pesan; ID sama untuk isi berbeda ditolak. File audio dapat dikirim sebagai lampiran; perekaman dan pemutaran voice message dalam aplikasi belum dibuat.
- Menu terminal menyediakan daftar arsip, pencarian, dan hitungan belum dibaca. Pilih navigasi halaman dan tindakan percakapan dengan panah atas/bawah lalu Enter, atau dengan angka jika tombol panah tidak tersedia. Tindakan Tulis pesan, riwayat, kirim file, media, arsip, dan senyap menggantikan perintah garis miring. Isi pesan, ID, dan path masih diketik. Media diunduh ke path yang dipilih tanpa menimpa file yang sudah ada. URL dapat dikirim sebagai teks; metadata preview belum dibuat. Terminal belum menyediakan pratinjau visual atau pemutar media.
- Grup task ODCS, tiket Help and Support, referensi objek dan Calendar bergantung pada modul pemiliknya yang belum terimplementasi. Preview tautan, Voice Message dengan perekaman, read receipt, indikator mengetik, reaksi, edit, dan hapus belum tersedia.
- Migrasi lokal `2026_11_26_000010_enhance_direct_messages` sudah diterapkan. Pengujian Laravel SQLite: 38 tes, 330 assertion lulus. Uji dua akun secara interaktif dan uji upload pada hosting belum dilakukan.

## Percakapan tiket Help and Support lokal

Pengambilan tiket membuat satu percakapan `support` untuk pelapor dan penanggung jawab. Percakapan memakai riwayat, pesan, lampiran privat, dan otorisasi kanal Messages yang sama. Hak petugas diperiksa ulang berdasarkan peran aktif ketika membuka chat atau mengambil data. Peserta melihat percakapan dengan ID tiket di daftar Messages. Penyelesaian tiket membuat percakapan hanya-baca. Grup ODCS dan referensi objek masih menunggu sumbernya.

## Referensi Messages dan status operasional lokal

Messages mendukung satu referensi tiket atau permohonan per pesan teks. Pengirim perlu akses objek. Riwayat menampilkan penanda dan ID pesan. Endpoint terpisah memeriksa akses percakapan serta objek ketika dibuka.

## Temuan verifikasi backend · 30 November 2026

Probe SQLite membuktikan kegagalan ConversationUpdated tidak masuk antrean retry NotificationUpdated. Pesan tetap tersimpan dan klien mengambil pesan melalui API saat reconnect atau sinyal berikutnya.

## Pemulihan sinyal percakapan dan insiden broadcast

Sinyal ConversationUpdated kini dicatat dalam transaksi yang sama dengan pesan teks atau lampiran. Setelah commit jalur normal langsung mencoba mengirim. Jika proses berhenti sebelum pengiriman, scheduler mencoba pesan yang masih menunggu. Pengiriman ulang tetap merupakan sinyal sinkronisasi tanpa isi dan tidak menciptakan pesan atau notifikasi baru.

## Katalog dan kelanjutan tujuan Home API

Kontrak grup task menunggu modul kerja. Modul sumber menyediakan ID task stabil dan perubahan penugasan, status mulai, penutupan serta pembukaan ulang. ID tugas yang sama mengarah ke percakapan yang sama. Sebelum baca, kirim, unduh dan otorisasi kanal, Messages memeriksa keanggotaan dan kebijakan akses dari sumber. Perubahan penugasan perlu membatalkan akses petugas lama sesuai aturan histori yang disepakati.

### Verifikasi Pusher setelah perubahan antrean pengiriman

Uji dua akun fixture pada PHP 8.2.31 dan SQLite terisolasi menerima sinyal percakapan tanpa isi pada kanal privat. Setelah terkirim, entri antrean pesan tersebut selesai dan hilang. Peserta tetap mengambil isi pesan melalui API.
