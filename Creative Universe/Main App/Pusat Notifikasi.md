# Pusat Notifikasi

[[Main App]]

Pusat Notifikasi menampilkan pembaruan di dalam portal untuk akun yang berhak. Modul sumber menyimpan keputusan bisnis dan menentukan penerima. Notifikasi membawa pengguna ke sumber sesuai akses yang berlaku saat dibuka.

## Pemicu Main App

| Peristiwa | Penerima | Tujuan |
| --- | --- | --- |
| Pengajuan onboarding Creative baru | Manajer dan SPV Design yang aktif | Antrean atau detail pengajuan sesuai izin. Admin tetap dapat membuka antrean melalui dashboard. |
| Hasil onboarding Creative | Pemohon | Halaman tunggu menampilkan hasil langsung. Akses Home mengikuti [[Onboarding dan Persetujuan Creative]]. |
| Pesan baru yang sah | Peserta yang masih berhak selain pengirim | Percakapan dan pesan pemicu jika tersedia. |
| Tiket biasa diambil, diminta informasi, dilanjutkan, atau selesai | Pelapor | Detail tiket sesuai izin. |
| Tiket ditugaskan atau dialihkan | Petugas yang ditunjuk | Detail tiket sesuai izin. Petugas menghubungi pelapor tiket login secara manual berdasarkan [[Help and Support]]. |

Petugas menerima pemberitahuan tanpa menampilkan isi pesan, isi laporan sensitif, atau nomor kontak pada judul. Modul kerja dapat mendaftarkan pemicu setelah aktor dan aturan aksesnya ditetapkan dalam spesifikasi modul tersebut.

Rancangan pemicu dan penerima per Sub App ada di [[Pemicu Notifikasi Lintas Modul]].

## Daftar, status baca, dan tujuan

1. Navbar menampilkan badge jumlah notifikasi belum dibaca. Panel ringkas memuat pembaruan terakhir dan tautan ke Pusat Notifikasi. Daftar penuh mendukung **Semua**, **Belum Dibaca**, dan **Tandai Semua Dibaca**.
2. Setiap penerima mempunyai status baca sendiri. Membuka suatu item atau menandainya dibaca memperbarui item itu. Filter atau pengelompokan tidak mengubah hitungan total badge. Pemberitahuan untuk satu target dapat dikelompokkan secara visual. Pengguna tetap dapat membuka setiap item.
3. Cek izin tujuan saat dibuka. Jika objek ada di arsip dan masih boleh dibaca, buka arsip. Jika tidak tersedia, beri pesan yang jelas dan jangan tampilkan detail target.
4. Popup pesan ditahan saat penerima sedang membuka percakapan yang sama atau percakapan dibisukan. Item tetap tercatat sesuai aturan baca. Badge Messages dan Notifikasi berasal dari sumber masing-masing.

## Pengiriman dan retensi

Simpan peristiwa dan penerimanya terlebih dahulu. Kirim sinyal privat setelah transaksi. Browser memuat ulang data sesuai izin saat mendapat sinyal, tersambung kembali, atau membuka daftar. Kegagalan broadcast tidak mengubah tindakan sumber. Ulangi pengiriman yang gagal lewat mekanisme pemulihan dengan ID yang sama. Gangguan berulang masuk status operasional Admin.

Untuk rancangan awal, simpan notifikasi yang sudah dibaca selama 90 hari sejak waktu baca. Notifikasi belum dibaca tetap tersedia. Penghapusan satu penerima tidak menghapus riwayat penerima lain. Kanal pemberitahuan luar portal dan preferensi per jenis ditunda.

Catatan implementasi di bawah mencatat perilaku lokal pada checkpoint masing-masing.

## Implementasi lokal Pusat Notifikasi

Backend menyimpan event unik berdasarkan sumber, jenis, dan referensi, dengan status baca terpisah pada masing-masing penerima. Tersedia daftar berpaginasi, filter belum dibaca, jumlah total belum dibaca, tandai satu atau semua dibaca, dan buka tujuan setelah pemeriksaan izin terkini. Menu `Notifikasi` tersedia pada `php artisan creative:terminal`; jumlah belum dibaca notifikasi berbeda dari jumlah pesan belum dibaca.

Pilih filter, Tandai semua dibaca, dan navigasi halaman dengan panah atas/bawah lalu Enter. Pilih Buka notifikasi untuk memasukkan ID tujuan. Jika tombol panah tidak tersedia, pilih menu dengan angka.

Pemicu yang sudah terhubung: pesan teks atau lampiran menuju anggota selain pengirim; permohonan Creative baru termasuk perpindahan divisi menuju Admin, Manajer, dan SPV yang aktif; serta hasil persetujuan atau penolakan menuju pemohon. Informasi pesan hanya berupa judul umum. Untuk pemohon yang belum memiliki akses Main App, hasil tetap dilihat lewat onboarding; daftar notifikasi memerlukan onboarding selesai. Setelah disetujui, pemohon dapat membaca riwayat notifikasi. Izin tujuan diperiksa ulang saat dibuka; permohonan yang sudah diproses atau dihapus ditampilkan sebagai tidak tersedia.

