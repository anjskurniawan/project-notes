# Standar Kerja Coding

Gunakan pedoman ini saat menerjemahkan spesifikasi Creative Universe menjadi perubahan kode. [Standar implementasi](../Creative%20Universe/Teknis%20dan%20Pengujian/Spesifikasi%20Teknis%20dan%20Deployment.md) adalah rujukan utama untuk contoh penamaan dan konvensi lintas modul.

## Sebelum mengubah kode

1. Tetapkan tujuan dan modul yang diminta. Baca keputusan, aturan akses, skenario gagal, dan tabel yang terkait. Periksa catatan yang statusnya masih usulan sebelum memilih cara implementasi.
2. Baca instruksi repo. Telusuri entry point, pemilik domain, kontrak API, model dan migrasi yang sudah digunakan. Gunakan kembali pola dan logika yang berlaku. Gunakan proyek lama sebagai rujukan baca saja kecuali pengguna meminta perubahan di proyek itu.
3. Identifikasi dampak ke UI, API, izin, data lama, notifikasi, dan skenario uji. Jika keputusan produk yang belum disepakati mengubah akses atau data secara berarti, catat pilihan yang masih terbuka.

## Saat mengerjakan

- Pakai satu istilah dan kode stabil untuk konsep yang sama. Pertahankan istilah proyek pada UI, lalu ikuti pemetaan teknis yang sudah terdokumentasi.
- Tempatkan alur dan aturan bisnis di modul pemiliknya. Backend menjadi rujukan validasi, izin, dan perubahan status. Frontend menampilkan keadaan yang dilaporkan backend.
- Jaga konsistensi data saat tindakan dijalankan ulang, berjalan bersamaan, atau berhenti di tengah. Untuk perubahan yang harus berhasil bersama, gunakan transaksi atau mekanisme yang sesuai.
- Gunakan migrasi yang dapat diterapkan pada data yang sudah ada. Jangan menjalankan reset, migrasi produksi, atau deployment kecuali tindakan itu termasuk permintaan pengguna.

## Sebelum selesai

- Verifikasi alur melalui entry point normal, termasuk jalur gagal yang berhubungan dengan perubahan. Jalankan pemeriksaan repo yang relevan.
- Sinkronkan catatan fitur, kontrak, skema, pengujian, dan indeks yang terdampak. Pertahankan pemisahan antara rencana dan perilaku yang sudah benar-benar diimplementasikan.
- Catat hasil, keputusan yang dibuat, dan pemeriksaan yang masih belum dilakukan. Untuk pekerjaan yang diteruskan ke agen lain, isi [Handoff Agen](Handoff%20Agen.md).
