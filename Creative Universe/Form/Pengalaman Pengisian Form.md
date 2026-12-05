# Pengalaman Pengisian Form

[[Form]]

Pengisian dibuat interaktif dengan menampilkan pertanyaan yang relevan dan mempertahankan jawaban saat responden kembali ke langkah sebelumnya.

## Alur yang diusulkan

1. Responden membuka tautan formulir yang masih menerima respons. Pada mode **Tanpa login**, halaman pengisian langsung terbuka. Pada mode **Wajib login**, responden yang belum login masuk ke Creative Universe lalu kembali ke formulir. Responden dengan sesi yang masih aktif langsung membuka formulir.
2. Responden menjawab per bagian atau satu pertanyaan per langkah. Tampilkan posisi dalam alur tanpa menjanjikan jumlah langkah tetap jika jalurnya bercabang.
3. Saat jawaban berubah, sistem menghitung ulang pertanyaan yang berlaku. Usulan awal adalah jawaban pada cabang yang sekarang tersembunyi tidak ikut dikirim. Tentukan apakah isinya boleh dipulihkan jika responden kembali memilih cabang itu.
4. Jika ada pertanyaan wajib yang relevan dan masih kosong, arahkan responden ke pertanyaan tersebut. Backend memvalidasi kembali jawaban terhadap versi yang diisi.
5. Saat respons tersimpan, tampilkan konfirmasi dan nomor respons jika dibutuhkan. Jika koneksi terputus, pertahankan isian sejauh memungkinkan dan izinkan pengguna memeriksa hasil pengiriman.

## Skenario uji

- Responden kembali dan mengganti jawaban. Pertanyaan lanjutan berubah dan jawaban tersembunyi tidak ikut terkirim.
- Pada mode Wajib login, setiap akun hanya dapat mengirim satu respons per formulir. Jika sudah mengirim, tampilkan konfirmasi bahwa responsnya sudah tercatat.
- Responden menekan Kirim dua kali atau mencoba ulang setelah timeout. Satu pengiriman yang sama hanya membuat satu respons.
- Form ditutup ketika responden sedang mengisi. Usulan awal adalah konfirmasi ketersediaan saat Kirim, lalu tampilkan pesan jelas jika pengisian sudah ditutup.
- Navigasi, pesan validasi, dan pengiriman tetap dapat digunakan lewat keyboard dan di layar kecil.

## Keputusan terbuka

### Edit setelah kirim

Jika opsi edit diaktifkan, responden dapat memperbarui respons yang sudah tersimpan. Form Wajib login hanya menerima edit dari akun pemilik respons. Untuk Form Tanpa login, rancangan awal menampilkan tautan edit pribadi pada konfirmasi pengiriman. Edit memakai versi pertanyaan yang dipakai saat respons dikirim. Simpan perubahan pada respons yang sama agar hitungan satu respons per akun tetap berlaku.

### Rancangan awal pengisian

Hak edit berlaku selama Form masih menerima respons dan opsi edit aktif. Untuk pengiriman pertama dari tab yang masih memakai versi lama, tampilkan pemberitahuan dan arahkan responden ke versi terbit terbaru. Penyimpanan draft lintas perangkat belum masuk lingkup awal.
