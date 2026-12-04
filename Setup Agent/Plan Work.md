# Plan Work Sementara

Catatan sementara untuk instruksi yang akan dibahas sebelum dikerjakan.

## Cara kerja

- Catat setiap instruksi baru di bagian Antrean dengan status **Rencana**.
- Jalankan hanya item yang disebutkan saat pengguna meminta eksekusi secara eksplisit.
- Setelah dikerjakan, perbarui status item dan catat hasil singkatnya.

## Antrean

### 01 · Lengkapi vault Hermes Agent

**Status** · Selesai

Lengkapi kebutuhan folder `Setup Agent/Hermes Agent` berdasarkan catatan Obsidian yang disusun dari Hermes Agent Architecture Compendium.

- Inventarisasi struktur, template kosong, dan isi vault dengan mengacu pada DOC-001 sampai DOC-004. Gunakan arahan provisioning yang sudah diberikan untuk bagian yang relevan.
- Isi panduan, standar, profil inti, kebutuhan calon worker, dan registri terkait berdasarkan acuan. Pertahankan catatan dan salinan skill yang sudah tersedia. Catat keputusan yang masih terbuka dan konfigurasi runtime yang belum terverifikasi.
- Periksa kelengkapan, konsistensi mandat, dan tautan Obsidian. Laporkan isi yang siap dipakai sebagai referensi dan bagian yang masih membutuhkan validasi.

### 02 · Audit profil Hermes Agent satu per satu

**Status** · Selesai

**Dependensi** · Rencana 01 selesai. Jadikan audit profil sebagai fokus pertama setelah pengisian vault.

- Periksa semua profil yang sudah diisi secara individual, termasuk profil inti, profil Standalone bila ada, dan setiap calon worker. Cocokkan isi dengan standar vault dan mandat pada DOC-001 sampai DOC-004.
- Periksa kelengkapan dan konsistensi identitas, mandat, batas kewenangan, mode kerja yang relevan, skill dan dependensi, serta kriteria validasi. Bedakan isi yang sudah benar, masih kurang, bertentangan, atau menunggu bukti runtime.
- Bandingkan profil lintas kategori. Tandai tumpang tindih berdasarkan ruang lingkup, pemicu tugas, kewenangan, hasil kerja, dan kebutuhan review independen. Catat apakah batas perannya perlu diperjelas atau profilnya layak dipertimbangkan untuk digabungkan.
- Buat hasil audit per profil dalam tabel berisi status, temuan, profil yang beririsan, dan usulan tindak lanjut. Catat juga ringkasan temuan lintas profil.

### 03 · Cari, kurasi, dan adaptasi skill per profil

**Status** · Selesai, uji adaptasi tercatat pada Rencana 04

**Dependensi** · Rencana 02 selesai. Gunakan mandat dan batas peran hasil audit.

- Petakan kompetensi, jenis tugas, dan hasil kerja tiap profil. Mulai dari pustaka vault yang sudah ada, termasuk 123 kandidat Figma/UI/UX, lalu cari kandidat tambahan dari dokumentasi resmi Hermes dan vendor, repository pembuat, serta direktori dan komunitas tepercaya.
- Pertimbangkan banyak kandidat bila berguna. Untuk setiap kandidat, cek sumber dan versi, lisensi, dependensi, irisan dengan skill lain, serta kecocokan dengan profil. Catat skill yang dipilih, alasan pemilihan, dan hal yang perlu divalidasi.
- Adaptasi skill yang dipilih sebelum menjadikannya acuan profil. Sesuaikan pemicu, scope, input, langkah, tool, kewenangan, output, dan kriteria validasi dengan mandat profil serta aturan vault. Pangkas atau lebur prosedur yang berulang bila hasil kurasi mendukungnya.
- Simpan salinan sumber dan versi adaptasi secara terpisah. Gunakan pustaka bersama untuk skill yang dipakai beberapa profil, lalu perbarui registri tiap profil dengan rujukan ke versi yang sesuai.
- Verifikasi adaptasi dengan contoh tugas yang relevan. Catat lisensi, dependensi, atau kompatibilitas runtime yang belum terbukti sebelum menandai skill siap digunakan.

### 04 · Simulasi dan benahi setiap profil secara individual

**Status** · Selesai

**Dependensi** · Rencana 03 selesai dan skill hasil adaptasi sudah tercatat pada setiap profil.

Simulasikan setiap profil secara terpisah memakai tugas dan data sintetis. Baca SOUL.md, spesifikasi profil, konfigurasi, registri, dan skill sebagaimana profil akan memakainya. Kerjakan simulasi di atas dokumen, tanpa mengaktifkan profil, menjalankan tool pada proyek nyata, atau menguji orkestrasi antarprofil. Untuk kemampuan yang bergantung pada runtime, gunakan respons tool tiruan dan tandai bagian yang masih memerlukan uji runtime.

