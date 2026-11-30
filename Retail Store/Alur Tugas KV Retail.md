# Alur Tugas KV Retail

[[Retail Store]]

KV Retail melacak kebutuhan Key Visual per toko. Satu tugas menyimpan tanggal dibuat, nama toko dari Branding, judul tugas jika diperlukan, PIC vendor, pengguna yang ditugaskan, file pendukung, deadline, serta draft yang diunggah.

## Alur usulan

1. Pembuat tugas mencari nama toko dari daftar Branding. Jika ditemukan, pilih toko tersebut. Jika belum ada, masukkan data identitas toko yang diperlukan. Saat tugas disimpan, sistem otomatis membuat data toko di Branding dan mengaitkan tugas ke ID toko itu. Pembuat tugas juga mengisi judul jika perlu, vendor dari daftar Vendor Retail Store, PIC vendor bila tersedia, deadline, dan file pendukung.
2. Pengelola menentukan penanggung jawab. Pengguna yang ditugaskan mengunggah draft. Usulan awal adalah menyimpan tiap versi agar versi yang diperiksa dapat dilacak.
3. Reviewer memeriksa draft atau desain sesuai kewenangan. Setiap perubahan tahap mencatat pelaku, waktu, dan versi yang disetujui jika terkait file.
4. Tim mencatat langkah pengiriman email dan penyelesaian tugas sesuai definisi yang nanti disepakati.

## Status dari catatan awal

| Status | Keputusan yang dibutuhkan |
| --- | --- |
| ACC Draft | Apakah terjadi sebelum Proses Design, siapa yang memberi ACC, dan apakah draft perlu direvisi bila belum disetujui. |
| Proses Design | Kapan dimulai dan apakah bisa dipilih ulang setelah ada revisi. |
| Approve Design | Siapa yang memberi persetujuan final dan file versi mana yang disetujui. |
| Kirim Email | Apakah label berarti email siap dikirim atau sudah terkirim. Tentukan apakah pengiriman dicatat manual atau melalui aplikasi, dan apakah langkah ini menutup tugas. |

Urutan status serta aturan revisi masih terbuka. Usulan awal adalah mencatat setiap transisi, termasuk kembali ke tahap sebelumnya, agar bottleneck dapat ditelusuri.

## Data dan skenario gagal

- Tabel usulan: `retail_kv_tasks`, `retail_kv_task_files`, dan `retail_kv_task_events`.
- Jika toko sudah terdaftar, tugas baru muncul di histori toko yang sama. Jika toko baru dibuat lewat KV, toko langsung tersedia di Branding. Jadwal pembukaan dapat dilengkapi kemudian.
- Usulan implementasi adalah menyimpan toko baru dan tugas dalam satu transaksi. Jika penyimpanan gagal atau dikirim ulang, sistem tidak membuat toko atau tugas ganda. Aturan identifikasi toko mengikuti Branding dan Timeline Toko.
- Jika deadline berubah, simpan nilai sebelumnya dan pelaku perubahan. Tentukan deadline mana yang dipakai untuk penilaian.
- Jika unggahan gagal, pertahankan versi terakhir dan biarkan pengguna mengulang unggahan.
- Jika reviewer menyetujui versi yang sudah diganti, tolak persetujuan sampai reviewer memeriksa versi yang berlaku.
- Jika email gagal dikirim, tampilkan hasilnya dan jangan otomatis mencatat email sebagai terkirim.
