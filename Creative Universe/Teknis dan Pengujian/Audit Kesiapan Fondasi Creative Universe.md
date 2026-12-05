# Audit Kesiapan Fondasi Creative Universe

[[Teknis dan Pengujian]]

Audit ini memeriksa cakupan modul, sambungan antarcatatan, keputusan terbuka, dan keberadaan rancangan tabel. Inventaris sebelum audit berisi 106 catatan aktif dan 38 catatan tabel. Kesiapan dinilai per alur dengan bukti yang dapat diperiksa. Audit dokumentasi ini belum membuktikan perilaku aplikasi, hasil migrasi, atau kemampuan hosting.

## Tinjauan blueprint setelah pembahasan modul

| Area | Acuan untuk review blueprint |
| --- | --- |
| Fondasi dan Main App | Cocokkan sesi, peran, dan izin per objek dengan tiap pintu masuk Home, notifikasi, dan tautan. Form yang dibuka tanpa login mengikuti mode pengisian. Lihat [[Peran dan Hak Akses]] dan [[Struktur Portal dan Modul]]. |
| ODCS | Gunakan [[Alur Design ODCS]] serta [[Workflow Produksi Video dan Foto]] untuk menelusuri penugasan, review, penyerahan, dan histori. Rancangan relasi dan aturan simpan tersedia di [[Tabel ODCS]]. |
| Creative Space | Gunakan [[Assessment Bulanan Creative]] untuk penilaian. Definisi data kerja ODCS yang dipakai untuk penilaian perlu ditelusuri hingga sumber dan contoh hasilnya. |
| Retail Store | Hak kelola, status KV, akses CC, aturan vendor, deadline laporan, dan timeline cabang sudah dicatat di [[Retail Store]]. Gunakan keputusan di catatan tersebut saat meninjau riwayat deadline dan akses baca. |
| Form | Mode login per formulir, satu respons per akun pada mode wajib login, pertanyaan yang dapat dikonfigurasi, dan opsi edit tercatat di [[Form]]. [[Tabel Form]] merinci relasi, versi, izin, dan keunikan respons. |

[[Pemicu Notifikasi Lintas Modul]] merinci peristiwa, penerima, tujuan, dan aturan ketika izin dicabut. [[Skenario Uji Lintas Modul]] memuat data awal, tindakan, serta hasil yang diharapkan. Keduanya masih rancangan. Kontrak IT Doran, kesiapan lingkungan tujuan, dan hasil uji aplikasi perlu diverifikasi saat pekerjaan terkait dijadwalkan.

### Pemetaan data aplikasi lama

Lihat [[Pemetaan Database Lama Creative Universe]] untuk inventaris salinan SQL 5 Desember 2026 dan cakupan yang bisa dipetakan.

Database lama yang akan disediakan menjadi sumber untuk menilai data yang bisa dibawa ke blueprint baru. Tentukan modul, cakupan, dan kebutuhan arsip berdasarkan isi salinan database. Mulai dengan inventaris tabel, relasi, status, jumlah baris, dan referensi berkas. Susun pemetaan kolom, ID lama ke ID baru, serta kebutuhan peninjauan manual.

Pada KV Retail, petakan label status lama ke alur baru dan hubungkan tugas ke cabang yang identitasnya dapat diverifikasi. Status lama tidak cukup untuk menetapkan versi yang disetujui CEO atau waktu pengiriman aktual tanpa bukti. Berkas yang disimpan di luar database perlu dicocokkan dengan salinan penyimpanannya. Data yang tidak bisa dipastikan tetap ditandai untuk review.

Sebelum pemindahan, jalankan uji impor pada database terpisah. Cocokkan jumlah data, relasi, histori, dan sampel tugas aktif. Pastikan percobaan ulang tidak membuat data ganda. Database sumber dipakai sebagai salinan baca saja untuk tahap pemetaan.

## Audit spesifikasi aplikasi · 26 November 2026

Audit mencakup spesifikasi aktif Creative Universe di Obsidian. Inventaris memuat 151 catatan, termasuk 38 catatan tabel dan 31 komponen tampilan Main App. Pemeriksaan struktur menemukan 269 tautan internal tanpa tujuan yang hilang. Pemeriksaan isi menelusuri alur utama, hak akses, skema, dan cakupan skenario uji. Kesiapan di sini berlaku pada dokumentasi rancangan.

### Kesiapan per bagian

