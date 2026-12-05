# ERD Creative Universe

[[Creative Universe]] · [[PRD Creative Universe]] · [[Katalog Skema Database]]

**Versi 0.1 · 5 Desember 2026.** Ini ERD logis konsep baru. Tabel detail, field opsional, dan aturan data mengikuti katalog. Diagram dipisah per area agar dapat dibaca di Obsidian. Nama pada diagram sama dengan nama rancangan tabel kecuali yang ditandai usulan.

PK adalah identitas unik, FK adalah referensi relasi, dan UK adalah nilai unik. Lambang lingkaran, garis, serta kaki gagak menyatakan nol, satu, atau banyak. Garis putus-putus menunjukkan relasi nonidentifikasi. Garis penuh digunakan saat identitas anak mencakup kunci induk. Relasi yang hanya bersifat referensi laporan atau memerlukan pola lintas objek dijelaskan di bawah diagram.

## Fondasi Portal

```mermaid
erDiagram
    departments o|..o{ users : menaungi
    users ||..o{ auth_identities : memiliki
    users ||..o{ account_device_sessions : membuka
    users ||--o| onboarding_states : menjalani
    users ||..o{ creative_approval_requests : mengajukan
    users ||..o{ creative_memberships : menjalani
    users ||..o| creative_profiles : memiliki
    users ||..o{ user_roles : memperoleh
    roles ||..o{ user_roles : diberikan
    users ||..o{ user_permissions : memperoleh
    roles ||..o{ role_permissions : memiliki
    creative_profiles ||--o{ creative_profile_specializations : memiliki
    specializations ||--o{ creative_profile_specializations : menetapkan

    users {
        bigint id PK
        bigint department_id FK
    }
    auth_identities {
        bigint id PK
        bigint user_id FK
        string provider
        string provider_subject
    }
    user_roles {
        bigint id PK
        bigint user_id FK
        bigint role_id FK
        datetime assigned_at
        datetime ended_at
    }
    creative_memberships {
        bigint id PK
        bigint user_id FK
        datetime joined_at
        datetime ended_at
    }
```

- Satu akun dapat memiliki riwayat sesi, role, dan beberapa rentang keanggotaan. Batas role aktif dan slot pimpinan mengikuti [[Tabel Role dan Izin]]. Izin tambahan memakai user_permissions serta cakupan aksi atau modul yang ditetapkan.
- Identitas provider unik menurut pasangan provider dan provider_subject sesuai [[auth_identities]]. Akses berlaku pada akun dan sesi aktif. Saat pendaftaran Creative pertama ditolak, aturan penghapusan akun dan data onboarding mengikuti [[Pengelolaan Akun]].
- Role pengambil keputusan, pihak pemberi izin, preferensi, dan audit akun merupakan relasi tambahan ke users menurut [[Tabel Akun dan Autentikasi]] dan [[Tabel Onboarding dan Profil Creative]].

## Main App

```mermaid
erDiagram
    users ||--o{ conversation_members : ikut
    conversations ||--o{ conversation_members : memuat
    conversations ||..o{ messages : memuat
    users ||..o{ messages : mengirim
    messages ||..o{ message_attachments : memuat
    messages ||..o{ message_references : menautkan
    odcs_tasks o|..o| conversations : menyediakan_grup
    conversations o|..o| support_tickets : menyediakan_chat
    users o|..o{ support_tickets : melaporkan
    users o|..o{ support_tickets : menangani
    support_tickets ||..o{ support_ticket_events : mencatat
    support_tickets ||..o{ support_ticket_attachments : memuat
    notifications ||--o{ notification_recipients : memiliki
    users ||--o{ notification_recipients : menerima

    conversations {
        bigint id PK
        bigint odcs_task_id FK, UK
        string kind
    }
    support_tickets {
        bigint id PK
        bigint reporter_user_id FK
        bigint assignee_user_id FK
        bigint conversation_id FK, UK
        string status
    }
    notification_recipients {
        bigint notification_id PK, FK
        bigint user_id PK, FK
        datetime read_at
    }
```

- Grup ODCS memakai relasi opsional yang unik per task. Tiket biasa dapat memiliki satu percakapan. Tiket login mencatat kontak sebelum sesi dan dapat memiliki reporter_user_id kosong menurut [[support_tickets]].
- Notifikasi memakai satu peristiwa unik per sumber, jenis, dan referensi kejadian. Tujuan adalah referensi ke objek sesuai jenis sehingga izin dicek kembali pada modul sumber. Log sinyal, audit operasional, dan preferensi tetap mengikuti [[Tabel Notifikasi]], [[Tabel Percakapan]], serta [[Tabel Dukungan dan Operasional]].
- Home, Dashboard, dan ringkasan merupakan tampilan atas data modul. Status proses bisnis tetap dimiliki tabel sumber.

## ODCS

