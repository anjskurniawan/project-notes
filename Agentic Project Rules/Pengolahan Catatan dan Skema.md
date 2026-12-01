# Pengolahan Catatan dan Skema

Instruksi ini hanya berlaku untuk pekerjaan di folder `Creative Universe/` beserta subfoldernya. Untuk folder proyek lain, ikuti instruksi yang berlaku di sana.

Saat pengguna meminta pengolahan catatan Obsidian, gunakan panduan berikut sebagai prosedur kerja agen. Baca terlebih dahulu `Creative Universe/Creative Universe.md` dan catatan terkait. Perbarui catatan topik yang sudah ada bila memungkinkan. Jaga Creative Universe sebagai halaman induk. Pedoman ini berada di luar vault. Gunakan halaman utama Creative Universe untuk masuk ke catatan proyek.

## Pengolahan Catatan Brainstorming

Panduan kerja untuk mengubah catatan mentah menjadi fondasi pengembangan Creative Universe. Tulis ide awal dengan bahasa sehari-hari. Saat catatan diolah, hasilnya harus menjelaskan kebutuhan pengguna, urutan proses, aturan, data, dan cara memeriksa bahwa aplikasi bekerja sesuai maksud.

## Menulis catatan mentah

Tulis bagian yang sedang kamu pikirkan. Kamu boleh mencampur pertanyaan, contoh kejadian, ide fitur, dan dugaan teknis. Tambahkan konteks ini jika sudah diketahui.

- Siapa yang akan memakai fitur dan masalah apa yang ingin diselesaikan.
- Apa yang dilakukan pengguna sekarang dan hasil apa yang mereka butuhkan.
- Bagian yang wajib, bagian yang masih ide, dan hal yang belum diputuskan.
- Contoh kejadian nyata atau catatan terkait yang membantu menjelaskan maksud.

Pakai judul berdasarkan topik. Nama seperti **Permintaan Bantuan Creative** lebih mudah ditemukan dan ditautkan daripada **Ide Baru**.

## Mengolah catatan

1. **Baca catatan dan kaitannya.** Mulai dari Creative Universe, cari topik serupa, dan baca catatan yang terdampak sebelum mengubah isinya. Pertahankan istilah proyek, tujuan, contoh penting, dan batasan yang sudah ditetapkan.
2. **Rumuskan kebutuhan.** Jelaskan siapa yang memakai fitur, kapan fitur dipakai, dan hasil yang harus tercapai. Pecah beberapa tujuan yang berdiri sendiri menjadi bagian atau catatan yang sesuai.
3. **Susun alur utama.** Tulis langkah bernomor sejak pemicu sampai hasil akhir. Pada tiap langkah, sebutkan tindakan pengguna, pemeriksaan sistem, dan perubahan data jika ada. Tulis kondisi alternatif di dekat langkah yang memicunya.
4. **Tetapkan aturan dan izin.** Catat siapa yang boleh melakukan tiap tindakan, terhadap data apa, pada status apa, dan apa yang terjadi setelahnya. Tautkan aturan akses bersama ke Peran dan Hak Akses.
5. **Turunkan kebutuhan data.** Mulai dari data yang harus diketahui untuk menjalankan proses. Untuk setiap kelompok data, catat nama kolom, kegunaan, sumber, wajib atau opsional, contoh nilai jika membantu, dan aturan validasi atau relasi yang sudah diketahui. Usulkan skema fisik setelah kebutuhan proses jelas.
6. **Tulis skenario gagal dan penerimaan.** Catat kondisi, respons yang terlihat oleh pengguna, keadaan data setelahnya, dan langkah pemulihan. Ambil kasus yang relevan seperti akses ditolak, data kosong atau duplikat, permintaan berulang, perubahan bersamaan, integrasi gagal, atau aksi berhenti di tengah.
7. **Catat keputusan yang masih terbuka.** Nyatakan apa yang perlu diputuskan, pilihan yang diketahui, dan bagian yang bergantung padanya. Ajukan pilihan yang masuk akal dengan alasan singkat. Minta klarifikasi saat pilihan mengubah cakupan, hak akses, kepemilikan data, atau pengalaman pengguna secara berarti.
8. **Rapikan navigasi.** Pilih catatan utama untuk tiap topik, perbarui tautan dari catatan terkait, lalu periksa judul, tautan, dan konsistensi istilah. Perbarui Creative Universe ketika susunan proyek berubah.

