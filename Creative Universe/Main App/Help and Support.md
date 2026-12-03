# Help and Support

[[Main App]]

Help and Support menampung pertanyaan dan kendala aplikasi. Pengguna dapat mencari panduan berdasarkan fitur atau topik sebelum membuat laporan. Permintaan pekerjaan Creative tetap dimulai dari fitur pemilik alurnya.

## Jalur laporan

| Jalur | Isian dan hasil pengajuan | Antrean dan cara menghubungi pelapor |
| --- | --- | --- |
| Tiket bantuan dari dalam portal | Pengguna yang sudah menyelesaikan onboarding memilih fitur terdampak, mengisi ringkasan dan deskripsi, serta boleh menambahkan langkah kejadian dan satu bukti privat maksimal 20 MiB. Jika dimulai dari halaman fitur, isi konteks yang boleh dibaca pelapor. Setelah tersimpan, tampilkan nomor tiket dan buka detail di **Tiket Saya**. | Admin, Manajer, dan SPV Design melihat antrean bersama. Petugas yang mengambil tiket berkomunikasi dengan pelapor lewat satu percakapan privat di Messages. |
| Tiket kendala login | Aksi **Laporkan Kendala Login** membuka formulir tanpa sesi portal. Isi ringkasan atau uraian kendala, alamat email, dan nomor WhatsApp. Setelah tersimpan, tampilkan nomor referensi dan konfirmasi bahwa petugas akan menghubungi pelapor. | Tiket baru masuk ke antrean Admin. Admin dapat menangani sendiri atau mengalihkan ke Manajer atau SPV Design. Penanggung jawab menghubungi pelapor secara manual lewat email atau WhatsApp. |

Form kendala login tidak meminta kata sandi atau lampiran. Detail tiket, kontak yang diisi, dan catatan tindak lanjut hanya tersedia bagi Admin dan pimpinan yang sedang ditugaskan. Tiket tetap berada di histori petugas, termasuk setelah pelapor berhasil login. Portal tidak menautkannya ke **Tiket Saya** berdasarkan kontak yang belum terverifikasi. Email dapat dipakai untuk langkah pemulihan tertulis dan WhatsApp untuk klarifikasi cepat. Catat kanal, waktu, petugas, dan ringkasan pada tiket.

Form yang gagal dikirim mempertahankan isian yang aman. Pengiriman ulang dari upaya yang sama memakai nomor tiket yang sama. Untuk formulir sebelum login, batasi pengiriman berulang. Jika layanan tiket sendiri sedang tidak tersedia, layar Login tetap menampilkan jalur bantuan yang dapat diakses.

## Status dan tindakan

| Status | Kapan berlaku | Tindakan berikutnya |
| --- | --- | --- |
| **Masuk** | Tiket sudah tersimpan dan belum diambil atau ditugaskan. | Petugas yang berhak memilih **Proses kendala**. Untuk tiket login, Admin dapat langsung menunjuk Manajer atau SPV. |
| **Diproses** | Tiket mempunyai satu penanggung jawab aktif. | Petugas dapat mencatat tindak lanjut, meminta informasi, meminta pengalihan, atau menyelesaikan tiket dengan ringkasan hasil. |
| **Menunggu Informasi** | Penanggung jawab meminta data tambahan. | Balasan pelapor ditandai pada antrean. Petugas melanjutkan penanganan. Untuk tiket login, petugas mencatat balasan dari email atau WhatsApp secara manual. |
| **Selesai** | Penanggung jawab mencatat hasil penanganan. | Tiket masuk arsip. Percakapan tiket biasa menjadi baca-saja bagi peserta yang masih berhak. Admin dapat membuka kembali tiket yang sama jika kendala yang sama belum tuntas. |

Pada tiket biasa, pengambilan tiket, pembukaan chat privat, dan pencatatan histori terjadi dalam satu transaksi. Saat dua petugas mengambil bersamaan, hanya satu yang berhasil. Jika pembukaan chat gagal, tiket tetap **Masuk** dan petugas dapat mencoba lagi. Tiket login tidak membuat chat portal.