| Area | Yang sudah dapat dijadikan acuan | Yang masih perlu ditetapkan sebelum implementasi area |
| --- | --- | --- |
| Fondasi Portal | Login Doran dan jalur lokal punya batas terpisah. Pemohon Creative perlu persetujuan dan role; Admin menetapkan Manajer atau SPV. HRD adalah izin tambahan. | Kontrak identitas dan status akun dari IT, kebijakan sesi yang dipilih, perubahan role atau pelepasan slot, serta konsekuensi pindah dan kembali bergabung. |
| Main App dan Tampilan | Home mengikuti role utama; User dengan Assessment HRD tetap memakai Home User. Hak chat, antrean bersama dengan satu petugas aktif, dan batas kedua dashboard sudah punya dasar. Delapan catatan view dan katalog 31 komponen tersedia sebagai draf. | Tutup keputusan per view tentang isi, aksi, izin, keadaan gagal, dan tujuan navigasi. Rinci pengalihan dan pembukaan ulang tiket, status arsip, serta daftar pemicu notifikasi per modul. |
| ODCS Design | Jalur brief, antrean, timer Designer, persetujuan jeda, review SPV, review Pengorder Kerja, revisi, selesai, dan rating sudah dapat ditelusuri. | Finalkan aturan nol atau satu kandidat, pemetaan kuadran dan hitung target, pembatalan atau alih tugas, dan awal siklus revisi. Buat spesifikasi tabel untuk task, assignment, output, review, timer, rating, dan histori. |
| ODCS Video dan Foto | Jalur pengajuan dibedakan menurut jenis hasil. Kalender produksi dapat dipakai bersama. Video sosial media punya jalur PIC, dan Foto punya moodboard serta ACC. | Pisahkan PIC Sosial Media, PIC Request, hingga PIC Produksi serta hak per tahap. Putuskan kapan kuota terpakai dan bulan acuan, pemicu H+1, penanganan jadwal bentrok, penyelesaian Video internal dan Foto, serta klasifikasi performa H+2/H+3. |
| Creative Space | Pembagian penilai, penerbitan oleh Manajer, dan formula penilaian sudah tercatat. Kandidat metrik ODCS masih rencana. | Finalkan izin rincian dan PDF, akses histori anggota keluar, syarat data cukup untuk periode parsial, dan penyimpanan versi hasil ketika rapor diterbitkan ulang. |
| Retail Store | Branding menjadi sumber daftar toko. Tugas KV dapat membuat toko baru otomatis, dan histori diakses per toko. Skema awal tersedia. | Finalkan kunci identitas cabang, aktor dan urutan ACC/status KV, peran vendor, tenggat penilaian, serta izin mengubah tanggal buka dan tahap Branding. |
| Form | Pembuatan, logika bercabang, preview, penerbitan versi, dan respons sudah punya alur. Respons lama merujuk versi yang diisi. | Tetapkan kebijakan penerbit dan pengelola, internal atau publik, anonim, pengiriman berulang, ekspor dan retensi. Definisikan perilaku saat versi berubah ketika pengguna sedang mengisi, lalu turunkan tabel dan skenario uji. |
| Teknis, data, dan pengujian | Ada rancangan stack, panduan deployment, katalog tabel, skenario akun/akses, dan skenario lokal per fitur. | Konfirmasi lingkungan target, pemulihan dan backup, serta kontrak API per alur. Tambahkan daftar skenario lintas modul yang dapat diulang dengan data awal, aktor, hasil UI, dan hasil tersimpan. |

### Temuan lintas catatan

| Temuan | Dampak | Bukti penutupan |
| --- | --- | --- |
| Histori keanggotaan belum punya bentuk yang konsisten. | Review profil mengusulkan satu identitas dengan beberapa rentang masuk dan keluar, sedangkan creative_profiles hanya memuat joined_at dan ended_at untuk profil. Assessment bulan parsial membutuhkan riwayat rentang yang akurat. | Sepakati model rentang, sumber tanggal efektif, dan hasil uji anggota keluar lalu masuk kembali. Acuan: Profil Anggota Divisi Creative, creative_profiles, Assessment Bulanan Creative. |
| Pembukaan grup Design sudah didefinisikan sebelum relasi task tersedia. | conversations mencatat odcs_task_id unik, tetapi relasi fisik menunggu tabel ODCS. ACC brief membuka satu grup. Aksi mulai menyalakan satu timer. Pastikan keduanya tetap tunggal jika permintaan diulang atau terputus. | Tentukan identitas task, cara memastikan aksi dapat diulang, serta hasil jika salah satu bagian gagal. Uji alih Designer dan akses arsip. Acuan: Alur Design ODCS, conversations, Percakapan Langsung dan Grup Task. |
| Keputusan dan usulan masih bercampur pada beberapa acuan. | Pusat Notifikasi membahas detail baca dan Pusher sebagai usulan, sedangkan Skenario Uji Akun dan Akses sudah mencantumkan kegagalan Pusher sebagai hasil uji yang diharapkan. Audit lama juga masih menanyakan hak chat dan jeda Design yang kini punya dasar. | Jadikan skenario yang bergantung pada usulan sebagai kandidat sampai keputusan dikunci. Tautkan tiap tes ke aturan versinya. Acuan: Pusat Notifikasi, Skenario Uji Akun dan Akses, Peran dan Hak Akses. |
| Peristiwa lintas fitur belum memiliki pemetaan lengkap. | Main App menerima efek dari aksi onboarding, task, Retail, publikasi rapor, Form, dan tiket. Penerima, akses ketika tujuan dibuka, dan efek saat pengiriman diulang belum seragam. | Buat satu matriks pemilik peristiwa, pemicu, penerima, tujuan, kunci duplikat, dan respons saat akses dicabut. Jadikan modul sumber rujukan status. |
| Katalog belum memiliki kelompok tabel ODCS dan Form. | Alur sudah menyebut kebutuhan data, tetapi relasi, keunikan, penyimpanan versi, dan kontrak pengiriman ulang belum lengkap. | Tambah catatan tabel setelah status, wewenang, dan aturan versi disepakati. Uji request ganda, kuota tersisa satu, dan pengisian Form versi lama. |
| Histori hasil terbit dan pengukuran perlu contoh data konkret. | Creative Space membedakan nol dan nilai kosong. Retail membedakan jadwal pembukaan, deadline KV, dan realisasi. Data tanpa baseline bisa menghasilkan angka yang keliru. | Tetapkan sumber nilai dan tanggal pembanding. Uji rapor dikoreksi, anggota aktif sebagian bulan, deadline KV berubah, serta toko pindah bulan pembukaan. |

### Prioritas yang diusulkan

