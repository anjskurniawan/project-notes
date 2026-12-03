# Pusat Notifikasi

Pengajuan onboarding Creative baru memberi notifikasi di dalam portal kepada Manajer Creative Production dan SPV Creative Designer yang aktif. Admin tetap dapat membuka antrean. Pembaruan status bagi pemohon tampil di halaman tunggu melalui alur onboarding.

[[Main App]]

Notifikasi adalah pusat pemberitahuan dalam Main App yang menampung peristiwa dari Main App dan Sub App. Catatan awal menetapkan Pusher sebagai layanan realtime.

## Alur yang diusulkan

1. Modul sumber melaporkan peristiwa dan objek yang terkait. Daftar peristiwa dan penerima ditetapkan per modul.
2. Backend menentukan penerima yang berhak, menyimpan pemberitahuan per penerima, lalu mengirim pembaruan realtime melalui Pusher.
3. Pengguna melihat pemberitahuan di pusat Notifikasi. Saat membuka halaman atau tersambung kembali, aplikasi mengambil daftar terbaru dari backend. Penyimpanan ini memungkinkan riwayat tetap tersedia saat pengiriman realtime gagal.
4. Pengguna membuka pemberitahuan. Backend memeriksa izin atas data tujuan. Status baca dicatat per penerima sesuai pemicu yang dipilih.

## Pemicu pemberitahuan yang diusulkan

| Peristiwa | Penerima | Tujuan |
| --- | --- | --- |
| Pesan baru di percakapan yang diizinkan | Peserta yang masih berhak, selain pengirim | Percakapan terkait |
| Tiket bantuan biasa mulai diproses, meminta informasi, dilanjutkan, atau selesai | Pelapor | Detail tiket di Help and Support. Percakapan tersedia bagi peserta berwenang. |
| Tiket dialihkan atau ditugaskan | Petugas yang ditunjuk | Detail tiket setelah izin diperiksa. Isi tiket dan kontak pelapor tidak ditampilkan pada judul notifikasi. |
| Permintaan keanggotaan Creative masuk | Admin, Manajer, dan SPV | Daftar persetujuan pada dashboard yang berwenang |
| Keanggotaan Creative disetujui atau ditolak | Pemohon | Halaman status Onboarding dan Persetujuan Creative. Jika akun belum mendapat akses Main App, hasil tetap harus dapat dilihat dari jalur onboarding. |

## Aturan tampil dan baca yang diusulkan

- Tampilkan jumlah belum dibaca dari backend. Item menjadi dibaca saat pengguna membukanya dari daftar atau menandainya secara eksplisit. Menerima pembaruan realtime saja tidak mengubah status baca.
- Simpan pemberitahuan sebelum mengirim sinyal Pusher. Setelah tersambung kembali, muat ulang riwayat dan jumlah belum dibaca dari backend.
- Periksa izin penerima ketika membuat pemberitahuan dan ketika membuka tujuan. Gunakan ringkasan yang tidak mengungkap isi tiket atau pesan kepada pihak yang tidak berhak.
- Untuk rilis awal, usulkan pemberitahuan hanya melalui aplikasi. Peristiwa dari ODCS dan Sub App lain dirinci saat alurnya sudah tersedia. Kandidat untuk Retail Store adalah penugasan KV, perubahan deadline, dan perubahan tanggal buka. Penerima serta aturan pengiriman masih terbuka.

## Data yang dibutuhkan

| Data | Usulan kolom dan aturan |
| --- | --- |
| Peristiwa notifikasi | id, modul_sumber, jenis_peristiwa, referensi_peristiwa, jenis_objek dan objek_id jika ada tujuan, judul, ringkasan opsional, dibuat_pada. Referensi peristiwa stabil membantu mencegah duplikasi. |
| Penerima notifikasi | notifikasi_id, user_id, dibaca_pada opsional. Pasangan notifikasi dan penerima unik. |
| Pengiriman realtime | Jika perlu pelacakan, catat ID pemberitahuan, status pengiriman, waktu percobaan, dan kode kegagalan. Status pengiriman terpisah dari status baca. |

## Pemicu ODCS Design

Brief baru dan brief yang diperbaiki memberi notifikasi kepada Creative Designer. Brief yang dikembalikan atau diterima hingga masuk antrean memberi notifikasi kepada Pengorder Kerja. Pemetaan tahap selanjutnya dan toast per tindakan ada di Notifikasi dan Toast Task Design.

## Akses dan skenario gagal

| Kondisi | Hasil yang diusulkan |
| --- | --- |
| Pusher gagal atau pengguna sedang offline | Pemberitahuan yang sudah tersimpan muncul setelah daftar dimuat ulang atau koneksi pulih. |
| Peristiwa yang sama diproses ulang | Penerima melihat satu pemberitahuan untuk peristiwa itu. |
| Objek dihapus, task diarsipkan, atau izin penerima dicabut | Periksa ulang akses. Jika ada tujuan arsip yang masih boleh dibuka, arahkan ke sana. Jika tidak, tampilkan bahwa tujuan tidak tersedia. |
| Pengguna membuka pemberitahuan akun lain | Backend menolak akses ke pemberitahuan dan data tujuannya. |
| Status baca berubah di perangkat lain | Saat daftar diperbarui, status dan jumlah belum dibaca mengikuti data backend. |

## Kriteria penerimaan

