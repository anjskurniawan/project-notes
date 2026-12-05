# PRD Creative Universe

[[Creative Universe]] · [[ERD Creative Universe]] · [[Skenario Uji Lintas Modul]]

| Informasi | Isi |
| --- | --- |
| Produk | Portal internal Creative Universe untuk PT Doran Sukses Indonesia |
| Versi dokumen | 0.1 · 5 Desember 2026 |
| Status | Blueprint produk untuk review |
| Cakupan | Fondasi Portal, Main App, ODCS, Creative Space, Retail Store, dan Form |
| Acuan | Aturan pada catatan modul dan SOP yang dipakai pada modul terkait |
| Migrasi | [[Pemetaan Database Lama Creative Universe]] |

## Tujuan produk

Satukan akses untuk meminta pekerjaan Creative, mengikuti progres, menyelesaikan review, dan menelusuri hasilnya. Tim Creative mendapat antrean yang dapat dijelaskan, pembagian wewenang yang jelas, serta riwayat yang dapat ditelusuri. Portal juga mendukung penilaian tim, pelacakan KV dan pembukaan cabang, serta pengumpulan respons Form.

Keberhasilan produk dilihat dari pekerjaan yang bisa ditelusuri dari pengajuan hingga hasil, keputusan yang tercatat dengan pelaku dan waktu, serta status dan laporan yang cocok dengan kejadian sumber. Target angka adopsi dan performa dapat ditentukan setelah baseline operasional tersedia.

## Pengguna dan cakupan akses

| Aktor | Kebutuhan utama |
| --- | --- |
| User atau Pengorder Kerja | Masuk melalui Doran, mengajukan pekerjaan yang diizinkan, melihat tugas sendiri, memberi review, menerima hasil, dan memberi rating bila berlaku. |
| Creative Agent | Menangani pekerjaan yang ditugaskan sesuai peran dan spesialisasi, melihat progres, serta membuka rapor sesuai izin. Designer dan PIC produksi memiliki aksi yang berbeda. |
| SPV Design | Menangani pengawasan Design, review, keputusan yang didelegasikan, dan penilaian Designer. Memiliki akses lihat Retail sesuai aturan modul. Cakupan ODCS SPV Design berada di Design. |
| Manajer Creative Production | Mengelola proses dan prioritas Creative, menyetujui produksi Video, menerbitkan Assessment, serta mengelola penugasan KV, CC, dan Store Branding. |
| Admin | Mengelola akun dan operasi sistem sesuai wewenang. Pengelolaan rutin Creative mengikuti hierarki Manajer dan SPV. |
| User dengan izin Assessment HRD | Mengisi bagian HRD sesuai izin tambahan per akun. Home mengikuti peran utamanya. |
| CEO dan pihak luar | CEO memberi ACC KV di luar portal. PIC vendor dicatat sebagai kontak. Responden luar bisa mengisi Form yang diterbitkan dalam mode Tanpa login. |

Peran di atas dapat memiliki tanggung jawab tambahan pada satu objek, seperti Designer yang ditugaskan, CC, atau PIC produksi. Hak akses diperiksa berdasarkan peran, izin tambahan, penugasan, dan keadaan objek. Rinciannya ada di [[Peran dan Hak Akses]].

## Kebutuhan fungsional

### Fondasi Portal dan Main App

