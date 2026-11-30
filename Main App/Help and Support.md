# Help and Support

[[Main App]]

Pengguna dapat membaca panduan penggunaan atau membuka tiket untuk pertanyaan dan kendala aplikasi. Permintaan pekerjaan Creative dimulai di Sub App yang sesuai.

## Alur tiket

1. Pengguna membaca panduan atau mengisi formulir tiket dengan fitur terkait, ringkasan, dan detail kendala.
2. Admin, Manajer, dan SPV dapat melihat antrean tiket dalam cakupan penanganan yang sama.
3. Admin atau pimpinan yang berwenang memilih **Proses kendala**. Tindakan menetapkan satu penanggung jawab dan membuka satu percakapan tertaut. Begitu tiket diambil, petugas lain tidak dapat ikut menangani tiket tersebut.
4. Penanggung jawab dan pelapor membahas kendala lewat Messages. Status dan hasil penanganan tetap tercatat pada tiket.
5. Setelah kendala selesai, petugas mencatat hasilnya. Pembaruan yang perlu diketahui pelapor mengikuti Pusat Notifikasi.

## Data dan skenario gagal yang diusulkan

- Simpan ID tiket, ID pelapor, fitur terkait, ringkasan, detail, status, ID penanggung jawab, ID percakapan jika sudah dibuka, serta waktu dibuat dan diselesaikan.
- Jika dua petugas menekan **Proses kendala** untuk tiket yang sama, satu penugasan berhasil dan petugas lain melihat penanggung jawab yang sudah tercatat.
- Jika percakapan gagal dibuka, tampilkan keadaan tiket yang sebenarnya dan sediakan percobaan ulang yang menggunakan tiket yang sama.
- Usulan status awal adalah **Masuk**, **Diproses**, dan **Selesai**. Admin, Manajer, dan SPV memiliki cakupan penanganan yang sama. Aturan pengalihan, penutupan, pembukaan ulang, dan akses arsip masih perlu dirinci. Peran dan Hak Akses

## Hubungan antarfitur

Dashboard Admin dan Operasional · Dashboard Pimpinan Creative · Percakapan Langsung dan Grup Task

## Panduan dan perjalanan tiket

1. Pengguna membuka daftar panduan berdasarkan modul atau topik. Usulkan pencarian judul dan artikel bantuan singkat. Jika belum terjawab, pengguna membuat tiket dari halaman bantuan atau dari fitur terdampak.
2. Form tiket mengisi modul terdampak, ringkasan, deskripsi, dan langkah kejadian. Bukti opsional bila lampiran disediakan. Setelah tersimpan, sistem menampilkan nomor tiket dan status kepada pelapor.
3. Tiket masuk ke antrean yang bisa diakses Admin, Manajer, dan SPV. Aksi **Proses kendala** mengambil satu penanggung jawab secara manual dan membuka satu percakapan tertaut. Jika keduanya disimpan terpisah dan salah satu gagal, tampilkan status nyata dan ulangi tanpa menggandakan tiket atau chat.
4. Petugas meminta informasi tambahan, memberi tindak lanjut, atau meneruskan penanganan teknis ke operator. Gunakan ID tiket yang sama ketika berganti dashboard atau penanggung jawab.
5. Petugas mencatat hasil penanganan. Pusat Notifikasi memberi kabar pada perubahan yang perlu diketahui pelapor.

## Status dan akses yang diusulkan

| Status | Pemicu | Yang dilihat pelapor |
| --- | --- | --- |
| Masuk | Tiket berhasil dibuat. | Nomor tiket dan status awal. |
| Diproses | Petugas mengambil penugasan. | Progres dan tautan percakapan jika tersedia. |
| Menunggu Informasi | Usulan ketika petugas perlu data tambahan. | Permintaan informasi dan cara menjawab. |
| Selesai | Petugas yang berwenang mencatat hasil akhir. | Ringkasan hasil dan riwayat yang boleh diakses. |

Pelapor melihat tiket sendiri. Admin, Manajer, dan SPV memiliki cakupan antrean yang sama. Selama tiket ditangani, hanya satu penanggung jawab yang dapat menjalankan tindakan penanganan. Catatan internal petugas dan pesan untuk pelapor dibedakan jika dibutuhkan. Tentukan kapan tiket bisa dibuka ulang, ditutup otomatis, atau dialihkan.

## Data dan skenario tambahan

Gunakan support_tickets dan support_ticket_events untuk status saat ini serta urutan tindak lanjut. Tautkan percakapan yang sama ke tiket. Uji dua petugas mengambil tiket, pelapor membuka tiket orang lain, lampiran gagal, tiket dialihkan ketika chat aktif, dan notifikasi yang gagal setelah status tersimpan.

## Hasil review Main App

Dasar keputusan berlaku sesuai jawaban pengguna. Bagian berlabel usulan dan detail yang masih menunggu desain belum ditetapkan sebagai aturan final.

- **SUP-01** — **Usulan.** mulai dari panduan login, onboarding, pengaturan profil, notifikasi, dan cara membuat tiket. Pemilik modul menulis isi dan Admin atau pimpinan yang ditunjuk meninjau sebelum tayang. Tetapkan tanggal pembaruan dan kontak pemilik panduan.
- **SUP-02** — **Usulan.** wajibkan modul terdampak, ringkasan, dan deskripsi. Langkah reproduksi serta bukti opsional bila tersedia. Dari halaman fitur, isi otomatis nama modul dan referensi objek yang aman. Petugas dapat menetapkan urgensi setelah melihat dampaknya.
- **SUP-03** — Dasar keputusan: Admin, Manajer, dan SPV memakai antrean dengan cakupan sama. Penugasan awal manual lewat Proses kendala. Petugas pertama yang berhasil mengambil menjadi penanggung jawab.
- **SUP-04** — Dasar keputusan: satu petugas aktif. Usulan: petugas aktif menutup atau meminta pengalihan, dan Admin dapat mengalihkan bila petugas tidak tersedia. Simpan alasan dan histori. Pembukaan ulang mengikuti tiket yang sama dengan aturan siapa yang mengambil kembali.
- **SUP-05** — **Usulan.** Masuk, Diproses, Menunggu Informasi, dan Selesai. Tetapkan target respons setelah beban dan jam kerja jelas. Kirim pengingat sebelum penutupan otomatis dipertimbangkan. Pada awalnya, petugas menutup secara manual.
- **SUP-06** — **Usulan.** pelapor melihat status, percakapan, dan hasil penanganan. Catatan internal serta audit sensitif hanya untuk petugas berwenang. Pertahankan tiket, bukti, dan chat selama masa retensi yang sama atau lebih lama jika diperlukan audit. Kandidat awal satu tahun setelah penutupan.
- **SUP-07** — **Usulan.** beri kabar saat tiket diambil, petugas meminta informasi, tiket dialihkan bila berpengaruh ke pelapor, atau tiket selesai. Rating bantuan opsional. Saat maintenance, tampilkan jalur bantuan jika API tiket tidak tersedia.
