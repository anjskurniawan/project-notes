# Riwayat Task Design

[[Detail Task Design]]

Riwayat mencatat keputusan dan perubahan sejak request dikirim. Ini menjadi sumber untuk menjawab siapa yang melakukan tindakan, kapan, dan apa yang berubah.

| Kelompok | Contoh kejadian |
| --- | --- |
| Pengajuan dan brief | Request dikirim, brief dikembalikan beserta alasan, brief diperbarui, brief diterima, task masuk antrean. |
| Produksi | Pengerjaan dimulai oleh Designer, jeda diajukan, jeda disetujui atau ditolak, timer dijeda langsung oleh atasan, pengerjaan dilanjutkan oleh Designer, penugasan atau target berubah, dan versi hasil dikirim. |
| Review dan revisi | SPV memberi keputusan, Pengorder Kerja meminta revisi, SPV memutuskan revisi tambahan, hasil akhir disetujui. |
| Penutupan | Task selesai, diskusi diarsipkan, rating dikirim. |

Usulan data per kejadian: ID task, jenis kejadian, pelaku atau sistem, waktu, ringkasan perubahan, dan referensi versi atau keputusan. Batasi alasan internal dan metadata sensitif berdasarkan peran. Jika aksi gagal, jangan tampilkan perubahan status sebagai berhasil. Uji urutan saat beberapa kejadian memiliki waktu yang sama dan percobaan ulang saat koneksi putus.
