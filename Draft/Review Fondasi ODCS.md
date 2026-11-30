# Review Fondasi ODCS

Draf historis ODCS. Rangkuman aktif tersedia di halaman ODCS.

Status **Draf untuk ditinjau**. Proyek terbaru memakai nama ODCS dan menyediakan referensi pengalaman pengajuan. Proyek lama memakai nama ODDS dan memiliki implementasi workflow yang lebih lengkap. Bagian usulan di bawah bisa direvisi sebelum menjadi dasar implementasi. Untuk Design, keputusan terbaru ada di Alur Design ODCS, termasuk antrean otomatis setelah brief diterima, review SPV wajib sebelum review Pengorder Kerja, batas revisi sesuai kategori, eskalasi revisi tambahan ke SPV, dan rating wajib setelah task selesai.

## Perbandingan dua implementasi

| Area | creativeuniverse · ODDS | apps · ODCS | Usulan untuk pondasi baru |
| --- | --- | --- | --- |
| Pintu masuk | Pengorder Kerja memilih kategori dan designer, menyusun brief, mengunggah referensi, dan dapat menyimpan draft lewat API. | Wizard lima tahap: Request type, Category atau Specialization, Creative agent, Brief, dan Review. Design dan Video muncul di preview. | Pertahankan pola wizard. Tetapkan kategori yang siap dilayani, pilihan pelaksana, dan sifat wajib field brief per kategori. |
| Agent | Designer profile berisi kecocokan kategori, ketersediaan, dan kapasitas. Backend memeriksa ulang ketika request dikirim. | Endpoint agent dan media tersedia. Agent berasal dari akun Creative aktif dengan profil atau settings, beberapa metrik berasal dari snapshot. All Tasks dan Management Dashboard tampil sebagai preview di source frontend. | Pakai identitas dan spesialisasi Creative Hub. Pisahkan kategori layanan, keahlian, availability, kapasitas, dan status akses. |
| Draft dan submit | Draft dan task memiliki endpoint berbeda. Submit membentuk task dan memindahkan lampiran dari konteks draft. | Save draft menyimpan state komponen dan hilang ketika halaman ditinggalkan atau dimuat ulang. Finish preview belum mengirim task. | Simpan draft persisten. Submit request secara atomik dengan nomor task unik dan perlindungan terhadap pengiriman ulang. |
| Terima brief | Task baru berstatus submitted. Agent yang ditugaskan menerima atau mengembalikan brief. Penerimaan memasukkan task ke antrean dan membuka percakapan. | Belum ada aksi workflow dari backend ODCS yang ditemukan. | Pisahkan pengembalian brief dari revisi hasil. Putuskan siapa memilih agent dan siapa bertindak jika brief terus dikembalikan. |
| Antrean dan SLA | Antrean dipengaruhi kategori, siklus pekerjaan dan skoring. Ada prioritas, skip, pause, reassign, dan perpanjangan deadline. Perhitungan estimasi antrean dan deadline memakai jalur berbeda. | Rekomendasi dan informasi workload digunakan dalam preview. Metrik impor agent tidak membuktikan kapasitas produksi terkini. | Mulai dari urutan antrean yang dapat dijelaskan. Bedakan tanggal yang diinginkan Pengorder Kerja, target yang disepakati, dan estimasi antrean. |
| Produksi dan review | Hasil punya versi. Hasil awal dan hasil revisi Leader masuk review Leader, sementara beberapa hasil revisi Pengorder Kerja langsung ke Pengorder Kerja. | Tidak ditemukan endpoint mutasi task atau review ODCS pada route yang diperiksa. | Setiap review menunjuk versi hasil. Tentukan apakah review Leader wajib untuk semua kategori atau hanya kondisi tertentu. |
| Selesai dan revisi | Persetujuan Client menulis approved_at, tetapi status tetap client_review. Rating menutup task pada jalur biasa. Ada revisi normal, Leader, extra, urgent dan auto-done. | Belum menjadi workflow produksi. | Untuk Design, persetujuan hasil menutup task. Rating wajib dan harus dilengkapi sebelum mengirim request baru. Revisi mengikuti batas kategori dengan persetujuan SPV untuk permintaan tambahan. Auto-done dan aturan Video belum ditetapkan. |
| Histori dan reporting | Tersedia percakapan per task, log waktu, histori keputusan, daily report, dan ranking. Laporan lama mengambil jumlah output dari teks catatan hasil dengan fallback. | Tampilan preview dan data agent tersedia. Belum ada sumber hasil ODCS yang bisa dipakai untuk angka laporan. | Gunakan jumlah output terstruktur dan riwayat task. Pisahkan metrik proses ODCS dari nilai Assessment manusia di Creative Hub. |

## Alur rilis pertama yang diusulkan

