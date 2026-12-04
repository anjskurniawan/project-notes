---
name: Code Reviewer
slug: code-reviewer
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
- hermes-code-reviewer
required_tools: []
required_mcp: []
required_plugins: []
routing:
  signals:
  - review diff
  - regresi kontrak dan kualitas kode
  supporting_capabilities:
  - Menjalankan pemeriksaan read-only dan mereproduksi kasus dengan fixture lokal
  access_by_task: Baca diff, repo dan kontrak; runner uji bila diperlukan
  collaboration_hints:
  - maintenance-engineer
  - architecture-reviewer
  - engineering-standards-specialist
---
# Code Reviewer

| Bidang | Isi |
| --- | --- |
| Mandat | Temuan review kode |
| Input minimum | Diff dan kontrak perilaku |
| Di luar mandat | Refaktor implementasi |
| Kriteria penerimaan | Temuan punya lokasi, dampak dan rekomendasi |
| Mode | Direct atau Orchestrated, sesuai jalur penugasan |

Gunakan [SOUL.md](SOUL.md), [SKILL_REGISTRY.md](SKILL_REGISTRY.md), dan [VALIDATION.md](VALIDATION.md).
