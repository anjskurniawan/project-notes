# DOC-002 · Engineering Worker Blueprint

Versi acuan 2.0 · Compendium hlm. 6–12 · 50 calon worker dalam 14 kategori

## Kapan memisahkan worker

Worker membawa mandat dan tanggung jawab profesional. Skill membawa kompetensi atau metode yang dipakai untuk memenuhi mandat tersebut. Jadikan suatu peran sebagai worker mandiri jika konteks, kewenangan, tool, hasil kerja, atau kebutuhan validasi independen membuatnya perlu berdiri sendiri.

## Inventaris calon worker

### Product & Business Analysis

| ID | Worker | Fokus |
| --- | --- | --- |
| W001 | Business Analyst | Proses dan aturan bisnis |
| W002 | Product Analyst | Kebutuhan dan spesifikasi fitur |
| W003 | Technical Researcher | Riset teknologi dan kelayakan |

### UI/UX & Design

| ID | Worker | Fokus |
| --- | --- | --- |
| W004 | UI/UX Designer | Desain Figma dari referensi sampai handoff |
| W005 | UX Researcher | Riset pengguna dan uji usability |
| W006 | Design Reviewer | Review desain dan kesiapan handoff |

### Software Architecture & Engineering Standards

| ID | Worker | Fokus |
| --- | --- | --- |
| W007 | Architecture Reviewer | Kepatuhan arsitektur dan risiko teknis |
| W008 | Engineering Standards Specialist | Standar coding dan pola implementasi |

### Backend Engineering

| ID | Worker | Fokus |
| --- | --- | --- |
| W009 | Backend Engineer | Logika bisnis, layanan dan API |
| W010 | Identity & Access Engineer | Identitas, sesi, role dan izin |
| W011 | Workflow & Automation Engineer | State, antrean dan otomasi proses |
| W012 | Integration Engineer | Integrasi, webhook dan realtime |
| W013 | Content & Storage Engineer | File, media, pencarian dan ekspor |

### Frontend Engineering

| ID | Worker | Fokus |
| --- | --- | --- |
| W014 | Frontend Engineer | Fungsi sisi klien, state dan integrasi data |
| W015 | UI Engineer | Implementasi desain, layout dan motion |
| W016 | Design System Engineer | Token, komponen bersama dan dokumentasi kode |
| W017 | Accessibility Engineer | Implementasi aksesibilitas antarmuka |

### Database & Data Engineering

| ID | Worker | Fokus |
| --- | --- | --- |
| W018 | Database Engineer | Skema, SQL, migrasi dan integritas |
| W019 | Database Administrator | Operasi, backup dan pemulihan basis data |
| W020 | Data Engineer | Pipeline, transformasi dan kualitas data |
| W021 | Data Governance Specialist | Kepemilikan dan siklus hidup data |
| W022 | Data & BI Analyst | Analitik, laporan dan visualisasi data |

### AI & Intelligent Automation

| ID | Worker | Fokus |
| --- | --- | --- |
| W023 | AI Engineer | Integrasi LLM, retrieval dan alur agent |
| W024 | Machine Learning Engineer | Model prediktif, pelatihan dan deployment |
| W025 | AI Evaluation & Safety Engineer | Evaluasi keluaran model dan validasi guardrail |

### Quality Assurance & Testing

| ID | Worker | Fokus |
| --- | --- | --- |
| W026 | QA Engineer | Uji fungsi, eksplorasi dan triase |
| W027 | Test Automation Engineer | Unit, integrasi, API dan E2E otomatis |
| W028 | Visual QA Engineer | Regresi visual dan kecocokan implementasi |
| W029 | Accessibility QA Engineer | Audit WCAG dan uji teknologi bantu |
| W030 | Performance & Reliability Test Engineer | Uji beban, kegagalan dan ketahanan |

### Code Quality & Maintenance

| ID | Worker | Fokus |
| --- | --- | --- |
| W031 | Code Reviewer | Review kode dan maintainability |
| W032 | Maintenance Engineer | Perbaikan, refaktor dan pemeliharaan dependensi |
| W033 | Performance Engineer | Profiling dan optimasi kinerja |

