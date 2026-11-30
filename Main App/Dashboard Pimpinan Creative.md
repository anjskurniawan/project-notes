# Dashboard Pimpinan Creative

[[Main App]]

Dashboard Pimpinan Creative memberi Manajer yang mencakup seluruh pekerjaan dan SPV yang berfokus pada Design satu tempat untuk memantau kegiatan tim Creative, meninjau laporan kendala aplikasi, dan melihat rekam jejak Creative Agent sesuai cakupan akses. Jika penanganan kendala membutuhkan pemeliharaan teknis, usulkan penerusan ke Dashboard Admin dan Operasional.

## Cakupan panel yang diusulkan

| Bagian | Isi awal | Ketergantungan |
| --- | --- | --- |
| Laporan kendala | Daftar laporan, status, penanggung jawab, dan tindak lanjut. Contohnya, pengguna tidak bisa mengganti foto profil di Pengaturan Akun. | Tiket berasal dari Help and Support. Antrean bersama Admin, Manajer, dan SPV. Satu tiket memiliki satu petugas aktif. |
| Rekam jejak Creative Agent | Daftar anggota dan aktivitas kerja yang sumbernya sudah tersedia. | Profil berasal dari Profil Anggota Divisi Creative. Aktivitas diambil dari Sub App setelah definisi peristiwanya disepakati. |
| Ringkasan kegiatan Sub App | Ringkasan per modul ketika sumber dan indikatornya sudah jelas. | Retail Store sudah memiliki usulan indikator KV. Tetapkan indikator dan izin sebelum menampilkannya di dashboard. ODCS dan Creative Space mengikuti rancangan masing-masing. |

Manajer dan SPV dapat memproses semua permohonan Creative dan wajib memilih role sebelum menyetujui. Pilihan yang dapat mereka tetapkan adalah role Creative Agent. Penetapan role Manajer atau SPV diteruskan ke Admin. Penempatan daftar permohonan di dashboard pimpinan masih berupa usulan. Onboarding dan Persetujuan Creative

## Alur laporan kendala yang diusulkan

1. Pengguna mengirim laporan berisi fitur yang terdampak, kendala yang dialami, dan langkah yang memunculkannya. Bukti dapat ditambahkan jika fitur mendukungnya.
2. Pimpinan yang berwenang melihat tiket masuk. Aksi Proses kendala menetapkan penanggung jawab dan membuka percakapan sesuai aturan Help and Support.
3. Jika butuh tindak lanjut teknis, teruskan laporan ke operator yang berwenang dengan referensi laporan yang sama.
4. Catat hasil penanganan. Tentukan perubahan status mana yang perlu disampaikan kepada pelapor melalui Pusat Notifikasi.

## Pengelolaan Creative Space

Pengaturan spesialisasi dan penilaian batch direncanakan di dashboard ini. Penilaian batch mengikuti cakupan dan izin Assessment. Manajer menerbitkan hasil. Bagian HRD tetap hanya dapat diisi oleh User dengan izin Assessment HRD atau Admin.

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

- Pimpinan melihat tiket melalui antrean Help and Support yang berlaku sama bagi Admin, Manajer, dan SPV. Akses rekam jejak dan tautan langsung ke pekerjaan mengikuti cakupan Manajer atau SPV Design.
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
4. Assessment batch menjalankan validasi per anggota dan per aspek. Cakupan HRD tetap hanya bagi User dengan izin Assessment HRD atau Admin. Manajer menerbitkan hasil sesuai aturan Creative Space. Putuskan apakah batch boleh berhasil sebagian atau harus atomik.
5. Metrik operasional dan nilai Assessment ditampilkan dengan sumber serta periode yang berbeda. Pemetaan nilai otomatis dari ODCS masih rencana.

## Pemeriksaan tambahan

Uji SPV membuka angka atau item di luar cakupan, anggota pindah tim ketika halaman masih terbuka, dua pemeriksa mengambil keputusan bersamaan, serta satu baris batch yang tidak valid. Keputusan tetap tercatat pada modul sumber, termasuk tiket yang diteruskan ke operator.