## Sinkronisasi perubahan catatan dan skema

- Setiap penambahan, perubahan, penggabungan, pemindahan, atau penggantian nama catatan harus disertai pemeriksaan catatan terkait. Cari hubungan dari tautan, istilah, alur, peran, status, peristiwa, serta nama tabel dan kolom. Perbarui semua bagian yang terdampak dalam pekerjaan yang sama, termasuk halaman Creative Universe, skenario uji, dan rujukan navigasi jika relevan.
- Jika keputusan mengubah data, tinjau dan perbarui tabel terkait dalam folder Skema Database. Periksa kolom, tipe logis, kunci, relasi, nilai status, validasi, dan aturan akses yang terdampak. Jika menambah tabel, buat satu catatan per tabel dan masukkan ke indeks kelompok yang sesuai di Katalog Skema Database. Jika definisi belum pasti, tandai sebagai usulan atau keputusan terbuka. Perubahan yang hanya menyentuh kata atau tata letak cukup diperiksa dampaknya.
- Jika skema berubah lebih dulu, selaraskan catatan fitur dan skenario uji yang memakai tabel tersebut. Sebelum selesai, periksa kontradiksi dan tautan yang rusak.

## Penempatan catatan dan Graph View

Folder vault saat ini dibagi menurut pokok bahasan. Creative Universe.md tetap berada di akar vault sebagai halaman utama. Setiap kelompok memiliki satu catatan indeks.

| Folder | Isi |
| --- | --- |
| Fondasi Portal | Struktur Main App dan Sub App, autentikasi, onboarding, akun, profil Creative, serta hak akses bersama |
| Main App | Fitur portal seperti Home, percakapan, notifikasi, pengaturan akun, dukungan, serta dashboard |
| Tampilan | Dokumentasi semua view dan komponen antarmuka Creative Universe. Kelompokkan menurut area atau modul dan rujuk aturan dari catatan sumber. |
| Teknis dan Pengujian | Keputusan teknis, hosting, deployment, dan skenario uji lintas fitur |
| Skema Database | Satu catatan untuk setiap tabel, terdaftar di Katalog Skema Database |

Saat pengguna meminta agen mengolah catatan yang baru dibuat atau diubah, lakukan langkah ini.

1. Baca isi catatan dan cari catatan yang membahas kebutuhan sama. Gabungkan jika sesuai aturan penggabungan. Pertahankan detail unik dan tentukan lokasi berdasarkan topik utama.
2. Jika catatan perlu berdiri sendiri, pilih folder dari tabel di atas. Catatan yang menyentuh beberapa area cukup disimpan pada satu tempat yang paling sesuai dengan tujuan utamanya. Selaraskan aturan dan rujukan di area lain jika terdampak.
3. Jika topik memiliki beberapa catatan dalam satu kelompok yang sudah ada, boleh buat subfolder dengan indeks di bawah kelompok tersebut. Buat folder dan indeks baru sebagai cabang utama hanya bila lingkupnya mandiri, berbeda dari kelompok yang ada, dan cukup luas untuk menampung beberapa catatan. Sub App seperti ODCS dapat menjadi cabang sendiri setelah alur dan topiknya mulai dirinci.
4. Pindahkan dan beri nama catatan berdasarkan isinya meskipun awalnya dibuat di akar vault. Periksa benturan nama dan perbarui tautan jika nama atau path berubah. Jika penempatan punya konsekuensi yang berarti bagi batas modul atau kepemilikan, jelaskan pilihan yang masih terbuka.
5. Perbarui indeks kelompok. Tambahkan tautan langsung dari Creative Universe ke indeks jika ada cabang utama baru. Untuk subfolder, hubungkan indeks subfolder dari indeks kelompok yang menaunginya. Periksa kategori, tautan, dan dampak terhadap skema sebelum selesai.

