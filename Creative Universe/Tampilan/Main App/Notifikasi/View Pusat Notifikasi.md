# View Pusat Notifikasi

[[Tampilan Main App]]

## Tujuan

Membantu pengguna memahami pembaruan dan menuju objek terkait.

## Susunan awal yang diusulkan

CMP-006 Navbar Portal dapat memuat CMP-015 Panel Ringkas Notifikasi. CMP-003 Daftar Notifikasi memakai CMP-016 Kartu Notifikasi untuk setiap pemberitahuan.

## Rancangan awal Pusat Notifikasi

Tampilkan panel ringkas pada navbar serta daftar penuh dengan Semua, Belum Dibaca, dan Tandai Semua Dibaca. Badge menunjukkan total belum dibaca. Pengelompokan berdasarkan tujuan tetap memberi akses ke tiap item. Saat tujuan tidak tersedia, tampilkan keterangan singkat dan akses kembali ke Home.

## Catatan review sebelumnya

Rinci penanda belum dibaca, informasi yang aman tampil, dan keadaan tujuan tidak tersedia.

Acuan kebutuhan: Pusat Notifikasi.

## Implementasi terminal lokal

Filter, aksi baca semua, dan navigasi halaman tersedia sebagai menu pilihan tunggal. Untuk membuka notifikasi tertentu, pilih Buka notifikasi lalu masukkan ID. Susunan komponen GUI tetap berupa usulan.

Halaman /notifications/ menampilkan daftar, status baca, dan tindakan dengan label pengguna. Metode HTTP, path, dan respons mentah hanya tampil di Pemeriksaan API Notifikasi pada /backend-checks/. Pesan gagal yang berisi rincian endpoint diganti dengan pesan singkat.
