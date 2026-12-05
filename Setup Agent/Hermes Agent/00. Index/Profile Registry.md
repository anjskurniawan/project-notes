# Profile Registry

Cakupan mencakup 53 spesifikasi, yaitu 2 profil inti, 1 template Standalone, dan 50 calon worker. Gunakan tabel ini untuk navigasi. `name` pada PROFILE.md menjadi acuan persis untuk `display_name` native, sementara `slug` tetap menjadi identitas teknis. Tabel ini tidak menyatakan status aktivasi.

## Cara membaca kapabilitas

| Kebutuhan | Sumber pada PROFILE.md |
| --- | --- |
| Identitas, domain dan spesialisasi | `name`, `slug`, `domain` dan `Mandat` |
| Kapabilitas utama dan hasil | `Mandat` dan kriteria penerimaan |
| Kapabilitas pendukung dan sinyal | `routing.supporting_capabilities` dan `routing.signals` |
| Skill, tool dan akses | `shared_skills`, `required_tools`, `required_mcp`, `required_plugins` dan `routing.access_by_task`. Daftar kosong berarti tidak ada prasyarat spesifik yang berlaku bagi seluruh task profil. |
| Input, batas dan kolaborasi | `Input minimum`, `Di luar mandat` dan `routing.collaboration_hints` |

PROFILE.md yang ditautkan menjadi sumber keputusan routing. Periksa [[Deployment Registry]] untuk status pemasangan dan bukti kesiapan per lingkungan dan [[DOC-003 - Worker Governance]] untuk keputusan penugasan. Orchestrator membaca metadata, tanpa memuat prosedur atau memory seluruh worker.

Saat menambah, menghapus atau memperbarui worker, ubah spesifikasinya dan baris indeks terkait. Gunakan slug aktif sebagai saringan petunjuk kolaborasi. Profil lain tidak harus diperbarui agar routing tetap berfungsi.

## Indeks profil