1. **Sebelum memilih implementasi pertama.** Tentukan batas satu alur yang ingin diuji sampai selesai. Sepakati kontrak IT Doran dan lingkungan target bila alur tersebut membutuhkannya. Kandidat untuk review adalah login dan onboarding → Home → ODCS Design → review → rating dan arsip.
2. **Sebelum membangun alur pilihan.** Satukan status, aktor, izin, efek samping, data tersimpan, dan skenario gagal. Review tampilan memakai komponen yang diperlukan oleh alur tersebut. Tetapkan skema dan kontrak API dari aturan ini.
3. **Sebelum memperluas cakupan.** Tutup keputusan operasi Video dan Foto, status dan akses Retail, serta akses dan versi Form ketika tiap modul dijadwalkan. Hubungkan metrik ODCS ke Assessment setelah definisi dan sampelnya disepakati.

## Audit sebelumnya

## Temuan yang sudah diselaraskan

- Help and Support menjadi rujukan penerimaan tiket. Kedua dashboard menangani tiket yang sama sesuai izin. Catatan Dashboard Pimpinan merujuk tabel tiket dan histori yang sudah dirancang, termasuk proses membuka percakapan setelah tiket diambil.
- Tabel profil Creative merujuk kelompok Penilaian Creative yang sudah ada. Integrasi metrik ODCS ke Assessment tetap rencana.
- Draft lama dipakai untuk histori keputusan. Catatan aktif menjadi rujukan untuk perilaku terbaru.

## Prioritas sebelum implementasi

| Prioritas | Area | Keputusan atau spesifikasi yang kurang | Bukti penutupan |
| --- | --- | --- | --- |
| P0 | Ruang lingkup rilis | Tetapkan fitur yang masuk rilis pertama dan alur lintas modul yang ingin dibuktikan. Creative Space adalah nama modul yang sebelumnya disebut Creative Hub. Seluruh modul didokumentasikan sebagai fondasi produksi. Urutan rilis belum ditetapkan. | Peta modul mempunyai satu pemilik per fitur dan cakupan rilis tertulis. |
| P0 | Home dan navigasi | Definisikan tampilan awal untuk User, Creative Agent, SPV, Manajer, Admin, dan User dengan izin tambahan Assessment HRD bila diperlukan. Tetapkan tujuan setelah login, onboarding, peran ganda, dan akun tanpa modul. | Matriks berisi informasi prioritas, aksi utama, dan kondisi kosong setiap role. |
| P0 | Identitas Doran | Konfirmasi kontrak respons, pengenal karyawan, status akun perusahaan, aturan perpindahan divisi, dan perilaku saat API lambat atau tidak tersedia. | Contoh respons yang sudah disamarkan, pemetaan field, dan skenario gangguan teruji pada lingkungan yang diizinkan. |
| P0 | Siklus akun dan sesi | Bedakan status akses akun, status onboarding, status persetujuan, dan status keanggotaan Creative. Putuskan perubahan hak sesi saat anggota resign, pindah divisi, atau kembali. | Tabel status dan transisi dengan pelaku, dampak izin, serta pemulihan. |
| P0 | Matriks wewenang | Isi per modul, aksi, dan cakupan data. Konfirmasi role ganda, HRD, Admin manajerial di Messages, siapa melepas slot Manajer/SPV, dan siapa yang berwenang menjeda ODCS. | Setiap aksi punya aturan izin UI dan backend, termasuk akses langsung ke data orang lain. |
| P0 | Hosting dan pemulihan | Verifikasi PHP web dan CLI, engine database, routing static export, sesi, batas unggah, antrean, serta backup dan restore. | Hasil pemeriksaan lingkungan, login end-to-end, dan uji restore yang terdokumentasi sebelum rilis. |
| P1 | Pengaturan Akun | Tetapkan atribut yang boleh diedit berdasarkan sumber akun, cakupan ganti divisi, kata sandi lokal, sesi perangkat, dan retensi riwayat. | Matriks atribut dan respons sistem ketika sumber Doran mengirim pembaruan. |
| P1 | Help and Support | Pisahkan tiket kendala dari permintaan kerja Creative. Tetapkan hak mengambil, mengalihkan, menutup, membuka ulang, dan membaca percakapan setelah selesai. | Skenario dari tiket dibuat hingga ditutup, termasuk dua petugas mengambil tiket yang sama. |
| P1 | Messages dan Notifikasi | Tetapkan siapa dapat memulai dan membalas chat langsung, akses lampiran dan arsip, penerima tiap peristiwa, serta batas retensi. | Matriks pengirim, penerima, pemicu, tujuan tautan, dan fallback saat realtime gagal. |
| P1 | Dashboard Admin dan Pimpinan | Tetapkan aksi rilis awal, pemilik tiap tindakan, data rekap yang layak dilihat, akses audit, dan prosedur pemulihan. | Pemetaan widget ke sumber data dan tindak lanjut yang berwenang. |
| P1 | ODCS Design | Konfirmasi perilaku satu atau nol kandidat, pemetaan kuadran, perhitungan target, awal siklus revisi, pembatalan, alih tugas, dan izin file jaringan. | Tabel transisi task dan peran, plus skema Design untuk request, brief, assignment, versi hasil, review, revisi, timer, dan rating. |
| P1 | ODCS Produksi Video dan Foto | Tetapkan PIC pengajuan Foto, peran produksi, pemicu H+1, kuota Video lintas bulan, jadwal bentrok, dan penyelesaian Video internal serta Foto. | Alur terpisah Video dan Foto, satu kalender produksi, serta skema agenda, output, dan kuota. |
| P1 | Retail Store | Tetapkan identitas toko saat dibuat otomatis, aturan vendor, urutan status KV, pemicu Selesai, pengelola tahap Branding, dan acuan metrik. | Uji toko ganda, pembukaan pindah bulan, revisi KV, dan perhitungan keterlambatan. |
| P1 | Creative Space | Lengkapi izin detail rapor dan PDF, koreksi hasil terbit, retensi histori, serta perlakuan data yang belum cukup. | Uji penerbitan, koreksi, anggota resign, dan akses nilai rekan. |
| P1 | Form | Tetapkan pemilik dan penerbit, internal atau publik, identitas responden, batas pengiriman, revisi, dan respons ketika versi berubah. | Skema versi dan jawaban, matriks akses, dan pengujian cabang serta pengiriman ulang. |
| P2 | Data bersama dan histori | Tetapkan cara menyimpan waktu, audit, kebijakan file dan retensi, serta indikator dari ODCS yang kelak dipakai untuk Assessment. | Setiap sumber memiliki pemilik, aturan akses, satuan dan periode ukur, serta kebijakan perubahan dan penghapusan. |