Penanggung jawab aktif dapat meminta pengalihan. Admin menentukan penerima dari petugas yang masih berwenang. Pengalihan menyimpan alasan dan ringkasan serta mempertahankan nomor tiket dan histori. Pada tiket biasa, akses chat petugas lama berakhir dan penerima masuk ke chat yang sama. Pada tiket login, penerima mendapat akses ke kontak dan histori tindak lanjut. Bila penanggung jawab kehilangan izin ketika tiket masih aktif, Admin dapat mengalihkan tiket lewat antrean. Pengulangan tindakan yang sama tidak membuat perubahan atau peristiwa ganda.

Tutup tiket secara manual setelah petugas menuliskan hasilnya. Jika kendala yang sama muncul lagi, Admin membuka tiket lama dan menetapkan penanggung jawab aktif. Alasan pembukaan ulang masuk histori internal. Tiket biasa memakai chat yang sama. Untuk kendala yang berbeda, buat laporan baru.

## Tampilan dan pemberitahuan

- **Pelapor yang sudah login** melihat nomor, status, nama penanggung jawab ketika ada, ringkasan hasil, dan percakapan jika berhak. Tampilan membedakan sedang menunggu balasan pelapor dan pelapor sudah membalas.
- **Petugas** melihat antrean sesuai izin, penugasan sendiri, filter status, pencarian nomor atau ringkasan, dan histori tindakan yang boleh dibaca. Catatan internal dan alasan pengalihan hanya muncul bagi petugas yang berwenang. Kontak tiket login hanya tampil pada detail yang berhak dibuka.
- **Notifikasi portal** memberi tahu pelapor tiket biasa saat mulai diproses, informasi diminta, penanganan dilanjutkan, atau tiket selesai. Petugas yang ditunjuk mendapat pemberitahuan penugasan atau pengalihan. Judul notifikasi cukup menyebut jenis pembaruan. Isi tiket dan kontak hanya dibaca dari detail setelah izin diperiksa ulang. Kegagalan mengirim sinyal notifikasi tidak mengubah keputusan tiket yang sudah tersimpan.
- **Tiket login** menampilkan konfirmasi pengajuan di layar Login. Tindak lanjut ke pelapor dilakukan manual lewat kontak yang diisi. Pemberitahuan penugasan untuk petugas tetap di portal.

Untuk rancangan awal, ukuran antrean, waktu laporan, penanggung jawab, dan umur tiket dipakai untuk memantau pekerjaan. Tiket tidak ditutup otomatis dan belum memakai SLA atau rating. Arsipkan tiket dengan histori, bukti, dan chat terkait. Patokan retensi awal adalah 12 bulan sejak penyelesaian terakhir. Pembersihan diproses sebagai satu paket dan mengikuti pengecualian retensi portal jika arsip masih perlu dipertahankan. Tiket aktif dan berkas yang masih dipakai di tempat lain tidak ikut dibersihkan.

## Acuan terkait

[[Dashboard Admin dan Operasional]] · [[Dashboard Pimpinan Creative]] · [[Percakapan Langsung dan Grup Task]] · [[Pusat Notifikasi]] · [[Tabel Dukungan dan Operasional]] · [[Skenario Uji Akun dan Akses]]

Catatan di bawah ini mendokumentasikan perilaku yang pernah dijalankan. Gunakan bagian di atas untuk aturan blueprint.

## Implementasi API dan terminal · 30 November 2026

Home menyediakan **Help and Support** bagi sesi aktif yang sudah menyelesaikan onboarding sesuai aturan portal. Menu terminal menyediakan panduan singkat, **Laporkan kendala**, serta **Tiket saya**. Pelapor memasukkan kode fitur, ringkasan, deskripsi, dan langkah kejadian opsional. Daftar tiket mendukung filter status dan paginasi. Detail menampilkan status, penanggung jawab, serta histori publik tiket. Bukti dapat dikirim sebagai lampiran privat di Messages setelah tiket diambil.