## Hasil review Main App

Dasar keputusan berlaku sesuai jawaban pengguna. Bagian berlabel usulan dan detail yang masih menunggu desain belum ditetapkan sebagai aturan final.

- **LDR-01** — **Usulan.** dahulukan daftar keputusan yang perlu tindakan, lalu ringkasan Creative Agent dan rekam jejak. Susunan panel spesifik Manajer dan SPV masuk pembahasan desain halaman. Tidak ada pembagian rilis yang ditetapkan dalam dokumen fondasi.
- **LDR-02** — Dasar keputusan: Manajer mencakup seluruh pekerjaan dan SPV berfokus pada Design. Usulan: agregat mengikuti izin data. Keinginan menampilkan semua data Creative Agent di dashboard dibedakan dari kebijakan siapa yang boleh melihat detail.
- **LDR-03** — **Usulan.** satu antrean untuk onboarding, review hasil Design, revisi tambahan, jeda, dan tiket dalam cakupan. Dashboard boleh memulai aksi yang sah melalui modul sumber. Penetapan Manajer dan SPV tetap hanya Admin. Penanganan tiket tetap satu petugas aktif.
- **LDR-04** — **Usulan.** mulai dari jumlah task selesai, menunggu review, keterlambatan dengan target yang sah, dan durasi jika data tersedia. Tampilkan periode dan sumber. Data belum tersedia ditandai jelas. Pemetaan metrik ke Assessment menunggu review ODCS.
- **LDR-05** — **Usulan.** Usulan dari Fondasi Portal: Manajer mengelola seluruh spesialisasi dan SPV terbatas pada Design. Penonaktifan menghentikan pilihan baru. Penugasan aktif ditinjau tanpa menghapus histori.
- **LDR-06** — Dasar keputusan: SPV menilai Designer, Manajer menilai Creative lain serta dapat mengisi atau mengoreksi Designer, dan bagian HRD hanya oleh User yang diberi izin atau Admin. Manajer menerbitkan. Usulan: validasi semua baris sebelum simpan batch dan batalkan satu batch jika terdapat kesalahan.
- **LDR-07** — **Usulan.** mulai dengan filter periode dan anggota. Tambahkan peringatan untuk antrean yang memerlukan tindakan, serta ekspor hanya bila diizinkan. Histori anggota pindah tim dibuka berdasarkan cakupan yang berlaku, dengan data sensitif mengikuti izin modul sumber.


## Dashboard Pimpinan di terminal lokal

Manajer Creative Production dan SPV Creative Designer yang sudah menyelesaikan onboarding dapat membuka Dashboard Pimpinan Creative dari Home. Panel pertama menampilkan jumlah permohonan Creative yang menunggu, lalu membuka antrean persetujuan dari modul onboarding. Kedua peran memakai cakupan antrean onboarding yang sama. Cakupan kerja SPV pada Design berlaku ketika data pekerjaan dari ODCS tersedia.

Menu memuat ulang ringkasan ketika kembali dari antrean. Endpoint memeriksa role aktif saat diminta. Penetapan role dalam persetujuan tetap mengikuti aturan onboarding, termasuk pembatasan penetapan Manajer dan SPV kepada Admin. Panel task, tiket, performa, dan Assessment menunggu modul sumbernya.

Pilihan terminal mengikuti navigasi Home: panah atas/bawah lalu Enter, dengan pilihan angka sebagai cadangan. Pemeriksaan interaktif perubahan navigasi dilakukan dari Home Admin lokal, bukan akun Doran.

Verifikasi lokal memakai suite Laravel dengan SQLite. Sebanyak 44 tes dan 395 assertion lulus, termasuk akses Manajer dan SPV, penolakan untuk User dan Admin lokal, serta perubahan role pada sesi yang sama. Tampilan terminal belum diuji secara interaktif dengan akun Doran.
