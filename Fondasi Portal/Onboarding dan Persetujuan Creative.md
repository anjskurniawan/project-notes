# Onboarding dan Persetujuan Creative

[[Fondasi Portal]]

Onboarding melengkapi profil pada login pertama melalui Doran. Pengguna luar Creative mendapat akses umum setelah melengkapi data. Pengguna yang memilih Creative menunggu persetujuan dan penetapan role sebelum mendapat akses Creative. Identitas berasal dari Autentikasi dan Sesi, sedangkan profil umum dikelola melalui Pengelolaan Akun.

## Titik masuk dan data wajib

1. Setelah Doran mengautentikasi pengguna, sistem mencocokkan akun dengan identitas karyawan yang stabil.
2. Jika onboarding belum selesai, tampilkan formulir atau status permohonan sesuai kondisi akun. Usulan teknisnya adalah akses terbatas yang memungkinkan pengguna mengisi formulir dan memeriksa status miliknya.
3. Pengguna mengisi dan mengirim tiga atribut berikut.

| Atribut | Pemeriksaan |
| --- | --- |
| Nama lengkap | Wajib berisi nama yang valid. Tentukan apakah nama Doran diisi sebelumnya dan boleh dikoreksi pada formulir. |
| Divisi | Wajib memilih divisi yang tersedia. Backend memakai ID atau kode divisi, bukan label teks yang dapat diubah pengguna. |
| Nomor WhatsApp | Wajib diisi dan lolos validasi format. Bentuk penyimpanan dan kebutuhan verifikasi mengikuti Pengelolaan Akun. |

## Alur setelah formulir dikirim

| Kondisi | Tindakan sistem | Yang dilihat pengguna |
| --- | --- | --- |
| Data belum valid | Tampilkan bagian yang perlu diperbaiki. Pertahankan input yang sudah diisi sejauh memungkinkan. | Formulir dan pesan kesalahan per bagian. |
| Memilih divisi di luar Creative | Simpan profil dan selesaikan onboarding. Beri akses umum sesuai role User. | Home sesuai aksesnya. |
| Memilih divisi Creative | Simpan pengajuan dan tampilkan status menunggu. Usulan awal adalah satu permohonan aktif per akun agar pengiriman ulang tidak menggandakan antrean. | Halaman **Menunggu Persetujuan**. Akses Creative belum tersedia. |
| Permohonan masih menunggu saat login ulang | Buka status permohonan yang sama. | Halaman Menunggu Persetujuan. |
| Permohonan disetujui | Catat keputusan, role terpilih, dan penyelesaian onboarding dalam satu perubahan. | Home sesuai role yang ditetapkan. |
| Permohonan ditolak karena pilihan divisi atau posisi tidak sesuai | Hapus permohonan dan simpan status ditolak. Pada login berikutnya, arahkan akun yang sama ke awal onboarding. | Formulir onboarding. Pengguna bisa mengirim permohonan baru. |

## Pemeriksaan dan persetujuan

1. **Admin, Manajer, dan SPV** dapat memproses semua permohonan Creative. Pemeriksa membuka permohonan yang masih menunggu dan meninjau data yang diajukan sebelum mengambil keputusan.
2. Jika menyetujui, pemeriksa wajib memilih salah satu role yang dapat ditetapkan melalui onboarding: Manajer Creative Production, SPV Creative Designer, Creative Designer, Creative Video, Content Creator, atau Creative Video Analyst.
3. Hanya Admin menetapkan Manajer atau SPV sesuai Peran dan Hak Akses. Admin, Manajer, dan SPV dapat menetapkan empat pilihan Creative Agent. Masing-masing role Manajer dan SPV mempunyai satu slot.
4. Backend memeriksa ulang status permohonan, wewenang pemeriksa, role yang dipilih, dan slot jika berlaku. Jika pemeriksaan gagal, permohonan tetap menunggu tanpa penetapan role.
5. Saat disetujui, simpan keputusan dan penetapan role secara atomik, lalu hubungkan hasilnya dengan Profil Anggota Divisi Creative. Jika proses penyimpanan gagal, pengguna tetap menunggu sampai keputusan berhasil dicatat.
6. Jika ditolak, simpan keputusan tanpa memberi role Creative. Pengulangan onboarding menggunakan identitas Doran yang sama. Usulan awal adalah setiap pengajuan baru memiliki ID permohonan baru agar keputusan lama tetap dapat ditelusuri.

