# TASK_STANDARD

| Bagian | Isi |
| --- | --- |
| Metadata | ID task, proyek, domain, versi, kebutuhan skill dan referensi |
| Tujuan dan scope | Deliverable, batas tindakan, workspace, akses, asumsi dan rujukan otorisasi awal |
| Pemilik | Slug yang dipilih berdasarkan kompetensi dan kesiapan aktual |
| Handoff | Artefak, revisi, penerima, dependensi yang nyata, bukti dan kondisi buka blocker |
| Acceptance criteria | Hasil teramati, pengujian, dan review independen jika diperlukan |

Pada Orchestrated, Orchestrator membuat satu task atau graf dan dapat memakai Task Architect jika kompleksitas memerlukannya. Gunakan assignee native eksplisit. Pada Direct, jalankan task dalam otorisasi Human tanpa kartu tambahan bila durabilitas dan koordinasi Kanban tidak diperlukan.

Catat dependensi antar-task dengan ID kartu. Sebelum mengubah graf atau assignee, tinjau klaim aktif, siklus, dependensi artefak dan risiko duplikasi. Gunakan kembali kunci idempotensi untuk unit kerja yang sama setelah restart. Gunakan slug terdaftar untuk pemilik dan penerima profil. Nama profil dipakai dalam laporan untuk Human.

Simpan artefak dan revisi pada attachment atau workspace yang tahan pemulihan. Gunakan jalur review native yang telah diuji atau task verifikasi terpisah bila diperlukan. Orchestrator memeriksa bukti sebelum menyatakan tujuan selesai.
