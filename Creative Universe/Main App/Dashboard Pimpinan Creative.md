# Dashboard Pimpinan Creative

Home Manajer dan SPV menyediakan pintasan menuju Management Dashboard (/management/). Detail antrean, pekerjaan, dan performa yang boleh dilihat tetap tersedia di Dashboard Pimpinan sesuai cakupan masing-masing.

[[Main App]]

Dashboard Pimpinan Creative memberi Manajer yang mencakup seluruh pekerjaan dan SPV yang berfokus pada Design satu tempat untuk memantau kegiatan tim Creative, meninjau laporan kendala aplikasi, dan melihat rekam jejak Creative Agent sesuai cakupan akses. Jika penanganan kendala membutuhkan pemeliharaan teknis, usulkan penerusan ke Dashboard Admin dan Operasional.

## Rancangan awal Dashboard Pimpinan

Manajer dan SPV memakai susunan yang sama. Utamakan **Antrean Keputusan**, lalu **Tiket**, **Anggota Creative**, dan **Rekam Kerja**. Manajer melihat cakupan tim Creative. SPV melihat cakupan Design. Antrean persetujuan onboarding dan tiket mengikuti wewenang khusus yang dicatat dalam [[Onboarding dan Persetujuan Creative]] dan [[Help and Support]].

Antrean menampilkan hal yang masih perlu keputusan. Setiap item menyebut tindakan, sumber, dan status terbaru. Buka detail pada modul pemilik dan periksa lagi izin serta status sebelum menyimpan keputusan. Jika item diproses petugas lain, tampilkan hasil terbaru. Pengelolaan profil anggota aktif, perpindahan, dan perubahan akses mengikuti [[Pengelolaan Akun]] serta hierarki yang berlaku.

Rekam Kerja memakai filter anggota dan periode. Tampilkan indikator hanya jika sumber, cakupan, dan definisinya tersedia. Bedakan nilai nol, data belum tersedia, dan gagal dimuat. Ringkasan serta detail selalu menggunakan izin data yang sama. Dashboard dapat menautkan kegiatan dan penilaian dari modul pemilik ketika tersedia. Rekap permintaan mendadak per pengaju dan divisi memakai histori Urgent Request dari ODCS Design. Rekap tersedia bagi Manajer dan SPV Design sesuai cakupan. Admin dapat menelusuri data sumber melalui akses sistemnya. Catatan keterlambatan yang relevan juga dibaca pada rapor Creative sesuai izin. Aturan penilaian, kuota, timer, dan keputusan bisnis tetap ditetapkan per modul.

## Riwayat rancangan panel

| Bagian | Isi awal | Ketergantungan |
| --- | --- | --- |
| Laporan kendala | Daftar laporan, status, penanggung jawab, dan tindak lanjut. Contohnya, pengguna tidak bisa mengganti foto profil di Pengaturan Akun. | Tiket biasa berasal dari antrean bersama Admin, Manajer, dan SPV. Tiket login muncul untuk Manajer atau SPV setelah dialihkan oleh Admin. Satu tiket mempunyai satu petugas aktif. |
| Rekam jejak Creative Agent | Daftar anggota dan aktivitas kerja yang sumbernya sudah tersedia. | Profil berasal dari Profil Anggota Divisi Creative. Aktivitas diambil dari Sub App setelah definisi peristiwanya disepakati. |
| Ringkasan kegiatan Sub App | Ringkasan per modul ketika sumber dan indikatornya sudah jelas. | Retail Store sudah memiliki usulan indikator KV. Tetapkan indikator dan izin sebelum menampilkannya di dashboard. ODCS dan Creative Space mengikuti rancangan masing-masing. |

Manajer dan SPV Design menangani pengajuan Creative sehari-hari. Saat pengajuan baru masuk, keduanya menerima notifikasi di dalam portal. Keduanya dapat memproses semua permohonan dan wajib memilih role sebelum menyetujui. Pilihan yang dapat mereka tetapkan adalah role Creative Agent. Penetapan role Manajer atau SPV diteruskan ke Admin. Keputusan 10 Desember 2026: antrean, detail, dan tindakan persetujuan berada di section Creative Approvals dalam Management Dashboard (/management/). Gunakan view persetujuan bersama Admin Dashboard dengan izin per aksi yang berbeda. Tidak ada route persetujuan independen. Onboarding dan Persetujuan Creative

