# Ringkasan Performa KV Retail

[[Retail Store]]

Dashboard merangkum status tugas, progres, ketepatan waktu, dan hambatan dari catatan Leader. Tahap Kirim Email menjadi penanda akhir KV. Waktu penyelesaian mengikuti waktu pengiriman yang dicatat.

| Indikator | Definisi usulan |
| --- | --- |
| Total tugas dan progres bulan ini | Kelompokkan tugas berdasarkan tanggal dibuat pada periode pilihan. Tampilkan status terkini dan rasio selesai terhadap total. |
| Selesai tepat waktu | Tugas yang selesai sebelum atau pada deadline penilaian. |
| Terlambat | Pisahkan tugas yang selesai setelah deadline dari tugas terbuka yang sudah melewati deadline. Tugas tanpa deadline ditampilkan terpisah. |
| Bulan ini vs bulan lalu | Bandingkan indikator dengan definisi yang sama. Untuk bulan berjalan, tampilkan rentang tanggal pembanding agar perbandingan jelas. |
| Rata-rata waktu selesai | Durasi dari dibuat sampai selesai, dihitung untuk tugas yang sudah selesai dengan data waktu lengkap. |
| Bottleneck | Tampilkan tahap dengan antrean aktif atau durasi tunggu tertinggi berdasarkan riwayat status. Sediakan detail tugas yang menyumbang hambatan. |
| Prioritas tindakan | Tampilkan lebih dulu tugas lewat deadline, tugas mendekati deadline, dan tugas yang tertahan. Ambang waktunya perlu ditetapkan. |

## Aturan data dan penerimaan

- Hitung metrik dari tugas serta riwayat status dan deadline. Tabel laporan khusus baru dipertimbangkan jika kebutuhan snapshot atau performa query sudah jelas.
- Jika periode tidak memiliki tugas, tampilkan “tidak ada data” untuk rata-rata. Tampilkan angka nol hanya untuk hitungan yang memang nol.
- Jika riwayat status belum lengkap, tunjukkan bahwa bottleneck belum dapat dihitung dengan lengkap.

## Keputusan terbuka

Rinci deadline pembanding setelah perubahan, perlakuan tugas batal, periode pembanding, dan akses ringkasan. Cakupan pelacakan saat ini memakai status, tanggal, dan histori. Catatan nilai performa dan rekomendasi AI pada referensi menjadi bahan pengembangan terpisah bila diperlukan.
