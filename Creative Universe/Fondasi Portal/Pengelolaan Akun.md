# Pengelolaan Akun

[[Fondasi Portal]]

Pengelolaan Akun menetapkan cara Creative Universe mengenali pengguna, menyimpan profil umum, memproses perubahan data, dan mempertahankan histori. Autentikasi dan Sesi mengelola proses masuk. Pengaturan Akun adalah halaman bagi pengguna untuk mengelola data miliknya. Peran dan Hak Akses menentukan izin. Profil Anggota Divisi Creative melengkapi data pengguna yang menjadi anggota Creative.

## Identitas dan sumber akun

| Bagian | Aturan |
| --- | --- |
| Akun internal | Gunakan satu ID internal sebagai referensi profil, role, sesi, permohonan, pekerjaan, dan histori. Nama, kontak, atau username yang berubah tetap terhubung ke ID yang sama. |
| Akun Doran | Cocokkan akun melalui sumber Doran dan ID karyawan stabil dari API. Username mengikuti Doran dan hanya dibaca oleh aplikasi. Password Doran digunakan untuk autentikasi tanpa disimpan di Creative Universe. |
| Akun lokal | Dipakai Admin developer dan akun dummy development. Username dan kata sandi dikelola melalui mekanisme lokal. Akun lokal tidak memerlukan email dan kata sandi minimal 6 karakter. Simpan hash kata sandi. |
| Benturan identitas | Username atau email yang sama pada dua sumber dapat dimiliki identitas berbeda. Hentikan pencocokan otomatis jika ID sumber hilang atau bertentangan. Penggabungan maupun penautan lintas sumber memerlukan prosedur yang ditetapkan. |

## Siklus akun

| Kondisi | Proses | Hasil |
| --- | --- | --- |
| Login Doran pertama | Cocokkan atau buat akun berdasarkan identitas dari Doran. Pengguna mengisi nama lengkap, divisi, dan nomor WhatsApp. | Profil dasar tersimpan. Formulir yang belum lengkap tetap berada pada onboarding. |
| Onboarding luar Creative selesai | Sistem memberi akses umum sesuai role User. | Pengguna masuk ke Home sesuai izin. |
| Pengguna memilih Creative | Buat permohonan yang ditinjau oleh Admin, Manajer, atau SPV sesuai aturan penetapan role. | Pengguna melihat halaman Menunggu Persetujuan. Akses Creative belum diberikan. |
| Permohonan Creative disetujui | Simpan keputusan dan role yang ditetapkan sesuai wewenang. Hubungkan profil Creative ke ID akun yang sama. | Pengguna masuk ke Home sesuai peran. |
| Permohonan Creative ditolak | Hapus permohonan dan simpan status onboarding ditolak. | Pada login berikutnya, pengguna mengulang onboarding dengan akun Doran yang sama. |
| Pengguna kembali masuk | Cocokkan identitas dan baca onboarding, role serta hak akses yang berlaku. | Akun yang sama digunakan kembali. |
| Anggota pindah divisi atau resign | Perbarui keanggotaan Creative, tinjau role, sesi, dan pekerjaan aktif. Pertahankan akun serta histori. | Profil keluar dari direktori aktif ketika keanggotaan berakhir. Nasib akses umum ditentukan oleh status akun dan kebijakan yang berlaku. |
| Akses akun dibatasi | Jika tindakan penangguhan atau penonaktifan ditetapkan, catat pelaku, alasan, waktu efektif dan cabut sesi sebagaimana aturan. | Akses privat dihentikan sesuai status terbaru. Mekanisme reaktivasi masih terbuka. |

## Dimensi status yang perlu dibedakan

| Dimensi | Menjawab | Contoh |
| --- | --- | --- |
| Onboarding | Apakah data awal lengkap dan pengguna dapat melanjutkan? | Belum lengkap, menunggu persetujuan, selesai. |
| Permohonan Creative | Apa hasil pemeriksaan terhadap pengajuan Creative? | Menunggu, disetujui, ditolak. |
| Keanggotaan Creative | Apakah pengguna masih tercatat sebagai anggota Creative? | Aktif atau telah keluar sesuai tanggal efektif. |
| Akses akun | Apakah pengguna dapat memakai aplikasi pada saat ini? | Izin akses berdasarkan identitas, status akun bila diterapkan, role, dan kebijakan penangguhan. |
| Sesi | Apakah akses pada perangkat masih berlaku? | Aktif, kedaluwarsa, atau dicabut. |

Catatan pengguna menetapkan status aktif atau resign untuk **keanggotaan Creative**. Kebijakan penangguhan atau penonaktifan seluruh akun masih perlu disepakati. Resign dari Creative memicu tinjauan izin Creative. Hak akses umum setelah perubahan itu perlu aturan tersendiri.

