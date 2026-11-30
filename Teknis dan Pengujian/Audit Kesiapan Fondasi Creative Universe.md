# Audit Kesiapan Fondasi Creative Universe

[[Teknis dan Pengujian]]

Audit ini memeriksa cakupan modul, sambungan antarcatatan, keputusan terbuka, dan keberadaan rancangan tabel. Inventaris sebelum audit berisi 106 catatan aktif dan 38 catatan tabel. Kesiapan dinilai per alur dengan bukti yang dapat diperiksa. Audit dokumentasi ini belum membuktikan perilaku aplikasi, hasil migrasi, atau kemampuan hosting.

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
| Pembukaan grup Design sudah didefinisikan sebelum relasi task tersedia. | conversations mencatat odcs_task_id unik, tetapi relasi fisik menunggu tabel ODCS. Aksi mulai harus menjaga satu timer dan satu grup ketika permintaan diulang atau terputus. | Tentukan identitas task, cara memastikan aksi dapat diulang, serta hasil jika salah satu bagian gagal. Uji alih Designer dan akses arsip. Acuan: Alur Design ODCS, conversations, Percakapan Langsung dan Grup Task. |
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

## Audit implementasi lokal · 30 November 2026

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
