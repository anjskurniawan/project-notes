# Detail Task Design

[[Alur Design ODCS]]

Detail Task Design adalah tempat Pengorder Kerja, Creative Designer, dan SPV Design melihat satu pekerjaan setelah request dikirim. Di `apps`, detail ini muncul saat pengguna memilih task di All Tasks. Delapan tab berikut sudah ada di prototipe. Data, sebagian besar tindakan, dan integrasi workflow masih berupa preview.

## Setelah request dikirim

1. Backend menyimpan request, menerbitkan nomor task, dan memberi tahu Creative Designer yang ditugaskan bahwa brief perlu diperiksa. Pengorder Kerja menerima toast keberhasilan setelah request benar-benar tersimpan.
2. Creative Designer membaca brief dan referensi. Jika lengkap, ia menerima brief dan sistem otomatis memasukkan task ke antrean. Jika belum lengkap, ia mengembalikan brief dengan alasan. Pengorder Kerja memperbaiki dan mengirim ulang brief pada task yang sama.
3. Grup diskusi aktif saat brief di-ACC. Saat Creative Designer mulai bekerja, sistem mulai mencatat waktu produksi. Designer dapat meminta jeda untuk disetujui atasan. Atasan yang berwenang dapat menjeda langsung, lalu Designer yang ditugaskan melanjutkan pekerjaan.
4. Creative Designer mengirim versi hasil ke SPV Design. Pengorder Kerja menerima hasil setelah lolos review SPV. Jika diminta revisi, versi berikutnya juga melewati review SPV.
5. Setelah persetujuan Pengorder Kerja dan verifikasi serah terima, task selesai. Rating 1–5 bintang tetap wajib dan ditagih sebelum request Design berikutnya jika belum diisi. Jika task asal ditutup otomatis saat task baru karena revisi terbentuk, rating diisi sekali setelah task baru selesai. Kedua task yang tertaut menampilkan nilai yang sama.

## Tab detail task

- [[Info Task Design]] — identitas, status, kategori, peserta, prioritas, dan deadline.
- [[Brief Task Design]] — baca brief, referensi, pengembalian, dan versi perubahan.
- [[Output Task Design]] — versi hasil berupa file, tautan web, atau referensi file jaringan.
- [[Revisi Task Design]] — riwayat revisi, kuota Pengorder Kerja, dan keputusan SPV.
- [[Diskusi Task Design]] — percakapan yang aktif sejak ACC brief.
- [[Audit Waktu Task Design]] — waktu produksi, revisi, dan pengukuran hambatan.
- [[Riwayat Task Design]] — histori sejak request dikirim hingga ditutup.
- [[Aksi per Peran Task Design]] — tindakan yang tersedia menurut tahap dan penugasan.

## Umpan balik

- [[Notifikasi dan Toast Task Design]] — pemberitahuan lintas pengguna dan konfirmasi setelah tindakan.

Referensi lokal: `C:/laragon/www/apps/frontend/src/features/odcs/components/task-detail-panel/task-detail-panel.tsx`, `components/all-tasks-preview`, dan `documentation/sub-apps/odcs/INTERFACE.md`. Alur Design ODCS tetap menjadi rujukan urutan produksi. Rancangan data di subcatatan menjadi rujukan saat menyusun tabel ODCS.