## Atribut akun dan sumbernya

| Atribut | Sumber dan validasi | Akses atau perubahan |
| --- | --- | --- |
| ID akun | Dibuat oleh Creative Universe. Wajib dan stabil. | Digunakan untuk relasi internal. |
| Nama lengkap | Wajib saat onboarding selesai. Dapat diisi pada formulir onboarding. | Aturan koreksi dan sinkronisasi Doran perlu ditetapkan. |
| Email | Kontak opsional di rancangan awal. Validasi format jika diisi. | Tentukan apakah berasal dari Doran atau profil lokal, dan siapa yang boleh mengubah atau melihat. |
| Nomor WhatsApp | Wajib saat onboarding selesai. Usulkan simpan dalam format yang konsisten dan tampilkan pesan kesalahan jika tidak valid. | Tentukan hak ubah dan kebutuhan verifikasi. Hindari menampilkan ke pengguna yang tidak memerlukan kontak tersebut. |
| Username dan sumber | Ada pada identitas login. Username Doran mengikuti API. | Username Doran ditampilkan sebagai baca saja. Aturan ganti username lokal masih terbuka. |
| Divisi | Wajib saat onboarding selesai. Pilih dari katalog divisi. | Koreksi divisi yang mengubah jalur Creative perlu evaluasi akses. Konfirmasi data mana yang mengikuti API. |
| Foto profil | Opsional. Usulkan menyimpan referensi file, serta mengganti foto aktif setelah unggahan berhasil. | Tampilkan sesuai izin profil. Jika penggantian gagal, pertahankan foto yang lama. |
| Waktu pencatatan | Simpan dibuat_pada, diperbarui_pada, dan terakhir_login_pada jika ada login berhasil. | Informasi perangkat dan riwayat login mengikuti Autentikasi dan Sesi serta Pengaturan Akun. |
| Hak akses | Diturunkan dari role aktif, izin, dan cakupan objek. | Perubahan dicatat melalui prosedur peran, terpisah dari perubahan profil umum. |

Usulan untuk UI adalah menurunkan indikator Creative dari data divisi dan keanggotaan yang telah disetujui. Pilihan divisi Creative saat onboarding sendiri belum memberikan akses Creative.

## Perubahan, pencabutan, dan pemulihan

1. Pengguna mengajukan perubahan atribut miliknya lewat Pengaturan Akun. Backend memeriksa sumber atribut, kepemilikan, dan kolom yang boleh diubah.
2. Pengelola yang berwenang menangani perubahan administratif. Untuk divisi, role, atau pembatasan akses, usulkan mencatat nilai sebelumnya, hasil perubahan, pelaku, waktu, dan alasan.
3. Jika data Doran tidak lengkap atau sinkronisasi gagal, pertahankan data terakhir yang valid dan tandai kondisi yang perlu diperiksa. Hak Creative baru mengikuti verifikasi keanggotaan yang berlaku.
4. Pemulihan akun lokal menggunakan jalur lokal yang dapat diaudit. Gangguan akun Doran mengikuti jalur bantuan atau pemulihan IT yang ditetapkan. Detail reset password dan pemulihan Admin terakhir masih terbuka.

## Kriteria penerimaan

| Skenario | Hasil yang diharapkan |
| --- | --- |
| Dua login pertama untuk ID Doran yang sama berjalan bersamaan | Hanya satu identitas dan satu akun internal tercatat untuk pasangan sumber dan ID tersebut. |
| Username atau email berubah | Riwayat, role, dan task tetap memakai akun yang sama. |
| Username lokal sama dengan username Doran | Identitas keduanya tetap dicocokkan menurut sumber login. |
| Pengguna mencoba mengubah username Doran lewat API | Perubahan ditolak dan username yang tersimpan tetap mengikuti Doran. |
| Pengguna memilih Creative di onboarding | Akses Creative menunggu persetujuan. Pengaturan profil tidak dapat melewati proses tersebut. |
| Anggota resign saat memiliki task | Pertahankan akun serta histori. Tinjau penugasan dan izin Creative sesuai aturan modul, lalu terapkan hak akses terbaru pada permintaan berikutnya. |
| Penggantian foto gagal | Foto sebelumnya tetap tampil dan pengguna dapat mencoba lagi. |
| Operator mencoba membatasi akses Admin terakhir | Terapkan prosedur pemulihan atau pembatasan yang disepakati dan catat percobaan di audit. |

## Keputusan terbuka untuk review Fondasi Portal

- Sumber dan hak ubah untuk nama, email, divisi, serta verifikasi kontak.
- Kebijakan penangguhan akun, reaktivasi, pencabutan sesi, dan pemulihan Admin terakhir.
- Siapa yang menangani koreksi identitas, permintaan penautan, dan perubahan divisi.
- Kapan perubahan Doran diterapkan, kapan perlu dikonfirmasi manual, dan bagaimana mengelola akun yang berpindah divisi.

