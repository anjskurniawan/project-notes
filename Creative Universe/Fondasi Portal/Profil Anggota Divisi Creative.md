# Profil Anggota Divisi Creative

[[Fondasi Portal]]

Profil Creative melengkapi akun anggota dengan informasi kerja, masa keanggotaan, jabatan, dan spesialisasi. Profil yang sama menjadi rujukan untuk direktori, showcase, pencocokan Creative Designer di ODCS, dan Assessment bulanan. Identitas login, izin aplikasi, serta hasil penilaian mengikuti sumber masing-masing.

## Pisahkan data yang berubah karena alasan berbeda

| Data | Arti | Sumber atau pemilik |
| --- | --- | --- |
| Akun | Identitas pengguna dan profil umum, seperti nama, foto dan kontak. | Pengelolaan Akun. Gunakan ID akun yang sama di seluruh modul. |
| Keanggotaan Creative | Hubungan pengguna dengan divisi, termasuk tanggal bergabung dan tanggal berakhir jika keluar. | Onboarding dan Persetujuan Creative untuk persetujuan awal. Sumber tanggal efektif dan pihak yang boleh mengoreksi masih terbuka. |
| Jabatan | Posisi kerja yang ditampilkan di profil. | Profil Creative. Sumber jabatan dan kebutuhan katalog tersendiri perlu ditetapkan. |
| Role aplikasi | Hak pengguna menjalankan tindakan tertentu. | Peran dan Hak Akses. Jabatan dan kelengkapan profil tidak otomatis memberikan hak aplikasi. |
| Spesialisasi | Keahlian anggota, termasuk yang dipakai untuk mencocokkan kategori Design di ODCS. | Katalog spesialisasi dan relasi anggota. Pengaturannya direncanakan melalui Dashboard Pimpinan Creative. |
| Ketersediaan dan kapasitas | Ketersediaan menunjukkan apakah anggota bisa menerima pekerjaan. Kapasitas menunjukkan beban yang terpakai. | Usulan sumber ketersediaan dan perhitungan kapasitas perlu ditetapkan bersama ODCS. Status aktif di divisi tidak berarti sedang tersedia. |
| Metrik kerja dan Assessment | Metrik kerja punya sumber dan periode. Assessment adalah penilaian bulanan per anggota dengan versi rubrik dan aturan akses. | ODCS untuk kandidat metrik operasional. Creative Space untuk rapor dan Assessment. Pemetaan metrik ODCS ke nilai masih rencana. |

## Siklus profil yang diusulkan

| Peristiwa | Perlakuan profil | Dampak ke fitur lain |
| --- | --- | --- |
| Pemohon memilih divisi Creative dan menunggu | Simpan data onboarding. Profil Creative aktif baru tersedia setelah persetujuan yang sah. | Pemohon belum muncul di direktori aktif dan belum menjadi kandidat Designer. |
| Permohonan disetujui | Kaitkan profil ke akun yang sama. Catat masa mulai keanggotaan dan siapkan data kerja yang perlu dilengkapi. Role ditetapkan lewat keputusan persetujuan. | Direktori dapat menampilkan anggota aktif. ODCS tetap memeriksa role, spesialisasi dan ketersediaan sebelum menawarkan pekerjaan. |
| User aktif dipindahkan ke Creative oleh pihak berwenang | Catat awal keanggotaan dan peran Creative pada akun yang sama saat perpindahan disimpan. | Keanggotaan dan akses Creative langsung aktif tanpa persetujuan terpisah. |
| Profil anggota Creative perlu diperbarui | Leader dapat mengedit profil anggota Creative, termasuk nama, melalui pengelolaan profil. Untuk perubahan nama, alasan tidak wajib diisi. | Pengaturan Akun anggota sendiri menampilkan nama sebagai informasi setelah onboarding. |
| Jabatan atau spesialisasi berubah | Pengelola yang berwenang memperbarui data. Usulkan pencatatan pelaku, tanggal berlaku, nilai lama, dan nilai baru untuk perubahan yang memengaruhi pekerjaan. | Direktori membaca data terbaru. Periksa dampak pada pencocokan ODCS dan izin jika ada aturan pemetaan jabatan. |
| Anggota Creative pindah ke divisi lain dan masih bekerja di Doran | Tutup periode keanggotaan Creative ketika pihak yang berwenang sesuai hierarki menyimpan perpindahan. Akun dan histori tetap tersimpan. | Peran menjadi User dan anggota keluar dari direktori Creative aktif. |
| Anggota Creative resign dari Doran | Pihak yang berwenang sesuai hierarki peran anggota menetapkan status Resign melalui opsi **Kelola Resign**. Histori tetap tersimpan. | Saat status Resign berhasil disimpan, keanggotaan berakhir, anggota keluar dari direktori aktif, dan sesi serta akses portal terputus otomatis. Login mengikuti verifikasi Doran. |
| Anggota kembali bergabung | Jika identitas Doran sama, pihak berwenang mengaktifkan kembali akun yang sudah ada dan memilih ulang divisi serta peran. | Jika kembali ke Creative, buka periode keanggotaan baru. Periode lama tetap tersimpan dan jeda keanggotaan tidak dihitung sebagai masa aktif. |

