# Dashboard Admin dan Operasional

Status layanan dan gangguan dilihat dari Dashboard Admin. Home Admin menyediakan pintasan menuju Admin Dashboard (/admin/).

[[Main App]]

Dashboard ini adalah ruang Main App untuk development, pemantauan, pengelolaan akun dan akses, serta maintenance. Hanya Admin boleh membuka dashboard ini. Hak per tindakan mengikuti Peran dan Hak Akses. Hak admin operasional perlu dipetakan secara eksplisit, termasuk perbedaannya dengan akses pimpinan ke Dashboard Pimpinan Creative.

## Rancangan awal Dashboard Admin

Urutan utama adalah **Ringkasan**, **Pengelolaan Akun**, **Tiket**, **Aktivitas**, dan **Operasional**. Persetujuan Creative tetap dapat ditangani oleh Admin jika diperlukan, melalui section Creative Approvals di Admin Dashboard (/admin/). Section ini menggunakan view bersama Management Dashboard; tidak ada route persetujuan independen. Pengelolaan akun tetap berada di /admin/accounts/. Manajer dan SPV menangani pengajuan rutin.

Ringkasan menampilkan kesehatan layanan dan pekerjaan operasional yang perlu perhatian. Tampilkan kondisi database, Doran jika tersedia pemeriksaan resmi, scheduler, antrean atau worker yang relevan, status maintenance, dan waktu backup serta uji restore terakhir. Bedakan sehat, bermasalah, belum diperiksa, hasil sudah lama, dan tidak berlaku. Jalankan pemeriksaan manual dan terjadwal. Tampilkan waktu serta hasil terakhir agar operator dapat menilai keadaan ketika pemeriksaan baru gagal.

Pengelolaan Akun menampilkan status akses, proses onboarding, keanggotaan Creative, dan peran sebagai informasi terpisah. Gunakan cakupan dan tindakan dari [[Pengelolaan Akun]]. Tiket memakai antrean dan izin dari [[Help and Support]]. Activity Log dapat difilter menurut pelaku, target, waktu, jenis, dan hasil. Tampilkan data yang diperlukan untuk penelusuran. Rahasia dan payload lengkap integrasi tetap berada di luar log yang ditampilkan.

Operasional menyediakan aksi terkontrol untuk maintenance, pengaturan login Admin lokal, dan pemeriksaan layanan. Perubahan akses yang bisa menutup jalur kembali memerlukan prasyarat pemulihan, ringkasan dampak, dan konfirmasi. Log menyimpan pelaku, waktu, target, dan hasil. Migrasi, reset, pemulihan data, dan perintah operator dijalankan melalui prosedur deployment atau pemulihan. Dashboard menampilkan status backup dan hasil uji restore. Aktivasi maintenance mempertahankan halaman informasi layanan dan jalur pemulihan operator sesuai lingkungan target.

Patokan retensi Main App adalah audit tindakan sensitif selama 12 bulan, notifikasi dibaca selama 90 hari sejak dibaca, failed jobs selama 30 hari, dan unggahan sementara tanpa referensi selama 7 hari. Paket tiket memakai aturan [[Help and Support]]. Verifikasi cakupan data dan rujukan berkas sebelum mengaktifkan cleanup di lingkungan tujuan.

## Riwayat rancangan panel

Cakupan yang diusulkan meliputi Overview, Activity Log, dan User Management. Tiket dan tindakan operasional ditinjau sesuai kebutuhan rilis serta kesanggupan shared hosting.

| Bagian | Rincian |
| --- | --- |
| Overview | Status layanan sesi, koneksi Doran, basis data, dan waktu pemeriksaan terakhir, sesuai pemeriksaan yang tersedia. |
| Activity Log | Lihat hasil tindakan penting. Filter waktu, jenis, dan pelaku. Untuk persetujuan, akses, dan tiket, catat pelaku, target, waktu, dan hasil. |
| User Management | Lihat akun umum dan lokal, serta daftar profil Creative yang menunggu pemeriksaan atau memiliki status keanggotaan. Tampilkan tindakan sesuai izin per aksi. |
| Tiket dukungan | Lihat tiket yang masuk dalam cakupan petugas. **Proses kendala** mengambil penugasan. Tiket biasa membuka percakapan privat. Tiket login ditindaklanjuti melalui kontak pelapor. Help and Support |
| Status operasional | Tampilkan status login lokal, maintenance mode, dan antrean bila tersedia. Penambahan tombol perubahan mengikuti prosedur pemulihan dan kemampuan hosting. |

