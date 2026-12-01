# Alur Kerja dan Verifikasi Agent

## Alur penugasan

1. Pemilik proyek menyampaikan hasil yang diinginkan kepada CREACODE.
2. CREACODE mencocokkan kebutuhan dengan catatan proyek dan checkout aplikasi yang benar. Catat revisi, perubahan lokal yang ikut diuji, dan ruang kerja yang disetujui.
3. CREACODE memilih worker dan mencatat penugasan pada board `creative-universe`. Jika akses atau fixture belum siap, buat atau pertahankan kartu terblokir. Folder scratch Kanban bukan pembatas filesystem atau jaringan.
4. Sebelum melepas kartu, periksa akses minimum, isolasi, revisi, status awal dan batas percobaan. Jangan melepas kartu hanya untuk mengubah tampilannya menjadi aktif. Worker hanya menangani kartu miliknya dan mengembalikan bukti atau hambatan.
5. CREACODE membaca balik hasil, memeriksa artefak yang disebut, dan melaporkan apa yang belum selesai. QA independen dan penerimaan hasil tidak otomatis memberi izin merge, rilis, atau tindakan produksi.

## Cara membaca status

| Status | Artinya |
| --- | --- |
| Gateway `Online` | Profil terhubung. Bukan tanda agent sedang bekerja. |
| `Idle` di monitor | Monitor tidak mendeteksi aktivitas yang memenuhi kriterianya. Pernah berbeda dengan log sesi CLI CREACODE; periksa sesi atau hasil kerja untuk memastikan. |
| Kartu `blocked` | Syarat penugasan belum terpenuhi. Lihat jumlah percobaan untuk membedakan belum mulai dari berhenti sesudah berjalan. |
| Kartu `done` | Kartu ditutup. Periksa isi hasil dan jenis buktinya sebelum menyatakan QA lulus. |

Agent Monitor: `http://127.0.0.1:8769/`, khusus lokal. Panel **QA Main App** menampilkan status kartu, temuan inspeksi, dan hasil preflight yang dipublikasikan. Galeri screenshot otomatis belum tersedia. Jangan memasukkan rahasia, data akun asli, log mentah, atau isi sesi ke monitor.

## Audit Main App, 1 Desember 2026

- **Kandidat:** aplikasi HEAD `7af04c3345c7ac06ae42b5656dc05f0e59defebc` beserta perubahan lokal yang masuk manifest. Guidebook HEAD `8dadecde37025b3ae4303666019bdde5af483393` beserta perubahan lokal yang dicatat. CREACODE membuat salinan terpisah dan hash baseline.
- **`CU-PF-API-001` PASS:** Laravel nyata, SQLite sementara, Admin sintetis. Home menolak tamu, login berhasil, Home dan Panduan Bantuan terbuka, dan Home kembali menolak setelah logout. Bukan tes browser atau integrasi eksternal.
- **`CU-PF-UI-001` BLOCKED:** langkah yang sama belum berjalan di browser desktop atau mobile. Tidak ada screenshot. Kartu Lens `t_b21b2dd6` nol percobaan; preflight adalah pekerjaan CREACODE.
- **Bukti:** run `preflight-20261201T065513Z-e13f`, manifest lokal di `%LOCALAPPDATA%/CreativeUniverseQA/creative-universe/t_b21b2dd6/preflight-20261201T065513Z-e13f/manifest.json`. Catat ketersediaan fitur dan hasil uji di kolom terpisah. Jangan menganggap kode yang ditemukan atau uji dengan stub setara dengan alur nyata yang lulus.

## Urutan perbaikan yang diusulkan

Prosedur uji satu alur, syarat rilis kartu, dan kriteria bukti: [[Pilot QA CREACODE ke Lens]].

1. Sediakan lingkungan QA terisolasi dengan salinan kandidat, basis data dan akun sintetis, browser bersih, serta koneksi ke luar tertutup atau diarahkan ke sink lokal. Berikan Lens akses hanya ke kandidat dan lokasi bukti yang disetujui. Buktikan akses yang diperbolehkan dan penolakan akses di luar batas.
2. Uji satu alur browser desktop dan mobile lewat Lens. Verifikasi bukti yang diterima CREACODE dan yang bisa dilihat pemilik proyek.
3. Verifikasi handoff nyata CREACODE → Core → CREACODE. Persona dan skill Core sudah diselaraskan; pemeriksaan konfigurasi tidak membuktikan handoff berjalan.
4. Setelah jalur QA terbukti, uji satu perubahan frontend Canvas dan satu build Forge dengan akses sesuai peran. Verifikasi representasi sesi CLI di monitor secara terpisah dari eksekusi kartu.

Kembali ke [[Hermes Agent]].
