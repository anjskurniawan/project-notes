# Creative Universe — Peta Penajaman Pondasi

Dokumen kerja · 2 Desember 2026

## Masalah di tingkat portal

Creative Universe dirancang sebagai portal internal PT Doran Sukses Indonesia. Divisi lain memiliki pintu masuk untuk kebutuhan Creative dan tim Creative memiliki tempat untuk menjalankan pekerjaannya. Saat sebuah proses berpindah peran atau melintasi modul, pengguna perlu bisa melihat pekerjaan yang sedang berjalan, tindakan berikutnya, siapa yang berwenang mengambil keputusan, dan hasil yang sudah tercatat.

Di ODCS Design, kebutuhan itu terlihat langsung ketika pemesan mengejar Designer atau meminta perlakuan Q1 meski sudah ada aturan kuadran. Itu bukti untuk satu alur. Untuk proses lain, pisahkan masalah operasional yang sudah dikonfirmasi dari risiko rancangan yang perlu diuji. Tahap ini menilai kebutuhan bisnis dan aturan operasional. Pilihan stack dan progres implementasi tidak menentukan kebutuhan baru. [Peta proyek](../../Creative%20Universe/Creative%20Universe.md) · [Brief ODCS Design](../../Creative%20Universe/concepts_brief.md)

## Fondasi yang sudah tercatat

- **Akses.** Portal membedakan identitas, sesi, onboarding, persetujuan, peran, dan izin. Izin ditentukan per tindakan dan cakupan objek. Izin Assessment HRD bisa diberikan kepada User yang ditunjuk. SPV Design berfokus pada Designer. Tim Video langsung berada di bawah Manajer Creative Production. [Peran dan hak akses](../../Creative%20Universe/Fondasi%20Portal/Peran%20dan%20Hak%20Akses.md)
- **Posisi Main App.** Home dan navigasi membuka alat yang diizinkan. Messages, notifikasi, dukungan, pengaturan, dan dashboard menyediakan fungsi bersama. Sub App yang menangani proses menjadi sumber status bisnis. [Struktur portal dan modul](../../Creative%20Universe/Fondasi%20Portal/Struktur%20Portal%20dan%20Modul.md) · [Main App](../../Creative%20Universe/Main%20App/Main%20App.md)
- **Cakupan penajaman.** Seluruh modul masuk dalam penajaman pondasi. Brainstorming sebelumnya menetapkan Feed Instagram JETE sebagai skenario uji ODCS Design. Keputusan tentang isi rilis, urutan pekerjaan, dan kriteria produk siap dipakai dibahas pada tingkat portal. [Peta proyek](../../Creative%20Universe/Creative%20Universe.md) · [Brief ODCS Design](../../Creative%20Universe/concepts_brief.md)

## Detail rancangan yang perlu diperkuat

| Area | Hasil yang pengguna butuhkan | Detail yang harus diputuskan atau diselaraskan |
| --- | --- | --- |
| Fondasi Portal | Masuk, memperoleh akses yang sesuai, lalu tetap bisa bekerja ketika sesi atau perannya berubah. | Siapa yang menetapkan identitas, divisi, role, dan keanggotaan. Dampak perubahan pada sesi, tugas aktif, histori, dan pengalihan tanggung jawab. |
| Main App | Menemukan pekerjaan, mengetahui tindakan yang menunggu, dan mendapatkan bantuan. | Tujuan tautan setelah login, aksi per peran, sumber status layar, penerima peristiwa, dan perlakuan ketika tujuan diarsipkan atau akses dicabut. Bedakan tiket kendala aplikasi dari permintaan kerja Creative. |
| ODCS Design | Mengajukan brief, mengikuti antrean yang sah, menerima hasil berversi dan memberi persetujuan. | Validasi kategori dan kuadran, urutan dalam kuadran yang sama, penugasan ketika Designer tidak tersedia, bukti perubahan target, serta hubungan antara review, revisi, selesai, dan rating. |
| ODCS Video dan Foto | Mengikuti proses produksi, jadwal, dan penyerahan masing-masing jenis hasil. | Hak PIC per tahap, dampak benturan jadwal, titik pemakaian kuota Video, penyelesaian Video internal, dan penerimaan hasil Foto. Manajer memimpin Video. Aturan penyelesaian dirinci per jenis hasil. |
| Creative Space | Melihat direktori, menyelesaikan penilaian sampai rapor terbit, lalu mengoreksi hasil bila diperlukan. | Keanggotaan pada periode penilaian, siapa yang boleh melihat detail dan PDF, pembukaan koreksi dan publikasi ulang, serta definisi sumber metrik ODCS bila kelak dipakai. |
| Retail Store | Membuat task KV terkait toko, meninjau hasilnya, dan menelusuri progres pembukaan toko. | Identitas cabang, pencegahan toko ganda, kewenangan ACC, peran vendor, dan dampak perubahan jadwal pembukaan pada task KV. |
| Form | Menyusun, menerbitkan, mengisi dan mengelola respons dari versi yang jelas. | Hak penerbit dan pembaca hasil, internal atau publik, respons yang sedang diisi ketika versi berubah, pengiriman ulang, dan masa simpan. |

