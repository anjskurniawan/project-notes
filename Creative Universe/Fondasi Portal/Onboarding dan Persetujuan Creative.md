# Onboarding dan Persetujuan Creative

[[Fondasi Portal]]

Onboarding melengkapi profil pada login pertama melalui Doran. Pengguna luar Creative mendapat akses umum setelah melengkapi data. Pengguna yang memilih Creative menunggu persetujuan dan penetapan role sebelum mendapat akses Creative. Identitas berasal dari Autentikasi dan Sesi, sedangkan profil umum dikelola melalui Pengelolaan Akun.

## Titik masuk dan data wajib

1. Setelah Doran mengautentikasi pengguna, sistem mencocokkan akun dengan identitas karyawan yang stabil.
2. Jika onboarding belum selesai, tampilkan formulir atau status permohonan sesuai kondisi akun. Usulan teknisnya adalah akses terbatas yang memungkinkan pengguna mengisi formulir dan memeriksa status miliknya.
3. Pengguna mengisi dan mengirim tiga atribut berikut.

| Atribut | Pemeriksaan |
| --- | --- |
| Nama lengkap | Wajib berisi nama yang valid. Isi otomatis dari Doran jika tersedia dan izinkan koreksi ringan. Perubahan yang jauh berbeda ditolak langsung. Jika Doran tidak mengirim nama lengkap, tampilkan langkah awal yang hanya berisi kolom nama lengkap dan wajib diisi pengguna. Setelah nama valid, lanjutkan ke langkah pilih divisi dan isi nomor WhatsApp. Nama yang dikirim saat onboarding menjadi nama profil dan dipertahankan saat login berikutnya. |
| Divisi | Wajib memilih divisi yang aktif pada katalog Creative Universe. Katalog dan pilihan pengguna tidak disinkronkan otomatis dari API Doran. Backend memakai ID atau kode divisi, bukan label teks yang dapat diubah pengguna. |
| Nomor WhatsApp | Wajib diisi dan lolos validasi format. Bentuk penyimpanan dan kebutuhan verifikasi mengikuti Pengelolaan Akun. |

## Alur setelah formulir dikirim

| Kondisi | Tindakan sistem | Yang dilihat pengguna |
| --- | --- | --- |
| Data belum valid | Tampilkan bagian yang perlu diperbaiki. Pertahankan input yang sudah diisi sejauh memungkinkan. | Formulir dan pesan kesalahan per bagian. |
| Memilih divisi di luar Creative dengan data wajib lengkap | Simpan profil, selesaikan onboarding, dan berikan peran User otomatis tanpa persetujuan. | Langsung ke Home pada sesi yang sama dan dapat membuka Pengaturan Akun sendiri. |
| Memilih divisi Creative | Simpan pengajuan dan tampilkan status menunggu. Usulan awal adalah satu permohonan aktif per akun agar pengiriman ulang tidak menggandakan antrean. | Halaman **Menunggu Persetujuan** menampilkan status dan arahan untuk memberi tahu Leader. Akses Creative belum tersedia. |
| Permohonan masih menunggu saat login ulang | Buka status permohonan yang sama. Pemohon tidak dapat menarik permohonan atau mengubah divisi selama menunggu. | Halaman Menunggu Persetujuan tetap menampilkan arahan untuk memberi tahu Leader. |
| Permohonan disetujui | Catat keputusan, role terpilih, dan penyelesaian onboarding dalam satu perubahan. | Jika halaman tunggu masih terbuka, portal langsung membuka Home sesuai role yang ditetapkan tanpa refresh manual. |
| Permohonan ditolak | Untuk onboarding pertama, hapus record pengguna Doran dari database Creative Universe beserta identitas yang tersimpan di portal, status onboarding, pengajuan, dan data isian. Pada login Doran berikutnya, buat record baru dan mulai dari formulir baru tanpa data pengajuan lama. Isian otomatis memakai respons Doran terbaru. | Jika halaman tunggu masih terbuka, langsung tampilkan pesan penolakan tanpa refresh manual. Tombol **Home** membuka formulir Login. |

Halaman tunggu cukup menampilkan status dan arahan singkat untuk memberi tahu Leader. Nama, jabatan, dan kontak personal tidak ditampilkan.

## Pemeriksaan dan persetujuan

Keputusan routing frontend 10 Desember 2026: pemeriksa membuka Creative Approvals di Management Dashboard (/management/) untuk Manajer dan SPV, atau Admin Dashboard (/admin/) untuk Admin. Antrean, detail, dan aksi keputusan memakai view bersama sesuai wewenang. Tautan dari Home atau Notifikasi menuju section dashboard sesuai izin. Tidak ada route frontend persetujuan independen. Route /onboarding/status/ bagi pemohon, kontrak API persetujuan, dan aturan akses tetap berlaku.

