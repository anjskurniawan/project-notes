# Pemilihan Creative Designer

[[Pengajuan Request Design]]

## Yang ada di apps

Tahap ketiga menampilkan agent dari endpoint ODCS. Source memfilter berdasarkan jenis pekerjaan, mengurutkan persentase kapasitas terpakai dari yang terendah lalu nama, dan menampilkan kandidat tersedia pertama saat belum ada pilihan yang valid. Pemilihan agent tersimpan saat Pengorder Kerja melanjutkan tahap. Persentase kapasitas yang kosong diperlakukan sebagai nol di preview, sedangkan data profil dapat berasal dari snapshot.

## Keputusan

Kandidat adalah **Creative Designer atau SPV Design dengan akun dan peran aktif serta spesialisasi yang sesuai dengan kategori pilihan**. Pengorder Kerja dapat memilih salah satu jika ada **dua atau lebih** kandidat. Jika SPV dipilih, ia menjadi Designer yang ditugaskan pada task tersebut dan menangani pekerjaan yang menjadi tanggung jawab Designer. Peran utamanya tetap SPV Design.

## Detail Creative Designer

Pengorder Kerja melihat ringkasan kandidat sebelum menentukan pelaksana. Bentuk dan susunan visual untuk pemilihan Designer fleksibel dan dapat ditentukan saat desain UI. Designer yang memenuhi syarat kategori tetap dapat dipilih ketika cuti, sakit, atau antreannya penuh. Gunakan ketersediaan kerja dan kapasitasnya untuk menghitung estimasi deadline otomatis serta tanggal yang bisa dipilih pada mode manual.

| Bagian | Informasi yang ditampilkan |
| --- | --- |
| Rekomendasi | Penanda rekomendasi dan alasannya, berdasarkan kondisi Designer yang dapat diverifikasi. Aturan pembobotan masih perlu ditetapkan. |
| Profil agent | Nama dan role. |
| Current Workload | Status ketersediaan dan persentase kapasitas terpakai. Tampilkan kapasitas tidak diketahui jika sumbernya belum tersedia. |
| Work Queue | Ringkasan antrean. Pengorder melihat ringkasan beban antrean dan estimasi selesai. Judul dan brief tetap mengikuti izin pada masing-masing task. Bentuk visual ringkasan ditentukan saat desain UI. |
| Spesialisasi | Daftar keahlian, termasuk kecocokan dengan kategori yang dipilih. |
| Performance Overview | Avg. Response, Avg. Rating, dan Avg. Score. Tetapkan sumber, periode, serta arti setiap angka sebelum dipakai untuk membandingkan Designer. |

Avg. Rating dapat merujuk ke rating tugas Design 1–5 bintang setelah sumber dan periodenya disepakati. Jika revisi dilanjutkan sebagai task baru, task asal dan task baru dihitung sebagai dua task. Satu isian rating dari Pengorder ditampilkan di keduanya. Sumber Avg. Score masih terbuka. Bukti pendukung untuk Assessment Creative Space mengikuti [[Bukti Pekerjaan ODCS untuk Assessment]].

## Usulan untuk jumlah kandidat lainnya

| Kandidat sesuai kategori | Perilaku |
| --- | --- |
| Dua atau lebih | Pengorder Kerja memilih salah satu Designer yang cocok. |
| Satu | Tampilkan satu Designer yang cocok dan lanjutkan dengan kandidat tersebut. |

Pengajuan Design mengasumsikan selalu ada Designer yang cocok dengan kategori. Rancangan awal tidak memiliki antrean pengajuan tanpa Designer. Jika pilihan tidak lagi valid saat dikirim karena data berubah, pertahankan brief dan muat ulang daftar kandidat.

Saat pengiriman, periksa ulang peran aktif dan kecocokan kategori. Gunakan ketersediaan kerja untuk memeriksa target tanggal sesuai mode deadline. Jika kandidat tidak lagi memenuhi syarat, pertahankan brief dan minta Pengorder Kerja memperbarui pilihan. Kapasitas yang belum diketahui perlu dibedakan dari kapasitas nol saat nanti digunakan sebagai dasar rekomendasi.