## Status dan pemberitahuan

| Data | Status atau peristiwa |
| --- | --- |
| Progres onboarding | Usulan status: belum lengkap, menunggu persetujuan, dan selesai. Hasil penolakan mengarahkan pengguna untuk mengulang pengisian saat login berikutnya. |
| Permohonan Creative | Menunggu, disetujui, atau ditolak. Keputusan akhir tetap tercatat ketika onboarding diulang. |
| Notifikasi pemeriksa | Permohonan baru dapat memberi tahu Admin, Manajer, dan SPV melalui aturan Pusat Notifikasi. Kirim pemberitahuan setelah permohonan tersimpan. |
| Informasi untuk pemohon | Halaman status onboarding menampilkan keadaan terkini. Notifikasi persetujuan atau penolakan mengikuti rancangan Pusat Notifikasi. Pengguna yang belum mendapat akses Main App tetap mendapat arah yang jelas melalui jalur onboarding. |

## Data yang dibutuhkan

| Data | Kolom dan aturan usulan |
| --- | --- |
| Profil umum | ID akun, nama lengkap, divisi, dan nomor WhatsApp. Gunakan data yang dikelola di Pengelolaan Akun. |
| Progres onboarding terkini | ID akun unik, status proses, waktu diserahkan, dan waktu selesai. Gunakan onboarding_states sebagai rujukan. |
| Permohonan Creative | ID permohonan, ID akun, status, waktu diajukan, role pilihan saat disetujui, ID pemeriksa, waktu keputusan, dan catatan jika diperlukan. Usulkan menyimpan atribut penting yang diajukan agar histori dapat dibaca meskipun profil berubah saat pengulangan. |
| Penetapan role | ID akun, role, pelaku, dan waktu mulai sesuai Peran dan Hak Akses. Penetapan efektif bersamaan dengan persetujuan. |

## Skenario uji

| Kondisi | Hasil yang diharapkan |
| --- | --- |
| Formulir belum lengkap atau divisi tidak valid | Pengguna tetap di onboarding. Role dan permohonan belum diterbitkan. |
| Dua submit terjadi bersamaan | Maksimal satu permohonan Creative aktif. Pengguna dapat melihat hasil pengiriman yang sudah tercatat. |
| Pemohon menunggu membuka URL modul Creative | Backend menolak tindakan. Pemohon masih dapat membuka status miliknya. |
| Dua pemeriksa memutuskan permohonan yang sama | Hanya satu keputusan akhir dan satu penetapan yang berlaku. Pemeriksa kedua melihat hasil terkini. |
| Pemeriksa tidak memilih role atau slot sudah terisi | Persetujuan ditolak dan permohonan tetap menunggu. |
| Manajer atau SPV memilih role Manajer atau SPV | Backend menolak. Admin dapat memproses penetapan sesuai slot. |
| Pemohon ditolak lalu login ulang | Onboarding dimulai kembali dengan ID akun yang sama. Permohonan yang ditolak dihapus. |
| Penyimpanan role gagal ketika persetujuan dilakukan | Permohonan tidak tercatat sebagai disetujui sampai role berhasil ditetapkan dalam transaksi yang sama. |
| Notifikasi gagal setelah keputusan disimpan | Status pengajuan tetap akurat saat pemohon memuat ulang halaman. Percobaan ulang pemberitahuan tidak mengulang keputusan. |

## Keputusan terbuka untuk review Fondasi Portal

- Apakah data sebelumnya sudah ditampilkan saat onboarding diulang atau hanya dipertahankan di histori.
- Apakah pengguna boleh menarik permohonan yang sedang menunggu dan bagaimana koreksi pilihan divisi ditangani.
- Rincian akses terbatas untuk formulir serta status, cakupan pemeriksa pada notifikasi, dan prosedur pelepasan atau pemindahan slot Manajer serta SPV.

