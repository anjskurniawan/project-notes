# Struktur Portal dan Modul

[[Fondasi Portal]]

Creative Universe adalah portal internal PT Doran Sukses Indonesia. **Main App** menangani masuk, Home, navigasi, dan fitur bersama. **Sub App** mengelola proses kerja masing-masing, mulai dari pengajuan sampai histori. Catatan ini menetapkan hubungan antarmodul. Detail izin per aksi dirinci di Peran dan Hak Akses.

## Lapisan portal

| Lapisan | Tanggung jawab | Contoh |
| --- | --- | --- |
| Akses masuk | Mencocokkan identitas, memeriksa sesi, dan mengarahkan pengguna ke tahap masuk yang sesuai. | Login, onboarding, menunggu persetujuan, dan kembali login setelah sesi kedaluwarsa. |
| Main App | Menjadi pintu masuk dan menyediakan fitur bersama bagi pengguna yang memiliki akses. | Home, navigasi aplikasi, Messages, notifikasi, pengaturan akun, dukungan, serta dashboard. |
| Sub App | Menjadi pemilik proses dan data bisnis yang dikerjakan di dalamnya. | ODCS mengelola task Creative. Retail Store mengelola KV dan pembukaan toko. Form mengelola definisi formulir dan respons. |

## Jalur masuk dan halaman tujuan

| Kondisi pengguna | Halaman tujuan | Perilaku |
| --- | --- | --- |
| Belum login atau sesi kedaluwarsa | Login | Pengguna memulai sesi sesuai sumber akunnya. |
| Login Doran pertama dan profil belum lengkap | Onboarding | Isi nama lengkap, divisi, dan nomor WhatsApp. |
| Onboarding selesai dan pengguna di luar Creative | Home | Akses umum diberikan otomatis. Modul yang terlihat mengikuti izin. |
| Memilih Creative dan masih menunggu | Menunggu Persetujuan | Pengguna melihat status permohonan. Akses khusus Creative menunggu persetujuan. |
| Permohonan Creative ditolak | Onboarding pada login berikutnya | Pengguna mengulang pengisian. Permohonan yang ditolak dihapus. |
| Permohonan Creative disetujui atau pengguna sudah memiliki akses | Home sesuai peran | Tampilkan fitur dan Sub App yang diizinkan. Detail prioritas Home per peran masih perlu dirancang. |

Sumber aturan masuk adalah Autentikasi dan Sesi serta Onboarding dan Persetujuan Creative.

## Main App

| Fitur | Tanggung jawab | Hubungan ke bagian lain |
| --- | --- | --- |
| Home dan navigasi | Menjadi halaman awal setelah akses diberikan. Menampilkan pintu masuk dan informasi yang relevan bagi peran pengguna. | Daftar modul mengikuti Peran dan Hak Akses. Usulan isi Home per peran dirinci di Home dan Navigasi Portal. |
| Percakapan Langsung dan Grup Task | Menampilkan percakapan langsung, grup task aktif, dan percakapan dukungan. | Sub App atau Help and Support menentukan konteks, peserta, dan kapan percakapan dibuka atau diarsipkan sesuai alurnya. |
| Pusat Notifikasi | Menampilkan pemberitahuan, status baca, dan tautan tujuan. | Modul sumber menentukan peristiwa dan referensi objek. Izin tujuan diperiksa saat pengguna membuka tautan. |
| Pengaturan Akun | Mengelola profil sendiri, sesi perangkat, dan preferensi tampilan. | Pengelolaan Akun menentukan sumber atribut. Identitas Doran dan atribut lokal mengikuti aturan masing-masing. |
| Help and Support | Menyediakan panduan, menerima tiket kendala aplikasi, dan memberi jalur tindak lanjut. | Tiket ditangani melalui dashboard yang berwenang. Percakapan terkait mengikuti tiket. |
| Dashboard Admin dan Operasional | Menampilkan kesehatan layanan, audit, pengelolaan pengguna, dan maintenance sesuai izin. | Menggunakan data akun, tiket, dan status layanan yang relevan. Izin pengelolaan pengguna terpisah dari izin maintenance. |
| Dashboard Pimpinan Creative | Memantau laporan kendala dan rekam jejak tim sesuai cakupan. | Tiket tetap dikelola Help and Support. Aktivitas kerja dan Assessment merujuk ke modul pemiliknya. |

## Sub App

| Aplikasi | Pintu mulai dan proses yang dimiliki | Hasil yang dicatat |
| --- | --- | --- |
| ODCS | New Request untuk Design serta Produksi Video dan Foto. Mengelola brief, penugasan, pekerjaan, review, dan penyelesaian. | Status task, output, keputusan review, histori, serta rating bila berlaku. |
| Creative Space | Direktori anggota, Report, dan Assessment. | Informasi profil kerja dan rapor tersedia sesuai izin. |
| Retail Store | Daftar toko, Branding, jadwal pembukaan, dan tugas KV Retail. | Histori toko, jadwal, tahap pembukaan, dan hasil tugas KV. |
| Form | Membuat, menerbitkan, mengisi, dan mengelola respons formulir umum. | Versi formulir, status penerbitan, dan respons. Integrasi ke alur bisnis modul lain belum ditetapkan. |

Permintaan pekerjaan Creative dimulai di Sub App yang menangani pekerjaan tersebut. Contoh: request desain dibuka lewat ODCS, kebutuhan KV toko melalui Retail Store, dan kendala aplikasi melalui Help and Support. Form digunakan untuk pengumpulan data umum sesuai rancangan saat ini.

## Navigasi dan batas antarbagian