1. **Manajer Creative Production dan SPV Creative Designer** menangani pengajuan rutin. Pemeriksa membuka permohonan yang masih menunggu dan meninjau pengajuan. Verifikasi nama bukan syarat persetujuan. Setelah anggota aktif, Leader dapat mengoreksi nama melalui pengelolaan profil Creative. Admin tetap memiliki wewenang sistem untuk memproses pengajuan. Alur rutin berjalan melalui pimpinan Creative.
2. Jika menyetujui, pemeriksa wajib memilih salah satu role yang dapat ditetapkan melalui onboarding: Manajer Creative Production, SPV Creative Designer, Creative Designer, Creative Video, Content Creator, atau Creative Video Analyst.
3. Hanya Admin menetapkan Manajer atau SPV sesuai Peran dan Hak Akses. Admin, Manajer, dan SPV dapat menetapkan empat pilihan Creative Agent. Masing-masing role Manajer dan SPV mempunyai satu slot.
4. Backend memeriksa ulang status permohonan, wewenang pemeriksa, role yang dipilih, dan slot jika berlaku. Jika pemeriksaan gagal, permohonan tetap menunggu tanpa penetapan role.
5. Saat disetujui, simpan keputusan dan penetapan role secara atomik, lalu hubungkan hasilnya dengan Profil Anggota Divisi Creative. Jika proses penyimpanan gagal, pengguna tetap menunggu sampai keputusan berhasil dicatat.
6. Jika onboarding pertama ditolak, hapus record pengguna Doran di Creative Universe beserta data onboarding dan pengajuannya. Jika halaman tunggu masih terbuka, tampilkan hasil penolakan. Saat pengguna login Doran lagi, buat record baru dan buka formulir dari awal.

## Status dan pemberitahuan

| Data | Status atau peristiwa |
| --- | --- |
| Progres onboarding | Usulan status: belum lengkap, menunggu persetujuan, dan selesai. Hasil penolakan mengarahkan pengguna untuk mengulang pengisian saat login berikutnya. |
| Permohonan Creative | Menunggu atau disetujui selama record tersimpan. Setelah onboarding pertama ditolak, hasil tetap perlu disampaikan ke halaman tunggu. Record pengguna, status onboarding, dan record pengajuannya dihapus. |
| Notifikasi pemeriksa | Permohonan baru dapat memberi tahu Admin, Manajer, dan SPV melalui aturan Pusat Notifikasi. Kirim pemberitahuan setelah permohonan tersimpan. |
| Pemberitahuan pengajuan baru | Pengajuan Creative baru memberi notifikasi di portal kepada Manajer Creative Production dan SPV Creative Designer yang aktif. Admin tetap dapat membuka antrean. Notifikasi rutin dikirim kepada pimpinan Creative. |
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
| Pemohon ditolak saat halaman tunggu terbuka | Pesan penolakan dan tombol **Home** muncul tanpa refresh manual. Tombol **Home** membuka Login. Setelah login Doran lagi, onboarding dimulai dari formulir baru tanpa memuat isian pengajuan lama. Record pengguna, pengajuan yang ditolak, dan data isian onboarding telah dihapus dari database Creative Universe. |
| Penyimpanan role gagal ketika persetujuan dilakukan | Permohonan tidak tercatat sebagai disetujui sampai role berhasil ditetapkan dalam transaksi yang sama. |
| Notifikasi gagal setelah keputusan disimpan | Status pengajuan tetap akurat saat pemohon memuat ulang halaman. Percobaan ulang pemberitahuan tidak mengulang keputusan. |

## Keputusan terbuka untuk review Fondasi Portal