- Pengguna yang berhak menerima pemberitahuan dari modul yang sudah terdaftar dapat menemukannya di satu daftar.
- Pengguna yang sedang terhubung mendapat pembaruan realtime. Pengguna yang sempat offline melihat pemberitahuan yang tersimpan setelah membuka ulang daftar.
- Membaca pemberitahuan pada satu akun memperbarui status milik akun tersebut.
- Tujuan pemberitahuan hanya dapat dibuka selama pengguna memiliki izin sesuai Peran dan Hak Akses.

## Aturan pengiriman dan visibilitas

| Tahap | Perilaku yang diusulkan |
| --- | --- |
| Buat peristiwa | Setelah aksi utama tersimpan, sumber menerbitkan ID peristiwa stabil, jenis, objek, dan waktu. Satu peristiwa dapat menghasilkan beberapa penerima. |
| Tentukan penerima | Backend membaca role, penugasan, dan status objek. Hindari pemberitahuan kepada pengirim untuk pesan biasa sebagai default usulan. |
| Simpan dan siarkan | Simpan penerima dan status belum dibaca sebelum mengirim pembaruan lewat kanal Pusher yang hanya dapat diakses penerima. Bila gagal, daftar tetap dapat dimuat lewat API. |
| Tampilkan | Usulan panel ringkas di Home menampilkan beberapa entri. Pusat Notifikasi memuat riwayat bertahap, filter belum dibaca, dan penanda waktu. |
| Buka atau tandai | Status baca milik penerima. Cek izin pada objek tujuan dan kembalikan status yang jelas jika akses hilang atau objek diarsipkan. |
| Bersihkan | Masa simpan mengikuti kebijakan. Usulkan retensi terpisah dari audit sensitif dan histori objek asal. |

## Pemetaan lintas fitur

- Pertahankan pemicu awal untuk pesan baru, tiket mulai diproses atau selesai, serta pengajuan dan hasil persetujuan Creative.
- Untuk ODCS Design, brief baru atau diperbaiki menuju Designer. Brief dikembalikan atau masuk antrean menuju Pengorder Kerja. Lihat Notifikasi dan Toast Task Design untuk rute peristiwa berikutnya.
- Kandidat tambahan adalah hasil siap direview SPV, hasil siap dicek Pengorder Kerja, revisi tambahan, rating tertunda, dan perubahan penugasan KV atau jadwal toko. Pilih penerima sebelum diaktifkan.
- Toast muncul di perangkat pelaku untuk memberi hasil tindakan. Notifikasi tersimpan untuk pihak yang perlu mengetahui perubahan. Aksi yang sama dapat memiliki keduanya bila dibutuhkan.

## Pemeriksaan tambahan

Uji penerima berubah setelah notifikasi dibuat, reconnect saat beberapa peristiwa tertunda, penandaan baca di dua perangkat, pengiriman ulang event, dan penerima yang belum boleh masuk Main App. Untuk pengguna onboarding, halaman status tetap menjadi jalur membaca hasil. Usulkan kunci unik event dan penerima agar notifikasi tidak berlipat.

## Hasil review Main App

Dasar keputusan berlaku sesuai jawaban pengguna. Bagian berlabel usulan dan detail yang masih menunggu desain belum ditetapkan sebagai aturan final.

- **NOT-01** — **Usulan.** Usulan pemetaan: onboarding ke pemeriksa dan pemohon menuju status; pesan baru ke peserta yang berhak menuju chat; tiket diproses atau selesai ke pelapor menuju tiket; brief ke Designer dan keputusan ke Pengorder Kerja menuju task; hasil siap dicek ke PIC Request; perubahan KV dan jadwal ke pihak yang ditugaskan; rapor terbit ke pemilik rapor; respons Form baru ke pengelola yang ditunjuk. Pengaturan tiap pemicu tetap dirinci di modulnya.
- **NOT-02** — **Usulan.** tetap simpan peristiwa untuk riwayat, tetapi hilangkan pop-up tambahan saat penerima sedang membuka percakapan yang sama. Kelompokkan pesan beruntun secara visual per chat. Gunakan satu ID per kejadian dan pengingat hanya untuk status yang membutuhkan tindakan.
- **NOT-03** — **Usulan.** item ditandai dibaca saat dibuka atau pengguna memilih tandai dibaca. Sediakan tandai semua dibaca. Badge mengikuti jumlah total belum dibaca milik pengguna, terpisah dari filter tampilan.
- **NOT-04** — **Usulan.** judul memuat jenis kejadian dan nama objek yang aman. Untuk tiket, pesan, dan Assessment sensitif, ringkasan cukup menyebut bahwa ada pembaruan. Detail hanya terlihat setelah pengguna berwenang membuka tujuan.
- **NOT-05** — **Usulan.** arahkan ke arsip jika masih berhak. Jika izin dicabut, sembunyikan detail dan tampilkan tujuan tidak tersedia saat pengguna mengikuti tautan lama. Riwayat pemberitahuan internal mengikuti kebijakan retensi.
- **NOT-06** — **Usulan.** mulai dari notifikasi dalam aplikasi dengan kandidat retensi 90 hari untuk review. Sediakan opsi tandai dibaca. Preferensi per jenis, hapus, arsip, dan kanal luar aplikasi diputuskan saat kebutuhan teruji.
- **NOT-07** — **Usulan.** backend mengotorisasi kanal Pusher per pengguna. Simpan notifikasi dulu, lalu kirim atau retry sinyal yang gagal tanpa membuat item ganda. Setelah reconnect, muat ulang dari API. Admin mendapat alert operasional jika gangguan berulang.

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