| ID | Kebutuhan | Penerimaan |
| --- | --- | --- |
| FND-01 | Login pengguna melalui Doran dan jalur Admin lokal sesuai aturan akun, melalui satu pintu masuk. | Sistem memilih sumber login. Pengguna melihat Home sesuai peran yang berlaku. |
| FND-02 | Jalankan onboarding berdasarkan pilihan divisi. Pengguna non-Creative masuk setelah setup. Pemohon Creative menunggu keputusan pihak yang berwenang. | Halaman tunggu meminta pengguna menghubungi Leader. Persetujuan membuka Home tanpa refresh manual. Penolakan menghapus record pendaftaran awal dan mengarahkan ke login untuk memulai ulang. |
| FND-03 | Kelola profil, sesi perangkat, akses, perubahan divisi, dan resign sesuai hierarki. | Batas awal empat perangkat. Pengguna dapat melihat nama perangkat dan terakhir aktif. Resign efektif mengakhiri akses dan sesi. Batas usia total sesi mengikuti keputusan teknis. |
| MAIN-01 | Home mengarahkan pengguna ke modul dan tindakan yang boleh diakses. Dashboard Admin dan Pimpinan memuat ringkasan sesuai perannya. | Home, navigasi, dashboard, dan tautan langsung memakai cakupan izin yang sama. |
| MAIN-02 | Sediakan chat langsung, grup tugas ODCS Design, percakapan tiket biasa, dan notifikasi portal. | Satu grup dibuat setelah ACC brief, notifikasi yang diulang tetap satu per penerima, dan tujuan memeriksa izin terbaru. |
| MAIN-03 | Sediakan Help and Support untuk tiket biasa dan kendala login. | Tiket biasa masuk ke antrean bersama dengan satu penanggung jawab aktif. Tiket login dapat dibuat tanpa sesi, mencatat email dan WhatsApp, serta masuk ke Admin untuk tindak lanjut. |

Acuan [[Autentikasi dan Sesi]], [[Pengelolaan Akun]], [[Main App]], [[Help and Support]], dan [[Pemicu Notifikasi Lintas Modul]].

### ODCS Design

| ID | Kebutuhan | Penerimaan |
| --- | --- | --- |
| DES-01 | Pengorder memilih kategori dan Designer yang cocok, mengirim brief, lalu memilih deadline otomatis atau manual. | Estimasi kedua mode memperhitungkan brief yang sedang diperiksa. Kuota kerja baru dialokasikan setelah brief di-ACC dan masuk antrean. |
| DES-02 | Kelola antrean berdasar kuadran dan urutan yang disepakati. Hitung kapasitas kerja dari kalender dan SLA per kategori. | Senin–Jumat 7 jam efektif dan Sabtu 5 jam, dengan istirahat fleksibel. Hari libur berkapasitas nol. Tanggal manual yang tidak layak tidak dapat dipilih. |
| DES-03 | Mulai SLA saat Designer mulai pengerjaan. Simpan review SPV dan penyerahan versi. | Revisi SPV masuk SLA awal sampai versi pertama yang lolos diserahkan ke Pengorder. Revisi klien sesudah itu berada di luar SLA awal. |
| DES-04 | Sediakan keputusan Urgent Request, pembatalan, dan reassign sesuai wewenang. | Urgent biasa mengatur urutan pada kuadran yang sama. Hanya Leader berwenang dapat menginterupsi tugas aktif. Histori mencatat dampak tanpa menggeser deadline tugas terdampak karena urgent. Reassign aktif karena cuti atau sakit menghitung SLA penuh dari mulai kerja Designer pengganti. |
| DES-05 | Tangani revisi, serah terima, dan rating. Cetak hanya bila dibutuhkan. | Revisi minor dalam kuota memakai tugas yang sama. Revisi mayor atau kuota habis menjadi calon tugas baru yang perlu ACC Leader. Tugas asal selesai saat pengganti terbentuk. Satu rating tampil pada kedua tugas dan keduanya dihitung di rekap. |
| DES-06 | Dukung tugas eksternal oleh Designer berizin khusus dan Big Project arahan CEO di ODCS. | Hak tugas eksternal mengikuti kategori Designer. Manajer atau SPV membuat Big Project dengan milestone yang dapat disesuaikan. |

Acuan [[Alur Design ODCS]], [[Matriks Kuadran Design]], dan [[Revisi Task Design]]. Alur utama mengikuti SOP.DSI.CRP.02 Rev.00.

### ODCS Video dan Foto

