# Provisioning Hermes Agent

Provisioning dan aktivasi adalah dua keputusan terpisah, masing-masing memerlukan izin Human. Pemasangan berkas dan validasi statis tidak memberi izin dispatch, inferensi, atau pengaktifan gateway. Lihat snapshot aktual di [[Deployment Registry]] dan batas rollout di [[Known Issues]].

## Baseline Windows native

- Gunakan Hermes native `v0.23.4` (`8fc0374447313e276f6b9a2764bfc750190c966a`) untuk merekonstruksi baseline ini. Pertahankan profil yang sudah terpasang; jangan membuat ulang nama yang sama atau mengganti state-nya.
- Untuk 52 profil bernama, pin `model.provider: openai-codex` dan `model.default: gpt-6.2-sol`. Atur `agent.reasoning_effort: high` untuk `orchestrator` dan `task-architect`, serta `medium` untuk 50 worker. Jangan gunakan model fallback (`fallback_providers: []`) pada baseline ini.
- Default bawaan bukan target provisioning, assignee, pengendali, atau fallback agent. Satu pengecualian yang diizinkan adalah **shared OAuth native** `openai-codex` dari store root Default. Jangan salin `auth.json`, ekspor token, login ulang, atau impor kredensial CLI eksternal (`auth.adopt_external_logins: false`). Refresh oleh runtime dapat memperbarui store root; validasi statis hanya memeriksa resolusi native tanpa refresh, inferensi, atau mengungkap nilai rahasia.
- Gunakan `slug` kanonis sebagai nama direktori, identitas native, dan rujukan Kanban. Isi `profile.yaml` `display_name` dari `name` di `PROFILE.md`; perubahan label tidak memigrasikan slug, direktori, sesi, atau referensi Kanban. Standalone Domain tetap template sampai domain dan slug instans disetujui.

## Preflight dan pemasangan nonaktif

1. Pin revisi blueprint dari checkout bersih terpisah dan pastikan `slug` unik. Resolusikan alias, symlink, direktori target, resource bersama dan rollback. Jika target sudah ada, verifikasi identitas dan pertahankan profil. Hentikan pada benturan nama atau scope tulis yang mengenai Default.
2. Terapkan artefak native yang diotorisasi: konfigurasi, SOUL, skill adaptasi yang ditunjuk dan template memory hanya untuk profil baru. Cocokkan `shared_skills` dengan lokasi, registry dan nama front matter; jangan menimpa skill, memory, sesi atau state yang sudah ada. Gunakan baseline model di spesifikasi dan batas toolset yang berlaku pada deployment; status nonaktif tidak membuktikan izin eksekusi.
3. Untuk profil baru yang harus nonaktif, siapkan layout pada staging tersembunyi di volume yang sama tanpa mewariskan model/state atau menyalin kredensial. Pasang dan verifikasi `gateway.standalone: true`, marker park native, `kanban.dispatch_in_gateway: false`, `kanban.auto_decompose: false`, dan tanpa allowlist dispatch pada profil baru. Baru publikasikan ke direktori native secara atomik, tanpa replace atau membuat alias yang menimpa identitas. Jangan memakai jalur pembuatan yang bisa mendaftarkan profil ke owner aktif sebelum guard terpasang.
4. Baca ulang inventaris native, label, SOUL, skill, dua berkas memory, config, sumber OAuth dan status gateway/dispatcher secara baca-saja. Jangan melakukan inferensi, boot gateway, login, atau refresh untuk membuktikan pemasangan statis. Catat hasil tersanitasi di [[Deployment Registry]]. Audit ini tidak membuktikan provider live, toolset aktual, akses workspace, MCP, plugin, atau izin layanan.

## Gerbang aktivasi

Pertahankan batas pilot yang tercatat. Jangan memperluas allowlist, memindahkan board, atau memakai Default sebagai fallback. Saat aktivasi diberi izin terpisah, buktikan toolset pada platform aktual, filesystem, dependensi, akses dan operasi rutin dengan hak minimum. Siapkan rollback, scope home/lock dan board yang terisolasi, allowlist assignee eksplisit yang nonkosong, serta limit retry dan concurrency. Jangan menganggap board slug saja mengisolasi dispatcher.

Gunakan [[Metode Simulasi]] untuk acceptance runtime dan [[DOC-005 - Provisioning Standard]] untuk batas native. Kesiapan model saat spawn tidak membuktikan autentikasi atau akses akhir. Jangan perluas dispatcher sebelum gap lifecycle pada [[Known Issues]] ditutup dan acceptance untuk scope yang diperluas lulus.
