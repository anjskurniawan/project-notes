# Brief dan Referensi Design

[[Pengajuan Request Design]]

## Yang ada di apps

| Bagian | Isi tahap pengisian |
| --- | --- |
| Judul request | Wajib dan maksimal 255 karakter. |
| Detail brief | Wajib, menggunakan editor dokumen. Panduan umum meminta tujuan, audiens, dan hasil yang diharapkan. |
| Referensi | Tautan HTTP atau HTTPS dan pilihan file lokal. Batas ukuran preview adalah 10 MB per file. |
| Prioritas | Diambil dari kategori. Contoh konfigurasi adalah Feed Instagram Q3 dan Modeling & Rendering 3D Produk Q2. |
| Tanggal yang diminta | Opsional. Pada preview, Q3 memiliki batas awal tiga hari kalender dan Q2 mulai hari ini. Jika kosong, UI menampilkan penjadwalan otomatis sebagai rencana. |

## Spesifikasi Brief Design

| Bagian | Kebutuhan |
| --- | --- |
| Judul | Wajib diisi dan jelas menjelaskan pekerjaan yang diminta. |
| Prioritas dan deadline | Prioritas mengikuti kuadran kategori dalam Matriks Kuadran Design. Jadwal dapat dihitung otomatis atau disesuaikan menurut tanggal yang diminta Pengorder Kerja. Simpan tanggal permintaan terpisah dari target pekerjaan agar perubahan jadwal dapat ditelusuri. |
| Isi brief | Gunakan editor dokumen dengan pengalaman pengisian yang familier seperti Google Docs. Pengorder Kerja dapat menyusun dan memformat arahan sesuai kebutuhan. |
| Referensi | Sediakan bagian khusus untuk menambahkan file dan tautan. Referensi tetap dapat dicantumkan di isi brief bila membantu menjelaskan arahan. |
| Review brief | Tampilkan kembali isi yang sudah ditulis, beserta judul, prioritas, deadline, dan referensi yang terkait. |

Jika tanggal yang diminta tidak memenuhi aturan kategori atau kuadran, tampilkan alasannya dan pertahankan isi brief. Rumus jadwal otomatis, siapa yang boleh menyesuaikan tanggal, dan batas lampiran produksi masih perlu ditetapkan.

## Detail yang perlu ditetapkan

- Tentukan field wajib per kategori. Contoh panduan Feed adalah format, dimensi, dan copy. Contoh untuk 3D adalah produk, ketersediaan model, sudut, material, dan lighting.
- Source menyimpan tipe data untuk field khusus dan daftar output. Editor brief yang diperiksa menampilkan judul, detail, deadline, dan referensi. Putuskan apakah setiap output perlu input tersendiri.
- Tetapkan format file, jumlah, ukuran, dan hak akses lampiran produksi. Uji judul kosong, tautan salah, tanggal di luar batas, dan unggahan gagal tanpa membuang brief.
