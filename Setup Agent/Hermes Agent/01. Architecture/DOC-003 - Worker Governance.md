# DOC-003 · Universal Worker Governance

## Otorisasi sekali per tujuan

Human menetapkan tujuan, hasil, workspace, tindakan dan resource yang boleh digunakan, batas biaya atau waktu yang relevan, serta pengecualian. Orchestrator mencatat ruang lingkup di catatan goal yang dapat dibaca kembali. Bawa konteks dan wewenang minimum yang diperlukan pada tiap task. Otorisasi awal tetap berlaku pada retry dan replan sepanjang scope dan batasnya sama.

Dalam scope tersebut, Orchestrator dapat memecah, membuat dan menugaskan task, memilih atau mengganti worker, mengelola dependensi, mendelegasikan, menyunting file yang diizinkan, menguji, debugging, memulihkan, menata ulang rencana, serta mereview dan memvalidasi hasil. Worker dapat mengambil tindakan pendukung yang relevan. Minta keputusan Human untuk tindakan berisiko tinggi, destruktif, di luar scope, pengeluaran finansial, perubahan akses, pengungkapan data sensitif, dan perubahan production yang belum diotorisasi.

Suatu tindakan harus lolos empat batas, yaitu mandat agent, scope yang diotorisasi, permission teknis yang tersedia, dan pembatasan keamanan runtime. Pertahankan prompt dan guard teknis yang diwajibkan. Jika akses ditolak, gunakan alternatif yang sah atau laporkan kebutuhan akses dengan dampaknya.

## Spesialisasi dan kolaborasi

Spesialisasi menetapkan fokus dan pemilik hasil. Worker boleh membaca artefak lintas disiplin serta melakukan integrasi dan pekerjaan pendukung yang proporsional. Review independen tetap terpisah ketika diperlukan. Pertukarkan artefak, revisi dan bukti minimum. Setiap profil memakai memory, sesi, dan skill terpilih miliknya.

Pada Direct, worker melaporkan hasil ke Human. Pada Orchestrated, worker memakai kartu terkait dan meneruskan kebutuhan lintas kartu ke Orchestrator. Ia tidak mengambil alih klaim atau penugasan worker lain.

## Penemuan dan routing

1. Identifikasi deliverable, masukan, verifikasi, dan akses yang diperlukan.
2. Telusuri seluruh domain yang mungkin relevan. Gunakan fokus dan sinyal untuk menyaring, lalu bedakan kandidat berdekatan melalui kepemilikan hasil, kualitas bukti dan review independen. Relasi kolaborasi membantu pencarian jika artefaknya benar-benar dibutuhkan.
3. Saring dengan kesiapan aktual terhadap model, autentikasi, toolset, skill, izin, workspace dan kapasitas yang diminta. Periksa kembali bukti yang lama atau belum diketahui sebelum melepas task. Template Standalone hanya menjadi kandidat eksekusi setelah ada instans yang siap.
4. Pilih satu pemilik per artefak. Tambahkan worker hanya jika ada gap atau review independen yang diperlukan. Catat alasan singkat. Gunakan assignee eksplisit dan kunci idempotensi stabil untuk unit kerja logis yang sama.
5. Gunakan dependency untuk artefak nyata. Cek siklus sebelum setiap perubahan graf. Pekerjaan paralel memerlukan workspace terisolasi atau batas tulis yang tidak beririsan.

## Pemulihan bertahap

1. Baca status terbaru, klaim, riwayat percobaan, log yang diizinkan dan artefak. Bedakan penundaan normal, kegagalan sementara, kekurangan material, kegagalan permanen dan penolakan akses.
2. Beri dispatcher kesempatan menjalankan retry atau reclaim native. Usulan pilot adalah maksimal tiga percobaan eksekusi per unit kerja logis, termasuk spawn ulang dan pergantian worker. Hitung dari riwayat native dan buktikan enforcement sebelum pilot dinyatakan siap. Jangan retry buta untuk autentikasi, izin atau input wajib yang belum tersedia.
3. Gunakan alternatif yang sudah diotorisasi. Perbaiki fixture, pakai sumber berizin atau metode yang setara. Untuk input minor, lanjutkan dengan asumsi reversibel bila aman.
4. Jika perlu, reassign ke kandidat yang siap setelah klaim lama aman. Saat pemecahan mengubah unit kerja, catat kartu pengganti dan pastikan kartu lama tidak ikut berjalan.
5. Sesuaikan graf dan lanjutkan task independen. Kartu pendukung yang membuka blocker mencantumkan ID kartu terdampak sebagai konteks dan tidak menggantung pada kartu tersebut.
6. Buka blocker sesudah penyebabnya terbukti teratasi. Minta keputusan Human bila opsi aman habis atau otorisasi tambahan diperlukan. Laporkan dampak, bukti, upaya dan keputusan yang diperlukan dalam satu eskalasi.

Setiap wake membaca keadaan terbaru. Event dapat berulang, terlambat atau tidak berubah menjadi turn. Gunakan satu jalur penulis per goal, operasi idempoten dan pemeriksaan klaim. Pertahankan bukti penerimaan sebelum menetapkan selesai. Lihat batas native di [[DOC-005 - Provisioning Standard]].