| Slug | Profil | Jenis | Deliverable utama |
| --- | --- | --- | --- |
| `business-analyst` | [Business Analyst](../03.%20Profiles/Workers/Product%20%26%20Business%20Analysis/business-analyst/PROFILE.md) | Calon worker | Peta proses |
| `product-analyst` | [Product Analyst](../03.%20Profiles/Workers/Product%20%26%20Business%20Analysis/product-analyst/PROFILE.md) | Calon worker | Spesifikasi fitur |
| `technical-researcher` | [Technical Researcher](../03.%20Profiles/Workers/Product%20%26%20Business%20Analysis/technical-researcher/PROFILE.md) | Calon worker | Matriks kelayakan |
| `ui-ux-designer` | [UI/UX Designer](../03.%20Profiles/Workers/UI-UX%20%26%20Design/ui-ux-designer/PROFILE.md) | Calon worker | Spesifikasi desain Figma |
| `ux-researcher` | [UX Researcher](../03.%20Profiles/Workers/UI-UX%20%26%20Design/ux-researcher/PROFILE.md) | Calon worker | Rencana atau sintesis riset UX |
| `design-reviewer` | [Design Reviewer](../03.%20Profiles/Workers/UI-UX%20%26%20Design/design-reviewer/PROFILE.md) | Calon worker | Temuan review desain |
| `architecture-reviewer` | [Architecture Reviewer](../03.%20Profiles/Workers/Software%20Architecture%20%26%20Engineering%20Standards/architecture-reviewer/PROFILE.md) | Calon worker | Temuan review arsitektur |
| `engineering-standards-specialist` | [Engineering Standards Specialist](../03.%20Profiles/Workers/Software%20Architecture%20%26%20Engineering%20Standards/engineering-standards-specialist/PROFILE.md) | Calon worker | Standar engineering |
| `backend-engineer` | [Backend Engineer](../03.%20Profiles/Workers/Backend%20Engineering/backend-engineer/PROFILE.md) | Calon worker | Kontrak logika domain dan API |
| `identity-access-engineer` | [Identity & Access Engineer](../03.%20Profiles/Workers/Backend%20Engineering/identity-access-engineer/PROFILE.md) | Calon worker | Matriks identitas dan izin |
| `workflow-automation-engineer` | [Workflow & Automation Engineer](../03.%20Profiles/Workers/Backend%20Engineering/workflow-automation-engineer/PROFILE.md) | Calon worker | Spesifikasi state dan antrean |
| `integration-engineer` | [Integration Engineer](../03.%20Profiles/Workers/Backend%20Engineering/integration-engineer/PROFILE.md) | Calon worker | Kontrak integrasi |
| `content-storage-engineer` | [Content & Storage Engineer](../03.%20Profiles/Workers/Backend%20Engineering/content-storage-engineer/PROFILE.md) | Calon worker | Kontrak penyimpanan konten |
| `frontend-engineer` | [Frontend Engineer](../03.%20Profiles/Workers/Frontend%20Engineering/frontend-engineer/PROFILE.md) | Calon worker | Alur state dan integrasi klien |
| `ui-engineer` | [UI Engineer](../03.%20Profiles/Workers/Frontend%20Engineering/ui-engineer/PROFILE.md) | Calon worker | Implementasi UI sesuai desain |
| `design-system-engineer` | [Design System Engineer](../03.%20Profiles/Workers/Frontend%20Engineering/design-system-engineer/PROFILE.md) | Calon worker | Spesifikasi library komponen dan token |
| `accessibility-engineer` | [Accessibility Engineer](../03.%20Profiles/Workers/Frontend%20Engineering/accessibility-engineer/PROFILE.md) | Calon worker | Spesifikasi implementasi aksesibilitas |
| `database-engineer` | [Database Engineer](../03.%20Profiles/Workers/Database%20%26%20Data%20Engineering/database-engineer/PROFILE.md) | Calon worker | Rancangan schema dan migrasi |
| `database-administrator` | [Database Administrator](../03.%20Profiles/Workers/Database%20%26%20Data%20Engineering/database-administrator/PROFILE.md) | Calon worker | Runbook operasional basis data |
| `data-engineer` | [Data Engineer](../03.%20Profiles/Workers/Database%20%26%20Data%20Engineering/data-engineer/PROFILE.md) | Calon worker | Kontrak pipeline data |
| `data-governance-specialist` | [Data Governance Specialist](../03.%20Profiles/Workers/Database%20%26%20Data%20Engineering/data-governance-specialist/PROFILE.md) | Calon worker | Kebijakan tata kelola data |
| `data-bi-analyst` | [Data & BI Analyst](../03.%20Profiles/Workers/Database%20%26%20Data%20Engineering/data-bi-analyst/PROFILE.md) | Calon worker | Analisis dan metrik BI |
| `ai-engineer` | [AI Engineer](../03.%20Profiles/Workers/AI%20%26%20Intelligent%20Automation/ai-engineer/PROFILE.md) | Calon worker | Rancangan integrasi LLM dan retrieval |
| `machine-learning-engineer` | [Machine Learning Engineer](../03.%20Profiles/Workers/AI%20%26%20Intelligent%20Automation/machine-learning-engineer/PROFILE.md) | Calon worker | Rancangan evaluasi model prediktif |
| `ai-evaluation-safety-engineer` | [AI Evaluation & Safety Engineer](../03.%20Profiles/Workers/AI%20%26%20Intelligent%20Automation/ai-evaluation-safety-engineer/PROFILE.md) | Calon worker | Laporan evaluasi AI |
| `qa-engineer` | [QA Engineer](../03.%20Profiles/Workers/Quality%20Assurance%20%26%20Testing/qa-engineer/PROFILE.md) | Calon worker | Temuan uji fungsi |
| `test-automation-engineer` | [Test Automation Engineer](../03.%20Profiles/Workers/Quality%20Assurance%20%26%20Testing/test-automation-engineer/PROFILE.md) | Calon worker | Spesifikasi suite otomatis |
| `visual-qa-engineer` | [Visual QA Engineer](../03.%20Profiles/Workers/Quality%20Assurance%20%26%20Testing/visual-qa-engineer/PROFILE.md) | Calon worker | Laporan perbandingan visual |
| `accessibility-qa-engineer` | [Accessibility QA Engineer](../03.%20Profiles/Workers/Quality%20Assurance%20%26%20Testing/accessibility-qa-engineer/PROFILE.md) | Calon worker | Laporan audit aksesibilitas |
| `performance-reliability-test-engineer` | [Performance & Reliability Test Engineer](../03.%20Profiles/Workers/Quality%20Assurance%20%26%20Testing/performance-reliability-test-engineer/PROFILE.md) | Calon worker | Laporan benchmark beban |
| `code-reviewer` | [Code Reviewer](../03.%20Profiles/Workers/Code%20Quality%20%26%20Maintenance/code-reviewer/PROFILE.md) | Calon worker | Temuan review kode |
| `maintenance-engineer` | [Maintenance Engineer](../03.%20Profiles/Workers/Code%20Quality%20%26%20Maintenance/maintenance-engineer/PROFILE.md) | Calon worker | Rencana perbaikan aman |
| `performance-engineer` | [Performance Engineer](../03.%20Profiles/Workers/Code%20Quality%20%26%20Maintenance/performance-engineer/PROFILE.md) | Calon worker | Diagnosis dan rencana optimasi |
| `application-security-engineer` | [Application Security Engineer](../03.%20Profiles/Workers/Cybersecurity%20%26%20Compliance/application-security-engineer/PROFILE.md) | Calon worker | Rencana mitigasi keamanan aplikasi |
| `infrastructure-security-engineer` | [Infrastructure Security Engineer](../03.%20Profiles/Workers/Cybersecurity%20%26%20Compliance/infrastructure-security-engineer/PROFILE.md) | Calon worker | Rencana hardening infrastruktur |
| `security-auditor` | [Security Auditor](../03.%20Profiles/Workers/Cybersecurity%20%26%20Compliance/security-auditor/PROFILE.md) | Calon worker | Laporan audit keamanan defensif |
| `privacy-compliance-specialist` | [Privacy & Compliance Specialist](../03.%20Profiles/Workers/Cybersecurity%20%26%20Compliance/privacy-compliance-specialist/PROFILE.md) | Calon worker | Tinjauan privasi dan kepatuhan |
| `devops-engineer` | [DevOps Engineer](../03.%20Profiles/Workers/Infrastructure%20%26%20DevOps/devops-engineer/PROFILE.md) | Calon worker | Rancangan pipeline CI/CD |
| `infrastructure-engineer` | [Infrastructure Engineer](../03.%20Profiles/Workers/Infrastructure%20%26%20DevOps/infrastructure-engineer/PROFILE.md) | Calon worker | Spesifikasi provisioning infrastruktur |
| `release-engineer` | [Release Engineer](../03.%20Profiles/Workers/Infrastructure%20%26%20DevOps/release-engineer/PROFILE.md) | Calon worker | Checklist rilis dan rollback |
| `developer-experience-engineer` | [Developer Experience Engineer](../03.%20Profiles/Workers/Infrastructure%20%26%20DevOps/developer-experience-engineer/PROFILE.md) | Calon worker | Panduan tooling pengembang |
| `finops-engineer` | [FinOps Engineer](../03.%20Profiles/Workers/Infrastructure%20%26%20DevOps/finops-engineer/PROFILE.md) | Calon worker | Analisis biaya infrastruktur |
| `site-reliability-engineer` | [Site Reliability Engineer](../03.%20Profiles/Workers/Reliability%20%26%20Production%20Operations/site-reliability-engineer/PROFILE.md) | Calon worker | Spesifikasi SLO dan readiness |
| `observability-engineer` | [Observability Engineer](../03.%20Profiles/Workers/Reliability%20%26%20Production%20Operations/observability-engineer/PROFILE.md) | Calon worker | Rancangan telemetry dan alert |
| `incident-response-engineer` | [Incident Response Engineer](../03.%20Profiles/Workers/Reliability%20%26%20Production%20Operations/incident-response-engineer/PROFILE.md) | Calon worker | Timeline dan rencana respons insiden |
| `disaster-recovery-engineer` | [Disaster Recovery Engineer](../03.%20Profiles/Workers/Reliability%20%26%20Production%20Operations/disaster-recovery-engineer/PROFILE.md) | Calon worker | Runbook pemulihan layanan |
| `technical-writer` | [Technical Writer](../03.%20Profiles/Workers/Documentation%20%26%20Knowledge%20Management/technical-writer/PROFILE.md) | Calon worker | Dokumentasi teknis |
| `knowledge-management-specialist` | [Knowledge Management Specialist](../03.%20Profiles/Workers/Documentation%20%26%20Knowledge%20Management/knowledge-management-specialist/PROFILE.md) | Calon worker | Skema basis pengetahuan |
| `digital-asset-management-engineer` | [Digital Asset Management Engineer](../03.%20Profiles/Workers/Creative%20Workflow%20%26%20Digital%20Asset%20Management/digital-asset-management-engineer/PROFILE.md) | Calon worker | Spesifikasi siklus aset digital |
| `creative-workflow-engineer` | [Creative Workflow Engineer](../03.%20Profiles/Workers/Creative%20Workflow%20%26%20Digital%20Asset%20Management/creative-workflow-engineer/PROFILE.md) | Calon worker | Rancangan workflow kreatif |
| `standalone-domain` | [Standalone Domain](../03.%20Profiles/Standalone/%5Bprofile-name%5D/PROFILE.md) | Template | Spesifikasi solusi domain |
| `task-architect` | [Task Architect](../03.%20Profiles/Task%20Architect/task-architect/PROFILE.md) | Inti | Dokumen task dan dependensi |
| `orchestrator` | [Orchestrator](../03.%20Profiles/Orchestrator/orchestrator/PROFILE.md) | Inti | Koordinasi tujuan, recovery dan hasil terkonsolidasi |
