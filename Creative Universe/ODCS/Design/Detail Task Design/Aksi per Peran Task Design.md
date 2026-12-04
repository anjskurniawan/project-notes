# Aksi per Peran Task Design

[[Detail Task Design]]

Tab Actions menampilkan tindakan berdasarkan tahap, peran, dan akses pengguna terhadap task. Tombol pada preview `apps` masih membutuhkan integrasi workflow.

| Tahap | Aktor | Tindakan |
| --- | --- | --- |
| Menunggu pemeriksaan brief | Creative Designer yang ditugaskan | Terima brief, kembalikan dengan alasan, atau minta bantuan SPV bila perlu. |
| Brief belum di-ACC | Pengorder Kerja pada request sendiri | Batalkan langsung tanpa persetujuan Leader. |
| Brief dikembalikan sebelum ACC | Pengorder Kerja | Perbaiki dan kirim ulang brief. |
| Brief sudah di-ACC | Pengorder Kerja | Baca brief yang berlaku. Edit dan pengajuan pemeriksaan ulang tidak tersedia. |
| Dalam antrean | Pengorder Kerja pada task sendiri | Ajukan Urgent Request untuk dipertimbangkan dalam kuadran yang sama. Antrean tetap berjalan sambil menunggu keputusan. |
| Urgent Request masuk | SPV Design atau Manajer Creative sesuai wewenang | Tinjau dampaknya, lalu pilih posisi pengerjaan secara manual dalam kuadran yang sama atau tolak. Opsi setelah task berikutnya mempertahankan task terdepan. Urgent Request biasa hanya mengurutkan ulang task yang masih antre. Task aktif tetap dikerjakan kecuali Leader menyimpan interupsi darurat. Jika SPV mengerjakan task, permintaan tetap masuk kepadanya dan Manajer juga dapat memutuskan. |
| Dalam antrean | Creative Designer yang ditugaskan | Mulai pengerjaan ketika task boleh dimulai. Tindakan ini menyalakan timer produksi. |
| Timer berjalan | Creative Designer yang ditugaskan | Ajukan jeda. Timer tetap berjalan sampai atasan menyetujui permintaan. |
| Permintaan jeda masuk | Atasan yang berwenang | Setujui atau tolak. Timer dijeda saat persetujuan tercatat. |
| Timer berjalan | Atasan yang berwenang | Jeda timer langsung. Catat pelaku dan waktu tindakan. Untuk interupsi karena urgensi yang luar biasa, hanya Leader yang boleh bertindak dan mencatat Urgent Request terkait. |
| Dijeda | Creative Designer yang ditugaskan | Lanjutkan pengerjaan dan nyalakan kembali timer. |
| Dikerjakan atau direvisi | Creative Designer yang ditugaskan | Unggah hasil dan kirim versi untuk review SPV. |
| Menunggu review internal | SPV Design atau Manajer ketika SPV cuti atau sakit | Setujui versi atau minta revisi internal. SPV tetap boleh memberi ACC internal ketika ia sendiri adalah Designer pada task. Setiap pengajuan versi memiliki satu keputusan review yang berlaku. |
| Revisi internal dikirim reviewer | Sistem dan Designer yang ditugaskan | Sistem otomatis menjeda task lain yang sedang aktif pada Designer tersebut. Designer mengerjakan revisi SPV satu per satu. Revisi SPV yang baru masuk menunggu jika revisi internal lain sudah aktif. Designer dapat melanjutkan task yang dijeda setelah revisi internal yang siap dikirim kembali ke SPV. |
| Menunggu review Pengorder Kerja | Pengorder Kerja | Setujui hasil atau minta revisi. |
| Revisi mayor atau revisi melebihi kuota | Hanya Creative Designer yang ditugaskan | Tinjau permintaan lalu pilih **Ajukan Task Baru** untuk keputusan Leader. Lihat [[Revisi Task Design#Pengajuan task baru karena revisi]]. |
| Usulan task baru menunggu keputusan | Manajer Creative Production atau SPV Design | Setujui pembentukan satu task baru yang tertaut dan selesaikan task asal secara otomatis, atau tolak usulan dengan alasan. |
| Sudah masuk antrean atau pengerjaan | Pengorder Kerja pada task sendiri | Ajukan pembatalan untuk persetujuan Leader. |
| Sudah masuk antrean atau pengerjaan | Manajer Creative Production atau SPV Design | Batalkan langsung sesuai wewenang. |
| Pembatalan menunggu keputusan | Manajer Creative Production atau SPV Design | Setujui atau tolak pembatalan. Lihat [[Alur Design ODCS#Pembatalan task Design]]. |
| Target deadline setelah brief di-ACC | Hanya Pengorder pada task sendiri | Ajukan perubahan deadline melalui ODCS. Lihat [[Brief dan Referensi Design#Perubahan target deadline setelah ACC]]. |
| Perubahan deadline menunggu keputusan | Manajer Creative Production atau SPV Design | Tinjau dampak, lalu setujui atau tolak. Target baru berlaku setelah Leader memberi ACC. |
| Selesai dengan rating tertunda | Pengorder Kerja | Beri rating 1–5 bintang. |

SPV yang ditugaskan sebagai Designer mendapat tindakan pelaksana serta tetap memegang tindakan persetujuan internal yang termasuk wewenangnya pada task tersebut. Backend perlu memeriksa ulang status, izin, dan penugasan ketika aksi dijalankan. Jika status berubah sejak halaman dibuka, tampilkan kondisi terbaru dan cegah perubahan ganda. Manajer berwenang menyetujui atau menjeda timer pada semua jenis pekerjaan yang dicakup aturan tersebut. SPV berwenang untuk Design. Alih tugas mengikuti [[Alur Design ODCS#Designer cuti atau sakit]] dan wewenang yang tercatat pada alur Design.
