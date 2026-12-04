# Pengajuan Request Design

[[Alur Design ODCS]]

Pengorder Kerja menyiapkan kebutuhan desain melalui lima tahap. Catatan ini mengambil perilaku yang terlihat di source terbaru `apps` dan menandai aturan produksi yang masih perlu direview.

**New Request → 1. Pilih Design → 2. Pilih kategori → 3. Tentukan Designer → 4. Isi brief → 5. Periksa dan kirim**

Kategori Design menjadi spesialisasi untuk menyaring kandidat Designer. Pengorder Kerja memilih Designer ketika ada dua atau lebih kandidat yang cocok dengan kategori, termasuk saat ketersediaan jadwalnya terbatas. Task Big Project dari arahan CEO dibuat langsung di ODCS Design oleh Manajer Creative Production atau SPV Design. Lihat [[Alur Design ODCS#Big Project arahan CEO]].

## Task dari client eksternal

Designer yang menangani pekerjaan client eksternal memiliki izin khusus untuk membuat task Design untuk dirinya sendiri di ODCS. Untuk Doran Souvenir, jalur penerimaan brief dari client mengikuti koordinasi melalui Sales Souvenir sesuai SOP.DSI.CRP.02 Rev.00 bagian 5.2. Designer terkait membuat task dan mencatat persetujuan yang sudah diberikan client di ODCS. Pencatatan ACC tidak memerlukan screenshot chat atau lampiran bukti. Dengan izin ini, pencatatan task dan ACC dapat berjalan tanpa menunggu Sales Souvenir menginputnya di portal. Manajer Creative Production dan SPV Design dapat menetapkan kategori Design pada Designer. Untuk kategori yang menangani client eksternal, izin membuat task sendiri dan mencatat ACC client langsung mengikuti penetapan kategori tersebut.

## Catatan atomik

- [[Jenis Pekerjaan Design]] — titik masuk, navigasi tahap, dan akibat mengubah jenis pekerjaan.
- [[Kategori Design]] — kategori layanan, contoh dan relasinya ke spesialisasi serta kebijakan task.
- [[Pemilihan Creative Designer]] — kandidat, profil, beban kerja, antrean, spesialisasi, dan metrik.
- [[Pemetaan Kategori ke Kuadran Design]] — draf padanan untuk 56 kategori yang bisa dikoreksi.
- [[Matriks Kuadran Design]] — acuan Q1–Q4 dan pemetaan kategori.
- [[Brief dan Referensi Design]] — judul wajib, editor dokumen, referensi, prioritas kuadran, dan deadline.
- [[Draft Request Design]] — simpan, pulihkan, dan lanjutkan pengisian.
- [[Review dan Pengiriman Request Design]] — periksa isi sebelum mengirim dan serahkan ke pemeriksaan brief.

## Batas yang dicek

Source apps menampilkan lima tahap. Pemilihan agent membaca API yang tersedia, tetapi aksi selesai pada prototipe belum menciptakan task, menyimpan draft ke server, atau mengunggah file. Setelah pengiriman nyata dirancang, alurnya berlanjut ke pemeriksaan brief dalam Alur Design ODCS.

Rujukan lokal ada di `C:/laragon/www/apps/frontend/src/features/odcs`, terutama `components/new-request-prototype`, `components/request-brief-editor`, `components/request-review`, `components/request-references`, `config/new-request-preview`, dan `hooks/use-request-agents`. Catatan rancangan lama ada di `C:/laragon/www/apps/documentation/sub-apps/odcs/NEW-REQUEST.md`. Jika dokumentasi dan implementasi berbeda, temuan perilaku yang dicatat di sini mengikuti source aktif.