## Usulan dari review Fondasi Portal

Rangkuman berikut masih berstatus usulan. Gunakan ID di Daftar Pertanyaan Fondasi Portal untuk meninjau jawabannya.

- **AKN-01** — Gunakan nama Doran sebagai isian awal jika tersedia. Pengguna dapat mengoreksi nama tampilan dan WhatsApp sesuai validasi. Email akun Doran mengikuti sumber. Divisi dipilih saat onboarding dan koreksi setelahnya diproses Admin. ID serta username Doran tetap mengikuti sumber. Kontak dibatasi ke pihak yang memerlukan.
- **AKN-02** — Email kontak opsional. Simpan WhatsApp dalam format internasional seperti +628… dan validasi format tanpa OTP untuk awal. Username lokal diubah oleh Admin setelah memeriksa keunikan dan mencatat histori.
- **AKN-03** — Admin menangani konflik bersama IT untuk identitas Doran. Penautan lintas sumber hanya jika diperlukan, kepemilikan keduanya terverifikasi, dan dampak histori sudah ditinjau. Username atau email yang sama tidak cukup.
- **AKN-04** — Perbarui username Doran saat login dengan ID karyawan yang sama. Admin meninjau perubahan divisi atau status yang memengaruhi izin berdasarkan informasi IT. Jika ada konflik, tandai untuk pemeriksaan sebelum memberi akses baru.
- **AKN-05** — Jika pindah dari Creative tetapi masih bekerja, cabut hak Creative saat tanggal efektif dan pertahankan hak umum sebagai User. Jika resign dari perusahaan sudah dikonfirmasi, cabut akses serta sesi. Simpan histori dan minta Manajer meninjau tugas aktif.
- **AKN-06** — Pisahkan penangguhan akses dari status keanggotaan. Admin dapat menangguhkan atau mengaktifkan kembali dengan alasan tercatat. Cabut sesi saat penangguhan berlaku. Periksa status akun dan role sebelum meminta pengguna login kembali.
- **AKN-07** — Admin berwenang memproses pemulihan lokal melalui prosedur yang diaudit. Akun Doran dirujuk ke IT. Jika Admin terakhir terkunci, gunakan jalur pemulihan operator yang terpisah dan terdokumentasi. Lihat AUT-09.

## Inventaris

### Admin lokal untuk developer

Satu akun Admin lokal sudah dibuat pada backend baru. Keberadaan identitas lokal dan penetapan role Admin terverifikasi di SQLite pengembangan pada 26 November 2026. Akun dibuat melalui account:create-local-admin. Autentikasi dan sesi API untuk Admin lokal sudah tersedia. Rincian dan hasil uji ada di Autentikasi dan Sesi. Pada pemeriksaan 26 November 2026, identitas Admin tidak ditemukan di SQLite lokal. Akun dibuat kembali dan login serta akses antrean diverifikasi lewat HTTP localhost. Penyebab hilangnya data belum diketahui.

- Username Admin lokal · `developer`
- Kata sandi Admin lokal · `anjas k123`

### Akun Pasti Sukses untuk testing API Doran

USERNAME = anjas-designer
PASSWORD = andina010204

Akun dummy lokal digunakan selama development. Pemeriksaan akun dummy sebelum rilis ada di Spesifikasi Teknis (Spesifikasi Teknis dan Deployment). Jika kredensial yang tercatat masih aktif, rotasi dan pindahkan ke penyimpanan rahasia.

Menu Detail akun membuka profil berdasarkan ID melalui GET /api/auth/local/accounts/{id}. Hanya sesi Admin lokal aktif yang dapat membacanya. Detail berisi nama, username dan sumber login, email tersimpan, WhatsApp, divisi, onboarding, role aktif, dan tanggal pembuatan. Login Doran mengisi users.email yang kosong jika respons memuat email valid dan email belum digunakan akun lain. Email yang sudah tersimpan diperbarui dari Doran jika valid dan tidak bentrok. Benturan email tidak menghalangi login atau menggabungkan akun. Akun lama memperoleh email saat login Doran berikutnya.

Detail akun di terminal memakai label tabel.kolom. Username ditampilkan sebagai auth_identities.username dan sumber login sebagai auth_identities.provider, masing-masing pada baris terpisah untuk setiap identitas.

## Status akses akun

Admin lokal dapat menangguhkan atau mengaktifkan kembali akun lain dari Detail akun melalui PATCH /api/auth/local/accounts/{id}/access. Kirim access_status dan reason. Aksi memerlukan konfirmasi di terminal. Perubahan dicatat secara atomik dan status onboarding serta role dipertahankan. Sesi lama ditolak pada permintaan berikutnya dan pengguna perlu login kembali setelah pengaktifan.

