# View Pengaturan Akun

[[Tampilan Main App]]

## Tujuan

Memisahkan informasi identitas pengguna dari pengelolaan akun miliknya. Kedua view berada dalam Main App, menggunakan Navbar Portal, dan tidak menjadi Sub App tersendiri.

## Rute dan tanggung jawab (disetujui 10 Desember 2026)

| View | Route | Tanggung jawab |
| --- | --- | --- |
| My Profile | /account/ | Menampilkan identitas dan informasi akun sendiri dalam mode baca. |
| Settings | /account/settings/ | Mengelola atribut profil, foto, divisi, keamanan, sesi perangkat, riwayat login, serta preferensi tema dan bahasa sesuai izin. |

Divisi ditampilkan sebagai informasi pada My Profile. Perubahan divisi mandiri yang diizinkan dilakukan di Settings. Tidak ada route departemen tersendiri. My Profile bukan profil profesional Creative Space. Pengguna dapat menuju Settings untuk perubahan data yang diizinkan.

Keputusan ini menetapkan routing dan pembagian tanggung jawab, bukan persetujuan detail tata letak atau implementasi frontend.

## Susunan awal yang diusulkan

CMP-006 Navbar Portal menghubungkan kedua halaman dengan portal. My Profile menampilkan nama, foto, username, email, WhatsApp, divisi, role, serta status akun dan onboarding sesuai aturan akses. Settings memakai CMP-017 Navigasi Pengaturan untuk membagi CMP-018 Editor Profil (termasuk pengelolaan divisi), CMP-019 Editor Foto Profil, serta CMP-020 Kontrol Preferensi Antarmuka. Keamanan, sesi perangkat, dan riwayat login juga berada di Settings. CMP-021 Akses Bantuan Akun menjadi kandidat jalur dukungan. Susunan visual dan komponen baru tetap bahan review.

## Bahan review

Tentukan komponen keamanan dan sesi perangkat saat membahas hak edit serta konfirmasi tindakan.

Acuan kebutuhan: Pengaturan Akun, Pengelolaan Akun.

## Pengaturan akun tambahan

Pengaturan akun menyediakan foto profil privat JPEG/PNG/WebP maksimal 5 MB, tema light/dark/auto dan bahasa id yang tersimpan per akun, serta perubahan kata sandi lokal dengan pemeriksaan kata sandi saat ini. Sesi lain dan token dicabut setelah perubahan password lokal. Akun dengan identitas Doran tidak dapat mengubah password melalui Creative Universe. Nilai bawaan id dan auto serta batas foto merupakan pilihan awal untuk review. Terminal menerima path foto dan tidak menyediakan crop. Daftar perangkat aktif, pencabutan per perangkat, dan riwayat login belum tersedia.

Tombol **Keluar dari Semua Perangkat** tetap tersedia di bagian Sesi perangkat pada /account/settings/. Setelah dikonfirmasi dan berhasil, pengguna kembali ke Login. Navbar menyediakan **Keluar** untuk sesi saat ini. Daftar **Perangkat Aktif** di Pengaturan Akun menyediakan aksi untuk mengakhiri satu sesi perangkat lain tanpa mengakhiri sesi saat ini.