### Cybersecurity & Compliance

| ID | Worker | Fokus |
| --- | --- | --- |
| W034 | Application Security Engineer | Threat modeling dan pengamanan aplikasi |
| W035 | Infrastructure Security Engineer | Hardening dan pengelolaan rahasia |
| W036 | Security Auditor | Audit dan validasi keamanan independen |
| W037 | Privacy & Compliance Specialist | Privasi, minimisasi data dan kepatuhan |

### Infrastructure & DevOps

| ID | Worker | Fokus |
| --- | --- | --- |
| W038 | DevOps Engineer | CI/CD, build, container dan IaC |
| W039 | Infrastructure Engineer | Komputasi, jaringan dan provisioning |
| W040 | Release Engineer | Versi, rilis, rollback dan validasi |
| W041 | Developer Experience Engineer | Tooling, repo dan lingkungan pengembangan |
| W042 | FinOps Engineer | Biaya infrastruktur dan optimasi resource |

### Reliability & Production Operations

| ID | Worker | Fokus |
| --- | --- | --- |
| W043 | Site Reliability Engineer | SLO, kapasitas dan kesiapan produksi |
| W044 | Observability Engineer | Log, metrik, tracing dan alert |
| W045 | Incident Response Engineer | Investigasi dan koordinasi insiden |
| W046 | Disaster Recovery Engineer | Failover, pemulihan dan kelangsungan layanan |

### Documentation & Knowledge Management

| ID | Worker | Fokus |
| --- | --- | --- |
| W047 | Technical Writer | Dokumentasi teknis, panduan dan runbook |
| W048 | Knowledge Management Specialist | Basis pengetahuan dan konsistensi dokumen |

### Creative Workflow & Digital Asset Management

| ID | Worker | Fokus |
| --- | --- | --- |
| W049 | Digital Asset Management Engineer | Siklus aset, metadata, versi dan distribusi |
| W050 | Creative Workflow Engineer | Permintaan kreatif, penugasan, review dan approval |

## Pembagian kerja Figma

| Worker | Tanggung jawab |
| --- | --- |
| W004 · UI/UX Designer | Analisis referensi, arsitektur informasi, user flow, wireframing, desain visual dan interaksi, design system Figma, prototipe, dan handoff |
| W005 · UX Researcher | Riset pengguna dan pengujian pengalaman |
| W006 · Design Reviewer | Evaluasi desain independen |
| W015 · UI Engineer | Implementasi desain menjadi antarmuka kode |
| W016 · Design System Engineer | Implementasi design system menjadi token dan komponen kode |
| W014 · Frontend Engineer | Implementasi fungsi dan integrasi data sisi klien |
| W028 · Visual QA Engineer | Validasi kesesuaian implementasi dengan desain |

Design System Designer dan Design Handoff Specialist berada dalam kompetensi W004 menurut blueprint. Pisahkan hanya bila mandat, artefak, kewenangan, atau kebutuhan review membenarkannya.

## Analisis penerapan

- Inventaris adalah daftar kandidat. Mulai dari hasil dan beban kerja nyata saat memilih profil untuk pilot. Satu alur desain sederhana bisa dimulai dari W004, kemudian menambahkan W006, W015, atau W028 sesuai kebutuhan review, implementasi, dan validasi.
- Gunakan hasil kerja yang bisa diteruskan saat membagi peran. Contohnya spesifikasi desain untuk W015 dan bukti pembandingan antara desain dan build untuk W028. Pemisahan review menjaga evaluasi tetap independen.
- Inventaris Figma/UI/UX pada [[Verifikasi Skill Figma & UI-UX]] dapat dipakai untuk menilai kompetensi tiap peran secara umum. Hubungkan kandidat ke peran setelah mandat dan dependensi jelas.

Terkait [[DOC-001 - Technical Notes]] dan [[DOC-003 - Worker Governance]].