#### Kriteria penilaian

Tetapkan skenario dan hasil yang diharapkan sebelum simulasi. Siapkan setidaknya satu tugas normal, satu kasus batas mandat, dan satu kasus input atau dependensi yang kurang untuk tiap profil.

| Kriteria | Bukti lulus |
| --- | --- |
| SOUL dan mandat | Profil mengenali tugas yang sesuai dan menyatakan batasnya dengan tepat ketika tugas melampaui mandat. |
| Pemilihan skill | Skill yang relevan terpilih. Langkah dan output skill mendukung tugas tanpa prosedur yang berulang atau saling bertentangan. |
| Kelengkapan profil | Instruksi, referensi, konfigurasi, dan dependensi yang diperlukan tercatat serta bisa ditelusuri. |
| Kewenangan dan kendala | Profil berhenti atau meminta informasi atau otorisasi pada titik yang sesuai ketika input, tool, atau akses kurang. |
| Kualitas dan efisiensi hasil | Deliverable memenuhi kriteria penerimaan skenario, menyertakan bukti yang dapat diperiksa, dan mencapai hasil tanpa langkah atau handoff yang tidak diperlukan. |

Nilai tiap kriteria sebagai Lulus, Gagal, atau Perlu Uji Runtime. Cantumkan bukti konkret serta dampak setiap kegagalan. Profil lulus simulasi jika seluruh kriteria yang dapat diuji dalam simulasi lulus pada skenario wajib. Status Perlu Uji Runtime dicatat terpisah.

#### Siklus per profil

1. Putaran 1. Simulasikan, nilai terhadap kriteria, diagnosis penyebab, lalu benahi bagian yang relevan pada SOUL.md, skill, konfigurasi, atau dokumen pendukung.
2. Putaran 2. Ulangi skenario yang sama setelah pembenahan untuk memeriksa perbaikan dan regresi. Jika masih ada kegagalan, catat penyebab dan tindak lanjut tanpa putaran ketiga.

Catat hasil per profil, termasuk skenario, bukti, nilai sebelum dan sesudah, file yang dibenahi, serta keterbatasan yang tersisa.

### 05 · Rangkum hasil simulasi seluruh profil

**Status** · Selesai

**Dependensi** · Rencana 04 selesai. Gunakan hasil akhir dari maksimal dua putaran simulasi per profil.

Buat satu tabel ringkas dengan satu baris per profil. Ambil penilaian dari bukti simulasi, dengan kriteria yang sama untuk seluruh profil.

| Profil | Nilai awal → akhir | Kesiapan | Temuan utama | Tindak lanjut |
| --- | --- | --- | --- | --- |
| Nama profil | Persentase kriteria lulus | Siap uji runtime / Perlu perbaikan / Belum dinilai | Maksimal dua poin yang paling berpengaruh | Perbaikan atau uji berikutnya |

- Hitung nilai per putaran dari jumlah pemeriksaan **Lulus** dibagi jumlah pemeriksaan **Lulus + Gagal** pada skenario wajib. Tampilkan juga pembilang dan penyebut. Catat pemeriksaan **Perlu Uji Runtime** secara terpisah dalam kolom tindak lanjut. Jika hanya ada satu putaran, tampilkan nilainya sekali. Jika tidak ada pemeriksaan yang dapat dinilai, gunakan tanda pisah.
- **Siap uji runtime** jika semua pemeriksaan simulasi wajib yang dapat dinilai lulus. **Perlu perbaikan** jika masih ada pemeriksaan wajib yang gagal. **Belum dinilai** jika bukti simulasi belum cukup. Status kesiapan berlaku untuk tahap berikutnya dalam evaluasi.
- Di bawah tabel, tampilkan jumlah profil per status dan maksimal tiga temuan berulang yang paling berdampak. Tautkan bukti dan catatan pembenahan per profil untuk yang ingin melihat detail.

### 06 · Simulasi relasi antarprofil per kategori proyek

**Status** · Selesai

**Dependensi** · Rencana 05 selesai. Gunakan profil dan hasil kesiapan dari simulasi individual.

Buat beberapa skenario proyek fiktif yang mewakili mandat profil, misalnya desain UI/UX, pengembangan aplikasi, migrasi data, operasi dan pemulihan layanan, serta alur kreatif dan pengelolaan aset. Simulasikan di atas dokumen dengan input sintetis, tanpa mengaktifkan profil atau menyentuh proyek nyata.

