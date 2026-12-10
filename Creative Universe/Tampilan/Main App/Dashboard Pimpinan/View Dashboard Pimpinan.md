# View Dashboard Pimpinan

[[Tampilan Main App]]

## Tujuan

Management Dashboard (/management/) menyajikan hal yang perlu ditangani Manajer dan SPV Design sesuai cakupan. Nama view frontend adalah Management Dashboard; nama catatan Dashboard Pimpinan dipertahankan sebagai rujukan domain.

## Susunan awal yang diusulkan

CMP-034 Panel Antrean Keputusan mengumpulkan jalur tindakan yang relevan. Creative Approvals berada di dalam Management Dashboard sebagai section yang memakai kembali view persetujuan pada Admin Dashboard. Antrean, detail, dan keputusan mengikuti izin pemeriksa; tidak ada route persetujuan independen. CMP-035 Panel Rekam Kerja Creative merangkum aktivitas. CMP-033 Daftar dan Detail Tiket dapat dipakai untuk antrean dukungan bersama.

## Susunan awal Dashboard Pimpinan

Gunakan urutan Antrean Keputusan, Tiket, Anggota Creative, dan Rekam Kerja untuk Manajer serta SPV. Tampilkan item sesuai cakupan peran dan tautkan ke sumbernya. Bedakan nol, data belum tersedia, dan gagal dimuat.

## Catatan review sebelumnya

Tentukan komposisi Manajer dan SPV serta data dan aksi yang mengikuti modul sumber.

Acuan kebutuhan: Dashboard Pimpinan Creative, Peran dan Hak Akses.


## Implementasi terminal lokal

Dashboard Pimpinan Creative sudah menyediakan ringkasan jumlah permohonan dan pintasan ke antrean persetujuan Creative untuk Manajer dan SPV Design. Rancangan panel lainnya mengikuti ketersediaan data modul sumber.

Pintasan di terminal mengikuti navigasi Home: panah atas/bawah lalu Enter, atau pilihan angka bila tidak tersedia.

## Panel terminal yang tersedia

Ringkasan menunjukkan anggota aktif, persetujuan, dan tiket menurut status. Menu membuka Antrean persetujuan Creative, Antrean tiket bantuan, Rekam kerja Creative Agent, Ringkasan aktivitas Sub App, dan pratinjau Assessment bulanan. Sumber yang belum terhubung tampil sebagai Data belum tersedia. Tampilan web mengikuti rancangan CMP-034 dan CMP-035.