P0 adalah keputusan yang memengaruhi beberapa modul atau fondasi rilis. P1 dirinci sebelum modul tersebut diimplementasikan. P2 dapat menyusul selama alur rilis awal tidak bergantung padanya.

## Pemeriksaan minimum per alur

| Pertanyaan | Syarat dinilai siap |
| --- | --- |
| Siapa mulai dan siapa menerima? | Aktor, pemicu, data awal, serta hasil penyerahan ke tahap berikutnya sudah tertulis. |
| Apa yang boleh dilakukan dan dilihat? | Role, kepemilikan, cakupan data, tahap yang diizinkan, dan larangan backend sudah ditetapkan. |
| Apa yang terjadi saat proses berjalan? | Status awal, status akhir, tindakan yang memindahkannya, penanggung jawab, dan data yang dicatat bisa ditelusuri. |
| Kalau gagal atau diulang? | Perilaku untuk validasi gagal, izin dicabut, koneksi putus, duplikat, dan dua aksi bersamaan sudah dijelaskan sesuai relevansi. |
| Dari mana data berasal? | Tabel atau sumber, kolom wajib, relasi, nilai yang boleh kosong, serta perilaku data lama ditetapkan. |
| Apa efeknya ke modul lain? | Pemicu notifikasi, chat, audit, metrik, akses lampiran, dan arsip punya pemilik dan aturan yang sama di kedua sisi. |
| Bagaimana cara mengujinya? | Ada contoh alur berhasil dan gagal dengan hasil yang dapat diperiksa. Rilis memerlukan bukti pelaksanaan tes pada lingkungan yang dituju. |

## Urutan pendalaman yang diusulkan

1. Definisikan satu alur rilis lintas fitur dari login sampai satu pekerjaan selesai. Untuk Creative Universe, kandidatnya adalah onboarding Doran → Home → request ODCS Design → review SPV → persetujuan Pengorder Kerja → rating dan arsip.
2. Kerjakan matriks akses dan status untuk alur itu. Uji dua peran yang paling berbeda, misalnya User luar Creative dan Creative Designer, lalu tambahkan Admin, SPV, dan Manajer sesuai titik keputusan.
3. Turunkan tabel, kontrak API, notifikasi, akses percakapan, dan skenario gagal dari alur tersebut. Isi kebutuhan Home berdasarkan tindakan yang benar-benar wajib dilakukan setiap peran.
4. Ulangi pola yang sama untuk Video dan Foto, Retail Store, Creative Space, dan Form sesuai urutan rilis yang disepakati.

## Audit implementasi lokal sebelum Help and Support · 30 November 2026

Repo creative-universe-new pada commit 1ec65a9. Pemeriksaan mencocokkan route, controller, migrasi, aset tampilan dan catatan aktif. Suite Laravel dengan SQLite terisolasi lulus 54 tes dan 490 assertion. Semua 17 migrasi lokal tercatat sudah diterapkan, termasuk service_checks, operational_settings dan operational_audit_events. Scheduler mendeklarasikan pemeriksaan operasional setiap jam. Pemeriksaan ini belum menguji runner yang aktif terus-menerus, login Doran nyata, Pusher lintas akun, atau hosting.

