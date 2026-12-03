# View Akses Portal

[[Tampilan Main App]]

## Tujuan

Membawa pengguna dari login ke tahap yang sesuai dengan status akunnya.

## Susunan awal yang diusulkan

CMP-001 Form Login membuka sesi. CMP-030 Form Onboarding mengumpulkan data yang dibutuhkan. CMP-031 Panel Status Persetujuan memberi konteks saat permohonan Creative menunggu. Jika disetujui saat panel terbuka, portal langsung mengalihkan pengguna ke Home sesuai role baru tanpa refresh manual. Jika ditolak saat panel terbuka, panel langsung menampilkan pesan penolakan dan tombol **Home** menuju Login.

## Bahan review

Tentukan informasi pada tiap tahap, pesan kesalahan, dan cara pengguna memahami langkah berikutnya.

Acuan kebutuhan: Onboarding dan Persetujuan Creative, Autentikasi dan Sesi.

## Riwayat pratinjau login pada rute akar

Pada prototipe awal, rute `/` membuka CMP-001 langsung. Identitas Creative Universe dan form berada dalam satu kartu di tengah pada desktop dan ponsel. Nama pengguna dan kata sandi diisi secara berurutan. Tahap onboarding, status persetujuan, integrasi backend, dan pengalihan setelah masuk berada di luar prototipe ini.

Footer login menempatkan bantuan, ketentuan penggunaan, dan privasi di baris pertama. Baris kedua memuat petunjuk penjelajahan privat dan tombol Pelajari selengkapnya. Keempat tombol membuka panel informasi pratinjau. Uji browser mencakup lebar 831, 478, dan 320 px serta pembukaan dan penutupan panel dengan keyboard.

## Alur frontend HTML polos

CMP-001 berada di /login/, CMP-030 di /onboarding/, dan CMP-031 di /onboarding/status/. Rute privat yang dibuka sebelum login menyimpan tujuan internal selama login dan onboarding. Pada implementasi awal ini, akun yang selesai melewati tahap persetujuan kembali ke halaman tujuan jika diizinkan oleh akses terkini. Keputusan terbaru untuk persetujuan yang diterima saat panel tunggu terbuka adalah langsung membuka Home.

Halaman login memakai CMP-001 dua langkah yang dimulai dari username. Backend menentukan sumber akun saat pengiriman kata sandi. Empat tautan teks di footer membuka panel informasi singkat dan halaman menampilkan pesan yang dapat ditindaklanjuti ketika pengguna gagal masuk.
