# Ringkasan Performa KV Retail

[[Retail Store]]

Dashboard merangkum beban tugas, progres, ketepatan waktu, hambatan, dan prioritas tindakan. Definisi berikut adalah usulan untuk menyamakan angka sebelum implementasi.

| Indikator | Definisi usulan |
| --- | --- |
| Total tugas dan progres bulan ini | Kelompokkan tugas berdasarkan tanggal dibuat pada periode pilihan. Tampilkan status terkini dan rasio selesai terhadap total. |
| Selesai tepat waktu | Tugas yang selesai sebelum atau pada deadline penilaian. |
| Terlambat | Pisahkan tugas yang selesai setelah deadline dari tugas terbuka yang sudah melewati deadline. Tugas tanpa deadline ditampilkan terpisah. |
| Bulan ini vs bulan lalu | Bandingkan indikator dengan definisi yang sama. Untuk bulan berjalan, tampilkan rentang tanggal pembanding agar perbandingan jelas. |
| Rata-rata waktu selesai | Durasi dari dibuat sampai selesai, dihitung untuk tugas yang sudah selesai dengan data waktu lengkap. |
| Bottleneck | Tampilkan tahap dengan antrean aktif atau durasi tunggu tertinggi berdasarkan riwayat status. Sediakan detail tugas yang menyumbang hambatan. |
| Prioritas tindakan | Tampilkan lebih dulu tugas lewat deadline, tugas mendekati deadline, dan tugas yang tertahan. Ambang waktunya perlu ditetapkan. |
| Nilai performa dan rekomendasi AI | Tetapkan bobot dan rumus skor terlebih dahulu. Usulan AI merangkum angka dan memberi saran yang dapat ditinjau pengguna dari data sumber. |

## Aturan data dan penerimaan

- Hitung metrik dari tugas serta riwayat status dan deadline. Tabel laporan khusus baru dipertimbangkan jika kebutuhan snapshot atau performa query sudah jelas.
- Jika periode tidak memiliki tugas, tampilkan “tidak ada data” untuk rata-rata dan skor. Tampilkan angka nol hanya untuk hitungan yang memang nol.
- Jika riwayat status belum lengkap, tunjukkan bahwa bottleneck belum dapat dihitung dengan lengkap.
- Jika AI gagal atau data tidak mencukupi, angka dashboard tetap tampil dan rekomendasi ditandai tidak tersedia.

## Keputusan terbuka

Tentukan status yang menandai selesai, deadline yang menjadi acuan setelah perubahan, perlakuan tugas batal, periode pembanding, bobot skor, dan siapa yang boleh melihat performa per orang.
