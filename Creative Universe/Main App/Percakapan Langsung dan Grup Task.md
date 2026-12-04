# Percakapan Langsung dan Grup Task

[[Main App]]

Messages menyediakan percakapan langsung dan menampilkan percakapan yang sudah dibuat oleh Help and Support atau modul kerja. Izin dibaca dari jenis percakapan, keanggotaan, status akun, dan konteks sumbernya.

## Percakapan dan wewenang

| Jenis | Buka dan kirim | Histori |
| --- | --- | --- |
| Langsung | Anggota Creative atau Admin dapat membuka chat dengan pasangan peran yang diizinkan. User non-Creative hanya membalas chat yang dibuka untuknya. Pasangan yang berlaku adalah Creative–User, Admin–User, Creative–Creative, dan Admin–Creative. Manajer dan SPV termasuk Creative. | Satu percakapan per pasangan akun. Peserta yang masih berhak dapat membaca histori. Jika peran berubah sehingga pasangan tidak lagi sah, chat menjadi baca-saja bagi peserta yang masih berhak. |
| Tiket biasa | Percakapan dibuat saat tiket diambil. Pengirimnya adalah pelapor dan satu penanggung jawab aktif. | Pengalihan mengganti petugas pada chat yang sama. Tiket selesai menjadi baca-saja. Admin dapat membuka ulang tiket dan percakapan yang sama. Lihat [[Help and Support]]. |
| Grup kerja | Modul pemilik menentukan kapan grup dibuka, siapa yang mengirim, dan siapa yang hanya membaca. Design memakai aturan grup yang telah dicatat pada alur Design. | Modul sumber menentukan akses setelah pengalihan, penyelesaian, dan pembukaan ulang. Messages mengikuti izin itu saat membuka chat, pesan, atau lampiran. |

Jika pasangan yang sama membuka chat bersamaan, keduanya memperoleh percakapan yang sama. Form chat baru hanya menawarkan akun yang boleh dihubungi. Informasi kontak pribadi tetap mengikuti [[Peran dan Hak Akses]].

## Kotak masuk dan pengiriman

- Daftar percakapan diurutkan berdasarkan aktivitas terbaru. Sediakan pencarian lawan bicara atau judul percakapan, indikator pesan belum dibaca, dan tampilan Arsip. Riwayat dimuat bertahap.
- Pengguna dapat membisukan dan mengarsipkan percakapan langsung untuk dirinya. Arsip menyembunyikan percakapan dari kotak masuk pribadi. Pesan baru yang sah memunculkannya kembali. Senyap menahan popup. Pesan dan notifikasinya tetap tercatat.
- Tampilkan status **Mengirim**, **Terkirim**, atau **Gagal**. Satu ID pengiriman dipakai ulang untuk upaya yang sama. Backend menyimpan pesan sebelum mengirim sinyal. Kegagalan sinyal tidak mengubah status pesan yang sudah tersimpan.
- Backend menyimpan posisi terakhir yang sudah dibaca per peserta. Membuka thread atau menerima sinyal tidak menandai pesan yang belum berhasil dimuat. Badge Messages menghitung pesan yang belum dibaca. Badge Notifikasi mengikuti penerimanya sendiri.
- Saat menerima sinyal atau tersambung kembali, muat pembaruan dari backend. Jaga draft di composer jika respons simpan gagal. Status terkirim baru muncul setelah server mengonfirmasi.

## Lampiran dan tautan

Dukung teks dan satu lampiran privat per pesan dengan teks opsional. Batas awal 20 MiB atau batas efektif hosting bila lebih kecil. Gunakan format yang sudah didukung backend lokal sebagai baseline. Tampilkan nama dan ukuran file sebelum dikirim. Panel media menampilkan lampiran yang boleh dibuka peserta. Hak baca diperiksa kembali setiap kali file dibuka atau diunduh.

Tautan web tampil sebagai tautan. Referensi internal hanya membuka objek jika pengguna berhak saat mengklik. Tampilkan pesan tujuan tidak tersedia jika objek hilang atau akses berubah. Fitur perekaman suara, pratinjau tautan web, pembuatan agenda dari chat, read receipt, indikator mengetik, reaksi, dan edit atau hapus pesan ditunda dari rancangan awal. Audio dapat dikirim sebagai lampiran.

Histori chat langsung tetap tersedia pada tahap awal, termasuk saat peserta mengarsipkannya. Histori dan lampiran chat tiket mengikuti retensi tiket. Histori chat kerja mengikuti modul pemilik.

## Data dan pengujian

Gunakan tabel percakapan, peserta, pesan, lampiran, dan referensi. Periksa akses pada daftar, detail, pengiriman, dan unduhan. Cakupan pengawas grup tidak memberi akses ke chat langsung atau chat tiket. Uji perubahan pasangan peran, pengiriman ulang, dua pembukaan chat bersamaan, reconnect, arsip pribadi, dan penolakan unduhan setelah izin hilang.

Catatan implementasi di bawah mencatat perilaku lokal pada checkpoint masing-masing.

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

Kontrak grup task menunggu modul kerja. Modul sumber menyediakan ID task stabil serta peristiwa aktivasi, perubahan penugasan, penutupan, dan pembukaan ulang. Pada ODCS Design, ACC brief mengaktifkan grup saat task masuk antrean. ID tugas yang sama mengarah ke percakapan yang sama. Sebelum baca, kirim, unduh dan otorisasi kanal, Messages memeriksa keanggotaan dan kebijakan akses dari sumber. Perubahan penugasan perlu membatalkan akses petugas lama sesuai aturan histori yang disepakati.

### Verifikasi Pusher setelah perubahan antrean pengiriman

Uji dua akun fixture pada PHP 8.2.31 dan SQLite terisolasi menerima sinyal percakapan tanpa isi pada kanal privat. Setelah terkirim, entri antrean pesan tersebut selesai dan hilang. Peserta tetap mengambil isi pesan melalui API.
