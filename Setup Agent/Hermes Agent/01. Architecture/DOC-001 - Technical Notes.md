# DOC-001 · Hermes Agent Technical Notes

Versi acuan 0.8 · Compendium hlm. 2–5 · Rancangan internal

## Batas ekosistem

Profil default bawaan Hermes Desktop adalah General Personal Assistant yang independen dan dikonfigurasi terpisah. Profil bawaan berada di luar routing, standardisasi, provisioning, deployment, dan pengelolaan lifecycle vault.

## Identitas profil

Gunakan nama profil saat menjelaskan peran kepada Human dan slug kanonis dari [[Profile Registry]] untuk routing, handoff, dan rujukan teknis antarprofil. Nama tampilan dapat diperbarui dengan tetap memakai slug yang sama. Pertahankan ID task, kartu Kanban, sesi, serta identifier native Hermes pada konteks operasionalnya. Lihat [[PROFILE_STANDARD]].

## Pembagian tanggung jawab

| Profil | Mandat | Hasil utama |
| --- | --- | --- |
| Standalone | Konsultasi dan perancangan pada domain tertentu | Spesifikasi proyek bersama manusia |
| Task Architect | Memecah goal menjadi tugas yang dapat diperiksa | Dokumen task, dependensi, dan kriteria penerimaan |
| Orchestrator | Memvalidasi rencana, mendaftarkan tugas, mengoordinasikan, dan mengevaluasi hasil | Task Kanban dan hasil tervalidasi |
| Worker | Menjalankan tugas sesuai spesialisasi dan kewenangan | Deliverable dan bukti verifikasi |

Rancangan awal memakai satu Task Architect dan satu Orchestrator lintas proyek, dengan pool worker bersama. Pisahkan workspace, sesi, dan konteks per proyek. Standalone dan Worker dapat memakai profil yang sama bila kompetensi dan kewenangannya sesuai.

## Alur kerja

1. Human dan Standalone menyusun spesifikasi. Task Architect memecah goal berdasarkan spesifikasi tersebut.
2. Human menyetujui rencana tugas. Orchestrator mendaftarkan task dan dependensinya langsung melalui toolset Kanban.
3. Dispatcher menjadwalkan worker. Worker mengerjakan task sesuai batas dan melaporkan hasil serta kendala melalui Kanban.
4. Orchestrator mengevaluasi hasil terhadap kriteria penerimaan. Human memberi penerimaan akhir.
5. Keputusan strategis kembali ke Human dan Standalone. Perubahan pembagian tugas kembali ke Task Architect.

Pada jalur Direct, Human menugaskan profil terdaftar sesuai mandat dan menerima hasil atau rujukan langsung. Permintaan umum di luar mandat kembali ke Human untuk klarifikasi. Pada jalur Orchestrated, Orchestrator mengatur ulang routing melalui Kanban jika pemilik yang berwenang dapat ditentukan dalam rencana yang disetujui. Jika pemilik belum jelas atau rencana perlu diubah, Orchestrator menahan task dan dependensinya lalu meminta keputusan Human. Lihat [[DOC-003 - Worker Governance]] dan [[TASK_STANDARD]].

| Sumber | Informasi yang dikelola |
| --- | --- |
| Dokumen proyek | Spesifikasi dan keputusan proyek |
| Dokumen task | Tujuan, scope, batasan, deliverable, acceptance criteria, dependensi rencana |
| YAML front matter | ID, judul, proyek, domain, kompleksitas, dependensi, skill, referensi konteks, versi |
| Kanban | Status, assignee native, dependensi operasional, hasil, dan handoff |
| Workspace proyek | Deliverable dan artefak kerja |

Contoh susunan workspace adalah `specifications/`, `planning/GOAL.md`, dan `tasks/TASK-001.md`. Simpan status serta assignee di Kanban agar perubahan operasional memiliki satu sumber.

## Komponen profil

| Komponen | Isi |
| --- | --- |
| `SOUL.md` | Identitas, mandat, perilaku, dan kewenangan |
| `USER.md` dan `MEMORY.md` | Preferensi pengguna dan pengetahuan yang bertahan lintas sesi |
| `skills/` dan `plugins/` | Prosedur kerja dan ekstensi kemampuan |
| `config.yaml` dan deskripsi profil | Model, tools, runtime, dan informasi untuk routing |
| `.env` | Kredensial dan konfigurasi lingkungan runtime |
| `sessions/`, `cron/`, `state.db`, `logs/` | Percakapan, penjadwalan, state operasional, dan diagnostik |

## Analisis dan validasi

- Pembagian tanggung jawab yang paling penting adalah siapa yang boleh merancang, memecah, menerima, dan mengeksekusi tugas. Setiap handoff membutuhkan artefak yang bisa diperiksa tahap berikutnya.
- Gunakan Kanban dan Dispatcher bawaan sebagai rancangan awal. Kebutuhan importer, scheduler tambahan, atau database status baru bisa dinilai setelah alur dasar diuji.
- Uji satu alur lengkap dengan dua task berdependensi. Periksa registrasi ganda, akses workspace, perubahan status, kegagalan dan pemulihan, serta bukti serah terima. Verifikasi nama tool, dukungan Goal Mode, dan heartbeat pada versi runtime yang dipakai.
- Uji dua proyek secara bersamaan untuk memeriksa pemisahan konteks, sesi, dan memory. Uji batas izin filesystem dan tool secara terpisah.

Lanjut ke [[DOC-002 - Worker Blueprint]] dan [[DOC-003 - Worker Governance]].