## Catatan terkait

Autentikasi dan Sesi, Pengelolaan Akun, Peran dan Hak Akses, Dashboard Admin dan Operasional, Dashboard Pimpinan Creative, Pusat Notifikasi, Skenario Uji Akun dan Akses.

## Usulan dari review Fondasi Portal

Rangkuman berikut masih berstatus usulan. Gunakan ID di Daftar Pertanyaan Fondasi Portal untuk meninjau jawabannya.

- **ONB-01** — Isi nama awal dari Doran jika tersedia dan izinkan koreksi nama tampilan. Wajibkan nama yang tidak kosong, divisi aktif dari katalog, dan WhatsApp yang valid. Pisahkan atribut profil dari ID karyawan Doran.
- **ONB-02** — Akses terbatas hanya untuk formulir, status sendiri, dan logout. Ketika persetujuan serta role sudah tersimpan, perbarui sesi sebelum membuka Home. Lihat AUT-06.
- **ONB-03** — Penolakan menghapus permohonan tanpa mencatat alasan. Status onboarding ditolak mengarahkan pengguna kembali ke formulir pada login berikutnya.
- **ONB-04** — Tampilkan nama dan WhatsApp sebelumnya sebagai isian yang dapat dikoreksi, lalu minta pengguna memilih divisi lagi. Simpan nama, divisi, dan waktu pengajuan dalam histori. Simpan kontak pada snapshot hanya jika diperlukan.
- **ONB-05** — Usulkan pemohon bisa menarik permohonan yang masih menunggu, memperbaiki divisi, dan mengajukan ulang. Simpan histori penarikan. Jika keputusan sudah tercatat, gunakan proses pengajuan ulang atau koreksi yang sesuai.
- **ONB-06** — Beri kabar kepada Admin, Manajer, dan SPV yang berwenang saat permohonan masuk. Pemohon melihat hasil di halaman status atau jalur onboarding meski belum bisa membuka Main App.
- **ONB-07** — Gunakan satu permohonan aktif per akun dan ID baru untuk pengajuan ulang. Admin mengalihkan slot secara tercatat. Permohonan menunggu tetap tersimpan dan ketersediaan slot diperiksa saat keputusan ditetapkan.

## Implementasi onboarding awal

Implementasi awal menyediakan GET dan POST /api/auth/onboarding untuk sesi pemohon Doran, GET /api/auth/creative-approvals untuk antrean, dan POST /api/auth/creative-approvals/{id}/decision untuk keputusan. Kirim name, department_id, dan whatsapp_number. Untuk keputusan, kirim decision, role saat approved, atau hanya decision saat rejected. Status yang digunakan adalah incomplete, pending, completed, dan rejected. Login Doran belum terhubung. Jalur pemohon diverifikasi dengan identitas dan sesi simulasi di tes. Katalog awal hanya berisi Creative. Daftar divisi perusahaan menunggu data resmi.

## Integrasi login Doran

Sesi dari POST /api/auth/doran/login dapat membuka onboarding setelah verifikasi identitas berhasil. Pengujian memakai respons Doran simulasi. Aktivasi integrasi nyata menunggu konfirmasi field identitas stabil.

## Isian otomatis Doran

Untuk onboarding Doran, hanya username dan email diisi otomatis dari respons login. Username mengikuti identitas Doran. Email valid tersedia sebagai prefill. Login juga mengisi users.email yang masih kosong jika alamat belum digunakan akun lain. Pengguna tetap mengisi nama lengkap, divisi, dan WhatsApp. Kode divisi dari API tidak digunakan untuk mengisi pilihan otomatis.

## Detail pemeriksaan onboarding

GET /api/auth/creative-approvals/{id} menyediakan detail permohonan bagi Admin, Manajer, dan SPV. Untuk permohonan menunggu, sertakan pilihan role sesuai izin pemeriksa dan penanda ketersediaan slot. Hanya Admin melihat pilihan Manajer dan SPV. Permohonan yang sudah diproses mengembalikan daftar pilihan kosong. Backend memeriksa ulang izin, status, dan slot saat keputusan dikirim.

