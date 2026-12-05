# Ringkasan Performa KV Retail

[[Retail Store]]

Dashboard merangkum status tugas, progres, ketepatan waktu, dan hambatan dari catatan Leader. Tahap Kirim Email menandai pekerjaan selesai. Tugas yang dibatalkan tercatat sebagai Batal. Waktu penyelesaian mengikuti waktu pengiriman yang dicatat.

| Indikator | Definisi usulan |
| --- | --- |
| Total tugas dan progres bulan ini | Kelompokkan tugas berdasarkan tanggal dibuat pada periode pilihan. Tampilkan status terkini dan rasio selesai terhadap total. |
| Selesai tepat waktu | Tugas yang email hasilnya dikirim sebelum atau pada tanggal deadline terbaru. |
| Terlambat | Pisahkan tugas yang email hasilnya dikirim setelah tanggal deadline terbaru dari tugas terbuka yang sudah melewati tanggal deadline terbaru. Tugas tanpa deadline ditampilkan terpisah. |
| Batal | Tampilkan hitungan tugas berstatus Batal secara terpisah beserta alasan di detail. Keluarkan tugas batal dari hitungan tepat waktu dan terlambat, termasuk penyebut jika ditampilkan sebagai persentase. |
| Bulan ini vs bulan lalu | Bandingkan indikator dengan definisi yang sama. Untuk bulan berjalan, tampilkan rentang tanggal pembanding agar perbandingan jelas. |
| Rata-rata waktu selesai | Durasi dari dibuat sampai selesai, dihitung untuk tugas yang sudah selesai dengan data waktu lengkap. |
| Bottleneck | Tampilkan tahap dengan antrean aktif atau durasi tunggu tertinggi berdasarkan riwayat status. Sediakan detail tugas yang menyumbang hambatan. |
| Prioritas tindakan | Tampilkan lebih dulu tugas lewat deadline, tugas mendekati deadline, dan tugas yang tertahan. Ambang waktunya perlu ditetapkan. |

## Aturan data dan penerimaan

- Hitung metrik dari tugas serta riwayat status dan deadline. Tabel laporan khusus baru dipertimbangkan jika kebutuhan snapshot atau performa query sudah jelas.
- Jika periode tidak memiliki tugas, tampilkan “tidak ada data” untuk rata-rata. Tampilkan angka nol hanya untuk hitungan yang memang nol.
- Jika riwayat status belum lengkap, tunjukkan bahwa bottleneck belum dapat dihitung dengan lengkap.

## Acuan deadline di KV Retail lama

- Saat deadline diubah, versi lama mengganti tanggal pada tugas. Aksi ini belum menyimpan deadline sebelumnya dalam riwayat perubahan khusus. [Perubahan deadline](<C:/laragon/www/creativeuniverse/apps/backend/app/Http/Controllers/Api/KvRetail/TaskController.php:314>)
- Ketepatan waktu memakai tanggal deadline terbaru. Tugas yang sudah dikirim terlambat jika tanggal pengiriman email melewati tanggal deadline. Pengiriman pada tanggal deadline masih tepat waktu. Jika waktu pengiriman belum tercatat, tugas ditandai lewat deadline mulai hari berikutnya. [Perhitungan ketepatan waktu](<C:/laragon/www/creativeuniverse/apps/backend/app/SubApps/KvRetail/Services/KvRetailTaskTimingService.php:36>)

Laporan ketepatan waktu memakai deadline terbaru. Histori tugas menyimpan deadline awal serta tanggal lama, tanggal baru, waktu, dan pelaku setiap perubahan.

## Hak akses

Ringkasan performa KV Retail dapat dilihat oleh Manajer, SPV, dan akun yang diberi izin lihat ringkasan performa KV. Hanya Manajer yang dapat langsung memberi dan mencabut izin lihat laporan per akun. Akses CC berlaku pada tugas yang diikuti.

## Keputusan terbuka

Rinci periode pembanding. Cakupan pelacakan saat ini memakai status, tanggal, dan histori. Catatan nilai performa dan rekomendasi AI pada referensi menjadi bahan pengembangan terpisah bila diperlukan.