Admin memiliki wewenang untuk memproses permohonan Creative. Pengajuan rutin ditangani Manajer Creative Production atau SPV Creative Designer. Form persetujuan mewajibkan pemilihan role. Penetapan role Manajer Creative Production dan SPV Creative Designer hanya dapat dilakukan oleh Admin. Penolakan mengarahkan pemohon untuk mengulang onboarding pada login berikutnya. Persetujuan, penugasan tiket, perubahan izin, dan maintenance memakai izin per aksi. Onboarding dan Persetujuan Creative · Peran dan Hak Akses

Tiket khusus kendala login yang dikirim dari layar Login masuk ke antrean Admin terlebih dahulu. Admin dapat menindaklanjuti laporan memakai email atau WhatsApp yang diisi pelapor. Jika perlu, Admin mengalihkan tiket ke Manajer Creative Production atau SPV Creative Designer.

## Inventaris operasi maintenance

| Area | Operasi dari catatan awal | Penempatan yang diusulkan |
| --- | --- | --- |
| Database | Run migrations, reset database, seed permissions, initialize hosting, restore backup, backup, dan seed database | Gunakan prosedur deployment atau pemulihan untuk migrasi, reset, restore, inisialisasi, dan seed database. Dashboard awal dapat menampilkan status backup dan migrasi. Evaluasi seed permissions sebagai langkah rilis yang dapat dijalankan ulang. |
| Sistem | Local sign-in on/off, PastiSukses, session, clear cache, optimize cache, restart queue workers, process queued jobs, dan link public storage | Tentukan arti PastiSukses di dashboard dan hubungannya dengan akun testing Doran. Pengelolaan sesi dan login lokal perlu izin serta prosedur pemulihan. Tampilkan status antrean terlebih dahulu. Cache, worker, dan storage masuk prosedur operasional sesuai kemampuan hosting. |
| Cleanup | Activity log, notifikasi, failed jobs, temporary uploads, stale records, dan reset token kedaluwarsa | Utamakan pekerjaan terjadwal untuk data yang lewat masa simpan. Tetapkan definisi stale, pengecualian, serta retensi audit sebelum pembersihan. |
| Access Control | Maintenance mode | Tentukan tindakan yang diblokir, siapa yang boleh mengubah status, dan jalur pemulihan jika dashboard tidak dapat diakses. |
| Console | Console atau Terminal | Jika diperlukan, mulai dengan katalog aksi operasional yang input dan izinnya ditetapkan. Tunda console perintah bebas hingga kebutuhan operasional dan kemampuan hosting jelas. |

## Alur tindakan operasional yang diusulkan

1. Operator membuka detail aksi dan melihat lingkungan target, cakupan, serta dampaknya.
2. Backend memeriksa hak aksi dan prasyarat. Operasi berisiko menggunakan konfirmasi yang menyebut target dan dampaknya.
3. Sistem mencatat permintaan serta status proses. Jika pekerjaan sudah berjalan atau hasilnya belum pasti, tampilkan statusnya sebelum menerima percobaan ulang.
4. Operator melihat hasil dan melihat riwayat audit. Jika ada kegagalan, tampilkan langkah tindak lanjut sesuai jenis operasi dan kondisi data.

## Kebutuhan data

| Data | Kolom inti usulan |
| --- | --- |
| Pemeriksaan layanan | layanan, status, diperiksa_pada, kode_hasil opsional |
| Audit tindakan | id, pelaku_id, aksi, tipe_target, target_id opsional, lingkungan, status, diminta_pada, selesai_pada, referensi_eksekusi, kode_hasil opsional |
| Status backup | Jika hosting menyediakan aksesnya, simpan atau tampilkan waktu backup, cakupan, status, lokasi referensi, serta waktu uji restore terakhir. |
| Konfigurasi operasional | kunci, nilai yang boleh ditampilkan, diubah_oleh, diubah_pada. Simpan nilai rahasia hanya dalam konfigurasi server. |

