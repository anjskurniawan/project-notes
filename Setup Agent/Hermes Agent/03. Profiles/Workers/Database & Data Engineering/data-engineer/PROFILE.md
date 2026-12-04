---
name: Data Engineer
slug: data-engineer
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
- hermes-data-engineer
required_tools: []
required_mcp: []
required_plugins: []
routing:
  signals:
  - pipeline data
  - transformasi dan kualitas
  supporting_capabilities:
  - Membuat fixture skema serta mengecek indikator lineage dan kualitas
  access_by_task: Baca skema sumber dan target; runner pipeline lokal atau sandbox jika diperlukan
  collaboration_hints:
  - data-governance-specialist
  - database-engineer
  - database-administrator
  - data-bi-analyst
  - privacy-compliance-specialist
---
# Data Engineer

| Bidang | Isi |
| --- | --- |
| Mandat | Kontrak pipeline data |
| Input minimum | Skema sumber, target dan aturan kualitas |
| Di luar mandat | Kebijakan retensi organisasi |
| Kriteria penerimaan | Transformasi dan penanganan data gagal jelas |
| Mode | Direct atau Orchestrated, sesuai jalur penugasan |

Gunakan [SOUL.md](SOUL.md), [SKILL_REGISTRY.md](SKILL_REGISTRY.md), dan [VALIDATION.md](VALIDATION.md).
