# Review Fondasi Creative Space

Catatan review untuk Creative Hub. Keputusan aktif dirinci di catatan spesifikasi dalam folder Creative Hub.

Status **Keputusan awal dicatat**. Bagian perbandingan dan usulan lama tetap tersedia sebagai riwayat review. Catatan awal menetapkan tiga menu, akses Report antaranggota Creative, dan Assessment yang diisi oleh Manajer, SPV, serta HRD. Temuan dari aplikasi lama menunjukkan opsi yang pernah dibuat. Aturan terbaru dirangkum pada bagian Keputusan setelah review.

## Apa yang ditemukan di dua proyek

| Area | creativeuniverse · Creative Report | apps · Creative Hub | Dampak untuk rancangan baru |
| --- | --- | --- | --- |
| Direktori | Creative Report memakai record anggota sendiri, dengan tanggal bergabung dan keluar, profil, spesialisasi, serta opsi memasukkan mantan anggota tanpa akun untuk riwayat. Daftar operasional dan histori dapat berbeda. | Direktori mengambil akun Creative aktif, dengan profil impor dan pengaturan lokal. Ada halaman Home showcase, Agents, Report, Assessment, dan Settings. | Gunakan akun dan keanggotaan Creative sebagai sumber direktori. Tentukan apakah mantan anggota muncul di filter atau hanya melalui histori. |
| Report | Ada daftar per periode dan detail per anggota. Backend memeriksa izin Creative Report. Detail dan daftar tidak memakai aturan self-only yang sama dengan proyek terbaru. | Developer dan Manager dapat memilih anggota Creative aktif. Anggota Creative lain hanya bisa membuka rapor sendiri. Daftar anggota juga tidak membawa rapor bulanan anggota lain. | Arah Report antaranggota berbeda dari versi terbaru. Tentukan bagian rapor yang terbuka, lalu beri akses berdasarkan bagian dan subjeknya. |
| Assessment | Root, Manajer, dan SPV dapat mengelola penilaian. Policy juga mengizinkan akun yang diberi permission update. Simpan draft dan selesaikan adalah langkah tersendiri. | Hanya Developer dan Manager pada route Assessment. Manajer dikeluarkan dari daftar subjek Assessment baru. Ada simpan satu anggota dan simpan kelompok. | Peran penilai baru perlu dirancang eksplisit. Keterlibatan HRD dalam catatan sekarang belum punya padanan izin yang terverifikasi di kedua implementasi. |
| Periode dan histori | Service memeriksa apakah masa keanggotaan beririsan dengan bulan penilaian. Sistem mendukung beberapa data historis tanpa akun. | Data lokal per akun dan bulan menimpa tampilan snapshot impor pada bulan yang sama. Dokumentasi mencatat periode sebelum tanggal bergabung belum diblokir di checkpoint ini. | Pertahankan histori dan tambahkan aturan kelayakan periode. Putuskan apakah data historis tanpa akun perlu dibawa ke versi baru. |
| Rubrik dan hasil | Konfigurasi aspek tersedia. Skor disimpan sebagai daftar sepuluh nilai, dengan batas atas validasi bersama dan aturan HRD di model. | Validasi maksimum per aspek, draft boleh berisi nilai kosong, dan simpan final mewajibkan sepuluh nilai. Template periode baru mengambil struktur dari histori, referensi sejawat tertentu, atau fallback. | Usulkan kode aspek stabil dan versi rubrik. Pembaruan rubrik harus punya tanggal mulai dan mempertahankan arti nilai historis. |
| Metrik kerja | Controller direktori menggabungkan data ODDS, termasuk contoh on-time rate, respons, dan kapasitas. | Work Profile menampilkan metrik snapshot impor dengan tanggal pembaruan tersendiri. Report bulanan memakai data assessment pada periode terpilih. | Pisahkan metrik operasional, skor assessment, dan ketersediaan. Tampilkan periode dan sumber agar angka tidak disalahartikan. |

### Perhitungan lama sebagai pilihan untuk direview