| Area | Implementasi dan kelengkapan yang masih terbuka |
| --- | --- |
| Fondasi Portal | Login lokal dan Doran, onboarding, persetujuan, role, keanggotaan, pengaturan akun, sesi perangkat dan izin Assessment HRD tersedia di backend. Profil anggota Creative dan spesialisasi khusus belum memiliki migrasi. Katalog modules dan role_permissions masih rancangan. Tabel sessions belum ada dan template memakai sesi file. |
| Home dan tampilan | Home berbasis role tersedia melalui API dan terminal. Katalog serta navigasi Sub App bergantung pada modul sumber. Repo hanya memiliki view Blade welcome. Frontend portal dan layar yang dirancang di Tampilan belum dibangun. |
| Help and Support | Belum ada API atau migrasi support_tickets dan support_ticket_events. Antrean bersama Admin, Manajer dan SPV, pengambilan oleh satu petugas, percakapan tertaut, status dan histori pelapor, serta panel pada dashboard masih terbuka. Pengalihan, pembukaan ulang, dan retensi mengikuti keputusan lanjutan pada catatan pemilik. |
| Dashboard Admin dan Operasional | Ringkasan, audit, health check manual dan terjadwal, serta maintenance lokal tersedia. Cleanup terbatas pada token reset kedaluwarsa. Panel backup membaca laporan operator. Backup, uji restore, runner permanen, konfirmasi endpoint kesehatan Doran, retensi dan cleanup lainnya masih perlu implementasi atau verifikasi operasional sesuai cakupan masing-masing. |
| Dashboard Pimpinan | Akses dan jumlah persetujuan Creative tersedia. Panel tiket, rekam kerja, ringkasan aktivitas Sub App dan pengelolaan Assessment masih menunggu sumber. |
| Messages | Chat langsung, pencarian, status baca pribadi, arsip, senyap, lampiran privat dan sinyal Pusher tersedia. Grup ODCS, percakapan tiket, referensi objek dan Calendar belum tersedia. Preview tautan, perekaman voice message, read receipt, indikator mengetik, reaksi dan edit atau hapus berada pada rancangan lanjutan. |
| Pusat Notifikasi | Peristiwa chat langsung dan onboarding tersedia. Pemicu tiket dan Sub App, pengelompokan, retry broadcast dan penyelarasan popup saat chat yang sama terbuka masih terbuka. |
| ODCS | Belum ada route, controller atau migrasi domain. Pengajuan Design, workflow Designer dan Pengorder Kerja, timer, review, revisi dan histori belum tersedia. Pengajuan Video dan Foto, jadwal, kuota dan penyerahan hasil juga belum tersedia. |
| Creative Space | Direktori, showcase, Report dan Assessment bulanan belum tersedia sebagai modul. Pemberian izin Assessment HRD sudah tersedia di pengelolaan akun. Lima tabel Assessment di vault belum memiliki migrasi. |
| Retail Store | Data toko, Branding, timeline pembukaan, tugas KV, vendor dan ringkasan performa belum tersedia. Tujuh tabel Retail Store di vault belum memiliki migrasi. |
| Form | Builder, logika cabang, pratinjau, versi terbit, pengisian dan pengelolaan respons belum tersedia. |
| Deployment | Laravel lokal 10.50.3 sesuai versi yang ditetapkan di vault. Lingkungan deployment tetap shared hosting. Pemeriksaan ini belum memverifikasi build frontend, database dan sesi hosting, routing, batas unggahan, worker, atau prosedur backup dan pemulihan di lingkungan tujuan. |

## Pembaruan Help and Support · 30 November 2026

API dan terminal sekarang menyediakan laporan, Tiket saya, antrean kedua dashboard, satu petugas aktif, percakapan tertaut, permintaan informasi, penyelesaian, histori, dan notifikasi untuk pelapor. Dashboard Admin juga menampilkan peristiwa tiket di log. Migrasi tiket dan histori sudah diterapkan pada SQLite lokal. Suite Laravel lulus 57 tes dan 570 assertion. Uji terminal lewat masukan bernomor dengan dua akun Admin dan SQLite terisolasi mencakup panduan, pelaporan, daftar, klaim, chat, dan penyelesaian. Pusher nyata, sesi Doran interaktif, serta hosting belum diuji dalam pekerjaan ini. Frontend web, pengalihan, pembukaan ulang, dan retensi masih terbuka.

## Pembaruan Dashboard Pimpinan Creative · 30 November 2026

Dashboard API dan terminal menambahkan jumlah anggota aktif menurut cakupan, ringkasan tiket per status, pencarian anggota, dan riwayat keanggotaan per bulan. Ringkasan sumber kerja menunjukkan ODCS, Retail Store, dan Creative Space sesuai cakupan dan menandai metrik yang belum tersedia. Assessment mempunyai pratinjau anggota saat ini dengan masa keanggotaan dalam periode yang dipilih. Penilaian, pengelolaan spesialisasi, batch, penerbitan, rekam pekerjaan Sub App, dan tampilan web masih terbuka. Suite Laravel lulus 59 tes dan 619 assertion di SQLite terisolasi. Tidak ada migrasi baru. Login Doran interaktif dan hosting belum diuji.

## Checkpoint uji terminal Dashboard Pimpinan · 30 November 2026

Checkpoint terminal Dashboard Pimpinan lulus untuk Manajer dan SPV dengan respons Doran fixture serta SQLite terisolasi. Terverifikasi melalui CLI bahwa tiket yang diambil Manajer tampil sebagai Diproses bagi SPV tanpa akses chat, histori Video di luar cakupan SPV ditolak, serta tampilan dan pratinjau mengikuti role. Doran nyata, Pusher, dan hosting masih menunggu uji.

## Checkpoint eksekusi Main App · 30 November 2026

Alur inti dari rencana Main App diverifikasi dengan 67 tes Laravel dan 744 assertion, uji terminal lintas peran dan klaim bersamaan, Pusher nyata dengan akun fixture, backup SQLite dan restore terisolasi, scheduler Windows, serta simulasi cleanup. Retensi belum ditetapkan. Endpoint health Doran belum dikonfigurasi dan login Doran nyata masih menunggu akun uji yang bisa digunakan. Tampilan web dan Sub App tetap di luar tahap ini.

## Audit sisa Main App setelah eksekusi · 30 November 2026

Cek ulang kode, route, migrasi, aset web, dan spesifikasi aktif. Suite lokal lulus 67 tes dan 744 assertion. Migrasi sampai 000018 sudah diterapkan.

