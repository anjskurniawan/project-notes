# Respons dan Akses Form

[[Form]]

Pengelola melihat respons dari formulir yang menjadi tanggung jawabnya. Pemisahan akses draft, penerbitan, pengisian, dan pembacaan respons mengikuti Peran dan Hak Akses.

## Akses dan pengelolaan

| Aktor                | Izin usulan awal                                                                                                 |
| -------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Pemilik formulir     | Mengelola draft, akses pengisian, penerbitan dan penutupan.                                                      |
| Editor yang ditunjuk | Mengubah draft sesuai izin. Akses membaca respons ditetapkan tersendiri.                                         |
| Pengelola respons    | Membaca respons formulir tertentu, memfilter berdasarkan waktu atau versi, dan mengekspor jika diizinkan.        |
| Responden            | Membuka dan mengirim jawaban sesuai kebijakan. Akses membuka formulir tidak memberi akses ke jawaban orang lain. |

## Kebutuhan data

| Data | Kolom atau aturan usulan |
| --- | --- |
| Formulir | ID, judul, pemilik, status, versi terbit, dan jadwal buka atau tutup. |
| Versi | ID formulir, nomor versi, snapshot definisi pertanyaan dan logika, waktu terbit, serta penerbit. |
| Pertanyaan dan pilihan | ID stabil, jenis, label, urutan, bagian, wajib isi, pilihan, dan aturan validasi. Tentukan apakah disimpan di snapshot atau tabel terpisah. |
| Akses formulir | Formulir, akun atau kelompok, izin aksi, pemberi akses, dan waktu. |
| Respons dan jawaban | ID respons, versi, responden jika teridentifikasi, waktu kirim, kunci pengiriman ulang, dan nilai menurut ID pertanyaan. |
| Berkas | Jika unggahan dipilih, simpan referensi penyimpanan serta kaitan ke respons dan pertanyaan. Aturan baca mengikuti izin respons. |

## Skenario uji dan keputusan

- Pengguna yang hanya boleh mengisi tidak bisa melihat respons orang lain lewat tautan langsung. Pemeriksaan yang sama berlaku jika ekspor diaktifkan.
- Formulir yang sudah ditutup tetap dapat dibaca oleh pengelola sesuai izin dan kebijakan retensi.
- Pertanyaan yang diubah atau dihapus pada versi baru tetap bisa dibaca dalam konteks versi respons lama.
- Tentukan kebutuhan anonim, apakah identitas boleh diakses pengelola, masa simpan respons, siapa menerima notifikasi respons baru, dan format ekspor.

Daftar ini merupakan rancangan logis. Tabel fisik dimasukkan ke Katalog Skema Database setelah kebijakan akses, versi, serta penyimpanan jawaban ditetapkan.