Kedua proyek menggunakan tiga pilar. Default yang ditemukan adalah **Collaborative 30** dengan lima aspek masing-masing 6 poin, **Performance 50** dengan lima aspek masing-masing 10 poin, dan **HRD 20** sebagai nilai awal yang dapat dipotong. Contoh aspek Collaborative adalah Komunikasi Aktif, Dapat Diandalkan, Inisiatif Tim, Pemahaman Brief, dan Skill & Powerful. Contoh aspek Performance adalah Timeline On Time, Hasil Rapi, Responsif Revisi, Cepat Tanggap, serta Todo & Report.

Rumus HRD lama memotong ketidakhadiran pertama dan kedua masing-masing 3 poin, berikutnya masing-masing 5. Keterlambatan pertama dan kedua masing-masing 1 poin, berikutnya masing-masing 2. Cuti dan izin dicatat tanpa potongan. Skor HRD dapat negatif. Nilai akhir menjumlahkan ketiga pilar. Dokumentasi versi terbaru memakai batas grade Excellent mulai 85 dan Good mulai 70. Bobot, label, sumber presensi, grade, serta perlakuan skor negatif masih menjadi bahan review.

## Usulan alur

### Creative Agent List

1. Ambil anggota berdasarkan data keanggotaan Creative yang sudah disetujui. Gunakan ID yang sama dengan Profil Anggota Divisi Creative agar nama, jabatan, dan spesialisasi tidak dikelola ulang di Hub.
2. Tampilkan profil kerja, jabatan, dan spesialisasi yang diizinkan. Pencarian nama dan filter jabatan dapat diambil dari pola versi terbaru. Ketersediaan kerja, status keanggotaan, dan kapasitas merupakan tiga informasi berbeda.
3. Dari profil, buka Report sesuai hak akses. Ketika anggota keluar, direktori aktif diperbarui. Rapor lama tetap dapat dirujuk sesuai aturan histori.

### Report

1. Pilih anggota dan periode bulan. Perlihatkan bila penilaian belum ada, masih dikerjakan, atau sudah terbit sesuai aturan visibilitas.
2. Sajikan ringkasan kerja, sumber data, dan periode yang dipakai. Jika angka Work Profile berasal dari snapshot yang lebih lama, tampilkan tanggal snapshot secara terpisah.
3. Usulan awal adalah membuka ringkasan yang sudah terbit kepada sesama anggota, lalu menentukan izin lebih sempit untuk tanggal presensi, catatan evaluasi, dan detail penilai. Tentukan apakah nilai akhir, rincian per aspek, dan opsi ekspor ikut terbuka untuk sesama anggota.
4. Dashboard Pimpinan dapat merujuk ringkasan atau rekam jejak yang sama. Definisi nilai dan status penerbitan tetap dikelola di Creative Hub.

### Assessment

1. Tentukan periode yang dibuka, anggota yang layak dinilai, dan versi rubrik. Tentukan aturan untuk anggota yang masuk atau keluar di tengah bulan dan apakah Manajer ikut dinilai.
2. Usulan pembagian untuk dibahas: Manajer dan SPV mengisi Collaborative dan Performance sesuai pembagian tim, HRD mengisi atau memverifikasi presensi, dan satu peran ditunjuk untuk meninjau serta menerbitkan hasil. Catatan awal menetapkan ketiganya terlibat. Pembagian bidang, cakupan, dan penentu nilai akhir belum ditetapkan.
3. Penilaian dapat disimpan sebagai draft. Bedakan nilai nol dari nilai yang belum diisi. Jika Manajer dan SPV menilai aspek yang sama, tentukan apakah masing-masing menyimpan nilainya sendiri atau satu penilai memiliki bagian tersebut.
4. Backend memvalidasi nilai terhadap maksimum aspek dan menghitung ulang hasil. Usulkan status **Draft → Siap Ditinjau → Terbit**. Model lama memakai draft dan completed. Tentukan siapa yang boleh mengoreksi hasil terbit dan apakah koreksi memerlukan penerbitan ulang.
5. Usulkan kontrol konflik saat dua orang menyimpan bersamaan. Mulai dari simpan per anggota. Simpan kelompok dapat menyusul jika frekuensi dan jumlah penilaian membutuhkannya.

## Usulan kebutuhan data

