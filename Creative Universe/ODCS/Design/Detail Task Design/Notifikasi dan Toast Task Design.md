# Notifikasi dan Toast Task Design

[[Detail Task Design]]

Notifikasi membantu pihak lain mengetahui perubahan dan tindakan berikutnya. Toast memberi konfirmasi langsung kepada orang yang baru melakukan tindakan. Keduanya memakai hasil aksi yang sudah tersimpan sebagai pemicu.

## Brief dan antrean

| Peristiwa | Notifikasi | Toast untuk pelaku |
| --- | --- | --- |
| Pengorder Kerja mengirim brief baru | Creative Designer: brief baru perlu diperiksa. | Pengorder Kerja: Brief berhasil dibuat dan dikirim ke Designer untuk diperiksa. |
| Creative Designer mengembalikan brief | Pengorder Kerja: brief dikembalikan dan perlu dilengkapi. | Creative Designer: Brief dikembalikan ke Pengorder Kerja. |
| Pengorder Kerja mengirim ulang brief | Creative Designer: perbaikan brief siap diperiksa. | Pengorder Kerja: Perbaikan brief berhasil dikirim. |
| Creative Designer menerima brief | Pengorder Kerja: task masuk antrean. | Creative Designer: Brief diterima dan task masuk antrean. |

## Perubahan status berikutnya

Buat pemetaan notifikasi untuk setiap perubahan status. Usulan penerima awal adalah SPV ketika hasil siap direview, Creative Designer ketika revisi ditugaskan, serta Pengorder Kerja ketika hasil siap ditinjau atau keputusan revisi tambahan tersedia. Tentukan penerima, pesan, dan tujuan untuk Mulai Pengerjaan, Selesai, dan Rating Tertunda sebelum implementasi.

Notifikasi disimpan dan dipublikasikan sesuai Pusat Notifikasi. Toast sukses tampil sesudah sistem mengonfirmasi keberhasilan. Jika aksi gagal atau responsnya terputus, tampilkan pesan yang membantu pengguna memeriksa status sebelum mencoba lagi. Percobaan ulang tidak boleh menggandakan notifikasi untuk penerima yang sama.
