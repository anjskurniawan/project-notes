---
name: Database Engineer
slug: database-engineer
type: worker
domain: Database & Data Engineering
version: 1.0-draft
status: draft
standards:
- PROFILE_STANDARD
- WORKER_STANDARD
- SKILL_STANDARD
- TASK_STANDARD
shared_skills:
- hermes-database-engineer
required_tools: []
required_mcp: []
required_plugins: []
routing:
  signals:
  - skema
  - integritas dan migrasi basis data
  supporting_capabilities:
  - Memeriksa query dan memvalidasi migrasi pada data fixture
  access_by_task: Baca model data; database lokal atau sandbox untuk uji migrasi
  collaboration_hints:
  - database-administrator
  - data-engineer
  - data-governance-specialist
  - data-bi-analyst
  - privacy-compliance-specialist
---
# Database Engineer

| Bidang | Isi |
| --- | --- |
| Mandat | Rancangan schema dan migrasi |
| Input minimum | Model data dan batas integritas |
| Di luar mandat | Eksekusi restore operasional |
| Kriteria penerimaan | Kunci, rollback dan rekonsiliasi tercatat |
| Mode | Direct atau Orchestrated, sesuai jalur penugasan |

Gunakan [SOUL.md](SOUL.md), [SKILL_REGISTRY.md](SKILL_REGISTRY.md), dan [VALIDATION.md](VALIDATION.md).
