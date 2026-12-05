# Respons dan Akses Form

[[Form]]

Pengelola melihat respons dari formulir yang menjadi tanggung jawabnya. Pemisahan akses draft, penerbitan, pengisian, dan pembacaan respons mengikuti Peran dan Hak Akses.

## Akses dan pengelolaan

| Aktor                | Izin usulan awal                                                                                                 |
| -------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Pemilik formulir     | Mengelola draft, akses pengisian, penerbitan dan penutupan.                                                      |
| Editor yang ditunjuk | Mengubah draft sesuai izin. Akses membaca respons ditetapkan tersendiri.                                         |
| Pengelola respons    | Membaca respons formulir tertentu, memfilter berdasarkan waktu atau versi, dan mengekspor jika diizinkan.        |
| Responden            | Membuka tautan formulir terbit dan mengirim jawaban sesuai mode Wajib login atau Tanpa login. Akses pengisian terbatas pada formulir yang dibagikan. |

## Kebutuhan data

| Data | Kolom atau aturan usulan |
| --- | --- |
| Formulir | ID, judul, pemilik, status, versi terbit, mode pengisian, opsi edit respons, dan jadwal buka atau tutup. |
| Versi | ID formulir, nomor versi, snapshot definisi pertanyaan dan logika, waktu terbit, serta penerbit. |
| Pertanyaan dan pilihan | ID stabil, jenis, label, urutan, bagian, wajib isi, pilihan, dan aturan validasi. Tentukan apakah disimpan di snapshot atau tabel terpisah. |
| Akses formulir | Formulir, akun atau kelompok, izin aksi, pemberi akses, dan waktu. |
| Respons dan jawaban | ID respons, versi, referensi akun untuk membatasi satu respons per akun pada mode Wajib login dan jawaban identitas jika ditanyakan, waktu kirim, kunci pengiriman ulang, dan nilai menurut ID pertanyaan. |
| Berkas | Jika unggahan dipilih, simpan referensi penyimpanan serta kaitan ke respons dan pertanyaan. Aturan baca mengikuti izin respons. |

## Skenario uji dan keputusan

- Form dengan mode Tanpa login dapat dibuka dan dikirim tanpa sesi selama masih menerima respons.
- Form dengan mode Wajib login meminta sesi Creative Universe sebelum membuka halaman pengisian dan memeriksa sesi lagi saat jawaban dikirim. Simpan hanya satu respons per pasangan formulir dan akun, termasuk saat pengiriman bersamaan atau versi formulir berganti.
- Pengguna yang hanya boleh mengisi tidak bisa melihat respons orang lain lewat tautan langsung. Pemeriksaan yang sama berlaku jika ekspor diaktifkan.
- Formulir yang sudah ditutup tetap dapat dibaca oleh pengelola sesuai izin dan kebijakan retensi.
- Pertanyaan yang diubah atau dihapus pada versi baru tetap bisa dibaca dalam konteks versi respons lama.
- Uji bahwa nama dan email hanya tampil jika ditambahkan dan hanya menghalangi pengiriman jika ditandai wajib. Uji konfigurasi ini pada kedua mode pengisian.
- Jika opsi edit aktif, perubahan tetap memakai ID respons dan versi pertanyaan semula. Simpan waktu kirim awal dan waktu edit terakhir. Cek kepemilikan akun atau tautan edit pribadi pada setiap permintaan.
- Rancangan awal menggunakan ekspor CSV sesuai izin pengelola serta filter tanggal dan versi. Identitas akun yang dipakai untuk pembatasan tidak tampil otomatis di laporan atau ekspor. Jawaban nama dan email tampil sebagai jawaban jika ditanyakan.
- Masa simpan respons dan notifikasi respons baru masih bisa ditentukan kemudian.

Rancangan kolom, kunci, dan aturan simpan tersedia di [[Tabel Form]].
