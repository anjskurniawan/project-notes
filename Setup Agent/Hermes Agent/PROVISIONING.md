# Provisioning Hermes Agent

Provisioning adalah tahap terpisah yang memerlukan izin Human. Otorisasi pekerjaan rutin berlaku sesudah lingkungan pilot terbukti siap. Profil default bawaan Hermes Desktop dikelola terpisah dan dikecualikan sebagai target, sumber penyalinan state atau fallback.

## Preflight per lingkungan dan profil

1. Pilih revisi Hermes, slug spesifikasi, profil bernama, board dan workspace yang eksplisit. Instans Standalone memerlukan domain dan slug instans yang disetujui. Resolusikan alias, symlink, tujuan tulis, lokasi bersama, backup dan rollback. Hentikan jika perubahan dapat menyentuh profil default atau resource yang dipakainya.
2. Pastikan profil terpasang dan dapat menjadi assignee pada dispatcher yang dituju. Jalankan pemeriksaan status efektif model dan autentikasi melalui mekanisme status yang sah. Catat status, waktu dan bukti tersanitasi. Jangan baca atau merekam nilai kredensial.
3. Buktikan toolset pada platform eksekusi nyata, skill terpilih, akses filesystem atau sandbox, kebutuhan MCP dan izin layanan. Cocokkan shared_skills dengan registry, folder dan front matter. Periksa workspace dan path dengan operasi non-destruktif yang mewakili jenis tugas sebelum mengandalkan izin. Pisahkan gagal, belum diuji, sedang sibuk dan siap. Periksa lagi data lama atau tidak diketahui sebelum assignment.
4. Verifikasi kebijakan teknis operasi rutin yang diotorisasi. Tetapkan batas minimum per profil dan per task. Uji bahwa operasi yang diizinkan tidak memicu prompt berulang, sementara operasi di luar akses tetap ditolak. Jangan menonaktifkan kontrol teknis atau memberi akses global untuk menghindari prompt.
5. Ajukan satu rencana pemasangan dan rollback untuk profil bernama yang dipilih. Siapkan allowlist assignee nonkosong, scope board, budget retry dan concurrency. Untuk pilot Orchestrator, siapkan akses baca minimum ke vault dan bukti readiness, serta akses tulis terbatas ke catatan goal dan artefak. Draf toolset CLI baru memuat Kanban. Verifikasi toolset file dan platform gateway melalui preflight. Buktikan dispatcher, channel wake, penanganan event berulang, kontrol mutasi, dan pemulihan setelah restart melalui [[Metode Simulasi]]. Periksa kembali path dan resource default melalui batas yang terdokumentasi.

## Bukti kesiapan

Catat hasil pada [[Deployment Registry]], termasuk target native, lingkungan, versi, lingkup akses, pemeriksaan, timestamp dan bukti. Preflight native model saat spawn membantu mendeteksi konfigurasi model yang belum dapat diselesaikan. Ia tidak membuktikan autentikasi, tools, skills atau akses akhir. Baca temuan kompatibilitas di [[DOC-005 - Provisioning Standard]].

Pada deployment yang telah diberi izin, terapkan hanya artefak native pada profil bernama. Profil bawaan dan state-nya berada di luar scope. Promosikan pilot ketika acceptance criteria runtime terpenuhi dan rollback telah dibuktikan.
