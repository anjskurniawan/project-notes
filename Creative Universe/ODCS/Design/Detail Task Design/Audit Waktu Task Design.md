# Audit Waktu Task Design

[[Detail Task Design]]

Audit waktu menjelaskan di mana waktu sebuah task terpakai sejak pengerjaan dimulai. Preview `apps` menampilkan total waktu dengan baris Production dan Revision menggunakan data contoh.

| Jenis waktu | Titik ukur usulan |
| --- | --- |
| Produksi aktif | Dari aksi Mulai Pengerjaan oleh Creative Designer yang ditugaskan sampai timer benar-benar dijeda atau hasil dikirim ke SPV. |
| Revisi aktif | Dari mulai mengerjakan revisi sampai versi berikutnya dikirim. |
| Menunggu review SPV | Dari output dikirim ke SPV sampai keputusan review. |
| Menunggu Pengorder Kerja | Dari versi dibuka bagi Pengorder Kerja sampai ia menyetujui atau meminta revisi. |
| Jeda | Dimulai saat atasan menyetujui permintaan jeda atau menjeda timer langsung. Waktu jeda tidak masuk durasi kerja aktif. |

## Aturan mulai dan jeda

1. Creative Designer yang ditugaskan memilih **Mulai Pengerjaan**. Sistem mencatat waktu mulai dan membuka sesi timer produksi.
2. Jika Designer perlu berhenti sementara, ia memilih **Ajukan Jeda**. Timer tetap berjalan ketika permintaan menunggu keputusan.
3. Saat atasan menyetujui, sistem menutup sesi kerja aktif pada waktu persetujuan dan membuka periode jeda. Jika permintaan ditolak, sesi kerja tetap berjalan.
4. Atasan yang berwenang dapat memilih **Jeda Timer** secara langsung. Waktu jeda dimulai saat tindakan berhasil disimpan.
5. Setelah jeda, Creative Designer yang ditugaskan memilih **Lanjutkan Pengerjaan**. Sistem menutup periode jeda dan membuka sesi waktu aktif baru untuk task yang sama.

Pisahkan waktu kerja aktif dan waktu menunggu agar bottleneck bisa ditelusuri. Waktu sebelum produksi, seperti respons brief dan lama antrean, bisa dihitung dari Riwayat Task Design bila nanti diperlukan.

Usulan data: task, jenis sesi, waktu mulai, waktu akhir, pelaku, dan putaran revisi jika terkait. Catat juga identitas pemohon dan atasan, waktu permintaan, waktu keputusan atau tindakan langsung, serta hasilnya. Uji aksi mulai ganda, penolakan jeda, dan persetujuan yang datang setelah timer ditutup atau dijeda lewat tindakan lain. Manajer berwenang untuk semua jenis pekerjaan yang berada dalam cakupannya. SPV berwenang untuk Design. Tentukan apakah waktu tunggu memakai jam kerja atau durasi kalender.
