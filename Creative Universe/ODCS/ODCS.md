# ODCS

[[Creative Universe]]

**One Dashboard Creative System** adalah Sub App untuk mengajukan, mengerjakan, dan melacak pekerjaan Creative. Semua pekerjaan dimulai dari **New Request**. Pengorder Kerja memilih **Design** atau **Produksi Video dan Foto**, lalu mengikuti brief dan proses yang sesuai. Pada jalur produksi, pilih jenis hasil **Video** atau **Foto**.

## Pedoman proses

- Desain mengikuti **SOP.DSI.CRP.02 Rev.00 Pembuatan Desain**.
- Video mengikuti **SOP.DSI.CRP.01 Rev.00 Pembuatan Video**.

Kedua SOP berlaku 8 Juni 2026. Spesifikasi aplikasi mengikuti urutan proses dan peran penanggung jawab pada SOP masing-masing. Rincian aplikasi seperti antrean, kapasitas, timer, dan notifikasi mendukung proses tersebut.

## Navigasi ODCS

- Pembagian Tampilan ODCS di folder Tampilan — akses ke Request, Design, serta Produksi Video dan Foto.
- [[Alur Design ODCS]] — spesifikasi Design dan jalan masuk ke catatan pengajuan serta detail task.
- [[Tabel ODCS]] — rancangan data untuk tugas, produksi, dan histori.
- [[Produksi Video dan Foto]] — indeks alur produksi, jadwal, kuota Video, dan penyerahan hasil.

## Peta alur

