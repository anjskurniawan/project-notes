# Pembuatan dan Penerbitan Form

[[Form]]

Hanya Admin, Manajer, dan SPV dapat membuat formulir. Pembuat formulir menyusun pertanyaan, aturan pengisian, dan tampilan tanpa menulis kode. Preview membantu memastikan formulir bekerja untuk jalur responden yang berbeda.

## Alur yang diusulkan

1. Buat draft dengan judul, tujuan singkat, dan pesan konfirmasi. Tambah bagian bila formulir perlu dibagi.
2. Tambah, duplikasi, hapus, atau urutkan pertanyaan. Untuk rilis awal, gunakan teks pendek, paragraf, pilihan tunggal, pilihan ganda, dropdown, dan tanggal. Tambahkan aturan wajib isi, deskripsi, dan batas yang sesuai per tipe. Nama dan email dapat ditambahkan sebagai pertanyaan wajib atau opsional, atau dibiarkan tidak muncul, sesuai kebutuhan Form.
3. Atur logika sederhana berdasarkan jawaban sebelumnya. Contohnya, jika memilih **Hadir**, tampilkan pilihan sesi. Jika memilih **Tidak hadir**, lanjutkan tanpa menanyakan sesi.
4. Preview sebagai responden, uji setiap jalur, dan perbaiki aturan yang mengacu ke pertanyaan atau pilihan yang telah dihapus. Preview tidak masuk daftar respons.
5. Pilih mode **Wajib login** atau **Tanpa login** untuk formulir, lalu publikasikan versi dan bagikan tautan pengisian. Mode Wajib login membatasi pengiriman menjadi satu respons per akun per formulir. Perubahan isi setelah terbit disimpan sebagai draft versi berikutnya. Respons lama tetap merujuk pada versi yang dilihat responden.

## Aturan dan skenario gagal

- Pertanyaan wajib yang disembunyikan oleh logika tidak menghalangi pengiriman. Cegah aturan yang melingkar atau merujuk ke pertanyaan yang belum bisa dijawab.
- Gunakan pengenal pertanyaan dan pilihan yang stabil agar penggantian urutan atau label tidak memutus aturan maupun histori.
- Jika dua editor mengubah draft yang sama, tampilkan konflik dan beri kesempatan memeriksa perubahan sebelum menimpa.
- Rancangan awal memberi pemilik Form hak menerbitkan atau menutup Form. Editor yang ditunjuk dapat mengubah draft. Saat menyiapkan Form, pemilik dapat mengaktifkan edit respons. Usulan awal memakai pengaturan edit dalam keadaan nonaktif saat Form baru dibuat.
