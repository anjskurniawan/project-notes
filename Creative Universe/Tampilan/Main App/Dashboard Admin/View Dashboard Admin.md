# View Dashboard Admin

[[Tampilan Main App]]

## Tujuan

Admin Dashboard (/admin/) menyediakan pemantauan dan pengelolaan operasional untuk Admin. Pengelolaan akun tetap memiliki route /admin/accounts/.

## Susunan awal yang diusulkan

CMP-022 Navigasi Dashboard Admin menghubungkan CMP-023 Ringkasan Sistem dan Akun, CMP-024 Direktori dan Editor Akun, CMP-025 Daftar Aktivitas Admin, CMP-026 Panel Maintenance, dan CMP-033 Daftar dan Detail Tiket.

## Susunan awal Dashboard Admin

Tampilkan Ringkasan, Pengelolaan Akun, Creative Approvals, Tiket, Aktivitas, dan Operasional. Creative Approvals merupakan section internal dashboard, menggunakan view yang sama dengan Management Dashboard dan menerapkan izin Admin. Tidak ada route persetujuan independen. Ringkasan memuat status serta waktu pemeriksaan terakhir. Aksi perubahan sistem memperlihatkan target dan dampak, lalu meminta konfirmasi sebelum dijalankan.

## Catatan review sebelumnya

Tentukan susunan layar dan aksi per izin. Item maintenance, retensi, dan rincian audit mengikuti hasil review fondasi.

Acuan kebutuhan: Dashboard Admin dan Operasional, Peran dan Hak Akses.


## Implementasi terminal lokal

Menu Dashboard Admin menyediakan ringkasan persetujuan Creative, daftar dan detail akun, serta akses riwayat tindakan per akun. Susunan layar GUI mengikuti rancangan komponen di atas.


Home terminal kini menyediakan ringkasan akun dan persetujuan, menu Status operasional, Log aktivitas lintas akun dengan filter, serta akses pengelolaan dan riwayat per akun.

Navigasi terminal memakai pilihan tunggal dengan tanda `[x]`, panah atas/bawah, dan Enter. Jika tidak tersedia, terminal menampilkan pilihan angka. Rancangan GUI tetap terpisah.

Submenu **Status operasional** menampilkan snapshot akses dan sistem, hasil health check per layanan, waktu dan sumber hasil, penanda hasil lama, serta pilihan **Jalankan pemeriksaan sekarang** dan **Lihat riwayat pemeriksaan**. Riwayat menampilkan hingga 10 eksekusi dan dapat dibuka per hasil. Bagian ini adalah padanan terminal dari CMP-023 dan CMP-026, bukan implementasi GUI.

Submenu **Maintenance dan tindakan sistem** adalah jalur terpisah untuk eksekusi CMP-026 di terminal lokal. Pilih tindakan, baca target dan dampak, lalu konfirmasi. Detail riwayat dapat dibuka dari 20 hasil terakhir atau referensi UUID. Panel dapat dibuka kembali setelah Admin lokal login dari loopback ketika portal dalam maintenance yang diaktifkan dari dashboard.

Dashboard Admin menampilkan antrean, detail, dan tindakan Persetujuan Creative jika sesi memiliki izin. Pada rancangan terbaru, Manajer dan SPV yang tidak memiliki akses Admin Dashboard membuka section Creative Approvals di Management Dashboard (/management/).

Dashboard Admin memiliki empat bagian. Ringkasan menampilkan jumlah tiket terbuka, persetujuan tertunda, akun aktif dan ditangguhkan, anggota Creative aktif, serta status layanan. Persetujuan Creative menampilkan antrean untuk pemeriksa berwenang. Aktivitas menampilkan riwayat, sementara Operasional memuat kesehatan layanan, insiden broadcast, dan maintenance.