| Data | Field dan aturan yang perlu dipertimbangkan |
| --- | --- |
| Direktori | ID akun atau profil Creative, jabatan, spesialisasi, masa keanggotaan, foto. Tentukan aturan untuk mantan anggota tanpa akun jika diperlukan. |
| Periode dan rubrik | Bulan penilaian, status periode, kode dan versi rubrik, tanggal berlaku, urutan aspek, pilar, maksimum tiap aspek dan aturan penilaian. |
| Penilaian | ID anggota, periode, versi rubrik, status, versi perubahan, dibuat_pada, diterbitkan_oleh dan diterbitkan_pada. Usulkan satu rapor utama per anggota dan bulan. |
| Nilai dan penilai | ID penilaian, kode aspek, nilai opsional selama draft, penilai, waktu, komentar opsional. Kunci mengikuti keputusan tentang satu atau beberapa penilai per aspek. |
| Presensi | ID anggota, kategori kejadian, tanggal, sumber atau referensi opsional, diverifikasi_oleh. Tentukan pembeda kejadian terverifikasi, tidak tersedia, dan tidak ada kejadian. |
| Riwayat koreksi | ID penilaian, pelaku, waktu, jenis perubahan, alasan, serta versi sebelumnya dan sesudahnya. |
| Metrik operasional | Jenis metrik, sumber, periode atau tanggal snapshot, nilai dan jumlah data pembentuk. Tentukan metrik ODCS atau Retail Store mana yang relevan untuk individu. |

Report dapat diturunkan dari penilaian yang terbit. Tabel khusus untuk salinan rapor baru diperlukan bila ada kebutuhan membekukan hasil cetak atau audit. Rancangan tabel per fitur ditunda sampai kepemilikan data dan aturan penilai dipilih. Katalog Skema Database yang ada tetap menjadi tempat detail tabel setelah keputusan dibuat.

## Skenario gagal untuk diuji

| Kasus | Hasil yang diusulkan |
| --- | --- |
| Anggota membuka detail rapor rekan lewat tautan atau ekspor | Akses mengikuti izin yang sama dengan daftar dan API. Bagian yang tidak diizinkan tidak ikut dibaca atau diekspor. |
| HRD membuka Assessment | Hanya bagian, anggota, dan periode yang diizinkan yang dapat dibaca atau diubah. |
| Dua penilai menyimpan bersamaan | Perubahan di bagian yang sama tidak saling menimpa. Jika ada konflik, editor menampilkan versi terbaru dan mempertahankan input yang belum disimpan. |
| Penilai mengisi nol atau membiarkan aspek kosong | Nol disimpan sebagai nilai. Aspek kosong tetap kosong dan memblokir penerbitan jika aspek itu wajib. |
| Presensi duplikat atau berbeda bulan | Sistem menolak entri yang tidak sesuai dengan aturan periode dan kategori. Data lama yang hanya punya hitungan ditandai sumbernya. |
| Rubrik berubah setelah rapor terbit | Rapor terdahulu tetap memakai versi rubrik yang berlaku saat penilaian itu dibuat. |
| Anggota pindah atau keluar dari Creative | Bulan penilaian mengikuti aturan kelayakan. Historinya tetap tersedia sesuai izin, meski anggota tidak lagi ada di daftar aktif. |
| Impor historis bertemu rapor lokal | Tampilkan konflik dan sumber sebelum penggabungan. Verifikasi identitas sebelum mengaitkan rapor lama ke akun baru. |
| Data ODCS belum tersedia untuk suatu peran | Tampilkan metrik belum tersedia. Jangan menghitungnya sebagai nol atau memasukkannya sebagai nilai buruk. |

## Daftar review