## Menu terminal pemeriksa onboarding

Dari Git Bash di folder backend, jalankan php artisan onboarding:review. Jika prompt kata sandi tersembunyi tidak berjalan di Git Bash, gunakan winpty php artisan onboarding:review. Menu membuka server loopback sementara, meminta login Admin lokal, lalu menyediakan antrean, detail, persetujuan dengan role, penolakan dengan konfirmasi, dan keluar. Cookie dan CSRF dikelola selama perintah berlangsung. Aksi simpan meminta konfirmasi.

Detail permohonan menyertakan application.role_code dan application.role_name dari role yang ditetapkan pada keputusan. Keduanya kosong sebelum persetujuan. Menu terminal menampilkan Belum ditetapkan selama belum ada role. Jabatan karyawan adalah atribut profil terpisah dan belum tersedia dalam respons Doran yang diuji. Tes API memverifikasi kedua kondisi.

Untuk menyetujui lewat terminal, pilih Tetapkan role, pilih role yang tersedia, lalu konfirmasi persetujuan. Pilihan role masih sementara hingga konfirmasi. Backend menyimpan role dan persetujuan dalam satu transaksi. Pemeriksa tetap bisa menolak dengan alasan.

Detail pemeriksaan menampilkan nama lengkap dan divisi saat pengajuan, serta WhatsApp profil terkini melalui application.current_whatsapp_number. Ketiga atribut wajib sudah terisi pada kedua akun dummy. Email adalah isian otomatis opsional dari sesi Doran.

## Menu utama terminal

Menu utama terminal dibuka dengan php artisan creative:terminal. Login satu kali sebagai Admin lokal, lalu pilih Sesi saya, Daftar akun, Persetujuan Creative, atau Keluar. Persetujuan Creative menyediakan Lihat antrean, Buka permohonan, dan Kembali. Perintah onboarding:review tetap menjadi alias. Endpoint GET /api/auth/local/accounts hanya menerima sesi Admin lokal aktif dan memberikan daftar akun baca saja berisi ID, nama, divisi, status onboarding, dan role.

## Uji login Doran dari terminal

Terminal menyediakan pilihan Admin lokal dan Doran. Sesi Doran dapat membuka Sesi saya, Onboarding saya, dan Keluar. Pada lingkungan lokal DORAN_SUBJECT_FIELD memakai id untuk pengujian. Login Doran nyata, baca onboarding, dan logout sudah diuji melalui HTTP dengan salinan SQLite. Stabilitas id dan katalog divisi resmi masih perlu dikonfirmasi sebelum produksi.

Login Doran mengisi users.email yang kosong jika respons memuat email valid dan email belum digunakan akun lain. Email yang sudah tersimpan tetap dipertahankan. Benturan email tidak menghalangi login atau menggabungkan akun. Akun lama memperoleh email saat login Doran berikutnya.

## Perpindahan divisi API awal

API awal perpindahan divisi tersedia untuk pengguna Doran sendiri dan Admin lokal. Pemilihan Creative membuat permohonan menunggu dan mengakhiri role aktif. Pemilihan divisi lain memberikan role User. Perubahan status akun dan pekerjaan aktif masih perlu penanganan lebih lanjut. Menu terminal sekarang tersedia.

Menu terminal mendukung Pindah divisi untuk pengguna Doran dan dari Detail akun oleh Admin lokal. Creative membuat permohonan menunggu persetujuan serta mengakhiri role aktif. Divisi non-Creative menetapkan role User. Jika ada permohonan menunggu, perubahan ditolak. Selesaikan penanganan penugasan aktif sebelum integrasi modul kerja.

## Integrasi notifikasi lokal

Permohonan Creative baru termasuk pindah divisi membuat pemberitahuan untuk pemeriksa yang aktif. Keputusan menghasilkan pemberitahuan bagi pemohon. Ketika onboarding belum lengkap, pengguna tetap melihat hasil melalui alur onboarding; daftar Pusat Notifikasi baru dapat diakses setelah onboarding selesai. Pemberitahuan tidak menggantikan sumber status onboarding.