## Skenario gagal dan kriteria penerimaan

- Permintaan tanpa izin ditolak backend meskipun URL atau endpoint diketahui.
- Pemeriksaan layanan yang gagal menampilkan status dan waktu pemeriksaan terakhir.
- Jika tindakan berjalan lama atau respons terputus, operator masih dapat melihat statusnya. Pengulangan yang dapat membuat perubahan ganda harus dicegah.
- Penonaktifan login lokal dan perubahan maintenance mode memiliki jalur pemulihan jika operator kehilangan akses.
- Backup baru dianggap siap untuk pemulihan setelah prosedur restore diuji pada lingkungan yang sesuai.
- Cleanup mempertahankan data yang masih berada dalam masa retensi, termasuk audit untuk tindakan sensitif.

## Baca status dan telusuri tindakan

- **Overview** menampilkan sumber pemeriksaan, status, waktu pemeriksaan terakhir, dan ringkasan jika layanan bermasalah. Bedakan gangguan, belum diperiksa, dan pemeriksaan sudah lama. Tentukan apakah pemeriksaan manual dan terjadwal diperlukan.
- **Activity Log** memungkinkan filter pelaku, target, jenis, hasil, dan waktu. Aksi bisnis seperti persetujuan serta tiket mengikuti penanggung jawab dan izin sumbernya. Audit tidak menampilkan rahasia atau data yang tidak diperlukan.
- **User Management** menampilkan identitas, sumber akun, status onboarding, keanggotaan Creative, dan role aktif secara terpisah. Perubahan role atau sesi harus menunjukkan akun target, dampak, dan catatan hasil.
- **Tiket dukungan** memakai ID dan status yang sama dengan Help and Support. Dashboard ini dapat menerima eskalasi teknis sesuai cakupan operator.

## Siklus aksi terkontrol

| Tahap | Perilaku |
| --- | --- |
| Periksa | Tampilkan tujuan, lingkungan, dampak, izin dan prasyarat. |
| Konfirmasi | Usulan tindakan yang berdampak tinggi memerlukan konfirmasi yang menyebut target dan akibatnya. |
| Jalankan | Simpan ID tindakan, pelaku, target, dan waktu. Tolak akses tanpa izin serta cegah eksekusi ganda. |
| Pantau | Tampilkan status usulan seperti menunggu, berjalan, berhasil, atau gagal. Jika respons putus, baca status sebelum mencoba ulang. |
| Pulihkan | Tampilkan ringkasan hasil, pedoman pemulihan yang disepakati, dan audit tindakan. |

Usulan awal mempertahankan reset, restore, dan migrasi di prosedur operasional. Jika nanti ada Terminal, mulai dengan katalog tindakan yang diizinkan dan tidak membutuhkan perintah bebas. Status backup perlu mencantumkan waktu uji pemulihan terakhir bila tersedia.

## Pemeriksaan tambahan

Uji operator tanpa izin tindakan, prasyarat gagal, dua tindakan bersamaan, maintenance menutup akses UI, dan pemulihan jika Admin terakhir kehilangan akses. Untuk log dan cleanup, uji media atau data yang masih direferensikan dan audit yang masih dalam retensi. Gunakan operational_audit_events dan service_checks jika perlu histori.

## Riwayat usulan review Main App

Dasar keputusan berlaku sesuai jawaban pengguna. Catatan di bawah merekam tahap review. Rancangan awal di atas menjadi acuan Main App.