| Topik                   | Bahan keputusan                                                                                               | Keputusanmu                                                                                                                                                                                                                                                                                                                                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Nama dan posisi Sub App | Creative Hub menggantikan Creative Space atau keduanya punya fungsi berbeda?                                  | Mungkin lebih bagusnamanya Creative Space ya karena lebih luas dari pada HUB                                                                                                                                                                                                                                                                                                                                            |
| Direktori               | Pertahankan anggota aktif, tambahkan arsip mantan anggota, atau dukung histori tanpa akun?                    | Mungkin untuk sekarang karena ini develop baru maka tidak perlu ada anggota hisotris. tetapi untuk kedepan tetap jika anggota sudha resign statusnya berubah. tidak perlu menghapus akun karena itu bisa menjadi log yang baik                                                                                                                                                                                          |
| Visibilitas Report      | Apa yang boleh dilihat semua anggota: ringkasan, nilai akhir, aspek, catatan, presensi, atau ekspor?          | Ynag bisa di liaht oleh anggota yang selevel mungkin ringkasan nilai akhir saja tanpa hal hal sensitif keluar untuk menjaga kerahasiaan                                                                                                                                                                                                                                                                                 |
| Penilai dan penerbit    | Siapa mengisi tiap pilar? Siapa menetapkan hasil ketika ada perbedaan? Siapa menerbitkan dan membuka koreksi? | Begini pembagiaannya, SPV Creative Designer itu bertugas mengelola mengisi penilaian untuk creative designer. unutk lainnya itu tugas manajer. tetapi manajer juga dapat mengisi creative designer juga. semua bisa di isi kecuali bagian HRD karena itu khusus HRD saja (kecuali admin). Sebenarnya aku ingin juga beberapa aspek itu otomatis terisi dari ODCS namun aku belum tau bagian mana yang bisa dihubungkan. |
| Akun HRD                | Perlu role HRD khusus atau izin Assessment terbatas untuk akun tertentu?                                      | Oiya berarti perlu role HRD dengan penunjukan hak akses ke orang tertentu. jadi tidak serta merta di divisi HRD maka dia dapat otoritas mengisi dia harus diberikan wewenang oleh admin dulu.                                                                                                                                                                                                                           |
| Subjek dan periode      | Apakah Manajer dan SPV ikut dinilai? Bagaimana menangani join atau resign di tengah bulan?                    | Manajer tidak ikut dinilai, SPV ikut dinilai (Manajer yang menilai). Join atau resign di tengah bulan tetap dimasukkan di penialaian bulanan (Atau mungkin kamu ada saran)                                                                                                                                                                                                                                              |
| Rumus dan data kerja    | Pilar 30/50/20, grade, potongan negatif, dan metrik ODCS mana yang dipertahankan atau diperbaiki?             | Untuk rumus data kerja pakai yang versi terbaru saja jangan yang lama                                                                                                                                                                                                                                                                                                                                                   |
| Riwayat lama            | Impor data penuh, arsip baca saja, atau mulai periode baru? Tentukan periode dan identitas pencocokan.        | mmungkin karena ini app baru maka harus dibuat ulang saja, jauh lebih baik tetapi bisa juga mengimport data lama jika dibutuhkan tetapi aku akan melakukan nya secara manual saja.                                                                                                                                                                                                                                      |
| Fitur tambahan          | Settings spesialisasi, batch edit, cetak PDF, showcase dan badge bisa dievaluasi setelah alur inti jelas.     | setting spesialisasi itu nanti masuk ke dashboard leader nantinya rencanaku, batch juga masuk ke dashboard leader. Cetak PDF itu pertahankan saja. Showcase itu juga dipertahankan,                                                                                                                                                                                                                                     |


## Keputusan setelah review

