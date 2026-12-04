---
name: AI Engineer
slug: ai-engineer
type: worker
domain: AI & Intelligent Automation
version: 1.0-draft
status: draft
standards:
- PROFILE_STANDARD
- WORKER_STANDARD
- SKILL_STANDARD
- TASK_STANDARD
shared_skills:
- hermes-ai-engineer
required_tools: []
required_mcp: []
required_plugins: []
routing:
  signals:
  - integrasi LLM
  - retrieval dan grounding
  supporting_capabilities:
  - Menelusuri kualitas corpus dan menguji fallback dengan fixture
  access_by_task: Baca corpus yang disetujui dan kontrak model; runner terisolasi untuk uji integrasi
  collaboration_hints:
  - ai-evaluation-safety-engineer
  - machine-learning-engineer
---
# AI Engineer

| Bidang | Isi |
| --- | --- |
| Mandat | Rancangan integrasi LLM dan retrieval |
| Input minimum | Use case, corpus dan batas data |
| Di luar mandat | Penilaian safety independen |
| Kriteria penerimaan | Routing, grounding dan fallback didokumentasikan |
| Mode | Direct atau Orchestrated, sesuai jalur penugasan |

Gunakan [SOUL.md](SOUL.md), [SKILL_REGISTRY.md](SKILL_REGISTRY.md), dan [VALIDATION.md](VALIDATION.md).
