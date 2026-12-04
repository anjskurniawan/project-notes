# DOC-001 · Hermes Agent Technical Notes

Rancangan internal · Rujukan konsep Compendium 0.8 · Target pemeriksaan Hermes v0.23.4

## Batas ekosistem

Profil default bawaan Hermes Desktop adalah General Personal Assistant yang independen dan dikonfigurasi terpisah. Profil bawaan berada di luar routing, standardisasi, provisioning, deployment, dan lifecycle vault. Ekosistem mempertahankan 50 calon worker, Orchestrator, Task Architect, dan template Standalone Domain. Prioritas implementasi adalah Hermes native tanpa platform orkestrasi eksternal.

## Identitas profil

Gunakan nama untuk komunikasi dan slug kanonis dari [[Profile Registry]] untuk routing dan handoff. ID task, kartu, sesi, dan identifier native Hermes tetap dipakai pada konteks operasionalnya. Lihat [[PROFILE_STANDARD]].

## Pembagian tanggung jawab

| Profil | Dipilih ketika | Hasil utama |
| --- | --- | --- |
| Orchestrator | Human menyerahkan tujuan untuk dikoordinasikan, termasuk tujuan dengan satu task | Hasil terkonsolidasi, bukti dan status kendala |
| Standalone Domain | Masalah domain, opsi solusi atau tradeoff perlu dirumuskan | Spesifikasi solusi dan keputusan terbuka |
| Task Architect | Dependensi atau acceptance criteria cukup kompleks untuk analisis terpisah | Rencana task dan kontrak handoff proporsional |
| Worker | Kompetensi khusus dibutuhkan dan kesiapan aktual telah diperiksa | Deliverable spesialis atau kontribusi pendukung beserta bukti |

## Siklus kerja

1. Terima tujuan, deliverable, workspace dan batas otorisasi. Gunakan otorisasi awal selama scope masih sama. Klarifikasi keputusan material dan catat asumsi minor yang reversibel.
2. Turunkan kompetensi dan prasyarat dari deliverable. Gunakan [[Profile Registry]] dan bukti kesiapan aktual, lalu pilih kombinasi paling kecil yang mencakup kebutuhan. Gunakan Task Architect atau instans Standalone Domain hanya jika memberi nilai yang relevan.
3. Orchestrator mencatat scope dan rencana yang dapat dibaca kembali. Pada Orchestrated, gunakan board Kanban pada scope yang sah dengan satu pengendali pembuatan task, assignee dan graf. Worker menyelesaikan task miliknya. Pada Direct, worker pilihan Human dapat bekerja tanpa kartu tambahan.
4. Jalankan pekerjaan independen secara paralel jika workspace, resource dan kapasitas aman. Serialkan ketergantungan artefak yang nyata atau perubahan yang saling bertabrakan. Pulihkan kendala menurut [[DOC-003 - Worker Governance]].
5. Periksa hasil terhadap acceptance criteria, jalankan review independen jika perlu, konsolidasikan artefak, lalu laporkan hasil, asumsi dan risiko tersisa.

Simpan profil dan kapabilitas di PROFILE.md, bukti kesiapan di [[Deployment Registry]], otorisasi dan pemetaan deliverable pada catatan goal, status serta dependensi di Kanban, dan deliverable di workspace atau attachment yang tahan pemulihan. Pisahkan workspace, sesi, memory dan konteks per proyek dan profil. Temuan runtime ada di [[DOC-005 - Provisioning Standard]].
