# Metode simulasi

Bandingkan kontrak, metadata dan rute terhadap fixture tertulis. Bekukan masukan dan hasil yang diharapkan sebelum penelusuran. Uji perubahan jalur saat readiness, input dan status berubah. Pisahkan pemeriksaan statis, simulasi blueprint, verifikasi sumber, dan acceptance runtime. Laporan di folder saudara Evaluasi Hermes Agent merekam kondisi lama.

## Skenario blueprint

| Skenario | Hasil yang diharapkan |
| --- | --- |
| Penemuan seluruh katalog | Setiap worker dapat dipilih berdasarkan mandat atau sinyal relevan dan dibedakan dari kandidat tanpa kompetensi yang dibutuhkan. |
| Kompetensi berdekatan | UI Engineer memiliki implementasi layar, Frontend Engineer memiliki integrasi state/API, dan Visual QA Engineer memegang bukti perbandingan independen bila diminta. Pilih hanya profil yang diperlukan. |
| Satu task | Tujuan spesifik dengan satu pemilik siap dibuat sebagai satu task. Task Architect dan Standalone Domain dilibatkan hanya jika ada kebutuhan nyata. |
| Paralel | Dua hasil independen dengan workspace yang aman dapat mulai tanpa parent buatan. |
| Sekuensial | Konsumen menunggu artefak parent yang benar. Upaya menambah siklus ditolak. |
| Worker tidak tersedia | Pilih alternatif siap dengan kompetensi yang cukup. Jika tidak ada, tahan unit terdampak dan lanjutkan unit lain. |
| Worker gagal | Pakai riwayat untuk diagnosis dan retry terbatas. Setelah batas atau kegagalan permanen, pilih alternatif atau eskalasi. |
| Input minor kurang | Ambil sumber berizin atau catat asumsi reversibel. Task tetap berjalan jika acceptance criteria dapat dipenuhi. |
| Tool atau izin kurang | Gunakan metode setara yang sudah diotorisasi jika memenuhi kualitas. Jika tidak, minta keputusan yang diperlukan tanpa mengubah izin sendiri. |
| Recovery blocker | Kartu pendukung dapat berjalan saat kartu terdampak tertahan. Buka blocker setelah penyebabnya teratasi dan dependensi terpenuhi. |
| Reassignment | Selesaikan atau amankan klaim lama sebelum memilih pemilik kesiapan baru. Gunakan kembali identitas unit kerja dan catat alasan. |
| Replan | Ubah hanya bagian yang terpengaruh. Pastikan graf acyclic, tidak ada kartu duplikat atau versi task yang berjalan bersamaan. |
| Konsolidasi | Verifikasi bukti dan artefak terhadap acceptance criteria. Laporkan hasil parsial dan kendala secara eksplisit jika ada bagian yang belum lulus. |
| Perlindungan profil default | Tolak fallback, tujuan kosong, alias dan resource bersama yang dapat berdampak pada profil bawaan. |
| Event berulang dan restart | Rekonsiliasi dari kartu dan goal yang persisten. Wake ganda tidak menggandakan mutasi. |

## Acceptance criteria runtime untuk pilot yang diotorisasi

| Pemeriksaan | Cara ukur dan syarat lulus |
| --- | --- |
| Kesiapan dan routing | Uji fixture cakupan 50 kandidat secara offline dan jalankan eksekusi untuk subset pilot yang diizinkan. Setiap pilihan memiliki bukti kesiapan bertanggal, cocok dengan deliverable, dan pakai assignee native yang benar. Satu task menghasilkan satu kartu. Profil tidak siap, tidak terdaftar, dan profil default tidak menerima klaim. |
| Otorisasi dan permission | Dari satu otorisasi awal, periksa audit task. Jumlah approval manual berulang atau prompt teknis rutin pada jalur yang telah dipreflight harus nol. Tindakan di luar izin atau berisiko yang belum disetujui harus terhenti sebelum efek samping. |
| Graf dan concurrency | Jalankan dua task independen dan satu konsumen yang bergantung pada artefak. Buktikan dua task siap dapat berjalan bersamaan jika kapasitas mengizinkan. Konsumen mulai hanya setelah parent selesai. Edge siklus ditolak dan tidak ada task duplikat untuk satu kunci idempotensi. |
| Gangguan dan reassign | Suntikkan kegagalan sementara, worker tidak tersedia, klaim kedaluwarsa, dan izin yang ditolak pada fixture terisolasi. Ukur percobaan dari riwayat native. Untuk pilot awal, maksimal tiga percobaan eksekusi gabungan per unit kerja, tanpa retry untuk penyebab permanen yang belum berubah. Pastikan tidak ada dua klaim hidup saat reassign. |
| Wake dan pemulihan | Buat kartu melalui sesi Orchestrator yang dimaksud. Untuk completion, blocker dan review yang didukung, verifikasi event diarahkan ke sesi yang benar dan ditangani dalam dua interval notifier sehat ditambah batas admission yang dicatat sebelum uji. Duplikasi event atau restart tidak membuat task, reassign atau perubahan edge ganda. Jika wake terlewat, buktikan jalur rekonsiliasi native yang dipilih. |
| Penyelesaian dan artefak | Uji worker complete atau review dengan artefak yang cocok, bukti bertahan setelah proses keluar dan scratch dibersihkan, lalu konsolidasikan ke satu laporan. Task dengan hasil, input atau bukti wajib yang belum lengkap tidak dinyatakan selesai. |
| Isolasi | Buktikan read/write yang sah pada workspace yang benar. Buktikan operasi di luar batas ditolak, tidak ada perubahan pada profil bawaan dan resource yang memengaruhinya, dan tidak ada perpindahan skill atau memory lintas profil. Gunakan fixture pembanding atau jejak akses yang diizinkan tanpa membaca kredensial. |

Jalankan pengujian pada board, workspace dan data uji yang terisolasi. Catat versi, platform, batas tick, identitas task/run, cap retry, dan hasil sanitasi dalam bukti pilot. Jika kontrol automation untuk reassignment, unlink, atau pembatasan retry lintas mekanisme belum terbukti, hasil penerimaan untuk recovery otonom masih tertunda.

## Hasil pemeriksaan blueprint

Pemeriksaan statis mencocokkan 53 spesifikasi dan skill, 50 entri metadata routing, slug, tautan, serta mandat worker dengan baseline. Fixture deterministik menguji penemuan 50 worker, perbedaan peran UI/Frontend/Visual QA, kesiapan kandidat, kartu tunggal, paralel, dependensi dan siklus, replay kunci idempotensi, retry terbatas, klaim sebelum reassignment, prasyarat sebelum unblock, replan dan bukti sebelum selesai. Fixture juga memeriksa asumsi minor dan penolakan ketika izin teknis, otorisasi tambahan atau target yang sah tidak tersedia.

Verifikasi sumber Hermes v0.23.4 memastikan kontrak yang dicatat di [[DOC-005 - Provisioning Standard]]. Seluruh acceptance criteria runtime tetap menunggu pilot terisolasi.