| Tahap | Tindakan dan hasil |
| --- | --- |
| Draft | Pengorder Kerja memilih tipe permintaan, kategori dan kebutuhan, lalu menulis brief. Simpan atau lanjutkan draft tanpa membuat nomor task produksi. |
| Pengajuan | Pengorder Kerja meninjau judul, deliverable, referensi, dan tanggal yang diinginkan. Sistem memvalidasi data, izin, dan kelayakan kandidat bila agent sudah dipilih. Setelah tersimpan, Pengorder Kerja melihat nomor dan status task. |
| Pemeriksaan brief | Agent atau petugas yang diberi wewenang menerima atau mengembalikan brief dengan alasan. Pengorder Kerja memperbaiki task yang sama. Setelah diterima, task masuk antrean dan percakapan dibuka sebagai usulan pemicu awal. |
| Antrean dan pengerjaan | Agent melihat urutan dan target. Saat pengerjaan dimulai, sistem mencatat waktu mulai. Jika agent berubah, simpan riwayat dan perbarui peserta percakapan. |
| Hasil dan review | Agent mengunggah hasil berversi. Reviewer yang berwenang menyetujui atau meminta revisi terhadap versi tertentu. Revisi menjadi siklus pekerjaan baru dalam task yang sama. |
| Selesai atau batal | Simpan keputusan dan waktu akhir. Tutup pekerjaan serta percakapan aktif sesuai aturan. Pengorder Kerja dan pihak berwenang masih bisa melihat histori task, versi hasil, dan keputusan. |

Rangkaian status yang bisa dipakai sebagai titik awal adalah **Draft → Menunggu Pemeriksaan Brief → Antrean → Dikerjakan → Review → Selesai**. Tambahkan **Perbaikan Brief**, **Revisi Hasil**, dan **Batal** sebagai jalur alternatif. Jika dipakai dua pihak review, bedakan review internal dan review Pengorder Kerja. Status task, jenis siklus, serta posisi antrean dicatat terpisah supaya dashboard dapat menjelaskan apa yang sedang ditunggu.

### Contoh satu task

Tim Marketing meminta satu KV kampanye melalui ODCS. Brief dikembalikan karena ukuran output belum disebutkan. Setelah Marketing memperbarui brief, agent menerima dan task masuk antrean. Agent mengunggah versi 1. Pimpinan meminta revisi pada versi itu. Agent mengunggah versi 2, Pengorder Kerja menyetujuinya, dan task ditutup jika aturan selesai yang diusulkan dipilih. Semua versi dan alasan revisi tetap tercatat pada satu nomor task.

## Peran dan batas akses yang perlu dipilih

| Aktor | Usulan awal dan pertanyaan |
| --- | --- |
| Pengorder Kerja | Buat draft, ajukan, baca task sendiri, perbaiki brief, dan review hasil jika ditugaskan sebagai reviewer. Putuskan apakah dapat memilih agent final atau hanya mengusulkan. |
| Creative Agent | Baca task yang ditugaskan, periksa brief jika berwenang, mulai kerja, unggah hasil dan menanggapi permintaan revisi. Putuskan apakah agent dapat mengembalikan atau menolak assignment. |
| Manajer dan SPV | Tinjau task sesuai cakupan, tangani pengalihan assignment dan pengecualian target, serta lakukan review internal bila diwajibkan. Tetapkan siapa dapat mengesahkan pembatalan setelah pengerjaan dimulai. |
| Admin | Tetapkan kebutuhan dukungan teknis dan konfigurasi. Akses atas isi task, file, dan chat mengikuti izin aksi yang disetujui. |

Akses menu perlu dibedakan dari izin membaca satu task, mengunduh lampiran, mengubah status, menerima notifikasi, dan membuka arsip. Penugasan ulang perlu menetapkan kapan pelaksana lama kehilangan akses dan bagian histori apa yang masih bisa dilihat.

## Integrasi dengan catatan yang ada

- **Percakapan Langsung dan Grup Task.** Aturan vault menetapkan satu percakapan per task, tersedia di Messages ketika task berjalan dan kembali ke histori ODCS saat selesai. ODDS lama membuka chat saat brief diterima. Keputusan untuk ODCS Design adalah membukanya saat pengerjaan dimulai. Pengorder Kerja dan Designer yang ditugaskan dapat mengirim pesan. Leader yang berwenang dapat membaca sebagai pengawas. Aturan akses mantan peserta masih perlu ditetapkan. Lihat Diskusi Task Design.
- **Pusat Notifikasi.** Kandidat awal adalah request masuk, brief dikembalikan, assignment berubah, hasil siap ditinjau, revisi diminta, dan task selesai. Tentukan penerima per peristiwa. Pemberitahuan mengikuti izin dan mengarah ke task atau versi yang tepat.
- **Creative Hub dan Dashboard Pimpinan Creative.** Kandidat metrik mencakup jumlah pekerjaan selesai, waktu produksi, lama menunggu review, ketepatan waktu, dan jumlah revisi. Tetapkan periode, penyebut, dan sumbernya sebelum menghitung. Nilai Assessment Creative Hub mengikuti rumus versi apps dan penilai tersendiri. Pemetaan indikator ODCS ke nilai masih sebatas rencana dan baru ditinjau setelah review ODCS.
- **Retail Store.** Tugas KV Retail memiliki alur dan histori toko sendiri. Jika ada kebutuhan merujuk silang ke ODCS, tentukan jenis pekerjaan yang dipesan di masing-masing modul dan siapa pemilik status tugas.

