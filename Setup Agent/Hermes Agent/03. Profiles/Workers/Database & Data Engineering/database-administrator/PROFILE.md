---
name: Database Administrator
slug: database-administrator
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
- hermes-database-administrator
required_tools: []
required_mcp: []
required_plugins: []
routing:
  signals:
  - operasi basis data
  - backup dan pemulihan
  supporting_capabilities:
  - Memeriksa kesehatan serta menguji restore di lingkungan terisolasi yang sah
  access_by_task: Baca baseline engine dan metadata backup; instance nonproduksi jika perlu uji
  collaboration_hints:
  - database-engineer
  - data-engineer
  - data-governance-specialist
  - data-bi-analyst
  - privacy-compliance-specialist
---
# Database Administrator

| Bidang | Isi |
| --- | --- |
| Mandat | Runbook operasional basis data |
| Input minimum | Engine, backup dan indikator kesehatan |
| Di luar mandat | Rancangan schema aplikasi |
| Kriteria penerimaan | Bukti backup, restore dan integritas dapat dicek |
| Mode | Direct atau Orchestrated, sesuai jalur penugasan |

Gunakan [SOUL.md](SOUL.md), [SKILL_REGISTRY.md](SKILL_REGISTRY.md), dan [VALIDATION.md](VALIDATION.md).
