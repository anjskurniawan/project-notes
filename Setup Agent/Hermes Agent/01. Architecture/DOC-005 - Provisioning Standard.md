# DOC-005 · Obsidian Vault & Profile Provisioning Standard

Versi acuan 1.0 · Usulan standar internal

## Pembagian lingkungan

| Lingkungan | Tanggung jawab |
| --- | --- |
| Obsidian | Master spesifikasi, standar, konfigurasi rencana, skill disetujui, dan dasar pengujian |
| GitHub | Version control dan backup |
| Hermes | Provisioning, eksekusi, konfigurasi aktif, kredensial, memory dinamis, sesi, Kanban, dan log |
| NotebookLM | Pembelajaran dan evaluasi konsep |

Obsidian mencatat versi dan keputusan deployment. State aktif dicatat oleh Hermes. Data runtime yang layak dipakai kembali masuk master melalui usulan, review, persetujuan, pembaruan spesifikasi, implementasi, validasi dan registrasi.

## Batas target

Pilih slug spesifikasi aktif dari [[Profile Registry]] dan targetkan satu profil bernama yang terpisah dengan lokasi tujuan eksplisit. Template Standalone perlu diinstansiasi dengan domain dan slug yang disetujui sebelum menjadi target. Profil default bawaan Hermes Desktop dikelola terpisah. Terapkan pemeriksaan identitas, lokasi tujuan, resource bersama, dan rollback di [[PROVISIONING]] sebelum menyusun rencana pemasangan.

## Kontrak profil dan resource

Entry point PROFILE.md memiliki `name`, `slug`, jenis, domain, versi, status, standar, dan dependensi. Gunakan nama untuk tampilan dan slug untuk referensi teknis. Status spesifikasi menggunakan draft, review, approved, atau deprecated. Gunakan SOUL.md untuk mandat dan konfigurasi untuk model, tool, serta runtime. Gunakan SKILL_REGISTRY.md, VALIDATION.md, CHANGELOG.md, .env.example, dan template memory sesuai kebutuhan. Folder skills dan plugins menyimpan komponen spesifik profil.

Simpan skill, definisi MCP, plugin, pengetahuan, dan template yang dipakai bersama di Shared Resources. Setiap profil menautkan resource yang dibutuhkan dan versi sumbernya. Provision hanya komponen yang didukung versi target. Vault ini berfungsi sebagai master internal.

## Tata kelola

Human menentukan profil dan menyetujui perubahan runtime. Provisioner membaca [[PROVISIONING]] serta PROFILE.md, menyelesaikan dependensi, menjalankan preflight, melaporkan rencana, menerapkan perubahan yang disetujui, memvalidasi, lalu registrasi. Gunakan akses minimum dan satu profil dalam scope permintaan. Jika ada konflik, spesifikasi kurang, atau profil bernama tujuan sudah terisi, laporkan sebelum melanjutkan. Jika tujuan atau resource yang akan ditulis beririsan dengan profil bawaan, hentikan rencana. Siapkan rollback dan bukti penerimaan.

## Kompatibilitas Kanban pada versi target