- Belum ada frontend Main App. Home terminal sudah berbasis role. Katalog akses modul, pintasan ke kerja pribadi, pemulihan tujuan setelah login, dan panel ringkas Home belum lengkap. Katalog dan ringkasan pekerjaan mengikuti sumber modul.
- Help and Support sudah punya penugasan, pengalihan, pembukaan ulang, lampiran privat, dan pencarian. Kandidat tersisa meliputi tiket dari konteks fitur atau objek, pengelolaan dan pencarian panduan, urgensi, target respons dan pengingat, rating, jalur bantuan saat maintenance, serta kebijakan retensi paket tiket, bukti, dan chat.
- Messages punya chat langsung dan tiket, lampiran, serta referensi tiket dan permohonan. Rekaman voice message dan pratinjau tautan belum tersedia. Read receipt, indikator mengetik, reaksi, edit, hapus, dan rincian histori masih butuh keputusan. Grup task, referensi kerja, dan Calendar menunggu sumber atau aturan pemilik.
- Notifikasi sudah punya filter, pengelompokan, buka pesan pemicu, pencegahan popup terminal, retry broadcast, dan log kegagalan. Alert proaktif Admin, pengingat tindakan, retensi, serta preferensi per jenis atau kanal luar aplikasi belum menjadi fitur operasional. Notifikasi lintas modul menunggu peristiwa dan izin sumber.
- Dashboard Pimpinan memakai daftar anggota, riwayat keanggotaan, pratinjau kandidat, dan antrean yang sudah ada. Antrean keputusan kerja, metrik dan histori per pekerjaan, manajemen spesialisasi, input Assessment, batch, dan penerbitan memerlukan modul sumber.
- Admin sudah punya backup dan restore uji SQLite, simulasi cleanup, pemeriksaan terjadwal lokal, dan katalog maintenance terbatas. Backup berkas privat, prosedur restore hosting, pemantauan worker antrean persisten, kebijakan retensi dan cleanup nyata, serta usulan ekspor audit dan alert operasional masih terbuka.
- Pengaturan Akun sudah menyimpan foto, kontak, tema, bahasa Indonesia, sesi, dan riwayat login. Pratinjau crop, penerapan tema di tampilan web, verifikasi kontak untuk pemulihan, bahasa tambahan, dan retensi audit masih berupa kelengkapan atau usulan. Perubahan divisi mempunyai alur yang berlaku, sementara usulan antrean verifikasi Admin khusus koreksi divisi belum tersedia.
- Login Doran nyata, endpoint health Doran, dan shared hosting belum diverifikasi. Pusher nyata telah diuji dengan dua akun fixture. Scheduler Windows terpasang dan sudah menghasilkan pemeriksaan terjadwal lokal. Perubahan kerja masih berada di worktree.

## Audit backend Main App mendalam · 30 November 2026

Audit mencakup kontrak API, data, akses, operasi dan kesiapan integrasi. Frontend, tampilan terminal, dan implementasi Sub App di luar lingkup. Implementasi dibandingkan dengan catatan fitur dan Fondasi Portal. Rancangan bertanda usulan tetap menunggu keputusan produk. Suite Laravel lulus 67 tes dan 744 assertion pada SQLite in-memory. Migrasi lokal sampai 000018 berstatus Ran. Tiga probe terpisah dengan fixture SQLite menghasilkan 12 assertion dan mengonfirmasi perilaku berikut. File probe hanya digunakan sementara. Kode aplikasi tidak diubah.

### Ketidaksesuaian dan kelengkapan backend yang terlewat

| Area | Bukti dan dampak |
| --- | --- |
| Sesi naik tingkat setelah onboarding | EnsureOnboardingComplete hanya memeriksa status. Probe membuktikan endpoint Notifikasi sudah memberi akses setelah persetujuan sebelum penanda onboarding_completed diperbarui. LocalSessionController memperbaruinya dan meregenerasi sesi saat /api/auth/me atau Home. Penegakan AUT-06 dan ONB-02 belum berada di setiap jalur transisi akses. |
| Perubahan divisi dan audit | DepartmentChangeController mengakhiri role dan izin, mengubah divisi dan status onboarding, tetapi tidak meminta alasan atau mencatat perubahan divisi ke account_admin_events. Probe memverifikasi aksi Admin berhasil tanpa entri audit tersebut. Usulan antrean verifikasi koreksi divisi merupakan kebutuhan tambahan tersendiri. |
| Pemulihan sinyal percakapan | NotificationBroadcastRetry berlaku untuk NotificationUpdated. Probe kegagalan ConversationUpdated menunjukkan pesan tetap tersimpan tanpa entri retry. Klien menyusul lewat API ketika reconnect atau sinyal berikutnya. Percobaan ulang kanal percakapan dan pemulihan akibat proses berhenti sebelum pengiriman pertama belum didukung. |
| Doran, katalog divisi, slot role dan Admin terakhir | Endpoint Doran lokal ada. Verifikasi akun nyata, sumber status karyawan dan notifikasi perubahan, serta endpoint health memerlukan kontrak dan akses IT. API katalog saat ini membaca daftar divisi DB tanpa flag aktif atau jalur sinkronisasi resmi. Penarikan permohonan pending, prosedur alih slot dengan histori, dan prosedur operator untuk memulihkan kredensial Admin terakhir masih terbuka. Pemulihan flag maintenance dan login lokal sudah ada. |
| Histori persetujuan dan audit | Penolakan menghapus permohonan sesuai keputusan ONB-03, tanpa alasan. Audit admin saat ini membaca persetujuan yang masih tersimpan. Bila perlu metadata penolakan untuk audit, sepakati pencatatan peristiwa minimal yang tidak menghidupkan kembali permohonan atau menyimpan alasan. |
| Ketahanan operasional dan diagnosis | Backup SQLite dan restore terisolasi sudah berjalan. Backup berkas privat, validasi referensi saat pemulihan dan runbook pemulihan lingkungan tujuan masih terbuka. Snapshot pemeriksaan dan scheduler lokal sudah ada, tetapi ukuran antrean database belum membuktikan worker hidup. Alert proaktif dan insiden terdeduplikasi belum tersedia. |
| Help and Support | Belum ada konteks objek terstruktur pada tiket, katalog panduan yang dapat dicari melalui API, atau jalur status dan bantuan umum saat maintenance. Filter Menunggu balasan pelapor saat ini melihat status Menunggu Informasi dan belum membedakan kapan pelapor sudah membalas. Pengalihan penanggung jawab tersedia. Eskalasi teknis tersendiri dengan tujuan operator masih usulan. |
| Home dan akses | API Home mengembalikan screen, role, actions dan ringkasan. Katalog modul dan izin per aksi lintas modul, pemetaan status layanan per modul, serta kelanjutan tujuan setelah login belum lengkap. Tabel modules dan role_permissions adalah desain bersyarat, bukan persyaratan membuat dua tabel. |
| Dashboard Pimpinan dan hubungan antarfitur | Pratinjau Assessment menggunakan anggota aktif saat ini. Kepastian histori anggota keluar dan cakupan role pada bulan penilaian memerlukan keputusan. Kegiatan ODCS, grup task, agenda atau Calendar, metrik pekerjaan, pengelolaan spesialisasi dan aksi Assessment memerlukan sumber masing-masing. Jadikan kontrak integrasi Main App sebagai ketergantungan dalam Goal backend, tanpa menyatakan data sumber sudah tersedia. |

