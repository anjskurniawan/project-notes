# Audit Waktu Task Design

[[Detail Task Design]]

Audit waktu menjelaskan di mana waktu sebuah task terpakai sejak pengerjaan dimulai. Preview `apps` menampilkan total waktu dengan baris Production dan Revision menggunakan data contoh.

| Jenis waktu | Titik ukur usulan |
| --- | --- |
| Produksi aktif | Dari aksi Mulai Pengerjaan oleh Creative Designer yang ditugaskan sampai timer benar-benar dijeda atau hasil dikirim ke SPV. |
| Revisi aktif | Dari mulai mengerjakan revisi sampai versi berikutnya dikirim. |
| Menunggu review SPV | Dari output dikirim ke SPV sampai keputusan review. Catat waktu ini terpisah dari kerja aktif Designer. Untuk review sebelum penyerahan pertama, waktu tunggu berada dalam rentang SLA awal. Lihat [[Alur Design ODCS#Pengerjaan saat menunggu review SPV]]. |
| Menunggu Pengorder Kerja | Dari versi hasil diserahkan dan dapat diakses Pengorder Kerja sampai ia menyetujui atau meminta revisi. Batas review mengikuti SOP, maksimal 1×24 jam sejak hasil diterima. Waktu tunggu ini tidak memakai timer atau kuota Designer. Designer langsung mengerjakan task berikutnya yang siap menurut antrean. |
| Jeda | Dimulai saat atasan menyetujui permintaan jeda atau menjeda timer langsung. Sistem juga menjeda timer aktif Designer saat revisi SPV untuk task lain masuk, selama Designer sedang mengerjakan task reguler. Revisi internal SPV yang sedang dikerjakan diteruskan sampai versi dikirim kembali untuk review. Simpan identitas task dan revisi pemicu. Waktu jeda tidak masuk durasi kerja aktif. Deadline SLA task yang dijeda karena revisi SPV pada task lain tetap berlaku. Catat waktu kerja koreksi pada task yang dikoreksi. |

## Aturan mulai dan jeda

1. Creative Designer yang ditugaskan memilih **Mulai Pengerjaan**. Sistem mencatat waktu mulai, membuka sesi timer produksi, dan menghitung deadline resmi berdasarkan durasi SLA kategori yang disimpan saat brief di-ACC. Hitungan SLA dimulai pada pengerjaan pertama. Jika Leader memindahkan task aktif karena Designer cuti atau sakit, akhiri sesi timer Designer awal ketika reassign berhasil. Hitung SLA penuh dari waktu Designer pengganti memilih **Mulai Pengerjaan**.
2. Jika Designer perlu berhenti sementara, ia memilih **Ajukan Jeda**. Timer tetap berjalan ketika permintaan menunggu keputusan.
3. Saat atasan menyetujui, sistem menutup sesi kerja aktif pada waktu persetujuan dan membuka periode jeda. Jika permintaan ditolak, sesi kerja tetap berjalan.
4. Atasan yang berwenang dapat memilih **Jeda Timer** secara langsung. Waktu jeda dimulai saat tindakan berhasil disimpan. Jika Leader menjeda task aktif karena urgensi yang luar biasa, catat waktu, alasan, pelaku, dan Urgent Request terkait. Waktu interupsi tetap dihitung sebagai waktu jeda.
5. Setelah jeda, Creative Designer yang ditugaskan memilih **Lanjutkan Pengerjaan**. Sistem menutup periode jeda dan membuka sesi waktu aktif baru untuk task yang sama.

Pisahkan waktu kerja aktif dan waktu menunggu agar bottleneck bisa ditelusuri. Waktu sebelum produksi, seperti respons brief dan lama antrean, bisa dihitung dari Riwayat Task Design bila nanti diperlukan.

Usulan data: task, jenis sesi, waktu mulai, waktu akhir, pelaku, dan putaran revisi jika terkait. Catat juga identitas pemohon dan atasan, waktu permintaan, waktu keputusan atau tindakan langsung, serta hasilnya. Uji aksi mulai ganda, penolakan jeda, dan persetujuan yang datang setelah timer ditutup atau dijeda lewat tindakan lain. Manajer berwenang untuk semua jenis pekerjaan yang berada dalam cakupannya. SPV berwenang untuk Design. Tentukan apakah waktu tunggu memakai jam kerja atau durasi kalender.

## Batas SLA produksi awal

SLA produksi awal berjalan dari **Mulai Pengerjaan** sampai versi pertama yang lolos review SPV diserahkan kepada Pengorder Kerja. Pengiriman ke SPV belum menutup SLA. Review SPV dan seluruh revisi internal sebelum penyerahan pertama berada dalam tahap SLA yang sama, tanpa mengulang hitungan dari awal. Simpan waktu ACC SPV, versi dan waktu penyerahan pertama, deadline SLA awal, serta hasil pencapaiannya. Untuk reassign task aktif karena cuti atau sakit, simpan kedua periode penugasan, sesi waktu, dan deadline SLA sebelum serta sesudah penggantian.

Review dan revisi client atau Pengorder Kerja setelah penyerahan pertama dicatat terpisah dari SLA awal, termasuk review SPV atas hasil revisi lanjutan. Audit durasi kerja aktif tetap membedakan produksi, revisi, waktu tunggu, dan jeda agar penyebab keterlambatan terlihat. Acuan urutan tahap adalah SOP.DSI.CRP.02 Rev.00 bagian 8 langkah 4–6.