- **Direktori.** Mulai dari anggota Creative yang tercatat di aplikasi baru. Saat resign, perbarui status keanggotaan dan pertahankan akun serta histori. Impor data lama bersifat opsional dan dilakukan manual bila dibutuhkan.
- **Subjek.** Manajer tidak dinilai. SPV dinilai oleh Manajer. Anggota yang masuk atau keluar di tengah bulan tetap masuk penilaian pada rentang keanggotaannya. Jika data belum cukup, tandai kondisinya dan jangan perlakukan sebagai nilai nol.
- **Penilai Creative.** SPV menjadi penilai utama Creative Designer. Manajer menilai role Creative lain, termasuk SPV. Manajer dapat mengisi penilaian Designer yang belum diisi SPV atau mengoreksi nilai yang sudah ada dengan alasan tercatat.
- **HRD.** Hanya pengguna dengan role HRD yang diberikan Admin dan Admin yang dapat mengisi bagian HRD. Keanggotaan divisi HRD tidak otomatis memberikan izin. Izin Assessment HRD terbatas pada bagian dan data yang dibutuhkan.
- **Terbit dan koreksi.** Manajer menerbitkan rapor setelah bagian yang wajib lengkap. Jika hasil terbit perlu dikoreksi, buka kembali dengan alasan, simpan riwayat, lalu terbitkan ulang setelah selesai.
- **Visibilitas.** Empat role Creative Agent dapat melihat ringkasan nilai akhir rapor terbit antaranggota Creative Agent. Rincian aspek, presensi, dan catatan evaluasi memerlukan izin detail. PDF dipertahankan dan mengikuti izin yang sama.
- **Rumus.** Pakai perilaku proyek `apps`. Baseline yang ditemukan adalah Collaborative 30, Performance 50, dan HRD 20. HRD dimulai dari 20. Potongan absensi pertama dan kedua masing-masing 3 poin, berikutnya 5 poin. Potongan terlambat pertama dan kedua masing-masing 1 poin, berikutnya 2 poin. Cuti dan izin dicatat tanpa potongan. Skor HRD dapat negatif. Grade yang tercatat di dokumen `apps` adalah Excellent mulai 85, Good mulai 70, dan Needs Review di bawah 70.
- **Penempatan fitur.** Showcase dan PDF tetap tersedia di Creative Hub. Pengaturan spesialisasi dan penilaian batch direncanakan melalui Dashboard Pimpinan Creative, memakai aturan Assessment yang sama.
- **Rencana ODCS.** Kandidat indikator seperti Timeline On Time masih menunggu review ODCS. Untuk versi awal, nilai aspek diisi oleh penilai. Tidak ada pemetaan metrik ODCS ke nilai yang sudah disetujui.

## Detail yang masih terbuka

Nama Creative Space masih tercatat sebagai preferensi pada tabel review. Batas akses detail rapor bagi pemilik rapor, pemeriksa, dan Admin perlu dirinci per bagian. Tentukan juga kapan kondisi data belum cukup menghalangi penerbitan atau tampil sebagai penanda pada rapor.

## Bukti dari proyek lama

Pemeriksaan dilakukan pada source, dokumentasi, migration, dan definisi tes. Aplikasi lama tidak dijalankan, tes tidak dieksekusi, data karyawan tidak disalin, dan perubahan dicatat sebagai draf Obsidian.

**Proyek terbaru · C:/laragon/www/apps**

- `documentation/sub-apps/creative-hub/README.md`, `REPORT.md`, `ASSESSMENT.md`, dan `SETTINGS.md` menjelaskan cakupan dan perilaku yang dicatat saat pengembangan.
- `backend/routes/web.php` dan `backend/app/Http/Controllers/CreativeHub/ReportController.php` menetapkan gate, cakupan self/team, dan akses Assessment.
- `backend/app/Http/Controllers/CreativeHub/AssessmentController.php` menunjukkan validasi per aspek, transaksi, pemeriksaan versi, serta simpan kelompok.
- `backend/app/Services/CreativeHub/AssessmentReports.php`, `CreativeMonthlyReport.php`, dan `CreativeAgentRatings.php` menunjukkan prioritas data lokal, pembentukan rubrik, dan perhitungan lama.
- `backend/tests/Feature/CreativeAssessmentTest.php` dan `CreativeReportAccessTest.php` memuat skenario akses, konflik simpan, draft, tanggal HRD, dan pembacaan rapor.

**Proyek sebelumnya · C:/laragon/www/creativeuniverse**

- `docs/frontend/creative-ownership-audit.md` memetakan Creative Agent, Summary, Performa, dan Option.
- `apps/backend/routes/api/creative-report.php`, `app/Policies/CreativeReport/AssessmentPolicy.php` dan `database/seeders/RolePermissionSeeder.php` menunjukkan izin aplikasi dan penilaian.
- `apps/backend/app/SubApps/CreativeReport/Services/CreativeMembershipService.php` dan `AssessmentService.php` menunjukkan seleksi periode keanggotaan, histori, draft, dan penyelesaian.
- `apps/backend/app/Http/Controllers/Api/CreativeReport/AssessmentController.php` menunjukkan detail, direktori, dan pembacaan metrik ODDS. `UpdateAssessmentRequest.php` dan model `Assessment.php` menunjukkan validasi serta perhitungan.
- `apps/backend/tests/Feature/Api/CreativeReportApiTest.php` memuat skenario izin, penilaian, penolakan, dan anggota historis.