### Keputusan sebelum implementasi

Voice message dipertahankan sebagai kebutuhan dengan kontrak format, durasi, ukuran, dan simpan yang masih terbuka. Lampiran audio umum sudah bisa diunggah. Pratinjau tautan, read receipt antar peserta, ketik, reaksi dan edit atau hapus merupakan pilihan lanjutan sesuai vault. Help and Support masih memerlukan keputusan urgensi, SLA atau target respons, pengingat, rating, dan retensi paket tiket, bukti dan percakapan. Retensi login, notifikasi, audit dan file perlu kebijakan berbeda serta pengecualian data yang masih terhubung. Simulasi saat ini hanya menghitung tiket selesai, job gagal, dan kegagalan siaran yang sudah ditangani. Notifikasi per jenis, kanal luar aplikasi, ekspor audit, batas sesi absolut, batas perangkat, penyesuaian throttle Doran, dan verifikasi kontak untuk pemulihan tetap keputusan produk atau operasi yang terbuka.

### Bukti lingkungan target yang masih diperlukan

Pusher nyata pernah lolos dengan dua akun fixture. Scheduler Windows lokal pernah menyimpan hasil pemeriksaan terjadwal dan mempunyai konfigurasi satu menit. Verifikasi ulang lingkungan target masih memerlukan akun uji Doran, health endpoint yang disetujui, routing dan HTTPS serta cookie dan CSRF pada hosting, driver database dan worker target, batas unggah efektif, serta restore database dan berkas privat pada lingkungan representatif. Worktree lokal masih memiliki perubahan belum di-commit.

## Pembaruan sesi dan audit divisi · 30 November 2026

Celah regenerasi sesi pada permintaan API langsung dan celah audit perubahan divisi telah ditangani pada kode. Suite Laravel lulus 67 tes dan 757 assertion. Perubahan kontrak Admin sudah digunakan oleh pemanggil terminal. Tidak ada migrasi baru.

## Pemulihan kredensial Admin lokal terakhir · 30 November 2026

Pemulihan kredensial Admin lokal terakhir tersedia melalui CLI dan telah diuji pada SQLite terisolasi. Migrasi 000019 diterapkan ke database lokal. Suite lulus 68 tes dan 775 assertion. Kata sandi akun aktif tidak diubah dalam verifikasi lokal.

## Checkpoint Goal backend Main App

Sesi onboarding, audit divisi, pemulihan Admin lokal terakhir, referensi tiket, pencarian panduan, status publik maintenance, pemisahan balasan pelapor, outbox percakapan, insiden broadcast, backup berkas privat, bukti worker, simulasi retensi, dan kontrak Home tersedia. Suite Laravel lulus 77 tes dan 909 assertion. Uji terminal Manajer dan SPV lulus kembali pada SQLite terisolasi dengan respons Doran fixture. Migrasi lokal sampai 000021 telah dijalankan. Pusher pada fixture telah diuji pada checkpoint sebelumnya. Akun uji Doran nyata, endpoint health yang disetujui, dan shared hosting atau staging belum tersedia untuk verifikasi ini.

### Usulan keputusan produk untuk penerapan lanjutan