Gunakan pola wikilink Creative Universe → indeks kelompok → catatan atau indeks subfolder. Catatan boleh menautkan balik ke indeks terdekat. Tulis rujukan silang antarfungsi sebagai teks dengan judul lengkap agar tetap dapat dicari tanpa menambah garis silang di Graph View. Untuk Skema Database, gunakan jalur Creative Universe → Katalog Skema Database → indeks kelompok tabel → catatan tabel. Tempatkan tabel baru pada kelompok yang paling sesuai, lalu perbarui indeks kelompok itu. Buat kelompok baru bila beberapa tabel memiliki fungsi bersama yang berbeda dari kelompok yang ada. Tulis rujukan fitur dan nama tabel dalam relasi sebagai teks atau kode, dan tetap sertakan rujukan itu saat mencari dampak perubahan.

## Dokumentasi view dan komponen

- Untuk merancang tampilan Main App baru, gunakan keputusan dan kebutuhan yang terdokumentasi di Fondasi Portal dan Main App. Referensi proyek lama digunakan hanya jika pengguna memintanya untuk pembahasan tertentu.

- Catat susunan sebuah view dengan merujuk ID dan nama komponen dari katalog. Simpan definisi komponen dalam satu catatan di area pemilik. Pakai ulang catatan dan ID tersebut untuk view lain.
- Setiap catatan komponen wajib punya satu entri pada katalog terkait. Gunakan satu Katalog Komponen untuk semua area Creative Universe dengan ID tetap CMP-NNN. Saat menambah, mengganti nama, memindahkan, atau menggabungkan komponen, perbarui katalog dan semua view pemakainya.
- Dokumentasikan fungsi, pemakaian, data, tindakan, rujukan akses, serta kondisi yang relevan. Catat varian bersama definisi utama jika fungsi dan aturan interaksinya sama. Perincian aturan bisnis tetap merujuk catatan fitur sumber.
- Gunakan jalur Creative Universe → Tampilan → Katalog Komponen → catatan komponen di Graph View. Tautkan indeks area tampilan dari Tampilan. Rujukan dari view ke komponen memakai ID dan nama dalam teks biasa.

## Menggabungkan atau memisahkan catatan

| Situasi | Tindakan |
| --- | --- |
| Dua catatan menjawab pertanyaan yang sama, memberi aturan yang sama, atau menjelaskan tahapan dari satu alur yang pendek | Gabungkan ke catatan dengan judul paling tepat. Pertahankan semua detail unik dan perbarui tautan yang merujuk ke catatan lama. |
| Dua catatan terkait tetapi punya tujuan, pemilik, aturan, atau siklus perubahan sendiri | Pertahankan keduanya dan hubungkan pada titik yang relevan. Autentikasi dan Sesi membahas cara masuk, sementara Pengelolaan Akun membahas status dan pengelolaan akun. |
| Satu aturan dipakai oleh banyak fitur | Tetapkan satu catatan rujukan dan tautkan dari fitur yang menggunakannya. Jika satu fitur punya pengecualian, jelaskan pengecualian itu di catatan fitur. |
| Isi dua catatan bertentangan | Pertahankan konteks kedua versi, tandai konflik, dan gunakan keputusan terbaru yang sudah jelas. Jika belum ada keputusan, catat pertanyaan yang perlu dijawab. |
| Catatan lama sudah digabung tetapi masih dipakai sebagai referensi | Perbarui tautan yang diketahui. Simpan catatan lama sebagai pengarah singkat jika alamatnya masih dibutuhkan. |

Sebelum menggabungkan, baca kedua catatan sampai selesai. Bawa keputusan, contoh, dan pertanyaan yang belum selesai ke catatan tujuan. Setelah penggabungan, baca hasilnya sebagai satu alur dan pastikan setiap detail penting masih bisa ditemukan.

## Aturan penulisan

