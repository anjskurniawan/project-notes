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
| Prioritas dan deadline | Prioritas mengikuti kuadran kategori dalam Matriks Kuadran Design. Sistem menghitung deadline resmi berdasarkan SLA kategori saat Designer pertama kali memulai pengerjaan. Pengorder Kerja memilih **Otomatis** berdasarkan kuadran atau **Pilih Deadline Sendiri** untuk memasukkan tanggal yang diinginkan. Simpan mode dan tanggal yang dipilih terpisah dari deadline SLA. Tanggal pilihan yang masih tersedia menjadi target saat Designer memberi ACC brief. |
| Isi brief | Gunakan editor dokumen dengan pengalaman pengisian yang familier seperti Google Docs. Pengorder Kerja dapat menyusun dan memformat arahan sesuai kebutuhan. |
| Referensi | Sediakan bagian khusus untuk menambahkan file dan tautan. Referensi tetap dapat dicantumkan di isi brief bila membantu menjelaskan arahan. |
| Review brief | Tampilkan kembali isi yang sudah ditulis, beserta judul, prioritas, deadline, dan referensi yang terkait. |

Jika tanggal yang diminta tidak memenuhi aturan kategori atau kuadran, tampilkan alasannya dan pertahankan isi brief. Kalender perhitungan SLA mengikuti [[Matriks Kuadran Design#Kuota harian Designer]]. Batas lampiran produksi ditentukan saat rancangan implementasi.

## Pilihan deadline

**Otomatis** memperkirakan tanggal selesai paling awal sesuai kuadran, antrean, dan kapasitas Designer. Perkiraan ini memasukkan brief yang sudah dikirim dan masih menunggu ACC, berdasarkan durasi SLA masing-masing kategori. Deadline SLA dihitung saat pengerjaan dimulai, baik untuk mode otomatis maupun manual. Tanggal pilihan Pengorder dicatat sebagai target dan tidak menggantikan SLA resmi.

**Pilih Deadline Sendiri** menonaktifkan tanggal jika sisa kapasitas Designer, menurut kuadran dan antrean yang berlaku, tidak cukup untuk menyelesaikan pekerjaan sampai akhir tanggal itu. Gunakan simulasi kapasitas yang sama dengan mode otomatis untuk menentukan tanggal yang tersedia. Pengorder memilih tanggal yang aktif dan mengirim request seperti biasa. Pilihan tanggal tidak memerlukan langkah konfirmasi tambahan. Pilihan tersebut baru mengikat kapasitas setelah ACC brief berhasil dan task masuk antrean.

### Jika deadline manual sudah tidak tersedia saat ACC

Cek kapasitas kembali saat Designer memberi ACC sebelum menyimpan alokasi. Jika tanggal sudah tidak tersedia, pertahankan brief pada request yang sama dan tampilkan pilihan tanggal yang masih aktif. Pengorder cukup memilih ulang pada date picker. Sampai ACC berhasil, task belum masuk antrean dan belum memakai kuota.

### Perubahan target deadline setelah ACC

Perubahan tanggal target setelah ACC dilakukan melalui alur resmi ODCS. Catat keputusan dan riwayat tanggal pada task.

Hanya Pengorder pada task miliknya yang dapat memilih **Ajukan Perubahan Deadline**, lalu mengisi tanggal yang diminta dan alasannya. ODCS menampilkan ketersediaan dan dampak perubahan pada antrean untuk ditinjau Manajer atau SPV Design. Perubahan tanggal memerlukan ACC salah satu Leader tersebut. Selama pengajuan ditinjau, target sebelumnya tetap berlaku. Setelah disetujui, ODCS menyimpan target baru dan mencatat tanggal lama, tanggal baru, alasan, dan pengambil keputusan. Durasi SLA kategori yang disimpan saat ACC tetap dipakai. Untuk permintaan yang membutuhkan perubahan prioritas antrean, ikuti [[Alur Design ODCS#Urgent Request]].

## Detail yang perlu ditetapkan

- Tentukan field wajib per kategori. Contoh panduan Feed adalah format, dimensi, dan copy. Contoh untuk 3D adalah produk, ketersediaan model, sudut, material, dan lighting.
- Source menyimpan tipe data untuk field khusus dan daftar output. Editor brief yang diperiksa menampilkan judul, detail, deadline, dan referensi. Putuskan apakah setiap output perlu input tersendiri.
- Tetapkan format file, jumlah, ukuran, dan hak akses lampiran produksi. Uji judul kosong, tautan salah, tanggal di luar batas, dan unggahan gagal tanpa membuang brief.