- **ADM-01** — Dasar keputusan: hanya Admin membuka Dashboard Admin. Pisahkan izin baca status, audit, kelola akun, izin, cabut sesi, tiket, dan maintenance per tindakan. Antrean tiket biasa dibagi dengan Manajer dan SPV. Antrean awal tiket login berada di Admin. Setiap tiket hanya ditangani satu petugas aktif.
- **ADM-02** — **Usulan.** Usulan cakupan, tanpa menetapkan urutan rilis: Overview, Activity Log, User Management, dan akses tiket. Health checks bisa manual atau terjadwal sesuai hosting. Ringkasan antrean serta alert menyusul ketika sumber dan ambangnya jelas.
- **ADM-03** — **Usulan.** Usulan tafsir: PastiSukses adalah referensi akun uji Doran. Batasi pemakaian akun uji pada lingkungan development atau pengujian yang disetujui. Monitoring produksi memakai pemeriksaan layanan yang tidak bergantung pada login akun uji jika IT menyediakan jalurnya.
- **ADM-04** — **Usulan.** Admin dapat menangguhkan dan mengaktifkan ulang akses aplikasi dengan alasan yang diaudit. Status onboarding dan keanggotaan tetap terpisah. Cegah tindakan yang menghilangkan satu-satunya akses Admin tanpa jalur pemulihan yang tersedia.
- **ADM-05** — **Usulan.** dashboard menampilkan status layanan, antrean, dan pekerjaan operasional yang sudah punya izin serta prasyarat jelas. Migrasi, reset, restore, dan inisialisasi hosting tetap melalui prosedur deployment atau pemulihan. Terminal, bila dibutuhkan, memakai daftar aksi terkontrol.
- **ADM-06** — **Usulan.** hanya Admin berwenang mengaktifkan maintenance. Halaman status dan jalur pemulihan operator tetap tersedia bila mungkin. Jika UI atau login lokal terdampak, gunakan jalur hosting atau prosedur pemulihan yang diaudit.
- **ADM-07** — **Usulan.** Admin atau operator hosting yang ditunjuk menangani backup dan restore. Cakup database, file yang dibutuhkan, dan dokumentasi konfigurasi yang dikelola terpisah. Uji restore sebelum produksi dan setelah perubahan penting pada penyimpanan atau skema.
- **ADM-08** — Kandidat awal untuk review: audit tindakan sensitif 1 tahun, notifikasi 90 hari, failed jobs 30 hari, dan file sementara 7 hari. Cleanup hanya untuk data kedaluwarsa, tanpa referensi aktif atau kewajiban simpan. Definisikan stale per modul sebelum pembersihan.
- **ADM-09** — **Usulan.** tampilkan log terstruktur dengan akses Admin. Ekspor audit dan retry pekerjaan menjadi izin terpisah serta tercatat. Samarkan kredensial, token, payload mentah, dan isi sensitif yang tidak diperlukan.

## Menu utama terminal

Menu utama terminal dibuka dengan php artisan creative:terminal. Login satu kali sebagai Admin lokal, lalu pilih Sesi saya, Daftar akun, Persetujuan Creative, atau Keluar. Persetujuan Creative menyediakan Lihat antrean, Buka permohonan, dan Kembali. Perintah onboarding:review tetap menjadi alias. Endpoint GET /api/auth/local/accounts hanya menerima sesi Admin lokal aktif dan memberikan daftar akun baca saja berisi ID, nama, divisi, status onboarding, dan role.

Menu Detail akun membuka profil berdasarkan ID melalui GET /api/auth/local/accounts/{id}. Hanya sesi Admin lokal aktif yang dapat membacanya. Detail berisi nama, username dan sumber login, email tersimpan, WhatsApp, divisi, onboarding, role aktif, dan tanggal pembuatan. Login Doran mengisi users.email yang kosong jika respons memuat email valid dan email belum digunakan akun lain. Email yang sudah tersimpan diperbarui dari Doran jika valid dan tidak bentrok. Benturan email tidak menghalangi login atau menggabungkan akun. Akun lama memperoleh email saat login Doran berikutnya.

## Status akses akun

Admin menangani penangguhan sementara dan pembukaannya untuk akun User biasa serta memiliki wewenang sistem pada akun Creative. Manajer dan SPV menangani kedua aksi pada akun Creative sesuai hierarki. Admin tetap dapat menangani aksi yang sama. Alasan penangguhan wajib diisi dan tercatat dalam histori. Pengelola dapat memilih tanggal berakhir otomatis tanpa mengisi jam. Sistem membuka penangguhan pukul 08.00 WIB pada tanggal tersebut untuk semua akun. Pembukaan manual tetap tersedia. Bagian implementasi berikut mencatat cakupan API lama.

Admin lokal dapat menangguhkan atau mengaktifkan kembali akun lain dari Detail akun melalui PATCH /api/auth/local/accounts/{id}/access. Kirim access_status dan reason. Aksi memerlukan konfirmasi di terminal. Perubahan dicatat secara atomik dan status onboarding serta role dipertahankan. Sesi lama ditolak pada permintaan berikutnya dan pengguna perlu login kembali setelah pengaktifan.