| ID | Kebutuhan | Penerimaan |
| --- | --- | --- |
| PRO-01 | Video mengikuti brief, ACC Pengorder dan Manajer, prioritas, produksi, review, dan serah terima. | Rekam ACC dari kedua pihak pada versi brief yang sama. Hak menulis mengikuti PIC dan tahap. Review hasil oleh Manajer mendahului tindak lanjut Pengorder. |
| PRO-02 | Kelola kalender shooting dan pemotretan, alokasi kuota Video bila aktif, serta catatan publikasi bila berlaku. | Satu agenda dapat terhubung ke beberapa tugas. Kuota baru teralokasi saat produksi disahkan. Status publikasi tercatat terpisah dari penyelesaian produksi. |
| PRO-03 | Foto memakai brief, moodboard, ACC Pengorder, agenda pemotretan, dan serah terima. | Pengorder dapat meninjau moodboard miliknya. Simpan versi dan feedback serta riwayat sesi dan hasil. |

Acuan [[Workflow Produksi Video dan Foto]], [[Peran dan Penugasan Video]], dan [[Kuota Video per Akun]]. Video mengikuti SOP.DSI.CRP.01 Rev.00.

### Creative Space

| ID | Kebutuhan | Penerimaan |
| --- | --- | --- |
| CSP-01 | Sediakan direktori, profil kerja, dan histori keanggotaan. | Anggota yang keluar dan kembali dapat ditelusuri melalui rentang keanggotaan pada identitas yang sama. |
| CSP-02 | Sediakan Assessment bulanan, pembagian bagian penilaian, penerbitan, dan koreksi. | SPV mengisi penilaian Designer. Manajer menilai peran lain dan memiliki wewenang koreksi sesuai aturan. Bagian HRD mengikuti izin. Hanya Manajer menerbitkan rapor. |
| CSP-03 | Tampilkan rapor sesuai izin, gunakan bukti ODCS, dan pertahankan versi terbit. | Izin ringkasan, detail, dan PDF diperiksa terpisah. Perubahan tugas setelah terbit tetap dapat ditelusuri di ODCS. Rapor memakai bukti dari versi terbit. |

Acuan [[Assessment Bulanan Creative]], [[Bukti Pekerjaan ODCS untuk Assessment]], dan [[Report Bulanan Creative]].

### Retail Store

| ID | Kebutuhan | Penerimaan |
| --- | --- | --- |
| RTL-01 | Manajer membuat tugas KV, wajib memilih vendor, menetapkan satu atau lebih Designer, dan mengelola CC. | CC dapat membuka tugas terkait dengan akses baca. PIC vendor opsional sebagai kontak. |
| RTL-02 | Lacak ACC Draft, Proses Design, Approve Design, Kirim Email, dan pembatalan. | CEO memeriksa di luar portal. Leader berwenang mencatat perubahan status, versi yang disetujui, waktu kirim aktual, atau alasan batal. |
| RTL-03 | Manajer mengelola data cabang, jadwal, dan progres Store Branding. | Cabang punya ID stabil, dapat memiliki beberapa tugas KV dan agenda. Manajer, SPV, dan akun yang diberi izin dapat melihat timeline. Perubahan jadwal toko tidak otomatis mengubah deadline KV. |
| RTL-04 | Sediakan laporan performa KV untuk Manajer, SPV, dan akun yang mendapat izin dari Manajer. | Ketepatan waktu memakai deadline terbaru, histori menyimpan perubahan, dan tugas batal tampil terpisah dari angka tepat waktu atau terlambat. |

Acuan [[Alur Tugas KV Retail]], [[Branding dan Timeline Toko]], dan [[Ringkasan Performa KV Retail]].

### Form