| Topik | Usulan yang perlu disetujui | Kriteria penerimaan |
| --- | --- | --- |
| Koreksi divisi | Pemilik akun meminta koreksi dengan divisi tujuan dan alasan. Admin lokal memeriksa lalu menerapkan melalui layanan perpindahan yang sudah diaudit. Usulan menerima satu permintaan aktif per akun dan menahan perubahan yang bertabrakan dengan pengajuan Creative pending. | Akun belum berubah sebelum keputusan. Permintaan diproses sekali. Perubahan role, izin, onboarding, dan audit atomik. |
| Penarikan pengajuan Creative | Pemohon boleh menarik permohonan sendiri saat pending. Persetujuan dan penarikan memakai aturan persaingan yang sama. Pengajuan ulang memakai ID baru. Retensi metadata penarikan dan penolakan diputuskan bersama. | Setelah keputusan pertama tersimpan, aksi kedua tidak memberi role atau mengubah status lagi. Pengajuan yang ditolak tetap mengikuti keputusan penghapusan tanpa alasan. |
| Alih slot pimpinan | Admin menangani pengalihan slot aktif secara atomik, dengan riwayat pemegang lama dan baru. Tentukan role pengganti untuk pemegang slot lama serta dampak ke tiket dan task aktif. | Tidak ada dua pemegang aktif atau tiket yang kehilangan jalur tindak lanjut. Audit bisa menelusuri pelaku, target dan hasil. |
| Voice message | Gunakan jenis pesan terpisah dan simpan berkas privat seperti media Messages. Tinjau kandidat M4A atau Ogg/Opus, durasi sampai dua menit, ukuran sampai 10 MiB, serta metode pengukuran durasi di hosting. Retensi mengikuti kebijakan percakapan terkait. | File bisa diambil oleh peserta berwenang, jenis atau durasi salah ditolak, dan pengiriman ulang tidak menggandakan media. |
| Retensi | Kandidat awal sesuai ADM-08 ialah audit sensitif satu tahun, notifikasi 90 hari, failed jobs 30 hari, dan file sementara 7 hari. Kandidat tiket adalah satu tahun setelah penutupan. Sepakati retensi audit login dan percakapan langsung, titik awal umur, mekanisme hold, serta penanganan paket tiket, bukti dan chat sebagai satu kesatuan. | Simulasi menunjukkan paket dan pengecualian. Cleanup nyata hanya diaktifkan setelah kebijakan disahkan dan restore teruji. |
| Kemampuan opsional | Pertimbangkan urgensi dan target waktu respons, pengingat, rating, eskalasi, metadata tautan, read receipt, reaksi, edit/hapus, preferensi notifikasi, dan ekspor audit. | Ubah menjadi aturan API per fitur setelah dipilih. Kriteria akses dan data sensitif diperiksa sebelum eksekusi. |

## Verifikasi eksternal dan status scheduler · 30 November 2026

Checkpoint lanjutan. Migrasi 000022 diterapkan dan 78 tes dengan 921 assertion lulus. Uji terminal fixture lulus untuk Manajer, SPV, klaim bersamaan, dan pencabutan role. Percobaan akun uji Doran nyata di database terisolasi mendapat HTTP 503 meski DNS dan TCP berhasil. URL health belum dikonfigurasi, dan staging untuk deploy atau restore belum dikonfirmasi. Task Windows terpantau Disabled dan pengaturannya dipertahankan.

## Diagnosis integrasi login Doran

Diagnosis lanjutan memastikan negosiasi TLS Doran lolos dan permintaan login nyata kedua menghasilkan HTTP 401 dengan kode audit internal invalid_credentials. Tidak ada bukti login berhasil. Endpoint health yang disetujui dan lingkungan staging masih menunggu akses. Suite 80 tes dan 929 assertion lulus.

## Verifikasi respons login Doran

Audit membedakan status penolakan eksplisit, bentuk status yang tidak dikenal, HTTP 401, dan respons HTTP lain. API lokal dengan SQLite terisolasi menerima penolakan eksplisit dari layanan Doran untuk akun uji. Hasil portal HTTP 401 dalam sekitar 0,5 detik dan alasan provider_login_rejected. Akun penyebab penolakan perlu diperiksa di jalur IT. Endpoint health belum dikonfigurasi dan staging belum dikonfirmasi. Prosedur pengujian staging ada di Spesifikasi Teknis dan Deployment. Suite lulus 81 tes dan 942 assertion.

## Perbandingan aplikasi rujukan Doran · 30 November 2026

Layanan `DoranLogin` dari `C:\laragon\www\apps` dijalankan langsung melalui terminal tanpa membuat sesi atau akun. Kedua konfigurasi lokal memiliki URL dan API key yang sama. Provider kembali mengirim HTTP 200 dengan `status: false` untuk akun uji. Hasil ini mengulang penolakan provider yang diterima backend baru. Enam tes fitur Doran dan 45 assertion lulus. Verifikasi keberhasilan dengan akun uji ini, health, dan staging masih terbuka.

## Verifikasi lokal PHP 8.2 dan Pusher setelah migrasi 000022

Laravel 10.50.3 pada PHP 8.2.31 lulus 81 tes dan 942 assertion. Migrasi lokal sampai 000022 berstatus Ran. Uji terminal HTTP dan SQLite terisolasi lulus untuk Manajer, SPV, klaim bersamaan, dan pencabutan akses chat. Uji Pusher nyata terpisah pada PHP 8.2.31 memakai dua akun fixture dan mengonfirmasi penerimaan sinyal pada kedua kanal privat, penyelesaian antrean pengiriman, serta perilaku popup saat chat dibuka dan ditutup.

Task Windows masih Disabled saat diperiksa. Hasil ini membuktikan verifikasi lokal dan pengiriman ke Pusher. Login Doran dengan akun uji yang diterima, health endpoint dari IT, serta deploy dan restore di shared hosting masih menunggu prasyarat masing-masing.

## Verifikasi worker database setelah migrasi 000023

Migrasi 000023 menyediakan tabel jobs yang dipakai driver database. Verifikasi worker antarproses menggunakan PHP 8.2.31 dengan SQLite dan cache berkas terisolasi. Dua probe menghasilkan satu job. Setelah queue:work database --once mengambil job, jumlah job menjadi nol dan status worker berubah dari unobserved ke observed.

Migrasi 000023 diterapkan pada SQLite lokal yang sudah berisi data. Konfigurasi antrean lokal memakai sync. Suite PHP 8.2.31 lulus 81 tes dan 942 assertion. Task Windows CreativeUniverse-MainApp masih Disabled. Riwayat Task Scheduler Operational dinonaktifkan, sehingga penyebab perubahan status belum terverifikasi.