## Pengelolaan akun melalui terminal

Admin lokal dapat mengelola role, mencabut semua sesi, memberi atau mencabut izin assessment.hrd untuk role User, mereset password identitas lokal, mengoreksi nama/email/WhatsApp atau username lokal, serta membaca riwayat tindakan dari Detail akun. Semua perubahan meminta alasan. Username Doran mengikuti sumber. Pencarian daftar akun mendukung nama/username dan filter akses, role, onboarding, serta divisi. Creative memerlukan persetujuan sebelum role Creative diberikan. Admin sendiri dan role Admin dilindungi dari perubahan role atau reset melalui jalur ini.

## Izin Sub App

Pengelolaan izin tambahan di terminal berada di Detail akun → Izin Sub App → Creative Space → Assessment HRD. Pemberian dan pencabutan tetap memakai permission assessment.hrd pada user_permissions. Izin ini hanya untuk akun dengan role User dan tidak mengubah role utama. Pilihan izin Sub App lain ditambahkan setelah kebutuhannya ditetapkan.

## Atribut yang mengikuti Doran

Keputusan terbaru: untuk akun dengan identitas Doran, username, password, dan email mengikuti Doran dan tidak dapat diubah pengguna maupun Admin melalui Creative Universe. Password Doran tidak disimpan. Saat login berhasil, username dan email valid diperbarui dari respons Doran; jika email bentrok dengan akun lain, nilai sebelumnya dipertahankan dan akun tidak digabung. Nama dan WhatsApp tetap dapat dikelola sesuai izin. Akun yang juga memiliki identitas lokal tetap mengikuti pembatasan atribut Doran.


## Dashboard Admin di terminal lokal

Dari Home, Admin lokal aktif dapat membuka **Dashboard Admin**. Ringkasan menghitung permohonan Creative berstatus pending dari antrean yang sama dengan menu persetujuan. Pilih Daftar akun, Detail akun, Persetujuan Creative, atau Riwayat tindakan akun. Riwayat dibuka berdasarkan ID akun dan memakai endpoint pengelolaan serta status akses yang sudah ada.

Backend memeriksa sesi lokal dan role Admin aktif saat dashboard dibuka. Manajer dan SPV tetap mengakses antrean persetujuan Creative dari menu mereka. Dashboard juga menyediakan ringkasan akun, status operasional saat dibuka, serta log aktivitas lintas akun.


## Ringkasan operasional dan log aktivitas lokal

