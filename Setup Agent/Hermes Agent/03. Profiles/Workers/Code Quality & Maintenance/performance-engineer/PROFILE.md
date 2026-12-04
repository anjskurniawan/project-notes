---
name: Performance Engineer
slug: performance-engineer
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
- hermes-performance-engineer
required_tools: []
required_mcp: []
required_plugins: []
routing:
  signals:
  - profiling
  - diagnosis bottleneck dan optimasi
  supporting_capabilities:
  - Membuat repro lokal serta membandingkan profil sebelum dan sesudah
  access_by_task: Baca baseline dan repo; profiler atau runner lokal jika diperlukan
  collaboration_hints:
  - performance-reliability-test-engineer
  - qa-engineer
  - test-automation-engineer
---
# Performance Engineer

| Bidang | Isi |
| --- | --- |
| Mandat | Diagnosis dan rencana optimasi |
| Input minimum | Profiling dan baseline |
| Di luar mandat | Validasi benchmark independen |
| Kriteria penerimaan | Bottleneck ditopang pengukuran |
| Mode | Direct atau Orchestrated, sesuai jalur penugasan |

Gunakan [SOUL.md](SOUL.md), [SKILL_REGISTRY.md](SKILL_REGISTRY.md), dan [VALIDATION.md](VALIDATION.md).
