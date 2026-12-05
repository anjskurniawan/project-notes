# Tabel ODCS

[[Katalog Skema Database]] · [[ODCS]]

Rancangan logis untuk Design, Video, dan Foto. ID tugas stabil untuk histori, chat, agenda, dan bukti Assessment. Kolom tanpa tanda opsional wajib saat baris terkait dibuat. Jenis status, pelaku, dan urutan aksi mengikuti [[Alur Design ODCS]] dan [[Workflow Produksi Video dan Foto]].

## Tugas, bukti, dan histori

| Tabel | Kolom inti | Kunci dan aturan |
| --- | --- | --- |
| odcs_tasks | id bigint, number varchar, kind varchar, requester_user_id bigint, created_by_user_id bigint, title varchar, status varchar, submitted_at datetime opsional, completed_at datetime opsional | PK id, nomor unik, akun merujuk ke users. Pelaku submit dapat berbeda dari Pengorder, misalnya PIC akun atau Leader. |
| odcs_task_assignments | id bigint, task_id bigint, user_id bigint, duty varchar, assigned_by_user_id bigint, assigned_at datetime, ended_at datetime opsional | FK tugas dan akun. Simpan rentang penugasan. Design hanya satu Designer aktif. Produksi bisa punya beberapa PIC dengan tanggung jawab berbeda. |
| odcs_artifact_versions | id bigint, task_id bigint, kind varchar, version_no int, data json, authored_by_user_id bigint, created_at datetime | Unik tugas, jenis, dan versi. Jenis mencakup brief, moodboard, script, dan hasil. Versi yang direview dipertahankan. |
| odcs_artifact_files | id bigint, version_id bigint, storage_ref varchar, name varchar, media_type varchar, size_bytes bigint | FK versi. File dan unduhan mengikuti izin tugas dan aturan versi yang sudah boleh dilihat aktor tersebut. |
| odcs_reviews | id bigint, task_id bigint, version_id bigint, review_step varchar, reviewer_user_id bigint, decision varchar, note text opsional, decided_at datetime | FK ke versi pada tugas yang sama. Satu keputusan efektif per tahap review dan versi. Brief Video menyimpan ACC Pengorder dan Manajer sebagai tahap berbeda pada versi yang sama. |
| odcs_task_events | id bigint, task_id bigint, actor_user_id bigint opsional, event_type varchar, previous_status varchar opsional, new_status varchar opsional, source_key varchar, detail json, occurred_at datetime | Unik tugas dan source_key. Histori menyimpan keputusan, serah terima, koreksi, dan pembatalan. ID event dapat menjadi referensi notifikasi. |

## Design

| Tabel | Kolom inti | Kunci dan aturan |
| --- | --- | --- |
| odcs_design_details | task_id bigint, category_id bigint, quadrant varchar, target_mode varchar, requested_due_at datetime opsional, official_due_at datetime opsional, first_delivered_at datetime opsional | PK dan FK task_id. Tanggal pilihan atau proyeksi antrean terpisah dari deadline SLA resmi. |
| odcs_design_categories | id bigint, code varchar, name varchar, quadrant varchar, sla_minutes int, client_revision_limit int, is_active bool | Kode unik. Simpan durasi, kuadran, dan kuota yang berlaku pada histori tugas agar perubahan konfigurasi dapat ditelusuri. |
| odcs_design_allocations | id bigint, assignment_id bigint, work_date date, minutes int, kind varchar, released_at datetime opsional | Kapasitas harian mengikuti kalender kerja. Proyeksi memasukkan brief yang masih diperiksa untuk opsi tanggal. Alokasi antrean dikukuhkan setelah ACC brief. |
| odcs_design_work_periods | id bigint, assignment_id bigint, phase varchar, started_at datetime, ended_at datetime opsional, stop_reason varchar opsional, source_event_id bigint opsional | Maksimum satu sesi kerja aktif per Designer. Pisahkan produksi awal, revisi internal, dan revisi Pengorder agar laporan SLA memakai fase yang benar. |
| odcs_design_sla_runs | id bigint, assignment_id bigint, duration_minutes int, started_at datetime, due_at datetime, first_delivery_event_id bigint opsional, closed_at datetime opsional | Simpan setiap periode SLA. Reassign karena sakit atau cuti mengikuti aturan hitung ulang dari mulai pengerjaan pengganti. |
| odcs_design_calendar_exceptions | id bigint, work_date date, designer_user_id bigint opsional, effective_minutes int, reason varchar, recorded_by_user_id bigint opsional | Tanpa Designer berlaku umum. Exception menyimpan libur, cuti, atau sakit sesuai cakupan. Histori menyimpan perubahan dan kaitannya dengan target yang dihitung ulang. |
| odcs_design_urgent_requests | id bigint, task_id bigint, requester_user_id bigint, reason text, status varchar, decided_by_user_id bigint opsional, decision_event_id bigint opsional | Satu keputusan efektif per permintaan. Catat tindakan, alasan, posisi yang berubah, dan ID tugas terdampak di event. |
| odcs_design_revisions | id bigint, task_id bigint, review_id bigint, class varchar, replacement_task_id bigint opsional, decision_event_id bigint opsional | Revisi internal dan Pengorder terpisah. Task pengganti terhubung pada tugas asal setelah persetujuan yang sah. |
| odcs_design_ratings | task_id bigint, rated_by_user_id bigint, score int, rated_at datetime | PK task_id, skor 1–5. Untuk revisi yang menjadi tugas baru, tampilkan rating tugas baru pada keduanya. Kedua tugas tetap dihitung di rekap. |