## Kebutuhan data usulan

| Kelompok data | Kolom inti dan aturan |
| --- | --- |
| Kategori layanan | ID, kode, nama, tipe permintaan, status aktif, spesialisasi yang cocok, aturan brief, kebijakan target atau review. Simpan versi kebijakan yang berlaku ketika task dibuat jika perubahan harus dapat ditelusuri. |
| Draft dan task | ID draft atau task, nomor task ketika diajukan, Pengorder Kerja, kategori, judul, agent yang diusulkan dan agent aktual bila berbeda, status, tanggal permintaan, deadline target, waktu submit dan selesai. |
| Brief dan deliverable | Task atau draft, deskripsi, daftar output, jumlah, ukuran atau format jika diperlukan, referensi, revisi brief, dan waktu perubahan. |
| File | Pemilik, konteks draft, brief atau hasil, ID objek, jenis, referensi penyimpanan, dan waktu unggah. Izin membaca mengikuti objek yang terkait. |
| Assignment dan antrean | Task, agent, pemberi tugas, mulai dan akhir assignment, alasan pengalihan, posisi antrean atau dasar urutan, jenis siklus, waktu masuk antrean. |
| Hasil dan keputusan | Task, nomor versi unik per task, pengunggah, file hasil, reviewer, keputusan, catatan, waktu. Setiap keputusan merujuk versi hasil tertentu. |
| Revisi serta histori | Task, versi hasil asal, kategori revisi, pihak yang meminta, alasan, status, dan waktu. Histori menyimpan perubahan status, deadline, assignment, dan penutupan. |
| Waktu dan metrik | Catat milestone sejak rilis awal. Jika log waktu diperlukan, simpan jenis aktivitas, mulai, selesai, pelaku dan siklus. Hitung metrik dari data tersebut dengan definisi yang disepakati. |

Skema Database sudah memiliki tabel percakapan yang menunggu relasi fisik ke task ODCS. Daftar di atas menjadi calon tabel logis. Kunci dan tabel baru dirinci setelah status, penugasan, dan aturan review dipilih.

## Skenario gagal dan penerimaan

| Kasus | Hasil yang diusulkan |
| --- | --- |
| Pengorder Kerja menekan submit dua kali atau respons terputus | Satu request menghasilkan satu task. Pengorder Kerja dapat membuka hasil pengajuan yang sama. |
| Agent sudah tidak tersedia saat submit | Pemeriksaan ulang menahan penugasan yang tidak valid. Brief tetap tersedia untuk memilih ulang agent atau diserahkan ke petugas sesuai aturan. |
| File gagal diunggah atau milik draft lain | Sistem menunjukkan file bermasalah. Submit tidak mengambil file yang tidak dimiliki atau belum siap. |
| Brief dikembalikan sebelum produksi | Task tetap sama dan belum masuk antrean. Alasan dapat dibaca Pengorder Kerja dan koreksi dapat dikirim lagi. |
| Reviewer membuka versi N saat versi N+1 sudah tersedia | Backend mencegah persetujuan versi yang sudah diganti, kecuali ada proses eksplisit untuk memilih versi lama. |
| Leader mengganti pelaksana saat sedang bekerja | Simpan riwayat assignment, hentikan log lama bila ada, dan hitung ulang akses task serta peserta chat. |
| Task selesai atau batal ketika pesan hendak dikirim | Periksa state terbaru saat pesan disimpan. Histori yang sudah tercatat tetap tersedia sesuai izin. |
| Realtime atau notifikasi gagal | Perubahan task tetap tersimpan, pengguna dapat melihat status saat memuat ulang, dan pengiriman ulang tidak membuat pemberitahuan ganda. |
| Pengorder Kerja belum merespons | Tampilkan siapa yang ditunggu dan sejak kapan. Default auto-done serta waktunya menunggu keputusan. |
| Jadwal libur atau target diubah | Tampilkan tanggal yang dipakai dan alasan perubahan. Tetapkan acuan laporan tepat waktu agar perpanjangan tidak mengaburkan histori. |