```mermaid
erDiagram
    users ||..o{ odcs_tasks : meminta
    odcs_tasks ||..o{ odcs_task_assignments : menugaskan
    users ||..o{ odcs_task_assignments : mengerjakan
    odcs_tasks ||..o{ odcs_artifact_versions : memiliki
    odcs_artifact_versions ||..o{ odcs_artifact_files : memuat
    odcs_artifact_versions ||..o{ odcs_reviews : ditinjau
    odcs_tasks ||..o{ odcs_reviews : memuat
    odcs_tasks ||..o{ odcs_task_events : mencatat
    odcs_tasks ||--o| odcs_design_details : dirinci_design
    odcs_design_categories ||..o{ odcs_design_details : mengatur
    odcs_task_assignments ||..o{ odcs_design_allocations : memakai_slot
    odcs_task_assignments ||..o{ odcs_design_work_periods : mencatat_kerja
    odcs_task_assignments ||..o{ odcs_design_sla_runs : menjalani
    users o|..o{ odcs_design_calendar_exceptions : memiliki
    odcs_tasks ||..o{ odcs_design_urgent_requests : menerima
    odcs_tasks ||..o{ odcs_design_revisions : mendapatkan
    odcs_reviews ||..o{ odcs_design_revisions : memicu
    odcs_tasks o|..o{ odcs_design_revisions : sebagai_pengganti
    odcs_tasks ||--o| odcs_design_ratings : dinilai
    odcs_tasks ||--o| odcs_production_details : dirinci_produksi
    odcs_content_accounts o|..o{ odcs_production_details : memakai_akun
    odcs_content_accounts ||--o{ odcs_content_account_members : memiliki_pic
    users ||--o{ odcs_content_account_members : menjadi_pic
    odcs_production_agendas ||..o{ odcs_production_agenda_people : melibatkan
    odcs_production_agendas ||--o{ odcs_production_agenda_tasks : mencakup
    odcs_tasks ||--o{ odcs_production_agenda_tasks : dijadwalkan
    odcs_content_accounts ||..o{ odcs_video_quota_months : memiliki_kuota
    odcs_video_quota_months ||..o{ odcs_video_quota_allocations : mengalokasikan
    odcs_tasks ||..o{ odcs_video_quota_allocations : memakai_kuota

    odcs_tasks {
        bigint id PK
        string number UK
        string kind
        bigint requester_user_id FK
        string status
    }
    odcs_artifact_versions {
        bigint id PK
        bigint task_id FK
        string kind
        int version_no
    }
    odcs_reviews {
        bigint id PK
        bigint task_id FK
        bigint version_id FK
        string review_step
        bigint reviewer_user_id FK
    }
    odcs_design_details {
        bigint task_id PK, FK
        bigint category_id FK
        datetime requested_due_at
        datetime official_due_at
    }
    odcs_production_agenda_tasks {
        bigint agenda_id PK, FK
        bigint task_id PK, FK
    }
```

- Jenis tugas menentukan detail yang dipakai. Design memakai detail Design. Video dan Foto memakai detail produksi. Penugasan, versi, review, dan histori mengacu ke ID tugas yang sama.
- Penugasan menyimpan riwayat. Satu Designer aktif dan satu sesi kerja aktif per Designer bila proses Design memerlukannya. Review mengacu pada versi dari tugas yang sama. ACC Pengorder dan Manajer untuk brief Video tercatat sebagai tahap review berbeda.
- Nomor versi unik per tugas dan jenis artefak. Tanggal yang diminta, deadline SLA resmi, target publikasi, dan tanggal realisasi memiliki arti berbeda. Rating tugas pengganti dapat ditampilkan pada tugas asal melalui relasi revisi.
- Agenda dapat dipakai lintas tugas. Untuk Video, satu alokasi kuota aktif per tugas bila kuota berlaku. Perpindahan periode dan pelepasan slot mengikuti [[Kuota Video per Akun]]. Seluruh kolom dan aturan tambahan ada di [[Tabel ODCS]].

## Creative Space

```mermaid
erDiagram
    users ||..o| creative_profiles : memiliki
    users ||..o{ creative_memberships : menjalani
    creative_profiles ||..o{ creative_assessments : dinilai
    creative_assessment_rubrics ||..o{ creative_assessments : digunakan
    creative_assessments ||..o{ creative_assessment_scores : mencatat
    creative_assessments ||..o{ creative_assessment_attendance : memuat
    creative_assessments ||..o{ creative_assessment_events : mencatat
    users ||..o{ creative_assessment_scores : menilai

    creative_assessments {
        bigint id PK
        bigint creative_profile_id FK
        bigint rubric_id FK
        date period
        int version
        string status
    }
    creative_assessment_scores {
        bigint id PK
        bigint assessment_id FK
        bigint evaluator_user_id FK
    }
```

- Satu Assessment per profil dan bulan pada model utama. Versi terbit, koreksi, dan histori harus dapat dilacak. Hasil terbit menyimpan bukti dan rentang aktif yang digunakan agar koreksi data ODCS berikutnya dapat ditangani melalui alur rapor.
- Bukti bisa merujuk beberapa tugas, keputusan, atau catatan waktu. Bentuk fisik penyimpanan snapshot dan referensi bukti masih harus dirinci sesuai [[Tabel Penilaian Creative]] dan [[Bukti Pekerjaan ODCS untuk Assessment]].