## Visibilitas dan perubahan data

Nomor WhatsApp anggota hanya dapat dilihat oleh pemilik akun dan pengelola yang berwenang atas akun tersebut. Nomor tidak ditampilkan kepada sesama anggota Creative tanpa izin pengelolaan.

| Permukaan | Informasi yang sesuai kebutuhan |
| --- | --- |
| Direktori dan Showcase | Pengguna yang berhak melihat nama, foto, jabatan, dan spesialisasi anggota aktif. Informasi kontak dan data penilaian mengikuti izin masing-masing. |
| Pemilihan Designer di ODCS | Tampilkan Designer yang memenuhi aturan role, spesialisasi, dan ketersediaan. Beban, antrean, serta Avg. Response, Avg. Rating, dan Avg. Score mengikuti sumber dan izin yang akan ditetapkan di ODCS. |
| Pengelolaan profil | Pengguna dapat melihat data yang diizinkan. Perubahan jabatan, masa keanggotaan, dan spesialisasi memerlukan izin yang ditetapkan. Tentukan apakah anggota boleh mengubah ketersediaannya sendiri. |
| Report dan Assessment | Report mengikuti izin Creative Space. Ringkasan nilai terbit antar-Creative Agent dan akses detail mengikuti aturan Report. Tanggal masuk atau keluar di tengah bulan dipakai untuk menentukan rentang penilaian. Manajer tidak menjadi subjek Assessment. |

## Kebutuhan data

| Bagian | Aturan data yang diusulkan |
| --- | --- |
| Identitas profil | `creative_profiles.id` dan `user_id` unik. Profil merujuk akun umum untuk nama, foto, dan kontak. |
| Masa keanggotaan | `joined_at` dan `ended_at` untuk rentang yang sedang digunakan. Bedakan tanggal efektif bergabung dari waktu persetujuan. Jika riwayat bergabung kembali diperlukan, simpan setiap rentang agar periode lama tidak tertimpa. |
| Jabatan | Simpan nama atau rujukan jabatan sesuai keputusan katalog. Role aplikasi tetap dikelola lewat penetapan role. |
| Spesialisasi | Gunakan kode stabil. Jika satu anggota bisa memiliki beberapa spesialisasi, simpan relasi profil dan spesialisasi dengan pasangan unik. Untuk ODCS Design, kategori memakai identitas spesialisasi yang sama. |
| Ketersediaan dan metrik | Simpan sumber dan waktu pembaruan jika membutuhkan snapshot. Data yang belum tersedia ditampilkan sebagai belum diketahui. Hitung kapasitas atau antrean dari sumber ODCS jika aturan sudah disepakati. |
| Assessment | Rapor, nilai, dan kejadian presensi disimpan di Tabel Penilaian Creative. Tautkan melalui identitas profil dan periode. |

## Skenario uji

| Skenario | Hasil yang diharapkan |
| --- | --- |
| Dua tindakan mencoba membuat profil untuk akun yang sama | Satu identitas profil terhubung ke akun tersebut. |
| Anggota belum punya spesialisasi atau ketersediaan belum diketahui | Direktori dapat menampilkan profil aktif. Kelayakan sebagai kandidat ODCS diperiksa sesuai aturan, dan data kosong tidak dianggap kapasitas nol. |
| Spesialisasi dibuat nonaktif | Spesialisasi berhenti dipakai untuk pemilihan baru sesuai kebijakan yang ditetapkan. Histori pekerjaan lama tetap dapat dibaca. |
| Anggota resign atau berpindah divisi di tengah bulan | Hentikan penawaran tugas baru sejak tanggal efektif. Assessment bulan tersebut menggunakan rentang aktif dan mempertahankan riwayat. |
| Anggota kembali setelah sempat keluar | Sistem memakai identitas lama dan dapat membedakan masa aktif lama, jeda, dan masa aktif baru sesuai skema yang disepakati. |
| Peran berubah ketika pengguna sedang membuka dashboard atau task | Backend memeriksa izin terkini pada aksi berikutnya. Tampilan jabatan tidak menjadi dasar pemberian akses. |
| Pengguna mencoba membaca kontak pribadi, nilai detail, atau catatan penilaian melalui profil | Backend hanya mengembalikan data yang diizinkan pada permukaan tersebut. |