1. **Dari Home.** Portal menampilkan fitur dan modul sesuai izin. Rincian konten Home mengikuti peran. Usulan navigasi adalah menyediakan cara kembali ke Home dan berpindah modul tanpa mengulang login selama sesi masih sah.
2. **Dari notifikasi atau tautan langsung.** Identifikasi modul dan objek tujuan. Periksa sesi, akses modul, izin aksi, dan cakupan objek. Usulan awal adalah kembali ke tujuan setelah login jika objek dan izinnya masih berlaku. Jika onboarding belum selesai, dahulukan jalur onboarding.
3. **Dari satu modul ke modul lain.** Tautkan ke objek sumber jika pengguna memiliki izin. Contoh: notifikasi ODCS membuka task, atau percakapan task membuka halaman detail yang sama. Usulan awal adalah memakai referensi ke data sumber agar status dan histori tetap konsisten.
4. **Saat izin berubah.** Permintaan berikutnya memakai izin terbaru. Jika pengguna kehilangan akses saat berada di modul, hentikan aksi yang dibatasi dan sediakan jalan kembali ke Home atau bantuan.
5. **Saat modul belum tersedia.** Bedakan modul yang belum dirilis, modul yang dimatikan sementara, dan modul yang tidak dapat diakses oleh pengguna. Perlakuan tampil atau sembunyi per kondisi masih berupa keputusan navigasi.

## Data yang diperlukan portal

| Data | Isi dan aturan |
| --- | --- |
| Katalog modul | ID atau kode stabil, nama tampil, kelompok Main App atau Sub App, dan route. Jika perlu dikonfigurasi, pertimbangkan status ketersediaan dan urutan menu. |
| Penetapan izin | Role, modul, aksi, dan cakupan data. Keputusan izin tetap mengikuti Peran dan Hak Akses. |
| Referensi menuju objek | Kode modul, jenis objek, dan ID objek. Digunakan oleh notifikasi atau percakapan untuk membuka tujuan yang sama dengan modul pemilik. |
| Konfigurasi Home per peran | Prioritas informasi dan pintu masuk yang ditampilkan. Bentuk penyimpanan dipilih setelah kebutuhan tiap peran ditetapkan. |

Rujukan data katalog ada di tabel `modules` dan `role_permissions`. Saat menentukan penyimpanan, pastikan kode modul yang dipakai oleh navigasi, izin, dan referensi tujuan tetap sama.

## Kriteria penerimaan

| Skenario | Hasil yang diharapkan |
| --- | --- |
| Pengguna luar Creative selesai onboarding | Home mengikuti peran dan hanya menyajikan fitur yang diizinkan. |
| Pengguna memilih Creative dan masih menunggu | Halaman status tetap dapat dibuka. Tautan langsung tidak membuka modul Creative sebelum persetujuan. |
| Pengguna membuka modul atau record tanpa izin | Backend menolak akses aksi dan data. UI memberi jalan kembali yang layak. |
| Sesi habis saat membuka notifikasi atau saat mengisi formulir | Pengguna diarahkan masuk kembali. Jika tujuan masih sah, ia dapat melanjutkan sesuai aturan modul. Aksi tulis tidak dikirim ulang otomatis. |
| Tautan mengarah ke objek yang sudah dihapus, diarsipkan, atau tidak dapat diakses | Jika tersedia arsip yang diizinkan, buka arsip. Jika tidak, tampilkan bahwa tujuan tidak tersedia. |
| Pengguna memiliki akses umum tetapi belum memiliki Sub App | Home tetap dapat dibuka. Jelaskan bahwa belum ada aplikasi yang tersedia dan tampilkan jalur Help and Support jika pengguna berhak. |
| Role atau izin berubah ketika modul terbuka | Permintaan berikutnya membaca izin terbaru. Data atau aksi yang sudah tidak diizinkan tidak diteruskan. |
| Modul sedang dinonaktifkan tetapi Home masih tersedia | Pengguna menerima status yang sesuai dan dapat kembali menggunakan fitur lain yang diizinkan. |

## Keputusan terbuka

- Home dibedakan untuk User luar Creative dan anggota Creative. User dengan izin Assessment HRD tetap memakai Home User. Isi halaman per peran dibahas pada tahap desain halaman.
- Seluruh modul yang dibahas dipersiapkan sebagai fondasi produksi. Urutan pengerjaan atau rilis belum ditetapkan.
- Tentukan cara menampilkan modul yang belum tersedia, urutan navigasi, dan fallback ketika tujuan dari notifikasi tidak dapat dibuka.
- Putuskan bagian katalog yang ditetapkan melalui kode dan bagian yang perlu dikelola. Matriks izin per aksi tetap dirinci di Peran dan Hak Akses.

## Katalog dan kelanjutan tujuan Home API

Katalog awal Main App dikelola di kode, berdasarkan aksi Home dan cakupan peran yang sudah diketahui di vault. Status available berarti titik masuk API siap. Status not_released menandai Sub App dalam cakupan tanpa path yang dapat dibuka. Portal membaca data dari pemilik domain. Perubahan katalog dapat memperkenalkan status suspended saat kebijakan penonaktifan modul ditetapkan.

## Implementasi katalog Home

Migrasi `2026_12_01_000024_create_portal_module_catalog` menyimpan katalog dan visibilitas awal yang sebelumnya ditetapkan di kode. Katalog menentukan tampilan navigasi, bukan penonaktifan API. Sub App yang belum dibangun tetap `not_released` tanpa aksi buka. Belum ada pengelolaan katalog lewat API Admin.
