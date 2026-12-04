# Riwayat Task Design

[[Detail Task Design]]

Riwayat mencatat keputusan dan perubahan sejak request dikirim. Ini menjadi sumber untuk menjawab siapa yang melakukan tindakan, kapan, dan apa yang berubah. Untuk keterlambatan dengan penyebab gabungan, Leader yang menilai menggunakan riwayat ini, catatan waktu, dan bukti perubahan antrean untuk mencatat penyebab yang menjadi tanggung jawab Designer.

| Kelompok | Contoh kejadian |
| --- | --- |
| Pengajuan dan brief | Request dikirim, brief dikembalikan beserta alasan, brief diperbarui, brief diterima, task masuk antrean. |
| Produksi | Pengerjaan dimulai oleh Designer, jeda diajukan, jeda disetujui atau ditolak, timer dijeda langsung oleh atasan, pengerjaan dilanjutkan oleh Designer, penugasan atau target berubah, dan versi hasil dikirim. Untuk reassign karena Designer cuti atau sakit, catat Leader yang memindahkan, Designer lama dan baru, serta target sebelum dan sesudah penyesuaian bila berubah. Jika pengerjaan sudah dimulai, riwayat mencatat penutupan timer lama dan awal SLA baru ketika Designer pengganti mulai bekerja. Jika target atau tenggat SLA dihitung ulang karena hari libur yang ditambahkan Leader, simpan tanggal sebelum dan sesudah penyesuaian serta tanggal libur yang memicunya. |
| Urgent Request | Identitas dan divisi pengaju, waktu pengajuan, tanggal yang diminta, alasan, keputusan Leader, perubahan posisi antrean, interupsi, dan tautan ke task yang terkena dampak. Deadline task terdampak tetap berlaku. Laporan operasional Design dan rapor Creative membaca catatan keterlambatan dari histori yang sama. |
| Review dan revisi | SPV memberi keputusan atau Manajer menangani review ketika SPV cuti atau sakit. Catat pelaku keputusan. Pengorder Kerja meminta revisi, Leader memutuskan usulan task baru karena revisi mayor atau kuota habis, hasil akhir disetujui. |
| Penutupan | Task selesai, diskusi diarsipkan, rating dikirim. |

Untuk pengajuan task baru karena revisi mayor atau kuota habis, riwayat mencatat Designer yang mengajukan, keputusan Leader, serta tautan task baru jika disetujui. Saat task asal selesai otomatis, catat bahwa pekerjaannya dilanjutkan di task baru.

Jika Pengorder membatalkan request sebelum ACC brief, riwayat mencatat pembatalan langsung. Untuk pembatalan setelah task masuk antrean, riwayat mencatat apakah task dibatalkan langsung oleh Leader atau melalui permintaan Pengorder yang disetujui Leader.

Jika revisi internal SPV menjeda task lain secara otomatis, riwayat mencatat task yang dijeda, waktu jeda, dan revisi SPV yang memicunya. Deadline SLA task yang dijeda tetap berlaku dan riwayat jeda tersedia untuk meninjau penyebab jika task terlambat.

Usulan data per kejadian: ID task, jenis kejadian, pelaku atau sistem, waktu, ringkasan perubahan, dan referensi versi atau keputusan. Batasi alasan internal dan metadata sensitif berdasarkan peran. Jika aksi gagal, jangan tampilkan perubahan status sebagai berhasil. Uji urutan saat beberapa kejadian memiliki waktu yang sama dan percobaan ulang saat koneksi putus.