## Daftar review

| Topik | Yang perlu kamu pilih | Keputusanmu |
| --- | --- | --- |
| Cakupan rilis awal | Mulai dari Design saja atau Design dan Video? Kategori apa yang siap menerima pekerjaan? | Belum diisi |
| Assignment | Pengorder Kerja menentukan agent, memilih usulan, atau Leader yang menetapkan? Apa yang terjadi jika semua agent penuh? | Belum diisi |
| Pemeriksaan brief | Siapa yang memeriksa? Kapan brief yang berulang kali dikembalikan perlu eskalasi? | Belum diisi |
| Deadline dan prioritas | Siapa yang bisa mengubah target? Perlukah prioritas dan skip sejak awal? Bagaimana perlakuan hari libur? | Belum diisi |
| Review hasil | Leader selalu meninjau, hanya pada hasil awal, atau hanya kategori tertentu? Siapa reviewer Pengorder Kerja? | Belum diisi |
| Selesai dan rating | Tentukan pemicu selesai serta aturan rating. | Design selesai saat hasil disetujui. Rating wajib 1–5 bintang. Jika tertunda, rating harus diisi sebelum request Design baru dapat dikirim. |
| Revisi dan batal | Tentukan batas revisi dan cara menangani pengecualian serta pembatalan. | SPV Design atau Manajer mengatur kuota per kategori Design. Revisi Pengorder Kerja dihitung saat diajukan pertama kali pada siklus tersebut. Revisi internal tidak mengurangi kuota. SPV Design memutuskan revisi tambahan. Pembatalan masih terbuka. |
| Histori dan percakapan | Kapan chat dibuka, siapa yang boleh menulis, dan siapa bisa melihat arsip setelah assignment berubah? | Belum diisi |
| Metrik dan migrasi | Data histori ODDS apa yang perlu dibawa? Metrik mana yang dapat dipakai di Creative Hub? | Belum diisi |

Pada alur pengajuan Design, kategori digunakan sebagai spesialisasi. Pengorder Kerja dapat memilih ketika ada dua atau lebih Designer yang cocok dan tersedia. Aturan satu kandidat dan tanpa kandidat masih berupa usulan. Rinciannya ada di Pengajuan Request Design. Pemilihan Designer menampilkan profil, beban kerja, antrean, spesialisasi dan metrik. Brief memakai editor dokumen serta bagian referensi terpisah, sedangkan prioritas dan deadline mengikuti aturan kuadran serta tanggal yang diminta.

Keputusan pertama yang paling berpengaruh adalah **siapa yang menetapkan agent**, **siapa yang menyetujui hasil**, dan **kapan task dianggap selesai**. Ketiganya menentukan jalur utama, izin, dan sumber angka dashboard.

## Bukti dari proyek lama

Pemeriksaan dilakukan pada kode, dokumentasi, migration, dan definisi tes. Kedua aplikasi tidak dijalankan atau diubah. Definisi tes memberi bukti skenario yang tersedia untuk diperiksa, sedangkan hasil eksekusinya belum diverifikasi pada review ini.

**Proyek terbaru · C:/laragon/www/apps**

- `documentation/sub-apps/odcs/README.md`, `NEW-REQUEST.md`, `ADOPTION.md`, serta `ODDS-WORKFLOWS.md` menjelaskan batas preview dan pemetaan alur lama.
- `frontend/src/features/odcs/pages/odcs-page/odcs-page.tsx`, `components/new-request-prototype/new-request-prototype.tsx`, dan `hooks/use-request-agents/use-request-agents.ts` dalam folder fitur menunjukkan panel terkini, state draft, Finish preview, dan pembacaan agen.
- `backend/routes/web.php`, `backend/app/Http/Controllers/Odcs/AgentController.php`, serta `backend/tests/Feature/OdcsAgentsTest.php` menunjukkan cakupan API agent.

**Proyek sebelumnya · C:/laragon/www/creativeuniverse**

- `apps/backend/routes/api/odds.php` dan `apps/backend/app/Policies/Odds/TaskPolicy.php` menunjukkan rute, izin dan cakupan task.
- `apps/backend/app/SubApps/Odds/Services/` memuat layanan intake, brief review, antrean, work review, revisi, percakapan, jadwal, dan reporting.
- `apps/backend/database/migrations/2026_06_26_000000_create_odds_workflow_tables.php` memetakan task, brief, antrean, log waktu, hasil berversi, review, revisi, laporan, dan ranking.
- `apps/backend/tests/Feature/Api/OddsWorkflowApiTest.php` berisi skenario request sampai selesai, pengalihan assignment, percakapan, revisi, scheduler, dan pembatalan setelah pengerjaan.