| ID | Kebutuhan | Penerimaan |
| --- | --- | --- |
| FRM-01 | Admin, Manajer, dan SPV membuat Form dengan pertanyaan, aturan wajib, logika, preview, serta penerbitan versi. | Preview tidak mencatat respons. Perubahan versi terbit menjaga konteks pertanyaan untuk respons lama. |
| FRM-02 | Pembuat memilih mode Wajib login atau Tanpa login. Nama, email, dan pertanyaan lain dapat diwajibkan, dijadikan opsional, atau tidak dimasukkan. | Mode wajib login menerima satu respons per akun per Form. Mode tanpa login dapat dibuka lewat tautan Form yang masih menerima respons. |
| FRM-03 | Sediakan opsi edit jawaban setelah dikirim. | Jika opsi aktif, edit memperbarui respons yang sama. Hak akses Form wajib login mengikuti akun pemilik respons. Rancangan awal untuk mode tanpa login memakai tautan edit pribadi. |
| FRM-04 | Pisahkan akses mengisi, mengedit draft, membaca respons, dan ekspor. | Daftar respons dan rancangan ekspor CSV tersedia bagi pengelola yang berizin. Pengisian tidak memberi izin membaca respons lain. |

Acuan [[Form]], [[Pembuatan dan Penerbitan Form]], dan [[Respons dan Akses Form]].

## Aturan lintas produk

| Bidang | Kebutuhan dan verifikasi |
| --- | --- |
| Akses dan privasi | Periksa izin di server pada halaman, aksi, daftar, file, dan ekspor. Cek izin terbaru saat tautan notifikasi dibuka. Batasi data sensitif pada antarmuka yang membutuhkannya. |
| Konsistensi | Tahan aksi bersamaan dan percobaan ulang agar penugasan, chat, alokasi kuota, publikasi, dan pengiriman respons tetap tunggal sesuai aturan sumber. |
| Histori | Simpan aktor, waktu, dan alasan pada keputusan yang perlu diaudit. Simpan versi hasil dan bukti yang digunakan pada review atau penerbitan. |
| Waktu dan kapasitas | Gunakan zona waktu portal yang konsisten. Pertahankan tanggal target, kejadian aktual, dan cap waktu pencatatan bila keduanya berbeda. |
| Penanganan gagal | Gangguan sinyal notifikasi tidak membatalkan aksi yang sudah tersimpan. Siapkan pesan dan pemulihan agar pengguna dapat mengetahui apakah tindakan berhasil. |
| Operasional | Verifikasi batas runtime dan penyimpanan, HTTPS, worker, pencadangan, serta pemulihan di lingkungan tujuan. Lihat [[Spesifikasi Teknis dan Deployment]]. |

## Migrasi dan penerimaan

- Arahkan data lama ke model baru melalui pemetaan identitas, status, cabang, dan referensi berkas. Data tanpa bukti cukup masuk daftar pengecualian. Gunakan [[Pemetaan Database Lama Creative Universe]] untuk inventaris dan verifikasi impor.
- Cakupan produk memuat seluruh modul. Rancangan urutan rilis adalah Fondasi dan Main App sebagai dependensi, lalu pilot satu alur ujung ke ujung seperti ODCS Design. Urutan dan cakupan produksi masih perlu ditetapkan.
- Penerimaan memakai [[Skenario Uji Akun dan Akses]] dan [[Skenario Uji Lintas Modul]], dengan bukti layar, hasil data, dan pemeriksaan izin. Pengujian aplikasi dilakukan pada lingkungan yang dituju.

## Keputusan yang masih terbuka

| Keputusan | Waktu penetapan |
| --- | --- |
| Cakupan rilis, pilot, dan data lama yang dibawa ke produksi | Sebelum penjadwalan rilis atau uji migrasi produksi. |
| Kontrak identitas Doran, hosting, kapasitas file, serta operasi worker dan pemulihan | Saat merinci integrasi dan lingkungan target. |
| Angka SLA dan kuota per kategori atau akun, serta kalender khusus | Melalui konfigurasi operasional berdasarkan kebijakan modul. |
| Periode pembanding Retail, retensi dan notifikasi respons Form, serta format unggahan lanjutan | Saat lingkup masing-masing fitur ditetapkan. |

Jenis aksi, izin, dan urutan kerja yang lebih rinci mengikuti catatan modul pemilik. [[ERD Creative Universe]] menyediakan relasi data lintas modul.
