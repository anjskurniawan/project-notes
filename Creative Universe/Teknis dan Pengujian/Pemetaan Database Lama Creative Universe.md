# Pemetaan Database Lama Creative Universe

[[Teknis dan Pengujian]] · [[Katalog Skema Database]]

Sumber pemeriksaan adalah `creativedoran_creativeuniverse.sql` dari aplikasi lokal `C:/laragon/www/creativeuniverse`. Header dump mencatat 5 Desember 2026 pukul 10.48 dan MariaDB 10.5.29. Zona waktu ekspor belum dikonfirmasi. Salinan berisi 57 tabel dan 95 perintah INSERT. Pemeriksaan membaca definisi tabel dan menghitung baris data tanpa menjalankan SQL.

## Data yang bisa dipetakan

| Area | Isi salinan | Pemetaan dan batas data |
| --- | --- | --- |
| Akun | 27 akun, 32 divisi, serta posisi dan role lama. | Cocokkan akun dan divisi ke identitas baru melalui referensi akun yang terverifikasi. Tabel users lama tidak punya kolom ID Doran tersendiri. Akun, password, sesi, dan akses efektif mengikuti kebijakan portal baru. Gunakan pemetaan ID lama ke ID baru agar penugasan dan histori tetap terhubung. |
| ODDS ke ODCS Design | 4 task, 4 brief, 3 draft, 1 antrean, 1 hasil, 10 review, dan 13 catatan waktu. Ada 85 kategori dan 20 profil Designer. | Petakan ke [[Tabel ODCS]]. Pertahankan status, nomor, versi, dan waktu sumber dalam jejak impor. Tinjau task terbuka sebelum masuk antrean baru. Cocokkan kategori lama ke kategori dan kuadran baru. SLA, rating, jenis review, dan penugasan diturunkan dari bukti yang tersedia. |
| KV Retail | 40 task dan 76 relasi penugasan. Pemeriksaan relasi penugasan menemukan nol pasangan duplikat dan nol referensi tanpa task atau akun. Ada 35 task berstatus Done dan 1 berstatus Kirim Email, seluruhnya punya entri waktu Email. | Petakan tugas dan penugasan ke [[Tabel Retail Store]]. Pertahankan cap waktu Email sebagai waktu yang tercatat pada sistem lama. Tandai bukti versi ACC CEO dan waktu kirim aktual yang belum dapat dipastikan. Kolom vendor lama adalah pic_vendor. Cocokkan nilai ke katalog baru sebelum membedakannya dari kontak. |
| Store Branding | Tabel tugas KV lama tidak memiliki relasi toko. Dump belum memiliki tabel katalog cabang dan agenda Store Branding. | Gunakan kode cabang resmi atau nama dan lokasi untuk pencocokan. Judul tugas bisa membantu menemukan kandidat. Tugas yang cabangnya ambigu ditinjau dulu. Agenda pembukaan perlu sumber tambahan bila histori pembukaan hendak dibawa. |
| Creative Space | 24 data anggota, 4 grup, dan 222 baris Assessment lama. | Sesuai arah yang sudah dicatat, histori lama bisa dijadikan arsip atau diimpor manual bila dibutuhkan. Jika impor dipilih, cocokkan identitas anggota, periode, skala penilaian, dan struktur nilai sebelum memindahkan hasil. Lihat [[Review Fondasi Creative Space]]. |
| Form, Video, dan Foto | Belum ditemukan tabel bisnis khusus untuk Form atau alur produksi Video dan Foto baru pada salinan ini. | Mulai dari struktur baru. Jika histori perlu ditarik, gunakan sumber terpisah yang memang mencatat proses lama. |
| File | 147 catatan di stored_files, termasuk 62 untuk KV Retail, 62 Creative Report, 11 ODDS, dan 12 fungsi inti. Tugas KV juga memuat referensi jalur dan tautan. | Cocokkan ID dan referensi file dengan salinan storage aplikasi. Verifikasi keberadaan file, checksum jika tersedia, serta cakupan akses sebelum data dipakai. Jumlah catatan belum membuktikan file fisiknya tersedia. |
| Data operasional | Dump mencakup cache, jobs, sesi, log aktivitas, notifikasi, chat, dan data modul lama lain. | Mulai sesi, antrean proses, dan notifikasi aktif dari sistem baru. Tinjau kebutuhan arsip log atau chat secara terpisah sesuai izin dan manfaat historisnya. |

## Urutan uji migrasi

1. Simpan daftar sumber yang akan dibawa dan tabel ID asal ke ID baru. Pisahkan data siap dipetakan, data yang perlu diperiksa manual, dan data untuk arsip.
2. Uji impor ke database terpisah. Mulai dari identitas dan divisi, lalu katalog, tugas, penugasan, versi, dan histori sesuai modul yang dipilih.
3. Bandingkan jumlah baris berdasarkan cakupan impor, catat hasil pemetaan dan pengecualian, lalu telusuri contoh tugas aktif, tugas selesai, serta relasi ke file dan cabang. Ulangi uji untuk memastikan impor tidak menggandakan data.
4. Tetapkan cakupan produksi setelah hasil dicocokkan. Salinan sumber yang diperiksa dipertahankan sebagai referensi baca saja.
