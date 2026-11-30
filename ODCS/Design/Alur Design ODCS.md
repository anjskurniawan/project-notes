# Alur Design ODCS

[[ODCS]]

Spesifikasi alur Design dari pengajuan hingga rating dan arsip.

## Rincian Design

- [[Pengajuan Request Design]] — formulir, kategori, kuadran, Designer, draft, dan pengiriman.
- [[Detail Task Design]] — pemeriksaan brief, detail produksi, diskusi, waktu, dan tindakan per peran.

## Alur utama

**New Request → Pilih Design → Pilih kategori dan Designer → Kirim brief → Pemeriksaan brief → Antrean → Pengerjaan → Review SPV → Review Pengorder Kerja → Selesai → Rating**

| Tahap | Aktor dan tindakan | Hasil |
| --- | --- | --- |
| Pengajuan | Pengorder Kerja memilih Design dari New Request bersama, memilih kategori dan mengisi judul, brief, serta referensi. Kategori menjadi spesialisasi untuk mencocokkan Designer. Jika ada dua atau lebih kandidat cocok dan tersedia, Pengorder Kerja memilih satu. | Setelah request tersimpan, sistem menerbitkan nomor task dan memberi tahu Designer bahwa brief perlu diperiksa. |
| Pemeriksaan brief | Creative Designer yang ditugaskan menerima atau mengembalikan brief dengan alasan. Ia bisa meminta bantuan SPV Design bila perlu eskalasi. | Brief yang dikembalikan diperbaiki pada task yang sama. Brief yang diterima otomatis masuk antrean. |
| Pengerjaan | Designer yang ditugaskan memilih Mulai Pengerjaan. Sistem membuka satu grup diskusi dan menyalakan timer. Designer lalu mengirim versi hasil ke SPV Design. | Pengorder Kerja melihat progres. Pengorder Kerja dan Designer dapat berdiskusi. Admin, Manajer, dan SPV Design dapat membaca sebagai pengawas. |
| Review SPV Design | SPV meninjau versi hasil atau meminta revisi internal. Designer mengirim versi berikutnya ke SPV jika perlu revisi. | Hanya versi yang lolos review SPV dibuka untuk Pengorder Kerja. |
| Review Pengorder Kerja | Pengorder Kerja menyetujui atau meminta revisi. Dalam kuota kategori, revisi diteruskan ke Designer. Di atas kuota, SPV Design memutuskan apakah revisi boleh dikerjakan. | Hasil revisi kembali ke review SPV sebelum ditampilkan kepada Pengorder Kerja. |
| Selesai | Pengorder Kerja menyetujui hasil akhir. | Task langsung berstatus Selesai. Hasil dan chat dapat diakses dari histori sesuai izin. |
| Rating | Pengorder Kerja memberi rating wajib 1–5 bintang. | Jika rating ditunda, task tetap Selesai. Pengiriman request Design berikutnya ditahan sampai rating diisi. |

## Aturan lintas tahap

- **Prioritas dan tanggal.** Kategori merujuk ke Matriks Kuadran Design. Tanggal yang diminta Pengorder Kerja dicatat terpisah dari target pekerjaan. Pemetaan 56 kategori dan aturan hitung target masih perlu disepakati.
- **Timer.** Designer yang ditugaskan menyalakan timer saat mulai. Ia dapat meminta jeda, dan timer berjalan selama menunggu persetujuan. Manajer dan SPV Design dapat menyetujui jeda atau menjeda langsung. Setelah dijeda, Designer yang ditugaskan melanjutkan pekerjaan dan membuka sesi waktu aktif baru.
- **Kuota revisi.** SPV Design atau Manajer mengatur kuota per kategori. Revisi Pengorder Kerja dihitung saat pertama kali diajukan dalam satu siklus. Revisi internal SPV dan Manajer tidak mengurangi kuota.
- **Hasil dan izin.** File, tautan web, serta referensi jaringan lokal disimpan per versi hasil. Backend memeriksa peran, penugasan, dan status ketika pengguna membuka data atau melakukan tindakan.
- **Notifikasi dan histori.** Toast mengonfirmasi tindakan pelaku. Notifikasi memberi tahu pengguna terkait. Riwayat task dimulai saat request dikirim, sedangkan audit waktu aktif dimulai saat pekerjaan dikerjakan.

## Data yang perlu terhubung

| Data | Aturan |
| --- | --- |
| Kategori, spesialisasi, dan kuadran | Hubungkan kategori dengan spesialisasi, kuadran, kebijakan brief, dan kuota revisi. |
| Task, brief, dan assignment | Satu identitas task untuk versi brief, referensi, Designer aktif, dan perubahan penugasan. |
| Sesi waktu dan jeda | Simpan awal dan akhir aktivitas, pemohon jeda, keputusan atasan, dan waktu keputusan. |
| Output, review, dan revisi | Nomor versi unik per task. Review dan revisi merujuk versi yang diperiksa. Sumber revisi membedakan permintaan Pengorder Kerja dan revisi internal. |
| Status, diskusi, dan rating | Pisahkan status selesai dari kewajiban rating. Simpan satu percakapan per task dan histori perubahan sejak submit. |

## Skenario uji utama

- Pengiriman ulang setelah koneksi putus tetap menghasilkan satu task.
- Brief yang dikembalikan memakai nomor task yang sama. Penerimaan ulang tidak menggandakan posisi antrean.
- Aksi mulai yang dikirim ulang tidak membuat grup atau timer ganda.
- Atasan menjeda dan Designer melanjutkan. Durasi jeda tidak tercampur dengan kerja aktif.
- Pengorder Kerja hanya dapat membuka hasil setelah review SPV menyetujuinya.
- Revisi internal berulang tidak mengurangi kuota. Revisi tambahan Pengorder Kerja menunggu keputusan SPV.
- Rating yang tertunda menghalangi pengiriman request Design baru. Task lama tetap Selesai.

## Keputusan terbuka

- **Penugasan.** Tegaskan perilaku jika hanya satu kandidat atau tidak ada Designer yang tersedia.
- **Jadwal.** Finalkan pemetaan kuadran, urutan antrean, hitung target, dan wewenang perubahan deadline.
- **Wewenang atasan.** Rinci syarat pembatalan dan penugasan ulang. Manajer mencakup seluruh jenis pekerjaan dan SPV terbatas pada Design.
- **Rincian implementasi.** Tentukan awal siklus revisi baru, efek perubahan kuota pada task berjalan, akses file jaringan, dan sumber metrik Designer. Pemetaan metrik ke Assessment tetap rencana.