Acuan modul. [ODCS](../../Creative%20Universe/ODCS/ODCS.md) · [Creative Space](../../Creative%20Universe/Creative%20Space/Creative%20Space.md) · [Retail Store](../../Creative%20Universe/Retail%20Store/Retail%20Store.md) · [Form](../../Creative%20Universe/Form/Form.md) · [Audit kesiapan pondasi](../../Creative%20Universe/Teknis%20dan%20Pengujian/Audit%20Kesiapan%20Fondasi%20Creative%20Universe.md)

## Keputusan yang berdampak ke beberapa modul

1. **Peran berubah saat pekerjaan berjalan.** Uraikan perubahan hak dan pengalihan tanggung jawab ketika seseorang keluar atau pindah divisi saat masih punya task, tiket, atau penilaian. Uji akses pengguna lama terhadap detail, file, chat, dan tautan notifikasi. Uji pula apa yang dibutuhkan penanggung jawab baru untuk melanjutkan pekerjaan dan apa yang tersimpan di histori.
2. **Sumber data dan tautan lintas modul.** Untuk setiap informasi di Home, notifikasi, dan dashboard, tetapkan modul pemilik, pemicu, penerima, tujuan, dan cara memeriksa izin terbaru. Uji satu notifikasi lama yang dibuka ketika akses sudah berubah dan satu tindakan bisnis yang dikirim ulang setelah koneksi terputus.
3. **Definisi hasil per proses.** Tuliskan bukti yang menandai hasil sah. Design memakai versi yang lolos review dan disetujui pemesan. Video membedakan siap unggah, sudah unggah, dan skenario hasil internal. Creative Space menyimpan rapor terbit per periode. Retail Store membedakan ACC KV dari pembukaan toko. Form menghubungkan respons dengan versi yang diisi. Uji masing-masing dengan satu perubahan setelah hasil dicatat.
4. **Batas informasi dan histori.** Tentukan informasi yang dilihat pemesan, pelaksana, pimpinan, Admin, dan HRD sesuai tanggung jawabnya. Uji bahwa ringkasan tetap berguna tanpa membocorkan brief, lampiran, atau rincian rapor di luar cakupan. Tentukan bukti minimum keputusan seperti pelaku, waktu, alasan yang diperlukan, perubahan, dan versi yang terdampak.

Dasar pembahasan. [Izin dan perubahan akses](../../Creative%20Universe/Fondasi%20Portal/Peran%20dan%20Hak%20Akses.md) · [Skenario akun dan akses](../../Creative%20Universe/Teknis%20dan%20Pengujian/Skenario%20Uji%20Akun%20dan%20Akses.md)

## Susunan dokumen yang diusulkan

| Dokumen | Isi yang perlu ada sebelum dijadikan acuan |
| --- | --- |
| Pondasi Produk | Masalah, pengguna, hasil yang ingin dicapai, batas produk, dan sasaran rilis yang disepakati. |
| Aturan Portal Bersama | Identitas, kewenangan, siklus akses, pemilik data, rujukan lintas modul, aturan histori serta akses file. |
| Spesifikasi per Modul | Aktor, pemicu, urutan kegiatan, status dan perpindahan status, hak per aksi, data, hasil, skenario gagal dan pemulihan, serta kriteria penerimaan. |
| Keputusan dan Skenario Lintas Modul | Rujukan sumber, keputusan yang disepakati, pilihan yang masih dibahas, dan contoh uji dengan kondisi awal, tindakan, dan hasil yang dapat diperiksa. |

Penajaman dimulai dari tujuan produk dan pembagian tanggung jawab, kemudian memakai alur nyata untuk mempertajam aturan bersama. Spesifikasi per modul memperdalam alur yang sudah ada. Pilihan arsitektur, skema, tampilan, dan urutan implementasi mengikuti keputusan produk yang telah ditinjau.