## Keputusan terbuka

- Siapa yang boleh mengubah jabatan, spesialisasi, tanggal efektif keanggotaan, dan ketersediaan.
- Apakah `joined_at` berasal dari tanggal masuk divisi atau keputusan onboarding, serta bagaimana memulai periode baru saat anggota bergabung kembali.
- Apakah setiap anggota dapat memiliki beberapa spesialisasi, dan bagaimana penugasan aktif ditangani saat spesialisasi dinonaktifkan.
- Sumber status ketersediaan, definisi kapasitas, periode metrik ODCS, dan bagian profil yang terlihat bagi pengguna luar Creative.

## Usulan dari review Fondasi Portal

Rangkuman berikut masih berstatus usulan. Gunakan ID di Daftar Pertanyaan Fondasi Portal untuk meninjau jawabannya.

- **PRO-01** — Gunakan tanggal efektif masuk Creative untuk joined_at dan simpan waktu persetujuan terpisah. Jika tanggal efektif belum ada, gunakan tanggal persetujuan sebagai data sementara. Admin atau Manajer dapat mengoreksi dengan alasan tercatat.
- **PRO-02** — Manajer memelihara jabatan kerja dari daftar jabatan Creative. Perubahan jabatan memicu peninjauan role. Admin menangani role Manajer atau SPV sesuai batas wewenang penetapan.
- **PRO-03** — Manajer dan SPV Design mengelola spesialisasi melalui Dashboard Pimpinan, dengan SPV terbatas pada Design. Anggota boleh punya beberapa spesialisasi. Spesialisasi nonaktif berhenti dipakai untuk task baru. Penanggung jawab meninjau tugas aktif dan histori tetap tersimpan.
- **PRO-04** — Anggota memperbarui ketersediaannya sendiri dan Manajer dapat mengoreksi bila perlu. Kapasitas berasal dari beban aktif dibanding kapasitas yang disepakati pada periode sama. Tampilkan belum diketahui jika datanya belum ada. Sumber dan periode metrik menunggu review ODCS.
- **PRO-05** — Pengguna internal di luar Creative melihat nama, foto, jabatan, dan spesialisasi saat perlu memilih pelaksana. Pimpinan melihat data kerja sesuai cakupan. Kontak hanya tersedia bagi pemilik atau petugas yang memerlukan. Rapor dan presensi mengikuti izin Creative Space.
- **PRO-06** — Simpan satu identitas profil dengan rentang keanggotaan terpisah setiap kali masuk dan keluar. Saat keluar, hentikan penugasan baru dan minta Manajer meninjau tugas aktif. Saat kembali, pakai akun yang sama dan minta persetujuan ulang sebelum memberi akses Creative.

## Pengelolaan akun melalui terminal

Admin lokal dapat mengelola role, mencabut semua sesi, memberi atau mencabut izin assessment.hrd untuk role User, mereset password identitas lokal, mengoreksi nama/email/WhatsApp atau username lokal, serta membaca riwayat tindakan dari Detail akun. Semua perubahan meminta alasan. Username Doran mengikuti sumber. Pencarian daftar akun mendukung nama/username dan filter akses, role, onboarding, serta divisi. Creative memerlukan persetujuan sebelum role Creative diberikan. Admin sendiri dan role Admin dilindungi dari perubahan role atau reset melalui jalur ini.

## Pembacaan keanggotaan oleh Dashboard Pimpinan

Dashboard memakai nama akun, role aktif, dan periode dari `creative_memberships`. Daftar kerja membatasi anggota kepada Creative Agent aktif di divisi Creative, dengan SPV hanya melihat Designer. Detail anggota memeriksa ulang cakupan yang sama. Profil terpisah, spesialisasi, penetapan tanggal efektif, dan visibilitas anggota keluar masih mengikuti rancangan profil.
