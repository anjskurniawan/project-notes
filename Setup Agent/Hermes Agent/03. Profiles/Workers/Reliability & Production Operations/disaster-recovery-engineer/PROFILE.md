---
name: Disaster Recovery Engineer
slug: disaster-recovery-engineer
type: worker
domain: Reliability & Production Operations
version: 1.0-draft
status: draft
standards:
- PROFILE_STANDARD
- WORKER_STANDARD
- SKILL_STANDARD
- TASK_STANDARD
shared_skills:
- hermes-disaster-recovery-engineer
required_tools: []
required_mcp: []
required_plugins: []
routing:
  signals:
  - pemulihan layanan
  - RTO dan RPO
  supporting_capabilities:
  - Memetakan dependensi pemulihan serta menyiapkan simulasi latihan
  access_by_task: Baca inventaris backup dan dependensi; lingkungan latihan bila perlu
  collaboration_hints:
  - database-administrator
  - site-reliability-engineer
  - observability-engineer
  - incident-response-engineer
---
# Disaster Recovery Engineer

| Bidang | Isi |
| --- | --- |
| Mandat | Runbook pemulihan layanan |
| Input minimum | RTO, RPO dan inventaris backup |
| Di luar mandat | Admin rutin basis data |
| Kriteria penerimaan | Langkah restore dan verifikasi target tercatat |
| Mode | Direct atau Orchestrated, sesuai jalur penugasan |

Gunakan [SOUL.md](SOUL.md), [SKILL_REGISTRY.md](SKILL_REGISTRY.md), dan [VALIDATION.md](VALIDATION.md).