Pemeriksaan ini menggunakan [panduan Kanban resmi pada revisi `8fc0374`](https://github.com/NousResearch/hermes-agent/blob/8fc0374447313e276f6b9a2764bfc750190c966a/website/docs/user-guide/features/kanban.md), commit yang ditunjuk oleh tag v0.23.4 dan dipakai pada pemeriksaan pra-deploy terdahulu. Temuan di bawah berasal dari pembacaan dokumentasi dan sumber.

| Bagian | Perilaku yang ditemukan | Keputusan blueprint |
| --- | --- | --- |
| Lifecycle dan dependensi | Kartu memiliki fase triage, todo, ready, running, blocked, review, done dan archived. Kartu yang menunggu parent tetap tertahan. Tool `kanban_create` menerima assignee, parents dan idempotency_key. `kanban_link` menolak child yang sudah berjalan di luar kondisi task pemilik yang dijelaskan dokumentasi. | Buat graf sekecil mungkin. Tetapkan input, penerima dan batas klaim sebelum dispatch. Cek siklus, termasuk deadlock semantik pada kartu pendukung. |
| Dispatcher dan scheduling | Gateway menjalankan loop dispatcher bila diaktifkan. Sumber menunjukkan promosi, pemilihan kandidat dari ready/review, klaim, pemeriksaan kapasitas, reclaim, dan spawn. Jadwal mulai mendatang dan batas konkurensi memang didukung. | Pilih satu dispatcher pilot, batasi profil dan konkurensi sesuai lingkungan. Gunakan tick dan status aktual saat menilai keterlambatan. |
| Registrasi dan assignee | Dispatcher menyelesaikan profil yang terpasang dan dapat membatasi assignee melalui `kanban.dispatch_profiles`. `kanban_create` meminta assignee secara eksplisit. Roster native tidak menyimpan kapabilitas maupun efektivitas izin task. | Cocokkan slug dengan profil bernama yang sudah terdaftar di runtime lewat preflight. Hindari fallback assignee dan jangan masukkan `default` pada allowlist. Hanya lakukan dispatch setelah bukti kesiapan memadai. |
| Dekomposisi | Auto-decomposer native mengolah kartu triage memakai roster dan deskripsi profil. Jalur ini dapat memilih fallback ke profil default bila pihak pengendali tidak eksplisit. | Pertahankan `kanban.auto_decompose: false` pada konfigurasi dispatcher pilot. Orchestrator tetap dapat membuat task dan graf melalui tool native. Hindari pengendali ganda dan penggunaan triage otomatis pada scope ini. |
| Worker dan penyelesaian | Worker yang di-spawn dispatcher memperoleh tool lifecycle dengan konteks klaim. Worker membaca konteks, dapat heartbeat, melaporkan `kanban_complete`, `kanban_request_review`, atau `kanban_block`. Anak `delegate_task` tidak memiliki klaim lifecycle kartu. Review dapat memakai profil reviewer tersendiri. | Pemilik klaim mencatat hasil dan bukti. Gunakan review native hanya dengan reviewer siap dan terpisah bila dibutuhkan. Simpan artefak scratch melalui attachment yang tercatat atau gunakan workspace yang tahan pemulihan. |
| Retry, unblock, dan reassignment | Dispatcher melakukan reclaim dan memiliki batas kegagalan beruntun. Provider error terminal dapat menghentikan percobaan lebih awal. Penggantian assignee mereset hitungan kegagalan beruntun native. Batas total per unit kerja tetap harus dihitung dari riwayat lintas assignee. Unblock menerapkan kembali fase asal dan gating parent. Block berulang dapat kembali ke triage. Reassign dan unlink tersedia di permukaan CLI native. Skema tool agent tidak menyediakan operasi reassign atau unlink umum. | Baca alasan dan klaim sebelum recovery. Jangan memakai unblock sebagai retry tanpa pemeriksaan. Saat butuh mengubah assignee atau melepas edge, pakai permukaan native yang telah dibuktikan aman untuk automation. Jangan berikan shell atau akses DB umum untuk menutup gap. |
| Notifikasi dan orkestrasi lanjutan | Auto-subscribe saat create dapat mendaftarkan wake pada sesi asal yang didukung. Notifier menangani completed, blocked, gave_up, crashed, timed_out, review_requested dan event perhatian lain yang terdaftar di sumber. `notify` pasif. `wake` membutuhkan gateway hidup, tujuan valid dan admission. Cursor bukan jaminan exactly-once. | Jadikan sesi gateway Orchestrator bernama sebagai jalur utama. Uji routing wake ke profil dan sesi yang sama. Setiap wake membaca state board terbaru. Gunakan catatan goal persisten untuk memulihkan konteks. |
| Lifecycle sesi | Worker task dijalankan dengan scope profil dan klaim per run. Jalur sesi gateway mengikat policy pada profil yang sesuai serta memeriksa attempt. Percobaan ulang dapat memiliki konteks sesi berbeda. Cron menjalankan sesi baru. SOUL tidak menjadi scheduler. | Simpan state koordinasi pada catatan goal, kartu dan artefak. Uji resume setelah gateway restart dan pastikan tidak ada dua pengendali goal yang menulis bersamaan. |

Rujukan sumber [dispatcher dan worker preflight](https://github.com/NousResearch/hermes-agent/blob/8fc0374447313e276f6b9a2764bfc750190c966a/hermes_cli/kanban_db_dispatch.py), [model preflight](https://github.com/NousResearch/hermes-agent/blob/8fc0374447313e276f6b9a2764bfc750190c966a/hermes_cli/kanban_worker_preflight.py), [pemeriksaan graf dan operasi kartu](https://github.com/NousResearch/hermes-agent/blob/8fc0374447313e276f6b9a2764bfc750190c966a/hermes_cli/kanban_db.py), [schema tool Kanban](https://github.com/NousResearch/hermes-agent/blob/8fc0374447313e276f6b9a2764bfc750190c966a/tools/kanban_tools_schemas.py), [notifier gateway](https://github.com/NousResearch/hermes-agent/blob/8fc0374447313e276f6b9a2764bfc750190c966a/gateway/kanban_watchers_notifier.py), [policy sesi task](https://github.com/NousResearch/hermes-agent/blob/8fc0374447313e276f6b9a2764bfc750190c966a/gateway/session_kanban.py), [profil](https://github.com/NousResearch/hermes-agent/blob/8fc0374447313e276f6b9a2764bfc750190c966a/website/docs/user-guide/profiles.md), dan [cron native](https://github.com/NousResearch/hermes-agent/blob/8fc0374447313e276f6b9a2764bfc750190c966a/website/docs/user-guide/features/cron.md).

### Jalur pilot dan gap yang harus dibuktikan

1. Pakai profil Orchestrator bernama, toolset Kanban untuk platform yang dipakai, board dan workspace terisolasi, dispatcher gateway, dan wake gateway. Dispatcher menelusuri board yang terlihat dari home-nya. Isolasi home dan board dari profil default, lalu uji batas teknis board serta allowlist assignee secara terpisah. Uji bahwa pembuatan kartu dari sesi itu mendaftarkan wake, termasuk saat blocked. Verifikasi nilai subscribed dan tujuan subscription; sesi CLI tanpa jalur persisten tidak cukup. Auto-subscribe chat menggunakan notify+wake. Jika event per task tidak boleh dikirim ke channel pengguna, uji mode wake atau channel internal yang diotorisasi dan pertahankan konsolidasi untuk laporan akhir. Jangan mengandalkan tampilan Desktop sebagai bukti mode tool atau notifikasi.
2. Jika wake hilang atau tertunda, gunakan rekonsiliasi terjadwal lewat cron native pada profil bernama jika toolset, workspace dan scope host terbukti tersedia. Pada jalur wake, cron berperan baca dan memberi sinyal. Jika cron dipilih sebagai pengendali cadangan yang menulis, hentikan jalur mutasi lama atau buktikan serialisasi sebelum beralih. Penjadwalan juga bergantung pada gateway.
3. Uji operasi native untuk reassignment, perubahan edge, dan batas percobaan lintas retry. Bila belum ada permukaan automation dengan scope sempit, tandai gap sebagai penghalang otonomi penuh. Opsi tambahan paling kecil adalah adaptor internal yang hanya memanggil operasi native yang diverifikasi, memeriksa board, operasi, assignee, klaim, path dan otorisasi, serta mencatat hasil. Worker tidak memperoleh adaptor tersebut. Jangan memakai broker eksternal atau menulis langsung ke basis data. Tidak ada adaptor atau job yang diimplementasikan pada perubahan blueprint ini.