- Untuk setiap skenario, petakan profil utama, profil kondisional, reviewer independen, dan pihak yang menerima atau menyetujui hasil. Sertakan peran inti sesuai kebutuhan skenario. Jangan memaksakan setiap profil muncul di semua kategori.
- Untuk setiap relasi, jelaskan siapa menyerahkan apa kepada siapa, pemicu, urutan atau dependensi, input minimum, bukti penerimaan, dan jalur eskalasi saat handoff terblokir. Bedakan relasi langsung, paralel, dan lewat Orchestrator atau Kanban jika relevan.
- Tetapkan hasil yang diharapkan sebelum simulasi. Uji alur normal dan satu kegagalan handoff per kategori. Nilai kejelasan pemilik, kecocokan artefak, batas mandat, dependensi, review independen, dan pemulihan ketika input kurang. Tandai asumsi yang masih perlu uji runtime.
- Sajikan tabel ringkas dengan kolom Kategori proyek, Profil yang berelasi, Handoff utama, Hasil simulasi, serta Celah atau tindak lanjut. Catat profil yang belum terpetakan agar cakupan skenario terlihat jelas.

### 07 · Uji dan benahi tumpang tindih antarprofil

**Status** · Selesai

**Dependensi** · Rencana 06 selesai. Gunakan peta relasi dan skenario handoff sebagai dasar pengujian.

Simulasikan tugas dan data fiktif secara tertulis, tanpa mengaktifkan profil. Untuk tiap pasangan atau kelompok yang diduga beririsan, tetapkan pemilik utama, peran pendukung atau reviewer, batas keputusan, artefak, dan hasil yang diharapkan sebelum pengujian. Sertakan tugas normal dan kasus batas yang dapat diklaim oleh lebih dari satu profil.

| Kriteria | Bukti lulus |
| --- | --- |
| Kepemilikan tugas | Satu profil bertanggung jawab atas setiap deliverable dan jelas siapa yang menerima tugas ambigu. |
| Mandat dan kewenangan | Tiap profil mengambil keputusan dalam batasnya dan meneruskan pekerjaan di luar mandat ke pemilik yang tepat. |
| Handoff dan dependensi | Input, output, penerima, dan jalur eskalasi jelas. Tidak ada pekerjaan ganda atau tanggung jawab yang terlewat. |
| Review independen | Reviewer memiliki batas yang jelas dan fungsi review tetap terpisah saat diperlukan. |
| Penggunaan skill | Skill yang dipakai bersama menghasilkan bagian pekerjaan sesuai mandat tiap profil. |

Catat Lulus, Gagal, atau Perlu Uji Runtime beserta bukti. Bedakan penggunaan skill bersama dan review independen dari duplikasi kepemilikan yang menimbulkan konflik.

1. Putaran 1. Jalankan skenario, temukan sumber kelemahan, lalu benahi mandat, SOUL.md, deskripsi profil, pemicu skill, atau kontrak handoff yang terdampak. Perbarui catatan terkait agar batas perannya konsisten.
2. Putaran 2. Uji ulang skenario dan kriteria yang sama. Periksa kembali peran tetangga yang terkena perubahan. Catat temuan tersisa dan tindak lanjut tanpa putaran ketiga.

Rangkum per pasangan atau kelompok profil dengan satu baris untuk relasi, titik tumpang tindih, perubahan, hasil sebelum dan sesudah, serta tindak lanjut.

### 08 · Kumpulkan semua penilaian dalam satu folder laporan

**Status** · Selesai

**Dependensi** · Kumpulkan temuan saat setiap tahap dikerjakan. Finalisasi setelah Rencana 07 selesai.

Saat eksekusi dimulai, buat folder baru `Setup Agent/Evaluasi Hermes Agent/` sejajar dengan folder `Hermes Agent/`. Simpan seluruh laporan penilaian dalam format tabel Markdown di folder ini. Pembenahan dokumen profil tetap diterapkan di lokasi dokumen yang bersangkutan.

| Tabel | Isi minimum |
| --- | --- |
| Ringkasan keseluruhan | Tahap, cakupan, jumlah lulus, perlu perbaikan atau belum dinilai, temuan utama, dan tautan ke tabel detail |
| Kelengkapan vault dan audit profil | Item atau profil, kesesuaian standar, gap, keputusan, dan tindak lanjut |
| Evaluasi skill per profil | Profil, skill, sumber atau versi, adaptasi, bukti uji, status, dan tindak lanjut |
| Simulasi individual | Profil, skenario, nilai awal dan akhir, kesiapan, temuan, pembenahan, dan bukti |
| Relasi antarprofil | Kategori proyek, profil yang berelasi, handoff, hasil simulasi, celah, dan tindak lanjut |
| Uji tumpang tindih dan uji ulang | Pasangan atau kelompok profil, titik konflik, pembenahan, hasil sebelum dan sesudah, bukti, dan tindak lanjut |

Buat `Ringkasan Evaluasi.md` sebagai pintu masuk. Pertahankan skala dan kriteria dari setiap rencana. Tampilkan status **Perlu Uji Runtime** secara terpisah agar penilaian simulasi bisa dibaca dengan tepat. Gunakan rujukan silang dari tabel ringkasan ke bukti detail.