| Jalur | Cara masuk dan pengerjaan | Review dan penyelesaian |
| --- | --- | --- |
| Design | Pengorder Kerja memilih kategori atau spesialisasi, menentukan Designer yang cocok, lalu mengirim brief. Designer memeriksa brief. Setelah brief di-ACC, task otomatis masuk antrean dan chat task aktif. Mulai pengerjaan menyalakan timer. | Setiap versi hasil melewati SPV Design sebelum sampai ke Pengorder Kerja. Revisi mengikuti kuota kategori. Setelah hasil disetujui, ikuti keputusan cetak dan verifikasi serah terima untuk menyelesaikan task. Rating 1–5 bintang wajib dan harus dilengkapi sebelum request Design baru dikirim. Untuk revisi yang dilanjutkan sebagai task baru, satu rating diisi setelah task baru selesai dan ditampilkan pada task asal serta task baru. |
| Video | Pengorder mengajukan tujuan, durasi, konsep awal, dan platform. Pengorder dan Manajer menyetujui brief. Scriptwriter menyiapkan timeline dan naskah, Manajer menetapkan prioritas, tim menjalankan shooting, lalu Editor mengedit. | Manajer Creative Production me-review hasil. Video final diserahterimakan dan status pekerjaan diperbarui sesuai SOP. Manajer memastikan unggahan dan memantau hasil. Rincian tahap dan lead time mengikuti [[Workflow Produksi Video dan Foto#Alur utama Video sesuai SOP]]. |
| Foto | Pengorder Kerja menyampaikan kebutuhan foto produk atau model. Tim menyiapkan moodboard, Pengorder Kerja memberi ACC, lalu tim menjadwalkan sesi foto. | Tim menyerahkan hasil foto. ODCS menandai Selesai setelah Pengorder mengonfirmasi penerimaan. Lihat [[Workflow Produksi Video dan Foto#Foto mandiri di ODCS]]. |

## Data dan hubungan antarmodul

- **Design.** Gunakan kategori yang sama dengan spesialisasi untuk mencocokkan Designer. Matriks kuadran menjadi acuan prioritas. Catat tanggal permintaan dan target secara terpisah. Simpan brief, output, review, revisi, timer, dan rating berdasarkan identitas task.
- **Produksi Video dan Foto.** Kalender shooting dan foto dapat membaca agenda dari dua jenis pekerjaan. Untuk Video, referensi mencatat kuota bulanan per akun, tanggal publikasi, dan distribusi. Foto mempertahankan moodboard serta hasil pemotretan.
- **Percakapan dan notifikasi.** Pada Design, Designer dan Pengorder Kerja dapat berdiskusi sejak brief di-ACC. Leader yang berwenang membaca sebagai pengawas. Peristiwa task memberi umpan balik melalui toast dan Pusat Notifikasi. Chat dan notifikasi Video mengikuti [[Operasional ODCS Video#Komunikasi dan data]].
- **Arsip dan laporan.** Riwayat task mempertahankan keputusan, versi hasil, dan penugasan. Audit waktu membedakan sesi kerja dari waktu menunggu. Riwayat ODCS menjadi bukti pendukung Assessment dan Report Bulanan sesuai [[Bukti Pekerjaan ODCS untuk Assessment]].

## Keputusan terbuka

| Jalur | Detail yang perlu ditetapkan |
| --- | --- |
| Design | Alur utama sudah ditetapkan untuk blueprint. Nilai konfigurasi kategori dapat diisi saat web sudah production. Detail implementasi dan validasi pilot mengikuti [[Alur Design ODCS#Kesiapan ODCS Design]]. |
| Video | Alur dan PIC utama mengikuti SOP. Pemetaan role dan PIC mengikuti [[Peran dan Penugasan Video]]. Status dan aksi portal dirinci pada [[Workflow Produksi Video dan Foto#Status dan aksi Video di ODCS]]. Blueprint Video sudah lengkap. Konfigurasi dan skenario pilot dicatat di [[Operasional ODCS Video]]. |
| Foto | Alur utama mengikuti referensi REQ FOTO dan [[Workflow Produksi Video dan Foto#Foto mandiri di ODCS]]. Kebijakan kuota Foto dapat ditetapkan saat operasional. |

Perbandingan aplikasi terdahulu ODDS dan prototipe ODCS tersimpan di folder Draft dengan judul Review Fondasi ODCS.

## Kesesuaian blueprint dengan SOP

- **Design rutin.** Tahap utama sudah sejalan dengan SOP Desain bagian 8 langkah 1–10. Pemilihan tanggal otomatis atau manual tetap diikuti kesepakatan due date sebelum antrean. Revisi internal masuk SLA sampai versi pertama yang lolos SPV diserahkan, sedangkan revisi Pengorder dicatat di luar SLA awal. Setelah ACC Pengorder, verifikasi softfile berlaku untuk hasil digital. Jalur cetak melalui General Affairs hanya berlaku bila diperlukan.
- **Detail Design yang perlu diselaraskan.** SOP bagian 5.1 memakai Q1–Q3 untuk ODDS. Q4 disepakati sebagai tambahan ODCS untuk Side Job dan request keperluan pribadi. Pemetaan kategori lain ke Q1–Q3 tetap perlu dicocokkan dengan SOP. SOP bagian 5.2 mengatur jalur client eksternal melalui Sales Souvenir dan prioritas khusus Doran Souvenir. Di ODCS, izin membuat task sendiri dan mencatat ACC client melekat saat Manajer atau SPV Design menetapkan kategori Design yang menangani client eksternal pada Designer. Pencatatan di portal dapat berjalan tanpa menunggu input Sales Souvenir. Big Project dari arahan CEO termasuk cakupan SOP bagian 3. Manajer Creative Production atau SPV Design membuat dan mengelola Big Project langsung di ODCS Design dengan milestone yang dapat disesuaikan. Lihat [[Alur Design ODCS#Big Project arahan CEO]]. Tahap review Pengorder maksimal 1×24 jam setelah file diterima sesuai bagian 8 langkah 6. Saat task menunggu keputusan Pengorder, Designer langsung melanjutkan task berikutnya yang siap di antrean. Batas review tidak memblokir kapasitas Designer dan tidak menghasilkan ACC otomatis. SOP menetapkan review oleh Leader. SPV yang menjadi Designer dapat memberi ACC internal pada versinya sendiri sesuai kebijakan ODCS. Jika SPV cuti atau sakit, Manajer dapat mengambil review tanpa menutup akses SPV.
- **Video.** Peta proses mengikuti SOP Video bagian 8, termasuk penetapan prioritas dan review oleh Manajer. Di ODCS, produksi selesai saat serah terima final pada langkah 8. Unggahan dan monitoring mengikuti langkah 9. Revisi Manajer kembali ke Editor. Revisi Pengorder setelah ACC Manajer kembali ke produksi dari langkah 5 sesuai tabel langkah 7. Perbedaan jalur pada diagram dicatat di [[Workflow Produksi Video dan Foto#Jalur revisi Video]].
- **Foto.** SOP Video mencakup kegiatan foto bila menjadi bagian produksi video. Alur Foto mandiri di blueprint menggunakan referensi operasional REQ FOTO untuk pengajuan, moodboard, ACC, jadwal, progres, dan tautan hasil.
- Pemeriksaan ini membandingkan dokumen blueprint dengan SOP. Rincian status atau perilaku aplikasi yang berjalan belum diuji.