## Retail Store

```mermaid
erDiagram
    retail_stores ||..o{ retail_store_openings : menjadwalkan
    retail_store_openings ||..o{ retail_opening_stages : memuat
    retail_stores ||..o{ retail_kv_tasks : memiliki
    retail_vendors ||..o{ retail_kv_tasks : dipilih
    users ||..o{ retail_kv_tasks : membuat
    retail_kv_tasks ||--|{ retail_kv_task_assignees : ditugaskan
    users ||--o{ retail_kv_task_assignees : mengerjakan
    retail_kv_tasks ||--o{ retail_kv_task_cc : ditembuskan
    users ||--o{ retail_kv_task_cc : mengikuti
    retail_kv_tasks ||..o{ retail_kv_task_files : memiliki
    retail_kv_tasks ||..o{ retail_kv_task_events : mencatat
    retail_kv_task_files o|..o{ retail_kv_task_events : diperiksa

    retail_stores {
        bigint id PK
        string code UK
        string official_branch_code UK
        string name
    }
    retail_kv_tasks {
        bigint id PK
        bigint store_id FK
        bigint vendor_id FK
        bigint created_by_user_id FK
        string status
        datetime deadline_at
        datetime completed_at
    }
    retail_kv_task_cc {
        bigint task_id PK, FK
        bigint user_id PK, FK
    }
```

- Satu cabang dapat memiliki banyak agenda pembukaan dan tugas KV. Ambiguitas cabang saat migrasi diperiksa sebelum tugas dihubungkan. Agenda toko dan deadline KV punya histori masing-masing.
- Tugas wajib memilih vendor serta satu atau lebih Designer saat dibuat. PIC vendor disimpan sebagai kontak. Penugasan dan CC mempunyai keunikan pasangan tugas dan akun masing-masing.
- Riwayat menyimpan status, versi yang diperiksa bila ada, pelaku pencatat, deadline awal dan perubahan, atau waktu email aktual. Wewenang CEO dan catatan Leader mengikuti [[Alur Tugas KV Retail]]. Lihat [[Tabel Retail Store]].

## Form

```mermaid
erDiagram
    users ||..o{ forms : memiliki
    forms ||..o{ form_versions : menerbitkan
    forms ||..o{ form_access_grants : mengizinkan
    users ||..o{ form_access_grants : memperoleh
    forms ||..o{ form_responses : menerima
    form_versions ||..o{ form_responses : mendefinisikan
    users o|..o{ form_responses : menjawab
    form_responses ||--o{ form_answers : memuat
    form_responses ||..o{ form_response_edit_tokens : mengizinkan_edit

    forms {
        bigint id PK
        string public_key UK
        bigint owner_user_id FK
        bigint published_version_id FK
        string submission_mode
        boolean allow_response_edit
    }
    form_versions {
        bigint id PK
        bigint form_id FK
        int version_no
        json definition
    }
    form_responses {
        bigint id PK
        bigint form_id FK
        bigint form_version_id FK
        bigint respondent_user_id FK
        string submission_key
    }
    form_answers {
        bigint response_id PK, FK
        string question_key PK
        json value
    }
```

- Versi terbit aktif merujuk satu versi dari Form yang sama. ID pertanyaan dan opsi berasal dari snapshot definisi versi tersebut. Setiap respons tetap terikat ke versi yang dipakai saat pengisian.
- Batas satu respons per Form dan akun berlaku di mode wajib login. Mode tanpa login dapat menyimpan referensi akun kosong. Keunikan kunci pengiriman mencegah percobaan kirim ulang menjadi respons ganda.
- Edit memperbarui respons yang sama. Skema token edit pribadi untuk mode tanpa login masih rancangan awal. Lihat [[Tabel Form]].

## Pemetaan dan verifikasi

| Data lama | Tujuan konseptual | Yang perlu diperiksa |
| --- | --- | --- |
| users, divisions, posisi dan role | users, departments, auth_identities, dan izin baru | Identitas Doran dan akun tujuan, status efektif, serta role yang sah. |
| odds_tasks dan tabel detail | odcs_tasks dan data Design | Jenis review, status, riwayat timer, dan kategori yang dipakai pada konsep baru. |
| kv_retail_tasks dan kv_retail_task_user | retail_kv_tasks, penugasan, histori dan relasi cabang | Cabang yang benar, penugasan, cap waktu lama, dan bukti ACC yang tersedia. |
| creative_report_members dan creative_report_assessments | Profil Creative dan arsip atau Assessment terpilih | Identitas anggota, periode, rubrik dan format nilai lama bila data akan dibawa. |
| stored_files dan referensi lampiran | Penyimpanan berkas yang terkait dengan objek baru | File fisik, ketersediaan storage, relasi pemilik, dan izin. |

Acuan inventaris adalah [[Pemetaan Database Lama Creative Universe]]. Relasi dan keunikan harus diuji melalui [[Skenario Uji Lintas Modul]] sebelum skema fisik dipakai untuk migrasi.