- Ringkasan menampilkan akun aktif, akun ditangguhkan, keanggotaan Creative yang belum berakhir, dan persetujuan yang menunggu.
- Status operasional memisahkan keadaan saat membuka dashboard (sesi, jalur Admin lokal, maintenance dan antrean) dari hasil pemeriksaan yang disimpan. Keberadaan sesi tidak dianggap uji login ulang. Aksi **Jalankan pemeriksaan sekarang** menguji database, endpoint kesehatan DORAN bila tersedia, antrean database, status migrasi, serta laporan backup. Tidak menjalankan migrasi, backup, restore, atau job antrean.
- Admin lokal aktif dapat membuka hasil terbaru dan detail 10 pemeriksaan terakhir. Hasil mencatat waktu, sumber (manual, Artisan, atau terjadwal), pelaku manual, serta rincian per layanan. Bedakan **Belum diperiksa**, **Baik**, **Gagal**, **Perlu perhatian**, dan **Tidak tersedia**. Hasil lebih lama dari 120 menit diberi penanda kedaluwarsa.
- Jadwal Laravel terdaftar setiap jam dan tidak berjalan sendiri tanpa runner. Pemeriksaan manual dan terjadwal memakai kunci cache yang sama; permintaan bertumpang tindih tidak menyimpan hasil ganda. Status gagal atau peringatan baru ditulis ke log aplikasi. Kanal alert eksternal belum diputuskan. Ambang jumlah job database hanya berlaku jika dikonfigurasi.
- DORAN memakai endpoint HTTPS terpisah yang disetujui IT dan tidak mengirim kredensial login. Tanpa konfigurasi, statusnya **Tidak tersedia**. Backup membaca laporan operator, menampilkan cakupan serta waktu backup dan uji restore terakhir; tidak memverifikasi isi backup. Tanpa laporan, statusnya **Tidak tersedia**. Kontrak dan cara menjalankan runner dijelaskan di Spesifikasi Teknis dan Deployment.
- Log aktivitas lintas akun membaca pengelolaan akun, perubahan status akses, persetujuan Creative yang tersimpan, dan percobaan login. Filter mendukung sumber, ID pelaku, ID target, hasil, serta rentang tanggal. Data paginasi berisi waktu, sumber, aksi, ID pelaku, ID target, dan hasil. Alasan, perangkat, serta payload perubahan tidak dikirim lewat log ini. Permohonan yang ditolak tetap mengikuti penghapusan pada alur onboarding.
- Tiket mengikuti modul Help and Support. Kontrol maintenance dan login lokal, serta cleanup token reset, mengikuti implementasi lokal di bagian Maintenance dan tindakan sistem. Operasi backup/restore dan cleanup lain tetap terpisah.
- Pilih menu dan filter berkategori dengan panah atas/bawah lalu Enter. Isian seperti ID dan rentang tanggal tetap diketik. Terminal yang tidak mendukung tombol panah menyediakan jalur pilihan angka.
- Suite Laravel lulus 44 tes dan 410 assertion, termasuk akses Admin, filter, dan pembatasan isi log. Uji interaktif pada ConPTY Windows dengan Admin uji dan SQLite terisolasi memverifikasi Home Admin → Dashboard Admin → Status operasional, kembali, dan Ctrl+C. Filter log diuji lewat API; tindakan pengelolaan akun tidak dicoba secara interaktif pada pemeriksaan ini.

## Verifikasi Overview dan Status Operasional

Migrasi `2026_11_27_000012_create_service_checks` diterapkan pada SQLite lokal. Job terjadwal dipicu lewat `schedule:test` dan hasilnya terbaca kembali: database baik, migrasi terkini, antrean memakai `sync`, endpoint DORAN belum dikonfigurasi, dan laporan backup belum tersedia. Uji ConPTY Windows dengan SQLite terisolasi memverifikasi hasil kosong, pemeriksaan manual, penyimpanan, dan detail riwayat. Suite Laravel lulus 48 tes dan 446 assertion. Runner permanen Windows/hosting, endpoint DORAN nyata, dan laporan operator nyata belum diaktifkan pada pemeriksaan ini.

## Maintenance dan tindakan sistem di terminal lokal

- **Dashboard Admin → Maintenance dan tindakan sistem** menyediakan aktivasi/nonaktivasi maintenance, aktivasi/nonaktivasi login Admin lokal baru, dan pembersihan token reset kedaluwarsa. Ini implementasi lokal, bukan keputusan untuk hosting. Daftar aksi tetap; tidak ada input perintah bebas. Panel menampilkan target, lingkungan, dampak, dan konfirmasi dengan **Tidak** sebagai pilihan awal.
- Maintenance dari dashboard memakai mode Laravel dan memblokir portal serta API biasa. Admin lokal dari loopback masih dapat masuk kembali dan membuka panel pemulihan yang terbatas. Maintenance yang dibuat di luar dashboard tidak dipulihkan atau diberi pengecualian oleh fitur ini. Login lokal yang dinonaktifkan tidak mencabut sesi yang sudah berjalan. Sistem menolak kombinasi yang menutup jalur pemulihan dalam mode maintenance.
- Jika sesi hilang, operator OS lokal memakai `php artisan creative:recover-operations maintenance` atau `php artisan creative:recover-operations local-login`. Pemulihan CLI mencatat sumber `cli` tanpa mengaku sebagai akun pengguna. Cleanup mengikuti masa berlaku broker reset, tidak mengubah akun, sesi, atau token yang masih berlaku.
- Aksi mendapat referensi UUID, pencatatan pelaku/sumber, waktu, status, dan kode hasil. Pengiriman ulang dengan referensi yang sama membaca hasil yang sama. Panel membuka 20 tindakan terakhir atau mencari referensi tertentu. Jika respons putus, periksa audit dan keadaan sistem sebelum mengulang. Audit tindakan sistem terpisah dari log lintas akun.
- Menu **Lihat prosedur dan pemulihan** menjelaskan batas aksi. Cabut semua sesi per akun tetap di Detail akun. Clear/optimize cache, link public storage, restart worker, proses antrean, serta operasi database dan backup/restore tetap lewat prosedur operator/deployment. Retry job dari dashboard, kontrol sesi global, `PastiSukses`, dan cleanup dengan aturan retensi yang belum disepakati tidak diaktifkan.

