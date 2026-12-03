# View Pengaturan Akun

[[Tampilan Main App]]

## Tujuan

Memberi pengguna kontrol atas profil dan pengaturan miliknya.

## Susunan awal yang diusulkan

CMP-006 Navbar Portal menghubungkan halaman dengan portal. CMP-017 Navigasi Pengaturan membagi CMP-018 Editor Profil, CMP-019 Editor Foto Profil, serta CMP-020 Kontrol Preferensi Antarmuka. CMP-021 Akses Bantuan Akun menjadi kandidat jalur dukungan.

## Bahan review

Tentukan komponen keamanan dan sesi perangkat saat membahas hak edit serta konfirmasi tindakan.

Acuan kebutuhan: Pengaturan Akun, Pengelolaan Akun.

## Pengaturan akun tambahan

Pengaturan akun menyediakan foto profil privat JPEG/PNG/WebP maksimal 5 MB, tema light/dark/auto dan bahasa id yang tersimpan per akun, serta perubahan kata sandi lokal dengan pemeriksaan kata sandi saat ini. Sesi lain dan token dicabut setelah perubahan password lokal. Akun dengan identitas Doran tidak dapat mengubah password melalui Creative Universe. Nilai bawaan id dan auto serta batas foto merupakan pilihan awal untuk review. Terminal menerima path foto dan tidak menyediakan crop. Daftar perangkat aktif, pencabutan per perangkat, dan riwayat login belum tersedia.

Tombol **Keluar dari Semua Perangkat** tetap tersedia di bagian Sesi perangkat pada /account/settings/. Setelah dikonfirmasi dan berhasil, pengguna kembali ke Login. Navbar menyediakan **Keluar** untuk sesi saat ini. Daftar **Perangkat Aktif** di Pengaturan Akun menyediakan aksi untuk mengakhiri satu sesi perangkat lain tanpa mengakhiri sesi saat ini.
