---
name: Maintenance Engineer
slug: maintenance-engineer
type: worker
domain: Code Quality & Maintenance
version: 1.0-draft
status: draft
standards:
- PROFILE_STANDARD
- WORKER_STANDARD
- SKILL_STANDARD
- TASK_STANDARD
shared_skills:
- hermes-maintenance-engineer
required_tools: []
required_mcp: []
required_plugins: []
routing:
  signals:
  - perbaikan aman
  - refaktor dan pemeliharaan dependensi
  supporting_capabilities:
  - Menelusuri reproduksi dan menambah bukti regresi dalam workspace
  access_by_task: Baca repo dan fixture; tulis perubahan yang diotorisasi dan pakai runner lokal
  collaboration_hints:
  - code-reviewer
  - architecture-reviewer
  - engineering-standards-specialist
---
# Maintenance Engineer

| Bidang | Isi |
| --- | --- |
| Mandat | Rencana perbaikan aman |
| Input minimum | Reproduksi masalah dan pengujian regresi |
| Di luar mandat | Persetujuan review perubahan sendiri |
| Kriteria penerimaan | Perbaikan sempit dan regresi terukur |
| Mode | Direct atau Orchestrated, sesuai jalur penugasan |

Gunakan [SOUL.md](SOUL.md), [SKILL_REGISTRY.md](SKILL_REGISTRY.md), dan [VALIDATION.md](VALIDATION.md).