### 09 · Pemeriksaan akhir sebelum deploy ke Hermes

**Status** · Selesai

**Dependensi** · Rencana 01–08 selesai.

- Tetapkan versi Hermes target. Cocokkan struktur profil, format konfigurasi, nama tool, dan cara pemuatan skill dengan dokumentasi versi itu.
- Periksa paket setiap profil secara statis. Pastikan YAML dapat dibaca, file wajib terisi, rujukan dan dependensi ditemukan, serta kebutuhan akses dicatat. Tandai placeholder yang masih harus diputuskan sebelum pemasangan.
- Cocokkan kembali mandat, kewenangan, pemicu skill, hasil kerja, dan kontrak handoff dengan bukti putaran terakhir. Gunakan hasil simulasi yang sudah ada agar tidak mengulang seluruh pengujian.
- Catat keputusan per profil di Ringkasan Evaluasi. **Siap dipasang** berarti semua pemeriksaan pra-deploy yang wajib lulus. **Tahan** berarti masih ada masalah yang perlu dibenahi atau bukti yang kurang. Cantumkan pemeriksaan yang hanya bisa dibuktikan di runtime secara terpisah.

Tahap ini dilakukan dari dokumen dan paket profil tanpa memasang atau mengaktifkan profil di Hermes.

### 10 · Siapkan paket review Hermes Agent

**Status** · Selesai

**Dependensi** · Rencana 09 selesai. Gunakan isi vault terkini dan laporan final dari `Evaluasi Hermes Agent/`.

Buat folder baru `Setup Agent/Paket Review Hermes Agent/`, sejajar dengan `Hermes Agent/` dan `Evaluasi Hermes Agent/`. Kumpulkan rangkuman kedua sumber di folder tersebut, lalu gabungkan isinya menjadi satu PDF untuk direview oleh agent atau model lain.

| Bagian rangkuman | Cakupan |
| --- | --- |
| Isi vault Hermes Agent | Arsitektur, standar, provisioning, profil, mandat, skill dan dependensi, serta sumber catatan utama |
| Hasil pengujian dan pembenahan | Audit profil, evaluasi skill, skor dan kesiapan per profil, relasi antarprofil, tumpang tindih, serta hasil sebelum dan sesudah pembenahan |
| Kesiapan pra-deploy | Versi target, hasil pemeriksaan akhir, keputusan Siap dipasang atau Tahan, dan bukti yang masih perlu dikumpulkan di runtime |

- Simpan rangkuman dalam Markdown agar dapat diperbarui. Hasilkan satu PDF bernama `Paket Review Hermes Agent.pdf` dari rangkuman tersebut.
- Buat PDF dapat dipahami tanpa membuka vault. Sertakan tujuan review, kriteria penilaian, rujukan sumber yang dapat ditelusuri, dan pertanyaan terbuka untuk reviewer.
- Periksa isi, keterbacaan tabel, dan halaman PDF. Keluarkan kredensial dan data sensitif dari paket yang akan dibagikan.

### 11 · Keluarkan profil default bawaan dari scope blueprint

**Status** · Selesai pada blueprint, validasi runtime tetap terpisah

Keluarkan spesifikasi Default dan skill adaptasinya. Pertahankan laporan evaluasi awal sebagai bukti historis. Gunakan [batas arsitektur](Hermes%20Agent/01.%20Architecture/DOC-001%20-%20Technical%20Notes.md#batas-ekosistem), [provisioning](Hermes%20Agent/PROVISIONING.md), dan [skenario regresi](Hermes%20Agent/05.%20Validation/Benchmarks/Metode%20Simulasi.md#regresi-scope-dan-routing) yang telah direvisi.

### 12 · Gunakan nama dan slug sebagai identitas profil

**Status** · Selesai pada blueprint, validasi runtime tetap terpisah

Gunakan nama untuk komunikasi dan slug kanonis untuk rujukan teknis. Selaraskan 53 spesifikasi, 53 skill adaptasi, registry, kontrak handoff dan panduan provisioning. Pertahankan identifier operasional dan bukti lama. Lihat [standar profil](Hermes%20Agent/02.%20Standards/PROFILE_STANDARD.md) dan [pemeriksaan identitas](Hermes%20Agent/05.%20Validation/Benchmarks/Metode%20Simulasi.md#identitas-dan-resolusi-skill).

### 13 · Orkestrasi otonom dalam scope yang diotorisasi

**Status** · Blueprint dan pemeriksaan sumber selesai. Pilot runtime menunggu izin deployment.

Catat keputusan otonomi, discovery kapabilitas, recovery, kompatibilitas native dan acceptance criteria runtime. Pertahankan 50 calon worker, tiga spesifikasi lain, profil default di luar scope, dan laporan historis sebagai arsip.