- Saat merapikan catatan, agen boleh langsung mengganti nama file yang sementara, terlalu umum, atau kurang sesuai dengan isinya. Pilih nama singkat yang mencerminkan topik utama, samakan judul di dalam catatan, lalu perbarui semua tautan Obsidian yang merujuk ke nama lama, termasuk tautan ke bagian dan alias. Periksa agar nama tujuan tidak bertabrakan dan semua tautan tetap berfungsi. Pertahankan nama yang sudah jelas atau yang sengaja ditetapkan pengguna.
- Gunakan bahasa Indonesia yang langsung dan judul sesuai fungsi. Pakai nama yang sama untuk judul utama, nama file, dan istilah yang muncul di catatan lain.
- Gunakan langkah bernomor untuk prosedur, tabel untuk data atau matriks izin, dan daftar singkat untuk keputusan.
- Gunakan wikilink Obsidian untuk navigasi sesuai aturan Penempatan catatan dan Graph View. Dalam tabel Markdown, escape pemisah alias wikilink dengan backslash atau gunakan wikilink tanpa alias.
- Tulis aturan yang sudah disepakati sebagai **Keputusan**. Tandai perilaku tambahan sebagai **Usulan**, dasar kerja sementara sebagai **Asumsi**, dan pilihan yang belum selesai sebagai **Pertanyaan terbuka**. Saat keputusan berubah, perbarui catatan rujukan dan beri catatan dampaknya jika alur lain ikut berubah.
- Pisahkan kebutuhan pengguna dari pilihan implementasi. Contohnya, kebutuhan pengguna adalah melihat status permintaan. Tabel, endpoint, atau komponen yang menyediakannya dirinci di Spesifikasi Teknis dan Deployment saat diperlukan.
- Simpan nama konfigurasi dan penanggung jawab dalam dokumentasi. Simpan nilai password, API key, dan token di penyimpanan rahasia.
- Catat data dan aturan secukupnya untuk keputusan saat ini. Catatan fitur kecil boleh ringkas selama perilaku dan hasilnya bisa diuji.

## Kerangka catatan fitur

Salin bagian yang relevan saat ide sudah siap dirinci.

~~~markdown
# Nama Fitur

## Tujuan dan pengguna
Masalah, pengguna, pemicu, dan hasil yang dibutuhkan.

## Cakupan
Bagian yang dikerjakan pada rilis ini dan bagian yang ditunda.

## Alur utama
1. Tindakan pengguna.
2. Validasi sistem dan perubahan data.
3. Hasil yang terlihat oleh pengguna.

## Aturan dan hak akses
Peran, tindakan, cakupan data, syarat, dan perubahan status.

## Kebutuhan data
| Data atau kolom | Fungsi | Sumber | Wajib | Validasi atau relasi |
| --- | --- | --- | --- | --- |

## Skenario gagal
| Kondisi | Respons pengguna | Keadaan data dan pemulihan |
| --- | --- | --- |

## Kriteria penerimaan
Dalam kondisi tertentu, ketika pengguna melakukan tindakan, sistem menghasilkan respons yang dapat diperiksa.

## Keputusan dan pertanyaan terbuka
Apa yang sudah disepakati, apa yang diusulkan, serta apa yang masih menunggu keputusan.

## Catatan terkait
Tautan ke catatan induk dan aturan yang dipakai bersama.
~~~

## Contoh dari ide ke spesifikasi

**Catatan mentah.** “Kalau divisi lain butuh bantuan Creative, mereka bisa minta lewat app dan lihat itu sudah diproses belum.”

**Kebutuhan.** Pengguna di luar Creative bisa mengirim permintaan bantuan dan melihat status permintaannya sendiri.

**Alur usulan.** Pengguna mengisi permintaan, sistem memvalidasi isinya dan membuat nomor permintaan, kemudian pengguna melihat permintaan tersebut di daftar miliknya.

**Data awal.** ID permintaan, ID pemohon, ringkasan, deskripsi, status, waktu dibuat, dan waktu diperbarui.

**Kriteria penerimaan.** Ketika pengguna yang memiliki izin mengirim formulir valid, sistem membuat satu permintaan dan menampilkan nomor serta status awalnya. Permintaan itu muncul di daftar milik pengguna.

**Pertanyaan terbuka.** Siapa penerima pertama, data apa yang wajib diisi, status apa yang boleh dilihat pemohon, dan apakah permintaan ditangani di ODCS atau modul lain. Contoh ini masih berupa usulan.

## Pemeriksaan sebelum implementasi

Satu fitur siap dijadikan dasar implementasi apabila hasil yang dituju jelas, cakupan rilis ditetapkan, langkah dan izin dapat diikuti, data yang dibutuhkan teridentifikasi, serta alur normal dan kasus gagal dapat diuji. Tautkan keputusan yang sudah disepakati dan tandai keputusan yang masih menghambat pengerjaan. Untuk alur yang melintasi beberapa catatan, rangkum pemeriksaannya seperti di Skenario Uji Akun dan Akses.
