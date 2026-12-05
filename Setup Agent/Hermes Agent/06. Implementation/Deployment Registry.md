# Deployment Registry

## Snapshot Windows native · 5 Desember 2026

**Provisioning nonaktif: PASS. Rollout aktif di luar pilot: HOLD.** Sumber instalasi: blueprint `1cf057aa0a4d36b990cd4a8983a9ccd6fedef763`, Hermes Agent `v0.23.4` native (`8fc0374447313e276f6b9a2764bfc750190c966a`). [Bukti provisioning dan pilot](https://github.com/anjskurniawan/hermes-sandbox/blob/8e012efb88f83daae3d07e1d0958afb60a00162b/results/LATEST.md). Snapshot mencakup penyelarasan display name dan penyesuaian effort Task Architect yang dilakukan setelah laporan provisioning sandbox tersebut.

- **Inventaris:** 53 spesifikasi, 52 profil native unik (2 profil inti, 50 worker), 1 template. Empat pilot dipertahankan, 48 tambahan nonaktif (Task Architect dan 47 worker). Default tidak dihitung sebagai target. Direktori native memakai slug; display name 52 profil cocok dengan metadata spesifikasi.
- **Baseline seluruh profil:** `openai-codex` / `gpt-6.2-sol`; OAuth native dari store root Default tanpa `auth.json` lokal pada profil bernama. Resolver diverifikasi pada provisioning tanpa inferensi atau refresh. Bukan uji koneksi provider untuk seluruh profil. Tidak ada fallback model atau agen Default.
- **Pilot terbatas:** Orchestrator memakai gateway standalone dengan dispatcher, Kanban home dan host-lock terpisah dari Default, board pilot dan workspace terisolasi. Allowlist hanya `backend-engineer`, `frontend-engineer`, `qa-engineer`; concurrency dan batas spawn `2`; auto-decompose nonaktif dan tidak ada assignee default. Worker pilot tetap dipanggil hanya dalam scope ini. Smoke sebelumnya membuktikan workflow paralel, dependensi dan wake, tetapi mencatat anomali lifecycle.
- **48 profil tambahan:** bertanda park native, standalone, tidak memiliki gateway aktif saat validasi, dengan dispatcher dan auto-decompose nonaktif. Verifikasi statis mencocokkan SOUL, skill yang dideklarasikan, kedua berkas memory, konfigurasi dan registry. Hak akses eksternal, inferensi, dispatch, dan wake profil tambahan belum diuji. Lihat [[Known Issues]] sebelum memperluas pilot.

## Inventaris per slug

| Slug spesifikasi dan native | Display name | Status deployment | Reasoning effort |
| --- | --- | --- | --- |
| `business-analyst` | Business Analyst | Terpasang nonaktif | `medium` |
| `product-analyst` | Product Analyst | Terpasang nonaktif | `medium` |
| `technical-researcher` | Technical Researcher | Terpasang nonaktif | `medium` |
| `ui-ux-designer` | UI/UX Designer | Terpasang nonaktif | `medium` |
| `ux-researcher` | UX Researcher | Terpasang nonaktif | `medium` |
| `design-reviewer` | Design Reviewer | Terpasang nonaktif | `medium` |
| `architecture-reviewer` | Architecture Reviewer | Terpasang nonaktif | `medium` |
| `engineering-standards-specialist` | Engineering Standards Specialist | Terpasang nonaktif | `medium` |
| `backend-engineer` | Backend Engineer | Worker pilot, hanya allowlist pilot | `medium` |
| `identity-access-engineer` | Identity & Access Engineer | Terpasang nonaktif | `medium` |
| `workflow-automation-engineer` | Workflow & Automation Engineer | Terpasang nonaktif | `medium` |
| `integration-engineer` | Integration Engineer | Terpasang nonaktif | `medium` |
| `content-storage-engineer` | Content & Storage Engineer | Terpasang nonaktif | `medium` |
| `frontend-engineer` | Frontend Engineer | Worker pilot, hanya allowlist pilot | `medium` |
| `ui-engineer` | UI Engineer | Terpasang nonaktif | `medium` |
| `design-system-engineer` | Design System Engineer | Terpasang nonaktif | `medium` |
| `accessibility-engineer` | Accessibility Engineer | Terpasang nonaktif | `medium` |
| `database-engineer` | Database Engineer | Terpasang nonaktif | `medium` |
| `database-administrator` | Database Administrator | Terpasang nonaktif | `medium` |
| `data-engineer` | Data Engineer | Terpasang nonaktif | `medium` |
| `data-governance-specialist` | Data Governance Specialist | Terpasang nonaktif | `medium` |
| `data-bi-analyst` | Data & BI Analyst | Terpasang nonaktif | `medium` |
| `ai-engineer` | AI Engineer | Terpasang nonaktif | `medium` |
| `machine-learning-engineer` | Machine Learning Engineer | Terpasang nonaktif | `medium` |
| `ai-evaluation-safety-engineer` | AI Evaluation & Safety Engineer | Terpasang nonaktif | `medium` |
| `qa-engineer` | QA Engineer | Worker pilot, hanya allowlist pilot | `medium` |
| `test-automation-engineer` | Test Automation Engineer | Terpasang nonaktif | `medium` |
| `visual-qa-engineer` | Visual QA Engineer | Terpasang nonaktif | `medium` |
| `accessibility-qa-engineer` | Accessibility QA Engineer | Terpasang nonaktif | `medium` |
| `performance-reliability-test-engineer` | Performance & Reliability Test Engineer | Terpasang nonaktif | `medium` |
| `code-reviewer` | Code Reviewer | Terpasang nonaktif | `medium` |
| `maintenance-engineer` | Maintenance Engineer | Terpasang nonaktif | `medium` |
| `performance-engineer` | Performance Engineer | Terpasang nonaktif | `medium` |
| `application-security-engineer` | Application Security Engineer | Terpasang nonaktif | `medium` |
| `infrastructure-security-engineer` | Infrastructure Security Engineer | Terpasang nonaktif | `medium` |
| `security-auditor` | Security Auditor | Terpasang nonaktif | `medium` |
| `privacy-compliance-specialist` | Privacy & Compliance Specialist | Terpasang nonaktif | `medium` |
| `devops-engineer` | DevOps Engineer | Terpasang nonaktif | `medium` |
| `infrastructure-engineer` | Infrastructure Engineer | Terpasang nonaktif | `medium` |
| `release-engineer` | Release Engineer | Terpasang nonaktif | `medium` |
| `developer-experience-engineer` | Developer Experience Engineer | Terpasang nonaktif | `medium` |
| `finops-engineer` | FinOps Engineer | Terpasang nonaktif | `medium` |
| `site-reliability-engineer` | Site Reliability Engineer | Terpasang nonaktif | `medium` |
| `observability-engineer` | Observability Engineer | Terpasang nonaktif | `medium` |
| `incident-response-engineer` | Incident Response Engineer | Terpasang nonaktif | `medium` |
| `disaster-recovery-engineer` | Disaster Recovery Engineer | Terpasang nonaktif | `medium` |
| `technical-writer` | Technical Writer | Terpasang nonaktif | `medium` |
| `knowledge-management-specialist` | Knowledge Management Specialist | Terpasang nonaktif | `medium` |
| `digital-asset-management-engineer` | Digital Asset Management Engineer | Terpasang nonaktif | `medium` |
| `creative-workflow-engineer` | Creative Workflow Engineer | Terpasang nonaktif | `medium` |
| `standalone-domain` | Standalone Domain | Template, tidak dipasang | Tidak berlaku |
| `task-architect` | Task Architect | Terpasang nonaktif | `high` |
| `orchestrator` | Orchestrator | Pilot, gateway standalone | `high` |

Status deployment tidak mengubah status spesifikasi di [[Profile Registry]]. Pada deployment berikutnya, catat scope, waktu, kapasitas, model, status autentikasi tanpa nilai rahasia, skill/toolset, workspace, izin dan bukti dispatcher/wake yang relevan. Untuk instans Standalone yang disetujui, catat slug instans dan domain. Jangan memasukkan Default sebagai target.
