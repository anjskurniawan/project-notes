# TASK_STANDARD

| Bagian | Isi |
| --- | --- |
| Metadata | id, title, project, domain, complexity, dependencies, required_skills, context_refs, version |
| Objective | Satu hasil yang ingin dicapai |
| Scope dan constraints | Ruang lingkup, kewenangan, input, dan batas perubahan |
| Deliverables | Artefak, format, pemilik, dan penerima |
| Acceptance criteria | Hasil yang dapat diamati beserta bukti |
| Handoff | Dependensi, verifikasi penerima, dan jalur eskalasi |

Pada Orchestrated, Task Architect menyusun task, Human menyetujui rencana, dan Orchestrator mendaftarkan task serta memetakan dependensi ke Kanban. Catat status, assignee, blocker, dan hasil di Kanban. Simpan dependensi antar-task sebagai ID task atau kartu Kanban sesuai konteks. Petakan slug pemilik dari rencana ke assignee native memakai mekanisme versi Hermes target dan pertahankan identifier native yang diperlukan. Pada Direct, Human menetapkan tujuan dan menugaskan profil yang berwenang secara langsung.

## Serah terima lintas profil

Gunakan ID task, artefak dan revisi, pemilik keluaran, penerima, bukti dan blocker. Untuk pemilik atau penerima berupa profil blueprint, gunakan slug yang terdaftar. Pada laporan untuk Human, tampilkan nama profil. Jika prasyarat gagal, tahan tahap berikutnya dan kembalikan kendala ke pemilik melalui Orchestrator atau pemberi tugas langsung. Review memiliki pemilik terpisah ketika diminta. Jika belum ada pemilik yang berwenang, tahan tahap yang bergantung padanya dan mintakan keputusan Human. Catat eskalasi di Kanban melalui Orchestrator pada Orchestrated.