## Perpindahan divisi API awal

API awal perpindahan divisi tersedia untuk pengguna Doran sendiri dan Admin lokal. Pemilihan Creative membuat permohonan menunggu dan mengakhiri role aktif. Pemilihan divisi lain memberikan role User. Perubahan status akun dan pekerjaan aktif masih perlu penanganan lebih lanjut. Menu terminal sekarang tersedia.

Menu terminal mendukung Pindah divisi untuk pengguna Doran dan dari Detail akun oleh Admin lokal. Creative membuat permohonan menunggu persetujuan serta mengakhiri role aktif. Divisi non-Creative menetapkan role User. Jika ada permohonan menunggu, perubahan ditolak. Selesaikan penanganan penugasan aktif sebelum integrasi modul kerja.

## Pengelolaan akun melalui terminal

Admin lokal dapat mengelola role, mencabut semua sesi, memberi atau mencabut izin assessment.hrd untuk role User, mereset password identitas lokal, mengoreksi nama/email/WhatsApp atau username lokal, serta membaca riwayat tindakan dari Detail akun. Semua perubahan meminta alasan. Username Doran mengikuti sumber. Pencarian daftar akun mendukung nama/username dan filter akses, role, onboarding, serta divisi. Creative memerlukan persetujuan sebelum role Creative diberikan. Admin sendiri dan role Admin dilindungi dari perubahan role atau reset melalui jalur ini.

## Izin Sub App

Pengelolaan izin tambahan di terminal berada di Detail akun → Izin Sub App → Creative Space → Assessment HRD. Pemberian dan pencabutan tetap memakai permission assessment.hrd pada user_permissions. Izin ini hanya untuk akun dengan role User dan tidak mengubah role utama. Pilihan izin Sub App lain ditambahkan setelah kebutuhannya ditetapkan.

## Atribut yang mengikuti Doran

Keputusan terbaru: untuk akun dengan identitas Doran, username, password, dan email mengikuti Doran dan tidak dapat diubah pengguna maupun Admin melalui Creative Universe. Password Doran tidak disimpan. Saat login berhasil, username dan email valid diperbarui dari respons Doran; jika email bentrok dengan akun lain, nilai sebelumnya dipertahankan dan akun tidak digabung. Nama dan WhatsApp tetap dapat dikelola sesuai izin. Akun yang juga memiliki identitas lokal tetap mengikuti pembatasan atribut Doran.

## Hierarki perubahan role

Perubahan atau pencabutan role setelah onboarding mengikuti hierarki. Admin dapat mengelola role akun lain, termasuk Admin lokal. Manajer dapat mengelola SPV, Creative Agent, dan User. SPV dapat mengelola Creative Agent dan User. Setiap pemeriksa hanya memilih role di bawah wewenangnya, kecuali Admin yang dapat mengelola Admin lain. Role diri sendiri tidak diubah melalui jalur ini. Role Creative tetap memerlukan persetujuan onboarding dan slot Manajer/SPV tetap diperiksa. Penetapan awal Manajer atau SPV saat persetujuan onboarding tetap dilakukan Admin.

## Profil dan sesi pengguna

Menu terminal menyediakan Profil saya untuk melihat nama, username, email, WhatsApp, divisi, role, status akun, dan status onboarding. Pengguna dapat memperbarui nama dan WhatsApp setelah onboarding selesai. Endpoint GET dan PATCH /api/auth/account memakai sesi sendiri. POST /api/auth/logout-all mencabut seluruh sesi dan token Creative Universe, termasuk sesi saat ini. Password, username, dan email Doran tetap mengikuti sumber. Pindah divisi tetap memakai alur persetujuan Creative yang sudah ada.

## Temuan verifikasi backend · 30 November 2026

Probe SQLite membuktikan perubahan divisi oleh Admin mengubah divisi tanpa entri account_admin_events. Alasan dan audit perubahan divisi perlu ditentukan bersama alur koreksi. Lihat Audit Kesiapan Fondasi Creative Universe.

## Pembaruan sesi dan audit divisi · 30 November 2026

Perubahan divisi oleh Admin sekarang memerlukan alasan. Audit account_admin_events menyimpan pelaku, akun target, divisi lama dan baru, jumlah role dan izin yang diakhiri, status onboarding, serta ID pengajuan Creative bila ada. Perubahan dan audit berada dalam transaksi yang sama.

## Pemulihan kredensial Admin lokal terakhir · 30 November 2026

Pemulihan kredensial Admin lokal terakhir tersedia melalui shell operator interaktif. Prosedur, prasyarat dan pemisahan jalur pemulihan Doran dirinci pada Autentikasi dan Sesi.