Dashboard Admin dan Dashboard Pimpinan menampilkan jumlah tiket Masuk dan membuka antrean yang sama. Admin, Manajer, dan SPV dapat melihat tiket dalam antrean. **Proses kendala** dijalankan oleh petugas selain pelapor. Aksi mengunci penugasan, membuat percakapan privat, dan mencatat peristiwa dalam satu transaksi. Bila gagal, tiket tetap Masuk. Petugas yang sama bisa mengulang tanpa membuat chat kedua. Petugas lain menerima konflik dan dapat memuat ulang detail untuk melihat penanggung jawab.

Penanggung jawab aktif meminta informasi dengan catatan, melanjutkan penanganan, atau menyelesaikan tiket dengan catatan hasil. Pelapor menjawab melalui chat. Status yang tersedia adalah **Masuk**, **Diproses**, **Menunggu Informasi**, dan **Selesai**. Saat tiket selesai, peserta tetap dapat melihat chat dan lampirannya. Pengiriman baru berhenti. Petugas lain dapat membaca histori tiket sesuai cakupan antrean, sementara chat hanya untuk pelapor dan penanggung jawab yang masih berwenang. Notifikasi kepada pelapor membuka detail tiket saat diambil, diminta informasi, dilanjutkan, atau selesai.

Yang masih terbuka adalah pengalihan penanggung jawab, termasuk ketika petugas kehilangan akses, pembukaan ulang, retensi, rating, pengelolaan isi panduan, lampiran pada formulir pertama, dan frontend web. Kontrak ada di Spesifikasi Teknis dan Deployment serta skenario uji di Skenario Uji Akun dan Akses.

Verifikasi lokal meliputi 57 tes Laravel dan 570 assertion pada SQLite terisolasi. Uji terminal bernomor dengan dua akun Admin lokal memeriksa panduan, laporan, Tiket saya, antrean, klaim, chat, serta penyelesaian. Migrasi lokal sudah diterapkan. Pusher nyata, sesi Doran interaktif, dan hosting belum diuji dalam pekerjaan ini.

## Antrean petugas dan pencarian

Kedua dashboard membuka Tiket saya tangani untuk petugas. Daftar bisa dicari berdasarkan nomor tiket atau teks ringkasan, termasuk dari antrean bersama. Pintasan Menunggu balasan pelapor memakai status Menunggu Informasi. Umur dihitung dari waktu pengajuan dalam jam. Batas waktu respons belum ditetapkan.

## Pengalihan dan pembukaan ulang tiket · 30 November 2026

Petugas aktif dapat meminta pengalihan. Admin menunjuk pengganti atau membuka ulang tiket selesai. Alasan dan ringkasan wajib dan hanya terlihat oleh petugas. Penggantian menutup keanggotaan chat petugas lama. Pembukaan ulang mengaktifkan chat yang sama. UUID aksi mencegah perubahan dan peristiwa ganda.

## Lampiran privat saat melapor

Pelapor dapat menyertakan satu lampiran opsional hingga 20 MiB saat pengajuan. Detail tiket menyediakan unduhan untuk pelapor dan petugas berwenang. Pengiriman ulang UUID yang sama memeriksa nama dan hash file.

## Konteks tiket dan jalur bantuan API · 30 November 2026

Tiket bisa menautkan percakapan atau permohonan Creative. Objek diperiksa saat membuat tiket dan saat dibuka. Detail tiket hanya menyatakan apakah objek masih tersedia. Tiket Menunggu Informasi menampilkan keadaan menunggu pelapor atau sudah dibalas melalui API. Panduan bawaan bisa dicari melalui API dan jalur status umum tetap bisa diakses saat maintenance.