Simpan ACC brief, penguncian versi, alokasi antrean, dan pembuatan grup sekali melalui ID tugas. Hitung ulang kapasitas ketika tanggal disimpan. Pada perubahan prioritas, pertahankan tanggal yang dijanjikan pada tugas terdampak dan catat penyebabnya. Kalender kerja dan hari libur mengikuti [[Matriks Kuadran Design]].

## Video dan Foto

| Tabel | Kolom inti | Kunci dan aturan |
| --- | --- | --- |
| odcs_content_accounts | id bigint, code varchar, name varchar, is_active bool, quota_enabled bool | Kode unik. Task internal atau Foto dapat tidak memiliki akun konten. |
| odcs_content_account_members | account_id bigint, user_id bigint, duty varchar | PK gabungan. Memetakan PIC akun dan hak pengajuan sesuai [[Peran dan Penugasan Video]]. |
| odcs_production_details | task_id bigint, account_id bigint opsional, request_kind varchar, priority_order int opsional, finalization_due_at datetime opsional, publication_due_at datetime opsional, published_at datetime opsional | PK dan FK task_id. Status produksi selesai mengikuti serah terima. Publikasi dan monitoring pada jalur yang berlaku dicatat terpisah dari status produksi. |
| odcs_production_agendas | id bigint, title varchar, starts_at datetime, ends_at datetime, location varchar, session_status varchar | Satu agenda dapat dipakai bersama Video dan Foto. Simpan perubahan jadwal dan konflik yang dimediasi Manajer. |
| odcs_production_agenda_tasks | agenda_id bigint, task_id bigint | PK gabungan dan FK ke agenda serta tugas. |
| odcs_production_agenda_people | id bigint, agenda_id bigint, user_id bigint opsional, name varchar opsional, duty varchar | Pisahkan PIC dan talent. Gunakan akun jika tersedia dan simpan nama untuk pihak tanpa akun. |
| odcs_video_quota_months | id bigint, account_id bigint, period_month date, regular_limit int | Unik akun dan bulan. Bulan mengikuti target finalisasi yang disetujui. Berlaku saat kuota akun diaktifkan. |
| odcs_video_quota_allocations | id bigint, quota_month_id bigint, task_id bigint, kind varchar, state varchar, assigned_at datetime, released_at datetime opsional | Simpan alokasi, pemakaian, pelepasan, dan pemindahan bulan. Maksimum satu alokasi aktif per tugas. Validasi slot dan simpan dalam satu transaksi. Jika target pindah bulan sebelum produksi, cek slot tujuan sebelum melepas slot lama. Sesudah produksi mulai, pertahankan bulan alokasi awal. |

Identitas akun konten dapat memakai katalog yang sama untuk PIC akun, filter timeline, dan kuota. Target per tahap, keputusan perubahan, versi hasil, dan serah terima dapat ditelusuri lewat versi, agenda, serta histori. Data contoh dan nilai kuota tidak ditanam sebagai aturan tetap. Lihat [[Kuota Video per Akun]], [[Jadwal dan Timeline Produksi]], serta [[Penyerahan Hasil Produksi]].
