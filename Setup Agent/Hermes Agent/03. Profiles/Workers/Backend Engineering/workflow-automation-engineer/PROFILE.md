---
name: Workflow & Automation Engineer
slug: workflow-automation-engineer
type: worker
domain: Backend Engineering
version: 1.0-draft
status: draft
standards:
- PROFILE_STANDARD
- WORKER_STANDARD
- SKILL_STANDARD
- TASK_STANDARD
shared_skills:
- hermes-workflow-automation-engineer
required_tools: []
required_mcp: []
required_plugins: []
routing:
  signals:
  - state transisi
  - event
  - antrean dan aturan otomasi
  supporting_capabilities:
  - Menelusuri kegagalan transisi dan memvalidasi fixture antrean
  access_by_task: Baca model alur dan event; runner atau antrean uji bila diperlukan
  collaboration_hints:
  - integration-engineer
  - backend-engineer
  - identity-access-engineer
  - frontend-engineer
---
# Workflow & Automation Engineer

| Bidang | Isi |
| --- | --- |
| Mandat | Spesifikasi state dan antrean |
| Input minimum | Event, state dan aktor |
| Di luar mandat | Kontrak integrasi vendor |
| Kriteria penerimaan | Transisi, idempotensi dan retry eksplisit |
| Mode | Direct atau Orchestrated, sesuai jalur penugasan |

Gunakan [SOUL.md](SOUL.md), [SKILL_REGISTRY.md](SKILL_REGISTRY.md), dan [VALIDATION.md](VALIDATION.md).