## Alur laporan kendala yang diusulkan

1. Pengguna mengirim laporan berisi fitur yang terdampak, kendala yang dialami, dan langkah yang memunculkannya. Bukti dapat ditambahkan jika fitur mendukungnya.
2. Pimpinan yang berwenang melihat tiket masuk. Aksi Proses kendala mengambil tiket biasa dan membuka percakapan sesuai aturan Help and Support. Tiket login yang dialihkan ditindaklanjuti secara manual melalui kontak pelapor.
3. Jika butuh tindak lanjut teknis, teruskan laporan ke operator yang berwenang dengan referensi laporan yang sama.
4. Catat hasil penanganan. Tentukan perubahan status mana yang perlu disampaikan kepada pelapor melalui Pusat Notifikasi.

## Pengelolaan Creative Space

Pengaturan spesialisasi dan penilaian batch direncanakan di dashboard ini. Saat Manajer atau SPV Design menetapkan kategori Design yang menangani client eksternal pada Designer, izin membuat task sendiri dan mencatat ACC client otomatis melekat pada kategori tersebut. Lihat [[Pengajuan Request Design#Task dari client eksternal]]. Penilaian batch mengikuti cakupan dan izin per anggota serta aspek. Manajer menerbitkan rapor yang siap. Lihat [[Assessment Bulanan Creative#Simpan batch, terbitkan, dan koreksi]]. Bagian HRD tetap hanya dapat diisi oleh User dengan izin Assessment HRD atau Admin.

## Pengaturan tanggal libur ODCS Design

Manajer Creative Production dan SPV Design dapat membuka pengaturan kalender libur ODCS Design di Dashboard Pimpinan Creative. Kalender memakai tanggal merah nasional Indonesia sebagai libur bawaan untuk sementara. Leader dapat menambah atau menyesuaikan tanggal yang ditandai libur. Kalender ini dipakai pada kuota Designer, estimasi deadline otomatis, ketersediaan deadline manual, dan hitungan jam kerja SLA. Penambahan tanggal libur memicu penghitungan ulang target deadline dan tenggat SLA yang masih berjalan pada task Design yang terdampak. Lihat [[Matriks Kuadran Design#Kuota harian Designer]].

## Pengaturan SLA kategori Design

Manajer Creative Production dan SPV Design dapat mengisi dan mengubah durasi SLA per kategori Design dari dashboard saat web sudah production. Durasi yang baru berlaku untuk brief yang di-ACC setelah perubahan. Lihat [[Matriks Kuadran Design#Perubahan durasi SLA kategori]]. Di pengaturan kategori yang sama, Manajer atau SPV Design dapat menetapkan batas putaran revisi minor Pengorder per kategori. Aturan saat ACC sama seperti durasi SLA, yaitu task menyimpan batas putaran yang berlaku saat brief diterima. Lihat [[Kategori Design#Pengaturan batas revisi minor per kategori]].

## Operasional ODCS Video

Manajer Creative Production melihat ACC brief, prioritas, penugasan, review hasil, pembatalan, dan monitoring publikasi. Manajer mengatur kuota akun serta memutuskan permintaan tambahan sesuai cakupan Video. Lihat [[Operasional ODCS Video]] dan [[Kuota Video per Akun#Penerapan kuota di ODCS]].

## Alur melihat rekam jejak

1. Pimpinan memilih anggota dan periode. Backend membatasi daftar anggota dan aktivitas sesuai Peran dan Hak Akses.
2. Dashboard menampilkan aktivitas yang tersedia beserta modul sumber dan waktu kejadian. Jika pengguna memiliki izin, tautkan ke detail di modul sumber.
3. Jika data belum tersedia, tampilkan status tersebut. Penggunaan Work Profile Rating atau Performance menunggu definisi penilaian dan aturan visibilitas pada Profil Anggota Divisi Creative.

## Data yang dibutuhkan

| Data | Usulan kolom dan aturan |
| --- | --- |
| Laporan kendala | Gunakan tiket dan status dari Help and Support. Skema dirinci di Tabel Dukungan dan Operasional. |
| Tindak lanjut laporan | Gunakan histori tiket Help and Support agar penanganan dari kedua dashboard tercatat pada referensi yang sama. |
| Rekam aktivitas anggota | anggota_id, modul_sumber, jenis_aktivitas, referensi_objek, waktu_kejadian. Sumber tetap di Sub App. Tentukan kebutuhan penyimpanan ringkasan setelah pola pembacaan jelas. |

## Skenario gagal dan kriteria penerimaan

- Pimpinan melihat antrean tiket biasa dan tiket login yang ditugaskan oleh Admin. Akses rekam jejak dan tautan langsung ke pekerjaan mengikuti cakupan Manajer atau SPV Design.
- Jika laporan diteruskan, status dan riwayat tetap dapat ditelusuri dari referensi yang sama.
- Jika Sub App belum menyediakan data, tampilkan bahwa data belum tersedia. Bedakan kondisi itu dari periode yang memang tidak memiliki aktivitas.
- Jika anggota pindah tim atau objek sumber diarsipkan, periksa ulang izin saat membuka detail.
- Jika sumber terlambat atau gagal dimuat, tampilkan status pemuatan dan waktu data terakhir jika tersedia.

## Struktur panel dan sumber data

| Panel | Tampilan yang diusulkan | Sumber |
| --- | --- | --- |
| Ringkasan tim | Anggota aktif, pekerjaan yang perlu tindakan, dan indikator yang sudah mempunyai definisi. | Profil Anggota Divisi Creative dan modul kerja. |
| Antrean keputusan | Permohonan onboarding, output Design untuk review, revisi tambahan, jeda, serta tiket dalam cakupan. | Modul pemilik keputusan. Kartu membuka entitas asal dengan izin yang sama. |
| Rekam jejak | Filter anggota, periode, dan modul. Perlihatkan aktivitas dengan tanggal serta tautan detail bila diizinkan. | ODCS, Retail Store, dan Creative Space sesuai data yang tersedia. |
| Kelola Creative Space | Spesialisasi dan penilaian batch sesuai rencana. | Katalog spesialisasi dan Assessment Creative Space. |
| Dukungan | Tiket sesuai penugasan atau izin tim, dengan tindakan Proses kendala jika berhak. | Help and Support. |

## Perilaku operasional

1. Tentukan konteks Manajer atau SPV sebelum memuat data. Pembatasan berlaku pada jumlah ringkasan, pencarian, drill-down, serta ekspor jika nanti tersedia.
2. Ketika membuka item, tampilkan sumber, status terbaru, dan tindakan yang diizinkan. Jika dua orang menangani item yang sama, baca ulang keputusan yang telah tersimpan dan cegah perubahan ganda.
3. Dashboard membaca data sumber. Bedakan belum ada aktivitas, data periode belum lengkap, dan sumber gagal. Jika ringkasan memakai snapshot, tampilkan waktu pembaruannya.
4. Assessment batch menjalankan validasi per anggota dan per aspek. Cakupan HRD tetap hanya bagi User dengan izin Assessment HRD atau Admin. Manajer menerbitkan hasil sesuai aturan Creative Space. Batch dapat berhasil sebagian. Baris yang tidak valid tetap tertunda dengan alasan sehingga penilai dapat memperbaikinya.
5. Metrik operasional dan nilai Assessment ditampilkan dengan sumber serta periode yang berbeda. Pemetaan nilai otomatis dari ODCS masih rencana.

## Pemeriksaan tambahan

Uji SPV membuka angka atau item di luar cakupan, anggota pindah tim ketika halaman masih terbuka, dua pemeriksa mengambil keputusan bersamaan, serta satu baris batch yang tidak valid. Keputusan tetap tercatat pada modul sumber, termasuk tiket yang diteruskan ke operator.

## Riwayat usulan review Main App

Dasar keputusan berlaku sesuai jawaban pengguna. Catatan di bawah merekam tahap review. Rancangan awal di atas menjadi acuan Main App.

- **LDR-01** — **Usulan.** dahulukan daftar keputusan yang perlu tindakan, lalu ringkasan Creative Agent dan rekam jejak. Susunan panel spesifik Manajer dan SPV masuk pembahasan desain halaman. Tidak ada pembagian rilis yang ditetapkan dalam dokumen fondasi.
- **LDR-02** — Dasar keputusan: Manajer mencakup seluruh pekerjaan dan SPV berfokus pada Design. Usulan: agregat mengikuti izin data. Keinginan menampilkan semua data Creative Agent di dashboard dibedakan dari kebijakan siapa yang boleh melihat detail.
- **LDR-03** — **Usulan.** satu antrean untuk onboarding, review hasil Design, revisi tambahan, jeda, dan tiket dalam cakupan. Dashboard boleh memulai aksi yang sah melalui modul sumber. Penetapan Manajer dan SPV tetap hanya Admin. Penanganan tiket tetap satu petugas aktif.
- **LDR-04** — **Usulan.** mulai dari jumlah task selesai, menunggu review, keterlambatan dengan target yang sah, dan durasi jika data tersedia. Tampilkan periode dan sumber. Data belum tersedia ditandai jelas. Pemetaan metrik ke Assessment menunggu review ODCS.
- **LDR-05** — **Usulan.** Usulan dari Fondasi Portal: Manajer mengelola seluruh spesialisasi dan SPV terbatas pada Design. Penonaktifan menghentikan pilihan baru. Penugasan aktif ditinjau tanpa menghapus histori.
- **LDR-06** — Dasar keputusan: SPV menilai Designer, Manajer menilai Creative lain serta dapat mengisi atau mengoreksi Designer, dan bagian HRD hanya oleh User yang diberi izin atau Admin. Manajer menerbitkan. Keputusan akhir: validasi dan simpan per anggota. Tampilkan hasil setiap baris, termasuk alasan pada baris yang tertunda.
- **LDR-07** — **Usulan.** mulai dengan filter periode dan anggota. Tambahkan peringatan untuk antrean yang memerlukan tindakan, serta ekspor hanya bila diizinkan. Histori anggota pindah tim dibuka berdasarkan cakupan yang berlaku, dengan data sensitif mengikuti izin modul sumber.


## Dashboard Pimpinan di terminal lokal

Manajer Creative Production dan SPV Creative Designer yang sudah menyelesaikan onboarding dapat membuka Dashboard Pimpinan Creative dari Home. Panel pertama menampilkan jumlah permohonan Creative yang menunggu, lalu membuka antrean persetujuan dari modul onboarding. Kedua peran memakai cakupan antrean onboarding yang sama. Cakupan kerja SPV pada Design berlaku ketika data pekerjaan dari ODCS tersedia.

Menu memuat ulang ringkasan ketika kembali dari antrean. Endpoint memeriksa role aktif saat diminta. Penetapan role dalam persetujuan tetap mengikuti aturan onboarding, termasuk pembatasan penetapan Manajer dan SPV kepada Admin. Panel task, tiket, performa, dan Assessment menunggu modul sumbernya.

Pilihan terminal mengikuti navigasi Home: panah atas/bawah lalu Enter, dengan pilihan angka sebagai cadangan. Pemeriksaan interaktif perubahan navigasi dilakukan dari Home Admin lokal, bukan akun Doran.

Verifikasi lokal memakai suite Laravel dengan SQLite. Sebanyak 44 tes dan 395 assertion lulus, termasuk akses Manajer dan SPV, penolakan untuk User dan Admin lokal, serta perubahan role pada sesi yang sama. Tampilan terminal belum diuji secara interaktif dengan akun Doran.

## Tiket bantuan di Dashboard Pimpinan lokal

Dashboard Manajer dan SPV menampilkan jumlah tiket Masuk dan membuka antrean yang sama dengan Admin. Detail menyediakan tindakan sesuai status dan penanggung jawab. Cakupan SPV pada pekerjaan Design tidak mempersempit antrean tiket bantuan.

## Ringkasan tim, rekam anggota dan pratinjau Assessment · 30 November 2026

Dashboard terminal menampilkan jumlah Creative Agent aktif dalam cakupan, persetujuan menunggu, serta jumlah tiket per status. Antrean dan tindakan tiket tetap memakai Help and Support bersama Admin, Manajer, dan SPV.

Panel Rekam kerja menyediakan pencarian nama, daftar berpaginasi, pemilihan anggota, dan rentang keanggotaan untuk periode bulanan. Manajer melihat empat role Creative Agent, sedangkan SPV melihat Creative Designer. Daftar dan detail memakai akun aktif di divisi Creative dengan keanggotaan aktif dan role terkini. Anggota yang keluar atau kehilangan role langsung terlepas dari cakupan. Riwayat yang tersedia berasal dari keanggotaan Creative.

Ringkasan aktivitas Sub App menampilkan sumber yang masuk cakupan. Manajer melihat ODCS Design, Produksi Video dan Foto, Retail Store, dan Creative Space. SPV melihat ODCS Design. Karena modul sumber belum menghasilkan data, status aktivitas adalah Belum tersedia dan metrik kosong. Form mengikuti izin per formulir dan belum memiliki indikator agregat yang ditetapkan.

Panel Assessment menampilkan pratinjau anggota aktif saat ini yang memiliki rentang keanggotaan pada bulan yang dipilih. Di pratinjau Manajer, cakupan meliputi Creative Agent dan SPV. Pratinjau SPV mencakup Designer. Riwayat kandidat yang sudah keluar, pengelolaan spesialisasi, rubrik, penyimpanan nilai, bagian HRD, penilaian batch, serta penerbitan memerlukan implementasi Creative Space dan kebijakan historis. Pratinjau tidak membuka nilai atau memberi tindakan Assessment.

Verifikasi API SQLite terisolasi lulus 59 tes dan 619 assertion. Pemeriksaan mencakup cakupan kedua role, pencarian literal, tiket bersama, penolakan ID di luar cakupan, pencabutan role, dan periode kandidat. Menu baru belum diuji interaktif dengan login Doran atau di hosting.

## Checkpoint uji terminal Dashboard Pimpinan · 30 November 2026

Kedua sesi terminal, Manajer dan SPV, lulus melalui menu bernomor dan server HTTP lokal dengan SQLite terisolasi. Respons autentikasi Doran memakai fixture pada salinan uji. Manajer mengambil tiket dan membuka percakapan. SPV melihat tiket yang sama sudah Diproses tanpa akses ke chat. Antrean persetujuan, pencarian anggota, histori bulan, ringkasan Sub App, dan pratinjau Assessment berjalan sesuai cakupan. Pembukaan histori role Video oleh SPV ditolak dengan HTTP 404. Pusher dan layanan Doran nyata belum diuji.

## Pengalihan dan pembukaan ulang tiket · 30 November 2026

Perlu tindakan membuka antrean persetujuan, tiket belum diambil, permintaan pengalihan, dan tiket yang masih aktif setelah dibuka ulang. Hitungan dan filter membaca sumber Help and Support yang sama.

## Checkpoint eksekusi Main App · 30 November 2026

Ringkasan sumber yang gagal memakai nilai null dan tampil sebagai Gagal dimuat. Angka nol tetap berarti antrean atau daftar kosong. Sumber Sub App yang belum ada tampil sebagai Data belum tersedia.

## Katalog dan kelanjutan tujuan Home API

Kontrak integrasi berikutnya membaca ringkasan dan peristiwa dari pemilik pekerjaan. Sumber mengembalikan kode modul, status ketersediaan, periode, cakupan, dan identitas objek stabil. Sumber memeriksa role aktif dan objek pada setiap daftar, rincian, dan aksi. Pimpinan tidak memiliki izin tambahan hanya karena melihat ringkasan. Assessment tetap milik Creative Space. Pratinjau kandidat sekarang tidak memberi izin menulis nilai dan tidak memutuskan kebijakan histori anggota keluar.
