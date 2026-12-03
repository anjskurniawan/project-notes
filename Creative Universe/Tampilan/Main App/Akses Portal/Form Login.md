# Form Login

ID **CMP-001** · **Prototipe UI**

- **Pemakaian** — Login.
- **Kebutuhan dan interaksi** — Memulai sesi berdasarkan sumber akun. Beri feedback ketika upaya masuk diproses, gagal, atau perlu diulang. Pengalihan setelah berhasil mengikuti status onboarding.
- **Acuan kebutuhan** — Autentikasi dan Sesi.

## Riwayat prototipe frontend

Rute `/` menampilkan form dua langkah. Pengguna mengisi nama pengguna, memilih Berikutnya, lalu mengisi kata sandi. Jenis akun akan ditentukan otomatis saat integrasi autentikasi. Pilihan sumber akun tidak ditampilkan. Prototipe mendukung validasi isian wajib, kontrol tampilkan kata sandi, dan simulasi kirim yang mengosongkan isian. Form berjalan lokal di browser tanpa permintaan API, penyimpanan kredensial, atau penerbitan sesi.

Styling login memakai utility class Tailwind di page.tsx dan LoginForm.tsx. Uji browser memverifikasi kartu, ukuran input dan label mengambang pada desktop serta alur dua langkah pada lebar 320 px.

Halaman memakai aset SVG latar gelap yang diberikan pengguna, dipusatkan dan diskalakan untuk mengisi layar. Font utama form adalah Segoe UI dengan fallback sistem. Ukuran judul form 24 px dengan bobot 600.

Kolom nama pengguna dan kata sandi memakai label mengambang. Saat kosong, label berada di dalam kolom. Saat input mendapat fokus, label bergerak ke garis atas dalam 150 ms dan garis biru di bawah melebar dari tengah ke kedua sisi dalam 200 ms. Jika pengguna mengaktifkan preferensi pengurangan gerak, kedua perubahan tampil langsung. Label tetap di atas selama ada isian. Tinggi kolom 40 px.

Pada viewport 831 × 767 px, kartu awal berukuran 440 × 428 px dengan padding 40 px, warna #292929, dan radius 12 px. Tombol Berikutnya setinggi 38 px dengan warna dasar #115EA3.

Teks langkah awal mencakup Gunakan akun Anda dan Lupa nama pengguna Anda. Footer memuat petunjuk penjelajahan privat untuk perangkat bersama.

## Implementasi login HTML polos

Rute /login/ menampilkan logo SVG Creative Universe di atas judul Masuk, dengan teks alternatif Creative Universe. Logo, judul, dan petunjuk masuk rata tengah. Langkah pertama menampilkan judul Masuk, petunjuk Gunakan akun PastiSukses Anda, kolom Username, dan tombol Berikutnya. Langkah kedua menampilkan username terpilih, kolom kata sandi, tombol Masuk, dan tombol Back untuk kembali ke langkah username.

Form web tidak menyediakan pilihan cara login. Laravel menentukan sumber saat kata sandi dikirim. Username Admin lokal memakai jalur lokal dan pengguna perusahaan memakai Doran. Layar menampilkan pesan yang dapat ditindaklanjuti ketika login gagal. Sediakan aksi Laporkan Kendala Login yang membuka formulir tiket khusus login sebelum pengguna masuk portal. Form meminta alamat email dan nomor WhatsApp pelapor. Jika kredensial valid tetapi akun ditangguhkan, tampilkan bahwa akun sedang ditangguhkan beserta alasannya. Jika penangguhan terjadwal, tampilkan juga tanggal berakhir dan jam 08.00 WIB. Setelah sesi berhasil, pengguna masuk ke Home, onboarding, atau status persetujuan sesuai keadaan akun dan tujuan awal. Jika empat perangkat sudah aktif, tampilkan pilihan sesi milik pengguna setelah kredensial valid. Setiap baris menampilkan nama perangkat dan waktu terakhir aktif. Pengguna memilih satu sesi untuk diakhiri atau membatalkan login di perangkat baru.

Footer berisi bantuan dan umpan balik, ketentuan penggunaan, privasi dan cookie, serta petunjuk penjelajahan privat. Empat tautan teks di footer membuka panel informasi singkat pada halaman.

Login memakai utility Tailwind untuk memusatkan kolom dan mengatur jarak form. Kedua baris footer rata tengah. Tautan mengikuti tampilan bawaan browser dan dapat membungkus pada layar sempit.
