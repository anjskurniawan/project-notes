# Tampilan Main App

[[Tampilan]]

Dokumentasi tampilan portal disusun per komponen. Cari komponen melalui Katalog Komponen dengan area Main App.

| Catatan view | Cakupan pembahasan | Catatan acuan |
| --- | --- | --- |
| [[View Akses Portal]] | Login, onboarding, dan menunggu persetujuan | Autentikasi dan Sesi, Onboarding dan Persetujuan Creative |
| [[View Home dan Navigasi]] | Home sesuai peran dan jalur ke fitur atau modul | Home dan Navigasi Portal |
| [[View Messages]] | Percakapan langsung, grup task, dan percakapan tiket | Percakapan Langsung dan Grup Task |
| [[View Pusat Notifikasi]] | Daftar notifikasi, status baca, dan tautan tujuan | Pusat Notifikasi |
| [[View Pengaturan Akun]] | My Profile (informasi akun) dan Settings (pengelolaan profil, divisi, keamanan, sesi perangkat, dan preferensi) | Pengaturan Akun |
| [[View Help and Support]] | Panduan, pelaporan kendala, dan riwayat tiket | Help and Support |
| [[View Dashboard Pimpinan]] | Management Dashboard untuk Manajer dan SPV Design, termasuk persetujuan Creative | Dashboard Pimpinan Creative |
| [[View Dashboard Admin]] | Tampilan status layanan, audit, pengelolaan akun, persetujuan Creative, dan maintenance | Dashboard Admin dan Operasional |

Draf tampilan disusun dari keputusan dan kebutuhan di Fondasi Portal serta Main App. Susunan komponen, pilihan interaksi, dan tata letak dibahas saat review setiap view.

## Cara mendokumentasikan view

1. Catat tujuan view dan susunan komponennya. Sebutkan ID dan nama komponen dari katalog, berikut fungsi atau posisi khususnya di view itu.
2. Simpan penjelasan tiap komponen di folder area pemilik. Catat tujuan, data yang ditampilkan, aksi, aturan akses yang dirujuk, dan kondisi yang relevan. Simpan varian di catatan yang sama selama fungsinya masih sama.
3. Daftarkan komponen baru di katalog pada perubahan yang sama. Jika komponen dipakai lintas area dengan kontrak yang sama, referensikan ID yang sudah ada. Buat folder Komponen Bersama bila kepemilikan bersama sudah diperlukan.

Dokumentasi tampilan Sub App disimpan di area masing-masing dalam folder Tampilan.

## Antarmuka pengujian backend

Frontend lokal 1 Desember 2026 memakai elemen HTML bawaan untuk memeriksa fungsi yang sudah tersedia di Laravel. Halaman akses memakai alur CMP-001 Form Login, CMP-030 Form Onboarding, dan CMP-031 Panel Status Persetujuan. Home membaca katalog modul untuk CMP-008 Daftar Aplikasi serta menampilkan ringkasan dan daftar aksi yang diizinkan. Menu fitur menyediakan pemilih tindakan, isian parameter endpoint, dan respons HTTP. Bentuk ini dipakai untuk pengujian lokal sebelum review rancangan visual masing-masing view.

## Rute frontend Main App

| URL | View atau fungsi |
| --- | --- |
| /login/ | CMP-001 Form Login |
| /onboarding/ | CMP-030 Form Onboarding |
| /onboarding/status/ | CMP-031 Panel Status Persetujuan |
| / | [[View Home dan Navigasi]] |
| /account/ | My Profile — informasi akun sendiri (lihat [[View Pengaturan Akun]]) |
| /account/settings/ | Settings — pengelolaan akun sendiri, termasuk divisi (lihat [[View Pengaturan Akun]]) |
| /messages/ | [[View Messages]] |
| /notifications/ | [[View Pusat Notifikasi]] |
| /support/ | [[View Help and Support]] |
| /admin/ | Admin Dashboard, termasuk Creative Approvals (lihat [[View Dashboard Admin]]) |
| /admin/accounts/ | Pengelolaan akun oleh Admin |
| /management/ | Management Dashboard, termasuk Creative Approvals (lihat [[View Dashboard Pimpinan]]) |

Keputusan routing akun 10 Desember 2026: /account/ menjadi halaman utama domain Account. Settings berada di /account/settings/. Divisi merupakan bagian Settings, bukan halaman atau route tersendiri. Rancangan ini menggantikan route profil dan departemen terpisah pada antarmuka pengujian sebelumnya; implementasi frontend belum diperbarui.

Keputusan routing dashboard 10 Desember 2026: gunakan /management/ untuk Management Dashboard. Creative Approvals menjadi section internal pada Admin Dashboard dan Management Dashboard, bukan route atau fitur navigasi utama tersendiri. Gunakan kembali view persetujuan yang sama dengan cakupan aksi sesuai izin. Tautan dari Home dan Notifikasi menuju section persetujuan pada dashboard yang diizinkan, misalnya `/admin/?section=approvals` atau `/management/?section=approvals`; detail mekanisme deep link mengikuti implementasi frontend. Keputusan ini menggantikan rute dashboard pimpinan dan persetujuan terpisah pada rancangan sebelumnya. Kontrak API tidak berubah.

Setiap URL memiliki halaman App Router sendiri. Navigasi portal memakai tautan, dan layout privat memakai sesi serta daftar aksi dari API Home. Rancangan visual tiap view tetap mengikuti catatan pemiliknya.

## Tampilan fitur untuk evaluasi

Halaman fitur menampilkan data dan tindakan dengan istilah portal. Pengguna memilih akun, perangkat, tiket, pengajuan atau anggota dari daftar untuk membuka detail atau tindakan yang relevan. Profil menampilkan informasi dan form edit. Pengaturan akun menampilkan preferensi, foto, kata sandi, perangkat dan riwayat masuk. Notifikasi menampilkan status baca dan dapat membuka detail tujuan di halaman yang sama. Bantuan menampilkan panduan, laporan baru, daftar tiket dan tindakan sesuai izin. Dashboard menampilkan ringkasan serta daftar sesuai lingkup masing-masing.

Pemilih endpoint, parameter mentah, dan JSON respons berada di /backend-checks/ dan mengikuti izin sesi tiap fitur. Pesan tetap memakai kotak masuk dan thread sendiri. Elemen memakai rancangan HTML dan Tailwind sederhana untuk review alur.
