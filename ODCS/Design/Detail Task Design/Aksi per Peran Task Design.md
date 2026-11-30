# Aksi per Peran Task Design

[[Detail Task Design]]

Tab Actions menampilkan tindakan berdasarkan tahap, peran, dan akses pengguna terhadap task. Tombol pada preview `apps` masih membutuhkan integrasi workflow.

| Tahap | Aktor | Tindakan |
| --- | --- | --- |
| Menunggu pemeriksaan brief | Creative Designer yang ditugaskan | Terima brief, kembalikan dengan alasan, atau minta bantuan SPV bila perlu. |
| Brief dikembalikan | Pengorder Kerja | Perbaiki dan kirim ulang brief. |
| Dalam antrean | Creative Designer yang ditugaskan | Mulai pengerjaan ketika task boleh dimulai. Tindakan ini menyalakan timer produksi. |
| Timer berjalan | Creative Designer yang ditugaskan | Ajukan jeda. Timer tetap berjalan sampai atasan menyetujui permintaan. |
| Permintaan jeda masuk | Atasan yang berwenang | Setujui atau tolak. Timer dijeda saat persetujuan tercatat. |
| Timer berjalan | Atasan yang berwenang | Jeda timer langsung. Catat pelaku dan waktu tindakan. |
| Dijeda | Creative Designer yang ditugaskan | Lanjutkan pengerjaan dan nyalakan kembali timer. |
| Dikerjakan atau direvisi | Creative Designer yang ditugaskan | Unggah hasil dan kirim versi untuk review SPV. |
| Menunggu review SPV | SPV Design | Setujui versi atau minta revisi internal. |
| Menunggu review Pengorder Kerja | Pengorder Kerja | Setujui hasil atau minta revisi. |
| Revisi melebihi kuota | SPV Design | Setujui atau tolak permintaan tambahan. |
| Selesai dengan rating tertunda | Pengorder Kerja | Beri rating 1–5 bintang. |

Backend perlu memeriksa ulang status, izin, dan penugasan ketika aksi dijalankan. Jika status berubah sejak halaman dibuka, tampilkan kondisi terbaru dan cegah perubahan ganda. Manajer berwenang menyetujui atau menjeda timer pada semua jenis pekerjaan yang dicakup aturan tersebut. SPV berwenang untuk Design. Tetapkan aturan alih tugas, pembatalan, dan perpanjangan target.
