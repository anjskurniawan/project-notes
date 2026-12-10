# View Home dan Navigasi

[[Tampilan Main App]]

## Tujuan

Membantu pengguna menemukan pekerjaan dan fitur yang tersedia menurut perannya.

## Susunan awal yang diusulkan

CMP-006 Navbar Portal dapat memuat CMP-009 Menu Pintasan Aplikasi, CMP-010 Menu Akun Portal, CMP-011 Panel Ringkas Messages, serta CMP-015 Panel Ringkas Notifikasi. Home dapat memakai CMP-007 Sapaan Home dan CMP-008 Daftar Aplikasi.

## Susunan awal Home User

Letakkan sapaan singkat dan pintasan fitur yang diizinkan di area utama. Tampilkan panel **Perlu Ditindaklanjuti** ketika ada tindakan yang menunggu pengguna. Tiap item menunjukkan langkah berikutnya dan membuka objek yang relevan. Sembunyikan panel saat daftar kosong dan sumber berhasil dimuat.

## Susunan awal Home Creative Agent

Utamakan **Pekerjaan Aktif** dan **Perlu Ditindaklanjuti** sesudah sapaan. Kartu pekerjaan memperlihatkan judul, status, dan langkah berikutnya jika tersedia. Pintasan membuka halaman yang diizinkan. Performa pribadi dibaca pada halaman detail terkait.

## Susunan awal Home pimpinan Creative

Gunakan susunan ringkas yang sama untuk Manajer dan SPV. Utamakan tautan ke Management Dashboard (/management/) dan tampilkan indikator jumlah pengajuan Creative yang menunggu jika ada. Indikator membuka section Creative Approvals dalam dashboard sesuai izin. Panel pekerjaan dan performa tim tersedia pada dashboard sesuai cakupan peran.

## Susunan awal Home Admin

Utamakan pintasan ke Admin Dashboard (/admin/). Creative Approvals tersedia sebagai section dalam dashboard. Status layanan dan gangguan ditampilkan di Dashboard Admin.

## Bahan review

Susunan awal Home tiap peran tercatat di atas. Izin Assessment HRD tetap memakai Home User.

Acuan kebutuhan: Home dan Navigasi Portal, Struktur Portal dan Modul.


## Acuan implementasi terminal

Home terminal sudah memakai sapaan, menu berdasarkan akses, jumlah notifikasi belum dibaca, dan jumlah persetujuan Creative yang menunggu untuk pemeriksa. Susunan komponen GUI di atas tetap menjadi bahan desain halaman.

Daftar menu terminal menandai satu pilihan dengan `[x]`. Gunakan panah atas/bawah lalu Enter, atau masukkan nomor yang ditampilkan jika tombol panah tidak tersedia.

## Navigasi frontend HTML polos

Home berada di /. Navbar menautkan ke halaman fitur berdasarkan daftar actions dari API Home. Halaman yang aktif ditandai di tautan menu. Login dan onboarding memiliki halaman terpisah seperti dijelaskan di [[View Akses Portal]].

Pada halaman Home, navigasi membungkus sesuai lebar layar. Ringkasan memakai grid responsif. Katalog modul tampil di panel di bawah tombol Modul portal saat kursor diarahkan ke tombol. Nama dan status modul ditampilkan sebagai daftar berpoin. Panel juga bisa dibuka lewat ketukan atau keyboard dan ditutup dengan Escape. Pemeriksaan tujuan tautan, status katalog, respons API Home, dan muat ulang sesi tersedia di halaman privat /backend-checks/. Home menampilkan navigasi, ringkasan, dan daftar modul sesuai akses akun.

Pada antarmuka pengujian HTML sebelumnya, Navbar mengelompokkan Profil dan sesi, Pengaturan akun, Departemen jika tersedia, Bantuan dan tiket, serta Keluar di menu Akun. Untuk rancangan terbaru, gunakan My Profile (/account/) dan Settings (/account/settings/); pengelolaan divisi dan sesi berada di Settings, tanpa tujuan halaman Departemen terpisah. Dashboard Admin dan Pengelolaan akun Admin dikelompokkan di menu Admin sesuai izin sesi. Tautan fitur utama tetap langsung terlihat.

Semua halaman privat memakai layout dan menu portal yang sama. Muat ulang sesi dan izin tersedia pada /backend-checks/. Pemohon dapat memeriksa keputusan terbaru langsung dari /onboarding/status/.
