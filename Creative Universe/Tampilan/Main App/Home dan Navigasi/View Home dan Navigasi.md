# View Home dan Navigasi

[[Tampilan Main App]]

## Tujuan

Membantu pengguna menemukan pekerjaan dan fitur yang tersedia menurut perannya.

## Susunan awal yang diusulkan

CMP-006 Navbar Portal dapat memuat CMP-009 Menu Pintasan Aplikasi, CMP-010 Menu Akun Portal, CMP-011 Panel Ringkas Messages, serta CMP-015 Panel Ringkas Notifikasi. Home dapat memakai CMP-007 Sapaan Home dan CMP-008 Daftar Aplikasi.

## Bahan review

Tentukan panel kerja untuk Home User dan Creative, serta kebutuhan sapaan dan pintasan. Izin Assessment HRD tetap memakai Home User.

Acuan kebutuhan: Home dan Navigasi Portal, Struktur Portal dan Modul.


## Acuan implementasi terminal

Home terminal sudah memakai sapaan, menu berdasarkan akses, jumlah notifikasi belum dibaca, dan jumlah persetujuan Creative yang menunggu untuk pemeriksa. Susunan komponen GUI di atas tetap menjadi bahan desain halaman.

Daftar menu terminal menandai satu pilihan dengan `[x]`. Gunakan panah atas/bawah lalu Enter, atau masukkan nomor yang ditampilkan jika tombol panah tidak tersedia.

## Navigasi frontend HTML polos

Home berada di /. Navbar menautkan ke halaman fitur berdasarkan daftar actions dari API Home. Halaman yang aktif ditandai di tautan menu. Login dan onboarding memiliki halaman terpisah seperti dijelaskan di [[View Akses Portal]].

Pada halaman Home, navigasi membungkus sesuai lebar layar. Ringkasan memakai grid responsif. Katalog modul tampil di panel di bawah tombol Modul portal saat kursor diarahkan ke tombol. Nama dan status modul ditampilkan sebagai daftar berpoin. Panel juga bisa dibuka lewat ketukan atau keyboard dan ditutup dengan Escape. Pemeriksaan tujuan tautan, status katalog, respons API Home, dan muat ulang sesi tersedia di halaman privat /backend-checks/. Home menampilkan navigasi, ringkasan, dan daftar modul sesuai akses akun.

Navbar mengelompokkan Profil dan sesi, Pengaturan akun, Departemen jika tersedia, Bantuan dan tiket, serta Keluar di menu Akun. Dashboard Admin dan Pengelolaan akun Admin dikelompokkan di menu Admin sesuai izin sesi. Tautan fitur utama tetap langsung terlihat.

Semua halaman privat memakai layout dan menu portal yang sama. Muat ulang sesi dan izin tersedia pada /backend-checks/. Pemohon dapat memeriksa keputusan terbaru langsung dari /onboarding/status/.
