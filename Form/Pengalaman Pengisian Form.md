# Pengalaman Pengisian Form

[[Form]]

Pengisian dibuat interaktif dengan menampilkan pertanyaan yang relevan dan mempertahankan jawaban saat responden kembali ke langkah sebelumnya.

## Alur yang diusulkan

1. Responden membuka formulir yang masih menerima respons dan memeriksa tujuan pengisian.
2. Responden menjawab per bagian atau satu pertanyaan per langkah. Tampilkan posisi dalam alur tanpa menjanjikan jumlah langkah tetap jika jalurnya bercabang.
3. Saat jawaban berubah, sistem menghitung ulang pertanyaan yang berlaku. Usulan awal adalah jawaban pada cabang yang sekarang tersembunyi tidak ikut dikirim. Tentukan apakah isinya boleh dipulihkan jika responden kembali memilih cabang itu.
4. Jika ada pertanyaan wajib yang relevan dan masih kosong, arahkan responden ke pertanyaan tersebut. Backend memvalidasi kembali jawaban terhadap versi yang diisi.
5. Saat respons tersimpan, tampilkan konfirmasi dan nomor respons jika dibutuhkan. Jika koneksi terputus, pertahankan isian sejauh memungkinkan dan izinkan pengguna memeriksa hasil pengiriman.

## Skenario uji

- Responden kembali dan mengganti jawaban. Pertanyaan lanjutan berubah dan jawaban tersembunyi tidak ikut terkirim.
- Responden menekan Kirim dua kali atau mencoba ulang setelah timeout. Satu pengiriman yang sama hanya membuat satu respons.
- Form ditutup ketika responden sedang mengisi. Usulan awal adalah konfirmasi ketersediaan saat Kirim, lalu tampilkan pesan jelas jika pengisian sudah ditutup.
- Navigasi, pesan validasi, dan pengiriman tetap dapat digunakan lewat keyboard dan di layar kecil.

## Keputusan terbuka

Tentukan apakah responden boleh menyimpan isian untuk diteruskan, mengirim lebih dari satu respons, atau mengoreksi jawaban setelah dikirim. Tetapkan perlakuan untuk sesi yang memakai versi lama saat versi baru diterbitkan.