Notifikasi pesan dari percakapan senyap tetap disimpan sebagai riwayat dan dihitung belum dibaca, tetapi sinyal popup Pusher untuk pesan tersebut tidak dikirim. Terminal mendengarkan channel privat milik akun selama sesi memenuhi syarat; saat menerima sinyal, terminal memuat jumlah dari API. Proses reconnect memuat ulang data, namun belum ada antrean dan retry khusus jika penyiaran oleh server gagal. Pop-up dapat muncul bersamaan dengan tampilan pesan ketika percakapan yang sama sedang terbuka. Tampilan popup dapat bergeser saat mengetik. Perubahan status baca di perangkat lain terlihat setelah daftar diperbarui, belum disiarkan realtime.

Migrasi `2026_11_26_000011_create_notification_center` diterapkan pada database lokal. Pemeriksaan SQLite: 42 tes dan 362 assertion lulus termasuk pemisahan penerima, idempotensi, mode senyap, channel privat, pencabutan hak objek, serta pengajuan dan persetujuan Creative. Uji end-to-end dua sesi interaktif Pusher belum dilakukan. Pemicu ODCS, tiket, Retail Store, dan Form belum terhubung karena modul sumbernya belum tersedia. Retensi, push notification luar aplikasi, pengelompokan dan antrean retry masih terbuka.

## Notifikasi Help and Support lokal

Peristiwa `ticket.claimed`, `ticket.request_information`, `ticket.resume`, dan `ticket.resolve` disimpan bersama tindakan sumber untuk pelapor. ID peristiwa pada histori tiket menjadi referensi deduplikasi. Sinyal Pusher dikirim setelah transaksi, dan aksi Buka memeriksa akses terkini sebelum mengembalikan tujuan `support_ticket`. Detail laporan dan catatan tetap dibaca dari API tiket.

## Pengelompokan dan buka pesan terkait

Terminal menampilkan pembaruan terakhir dan jumlah item per target. Pengguna dapat beralih ke semua pembaruan. Notifikasi pesan membuka pesan pemicu setelah pemeriksaan akses. Tautan persetujuan membuka permohonan terkait. Status baca tetap per item.

## Pemulihan sinyal dan popup terminal

Pusat Notifikasi menyimpan kegagalan sinyal untuk percobaan ulang terjadwal. Maksimal empat percobaan termasuk pengiriman pertama. Sinyal tidak membuat pemberitahuan ganda. Terminal menahan popup untuk chat terbuka dan chat senyap dengan cursor. Badge dan status baca tetap mengikuti API masing-masing.

## Checkpoint eksekusi Main App · 30 November 2026

Uji Pusher nyata pada 30 November 2026 memakai dua akun fixture dan SQLite terisolasi. Kanal notifikasi penerima dan kanal percakapan privat menerima sinyal tanpa isi pesan. Akun lain ditolak saat mencoba otorisasi kanal notifikasi penerima. Saat chat tersebut aktif, API menahan popup dan pesan tetap dapat diambil.

Uji tambahan worker terminal dengan Pusher nyata menunjukkan popup tidak muncul saat chat terkait aktif dan muncul untuk pesan berikutnya setelah chat ditutup.

## Pemulihan sinyal percakapan dan insiden broadcast

Admin lokal dapat membaca insiden secara mandiri dari Pusher melalui API dashboard. Sinyal notifikasi dan percakapan yang mencapai batas percobaan dikelompokkan berdasarkan kanal dan tanggal penyimpanan.

## Katalog dan kelanjutan tujuan Home API

Kontrak peristiwa lintas modul membawa kode modul, jenis aksi, referensi kejadian yang stabil, jenis dan ID objek, serta penerima hasil pemeriksaan modul sumber. Kejadian yang diulang tidak menciptakan item ganda. Pusat Notifikasi menyimpan status baca per penerima. Saat resume Home atau pembukaan notifikasi, referensi diselesaikan kembali melalui izin objek yang berlaku.

## Pemulihan sinyal pertama notifikasi

Pembuatan penerima kini menyimpan antrean sinyal pertama dalam transaksi sumber. Sinyal untuk chat senyap tetap tidak dibuat. Scheduler melanjutkan sinyal bila proses berhenti sebelum percobaan pertama. Permintaan berulang tidak menambah penerima atau antrean ganda.

### Verifikasi Pusher setelah migrasi 000022

Uji dua akun fixture pada PHP 8.2.31 dan SQLite terisolasi menerima sinyal privat dan memastikan antrean penerima selesai setelah pengiriman. Worker terminal menahan popup ketika chat terkait aktif. Pesan berikutnya kembali memicu popup setelah chat ditutup.