- Rinci cara membandingkan nama sesuai [[Pengelolaan Akun#Validasi perubahan nama profil]]. Jika Doran mengirim nama lengkap, nama itu dapat menjadi acuan saat pengguna mengoreksi isian otomatis. Jika tidak, pengisian awal hanya dapat diperiksa formatnya melalui portal.

- Rincian akses terbatas untuk formulir serta status.

## Catatan terkait

Autentikasi dan Sesi, Pengelolaan Akun, Peran dan Hak Akses, Dashboard Admin dan Operasional, Dashboard Pimpinan Creative, Pusat Notifikasi, Skenario Uji Akun dan Akses.

## Usulan dari review Fondasi Portal

Rangkuman berikut masih berstatus usulan. Gunakan ID di Daftar Pertanyaan Fondasi Portal untuk meninjau jawabannya.

- **ONB-01** — Isi nama awal dari Doran jika tersedia dan izinkan koreksi nama tampilan. Wajibkan nama yang tidak kosong, divisi aktif dari katalog, dan WhatsApp yang valid. Pisahkan atribut profil dari ID karyawan Doran.
- **ONB-02** — Akses terbatas hanya untuk formulir, status sendiri, dan logout. Ketika persetujuan serta role sudah tersimpan, perbarui sesi sebelum membuka Home. Lihat AUT-06.
- **ONB-03** — Penolakan onboarding pertama menghapus record pengguna di Creative Universe dan permohonannya tanpa mencatat alasan. Login Doran berikutnya membuat record baru.
- **ONB-04** — Setelah onboarding pertama ditolak, buka formulir dari awal tanpa mengambil nama, divisi, atau WhatsApp dari pengajuan lama. Nama dapat terisi otomatis dari respons Doran terbaru jika tersedia. Hapus record pengguna, pengajuan, dan data isian yang pernah dikirim dari database Creative Universe.
- **ONB-05** — Jika pemohon salah memilih Creative, permohonan tetap menunggu keputusan Leader. Pemohon tidak dapat membatalkan pengajuan atau mengubah pilihan divisi sendiri selama menunggu.
- **ONB-06** — Beri kabar kepada Admin, Manajer, dan SPV yang berwenang saat permohonan masuk. Pemohon melihat hasil di halaman status atau jalur onboarding meski belum bisa membuka Main App.
- **ONB-07** — Gunakan satu permohonan aktif per akun dan ID baru untuk pengajuan ulang. Admin mengalihkan slot secara tercatat. Permohonan menunggu tetap tersimpan dan ketersediaan slot diperiksa saat keputusan ditetapkan.

## Implementasi onboarding awal

Implementasi awal menyediakan GET dan POST /api/auth/onboarding untuk sesi pemohon Doran, GET /api/auth/creative-approvals untuk antrean, dan POST /api/auth/creative-approvals/{id}/decision untuk keputusan. Kirim name, department_id, dan whatsapp_number. Untuk keputusan, kirim decision, role saat approved, atau hanya decision saat rejected. Status yang digunakan adalah incomplete, pending, completed, dan rejected. Login Doran belum terhubung. Jalur pemohon diverifikasi dengan identitas dan sesi simulasi di tes. Katalog awal hanya berisi Creative. Daftar divisi perusahaan menunggu data resmi.

## Integrasi login Doran

Sesi dari POST /api/auth/doran/login dapat membuka onboarding setelah verifikasi identitas berhasil. Pengujian memakai respons Doran simulasi. Aktivasi integrasi nyata menunggu konfirmasi field identitas stabil.

## Riwayat implementasi isian otomatis Doran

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

## Perpindahan User aktif ke Creative

Pihak yang berwenang memilih peran dan memindahkan User yang sudah aktif ke Creative melalui Pengelolaan Akun. Setelah perubahan tersimpan, keanggotaan dan akses Creative langsung aktif pada akun yang sama. Alur ini tidak membuat permohonan onboarding atau tahap Menunggu Persetujuan.

## Riwayat implementasi awal API perpindahan divisi

API awal perpindahan divisi tersedia untuk pengguna Doran sendiri dan Admin lokal. Pemilihan Creative membuat permohonan menunggu dan mengakhiri role aktif. Pemilihan divisi lain memberikan role User. Perubahan status akun dan pekerjaan aktif masih perlu penanganan lebih lanjut. Menu terminal sekarang tersedia.

Menu terminal mendukung Pindah divisi untuk pengguna Doran dan dari Detail akun oleh Admin lokal. Creative membuat permohonan menunggu persetujuan serta mengakhiri role aktif. Divisi non-Creative menetapkan role User. Jika ada permohonan menunggu, perubahan ditolak. Selesaikan penanganan penugasan aktif sebelum integrasi modul kerja.

## Integrasi notifikasi lokal

Permohonan Creative baru termasuk pindah divisi membuat pemberitahuan untuk pemeriksa yang aktif. Keputusan menghasilkan pemberitahuan bagi pemohon. Ketika onboarding belum lengkap, pengguna tetap melihat hasil melalui alur onboarding; daftar Pusat Notifikasi baru dapat diakses setelah onboarding selesai. Pemberitahuan tidak menggantikan sumber status onboarding.