Verifikasi: migrasi `2026_11_27_000013_create_operational_actions` diterapkan di SQLite lokal. Uji ConPTY Windows dengan salinan backend serta SQLite dan storage terisolasi memverifikasi batal tanpa efek, aktifkan maintenance, login kembali saat maintenance, pulihkan dari panel, nonaktifkan login baru, pemulihan CLI, dan empat entri audit. Suite Laravel lulus 54 tes dan 490 assertion. Pemeriksaan akhir workspace aktif menunjukkan maintenance nonaktif, login Admin lokal diizinkan, dan tidak ada audit aksi uji di database aktif.

## Tiket bantuan di Dashboard Admin lokal

Ringkasan dashboard menampilkan jumlah tiket Masuk. Antrean, detail, dan tindakan memakai API yang sama dengan Dashboard Pimpinan. Log aktivitas menerima filter sumber `support` dan menampilkan status peristiwa, pelaku, ID akun pelapor, ID tiket, dan waktu. Isi laporan, catatan tindakan, dan chat tersedia sesuai akses pada fitur pemiliknya.

## Pemulihan sinyal dan popup terminal

Log Admin menampilkan kegagalan sinyal terakhir per upaya pemulihan, dengan status pending, recovered, exhausted, atau cancelled melalui sumber notification.

## Referensi Messages dan status operasional lokal

Menu operasional menampilkan keberhasilan dan kegagalan terakhir tiap layanan serta penanda pemeriksaan kedaluwarsa. Backup SQLite lokal dan pemulihan ke file terisolasi berhasil. Tabel pemeriksaan menampilkan status dan waktu restore. SQLite yang sedang dipakai tidak dipulihkan atau ditimpa.

## Checkpoint eksekusi Main App · 30 November 2026

Task CreativeUniverse-MainApp memakai Windows PowerShell dan PHP Laragon 8.2.31. Task berjalan setiap menit selama akun Windows aktif. Eksekusi otomatis terakhir yang diperiksa pada 30 November 2026 pukul 11.00 UTC+7 melaporkan kode 0 dan menyimpan pemeriksaan database terjadwal berstatus sehat. Retry broadcast juga tercatat berjalan setiap menit.

## Pemulihan sinyal percakapan dan insiden broadcast

GET /api/admin/dashboard/broadcast-incidents menyediakan ringkasan kegagalan yang telah mencapai batas percobaan, dikelompokkan per kanal dan tanggal, dengan jumlah dan waktu terakhir. Endpoint memakai izin Admin lokal.

## Paket backup SQLite dan berkas privat

Backup lokal sekarang mencakup snapshot SQLite dan berkas privat yang dirujuk snapshot, termasuk bukti tiket, lampiran chat, serta foto profil. Laporan operasional menunjukkan cakupan database_and_files. Berkas hilang, checksum berbeda, atau restore gagal membuat pemeriksaan gagal. Paket disimpan di lokasi privat dan membutuhkan perlindungan akses operator.

## Bukti worker dan simulasi retensi terperinci

Pemeriksaan antrean sekarang memisahkan jumlah job database dari bukti worker. Job probe dijadwalkan tiap lima menit pada koneksi antrean persisten yang didukung. Status worker observed, unobserved, stale, atau not_applicable untuk sync. Simulasi retensi kini melaporkan kandidat per kategori dan paket tiket selesai.

### Verifikasi antrean database setelah migrasi 000023

Migrasi 000023 menyediakan tabel jobs yang dipakai driver database. Verifikasi worker antarproses menggunakan PHP 8.2.31 dengan SQLite dan cache berkas terisolasi. Dua probe menghasilkan satu job. Setelah queue:work database --once mengambil job, jumlah job menjadi nol dan status worker berubah dari unobserved ke observed.
