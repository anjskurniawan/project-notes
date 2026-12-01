# Verifikasi Skill Figma & UI-UX

Inventaris umum untuk Figma dan UI/UX. Kolom **Status verifikasi** mencatat apakah file individual dapat dibaca dan nama pada metadata cocok dengan kandidat. Pemeriksaan ini mencakup sumber dan identitas file. Lisensi, dependensi, dan kompatibilitas runtime Hermes belum diuji.

Untuk 111 kandidat Designer Skills, sumber yang dipakai adalah file individual pada commit yang sama dengan [indeks upstream](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/INDEX.md).

Untuk penyortiran, gunakan kolom **Kategori** dan **Aksi**. Alasan pemilihan dan usulan penggabungan ada di [[#Analisis tumpang tindih dan usulan penggabungan]].

## Ringkasan

| Status | Jumlah |
| --- | ---: |
| Terverifikasi | 123 |
| Perlu tinjauan | 0 |
| Belum terverifikasi | 0 |
| **Total** | **123** |

## Skill utama

| No. | Skill | Fungsi | Sumber individual | Status verifikasi | Kategori | Fokus | Aksi |
| ---: | --- | --- | --- | --- | --- | --- | --- |
| 1 | `figma-implement-design` | Figma to code | [SKILL.md](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/figma-implement-design/SKILL.md) | Terverifikasi | Figma → kode | Implementasi frame dan komponen | Mandiri |
| 2 | `figma-generate-design` | Generate Figma design | [SKILL.md](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/figma-generate-design/SKILL.md) | Terverifikasi | Kode → Figma | Pembuatan screen editable dari brief atau kode | Mandiri |
| 3 | `user-context` | Product design context | [SKILL.md](https://github.com/openai/plugins/blob/981b02c0c44058b595f3b4180002c3ae3c806d40/plugins/product-design/skills/user-context/SKILL.md) | Terverifikasi | Konteks agent | Preferensi dan sumber Product Design tersimpan | Pendukung |

## Figma & frontend design

| No. | Skill | Sumber individual | Status verifikasi | Kategori | Fokus | Aksi |
| ---: | --- | --- | --- | --- | --- | --- |
| 4 | `figma-use` | [SKILL.md](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/figma-use/SKILL.md) | Terverifikasi | Operasi Figma | Eksekusi dan aturan penulisan via use_figma | Mandiri |
| 5 | `figma-code-connect-components` | [SKILL.md](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/figma-code-connect-components/SKILL.md) | Terverifikasi | Pemetaan komponen | Code Connect antara Figma dan komponen kode | Mandiri |
| 6 | `figma-create-design-system-rules` | [SKILL.md](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/figma-create-design-system-rules/SKILL.md) | Terverifikasi | Aturan integrasi | Konvensi design-to-code untuk repo | Mandiri |
| 7 | `frontend-design` | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/frontend-design/SKILL.md) | Terverifikasi | Desain frontend | Arah visual dan implementasi UI umum | Serupa |
| 8 | `canvas-design` | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/canvas-design/SKILL.md) | Terverifikasi | Desain grafis | Poster dan karya statis PNG/PDF | Di luar inti |
| 9 | `ui-ux-pro-max` | [SKILL.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/b9f48bb1bfda323a5fc64a9f0fdcb9870183be88/.claude/skills/ui-ux-pro-max/SKILL.md) | Terverifikasi | Referensi desain | Pencarian pola, palet, tipografi dan stack | Serupa |
| 10 | `web-design-guidelines` | [SKILL.md](https://github.com/vercel-labs/agent-skills/blob/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/web-design-guidelines/SKILL.md) | Terverifikasi | Audit web | Review kode terhadap Web Interface Guidelines | Mandiri |
| 11 | `design-taste-frontend` | [SKILL.md](https://github.com/leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/skills/taste-skill/SKILL.md) | Terverifikasi | Desain frontend | Website perusahaan dan landing page | Serupa |
| 12 | `impeccable` | [SKILL.md](https://github.com/pbakaus/impeccable/blob/f203ac0b2912b3ae147bc1a6a2c82ddb940d2e3e/.hermes/skills/impeccable/SKILL.md) | Terverifikasi | Desain frontend | Workflow desain, audit dan penyempurnaan frontend | Serupa |

## UI Design

| No. | Skill | Sumber individual | Status verifikasi | Kategori | Fokus | Aksi |
| ---: | --- | --- | --- | --- | --- | --- |
| 13 | `visual-hierarchy` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/visual-hierarchy/SKILL.md) | Terverifikasi | Komposisi | Urutan perhatian, bobot dan penekanan | Gabung |
| 14 | `layout-grid` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/layout-grid/SKILL.md) | Terverifikasi | Tata letak | Kolom, gutter, margin dan breakpoint | Gabung |
| 15 | `spacing-system` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/spacing-system/SKILL.md) | Terverifikasi | Tata letak | Skala padding dan margin | Gabung |
| 16 | `typography-scale` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/typography-scale/SKILL.md) | Terverifikasi | Tipografi | Skala ukuran, bobot dan line height | Gabung |
| 17 | `color-system` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/color-system/SKILL.md) | Terverifikasi | Warna dan tema | Palet tonal, peran semantik dan kontras | Gabung |
| 18 | `illustration-style` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/illustration-style/SKILL.md) | Terverifikasi | Ilustrasi | Panduan gaya ilustrasi produk | Pendukung |
| 19 | `dark-mode-design` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/dark-mode-design/SKILL.md) | Terverifikasi | Warna dan tema | Adaptasi warna dan elevasi ke mode gelap | Gabung |
| 20 | `responsive-design` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/responsive-design/SKILL.md) | Terverifikasi | Tata letak | Adaptasi viewport, konten dan metode input | Gabung |
| 21 | `data-visualization` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/data-visualization/SKILL.md) | Terverifikasi | Visualisasi data | Pemilihan grafik dan encoding data | Mandiri |
| 22 | `readable-measure` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/readable-measure/SKILL.md) | Terverifikasi | Tipografi | Panjang baris dan kenyamanan membaca | Gabung |
| 23 | `platform-conventions` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/platform-conventions/SKILL.md) | Terverifikasi | Desain platform | Konvensi UI native iOS dan Android | Mandiri |
| 24 | `aesthetic-usability` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/aesthetic-usability/SKILL.md) | Terverifikasi | Persepsi visual | Pengaruh polish pada persepsi usability | Gabung |
| 25 | `law-of-proximity` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/law-of-proximity/SKILL.md) | Terverifikasi | Persepsi visual | Pengelompokan lewat jarak | Gabung |
| 26 | `law-of-similarity` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/law-of-similarity/SKILL.md) | Terverifikasi | Persepsi visual | Pengelompokan lewat kemiripan | Gabung |
| 27 | `law-of-closure` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/law-of-closure/SKILL.md) | Terverifikasi | Persepsi visual | Bentuk tersirat dan kontur tak lengkap | Gabung |
| 28 | `law-of-continuity` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/law-of-continuity/SKILL.md) | Terverifikasi | Persepsi visual | Alur baca melalui alignment dan kontinuitas | Gabung |
| 29 | `law-of-common-region` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/law-of-common-region/SKILL.md) | Terverifikasi | Persepsi visual | Pengelompokan lewat wadah bersama | Gabung |
| 30 | `law-of-figure-ground` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/law-of-figure-ground/SKILL.md) | Terverifikasi | Persepsi visual | Pembedaan foreground dan background | Gabung |
| 31 | `von-restorff-effect` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ui-design/skills/von-restorff-effect/SKILL.md) | Terverifikasi | Persepsi visual | Penekanan satu elemen lewat perbedaan | Gabung |

## Design System

| No. | Skill | Sumber individual | Status verifikasi | Kategori | Fokus | Aksi |
| ---: | --- | --- | --- | --- | --- | --- |
| 32 | `design-token` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-systems/skills/design-token/SKILL.md) | Terverifikasi | Token desain | Tingkat, penamaan dan penggunaan token | Gabung |
| 33 | `design-token-audit` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/designer-toolkit/skills/design-token-audit/SKILL.md) | Terverifikasi | Audit token | Cakupan token, drift dan nilai hardcoded | Mandiri |
| 34 | `component-spec` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-systems/skills/component-spec/SKILL.md) | Terverifikasi | Dokumentasi sistem | Spesifikasi API, varian, state dan aksesibilitas komponen | Gabung |
| 35 | `pattern-library` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-systems/skills/pattern-library/SKILL.md) | Terverifikasi | Dokumentasi sistem | Dokumentasi solusi untuk pola berulang | Gabung |
| 36 | `theming-system` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-systems/skills/theming-system/SKILL.md) | Terverifikasi | Warna dan tema | Arsitektur tema lintas merek, mode dan kontras | Gabung |
| 37 | `naming-convention` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-systems/skills/naming-convention/SKILL.md) | Terverifikasi | Token desain | Konvensi nama token, komponen dan layer | Gabung |
| 38 | `motion-system` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-systems/skills/motion-system/SKILL.md) | Terverifikasi | Motion | Token durasi, easing dan reduced motion | Gabung |
| 39 | `icon-system` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-systems/skills/icon-system/SKILL.md) | Terverifikasi | Ikonografi | Grid, stroke, penamaan dan penggunaan ikon | Mandiri |
| 40 | `documentation-template` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-systems/skills/documentation-template/SKILL.md) | Terverifikasi | Dokumentasi sistem | Template dokumen komponen, pola dan fondasi | Gabung |
| 41 | `design-system-governance` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-systems/skills/design-system-governance/SKILL.md) | Terverifikasi | Tata kelola sistem | Kontribusi, versi dan deprecation | Mandiri |
| 42 | `design-system-adoption` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/designer-toolkit/skills/design-system-adoption/SKILL.md) | Terverifikasi | Tata kelola sistem | Adopsi, enablement dan pengukuran penggunaan | Mandiri |
| 43 | `localization-design` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-systems/skills/localization-design/SKILL.md) | Terverifikasi | Lokalisasi | Text expansion, RTL dan format lokal | Mandiri |
| 44 | `accessibility-audit` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-systems/skills/accessibility-audit/SKILL.md) | Terverifikasi | Aksesibilitas | Audit antarmuka terhadap WCAG | Mandiri |

## Interaction Design

| No. | Skill | Sumber individual | Status verifikasi | Kategori | Fokus | Aksi |
| ---: | --- | --- | --- | --- | --- | --- |
| 45 | `animation-principles` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/animation-principles/SKILL.md) | Terverifikasi | Motion | Easing, staging dan kualitas animasi spesifik | Gabung |
| 46 | `micro-interaction-spec` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/micro-interaction-spec/SKILL.md) | Terverifikasi | Interaksi | Trigger, aturan, feedback dan mode mikrointeraksi | Gabung |
| 47 | `gesture-patterns` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/gesture-patterns/SKILL.md) | Terverifikasi | Interaksi | Swipe, drag, long-press dan alternatif input | Mandiri |
| 48 | `feedback-patterns` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/feedback-patterns/SKILL.md) | Terverifikasi | Status UI | Konfirmasi, notifikasi dan status aksi | Gabung |
| 49 | `state-machine` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/state-machine/SKILL.md) | Terverifikasi | Status UI | State, event dan transisi eksplisit | Gabung |
| 50 | `loading-states` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/loading-states/SKILL.md) | Terverifikasi | Status UI | Skeleton, progres dan optimistic UI | Gabung |
| 51 | `error-handling-ux` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/error-handling-ux/SKILL.md) | Terverifikasi | Status UI | Pencegahan error dan pemulihan | Gabung |
| 52 | `navigation-patterns` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/navigation-patterns/SKILL.md) | Terverifikasi | Navigasi | Pemilihan pola navigasi dan state aktif | Serupa |
| 53 | `form-design` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/form-design/SKILL.md) | Terverifikasi | Formulir | Urutan field, input dan validasi | Mandiri |
| 54 | `onboarding-design` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/onboarding-design/SKILL.md) | Terverifikasi | Onboarding | Aktivasi dan pengalaman sesi pertama | Mandiri |
| 55 | `search-ux` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/search-ux/SKILL.md) | Terverifikasi | Pencarian | Query, saran, hasil dan zero results | Mandiri |
| 56 | `conversational-ux` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/conversational-ux/SKILL.md) | Terverifikasi | UI percakapan | Perancangan antarmuka percakapan | Mandiri |
| 57 | `interfaces-that-feel` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/interfaces-that-feel/SKILL.md) | Terverifikasi | Interaksi | Resonansi emosional lewat copy, motion dan timing | Mandiri |
| 58 | `fitts-law` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/fitts-law/SKILL.md) | Terverifikasi | Psikologi interaksi | Ukuran dan jarak target aksi | Gabung |
| 59 | `hicks-law` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/hicks-law/SKILL.md) | Terverifikasi | Psikologi interaksi | Beban pilihan dan waktu pengambilan keputusan | Gabung |
| 60 | `jakobs-law` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/jakobs-law/SKILL.md) | Terverifikasi | Psikologi interaksi | Ekspektasi dari konvensi yang familier | Gabung |
| 61 | `millers-law` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/millers-law/SKILL.md) | Terverifikasi | Psikologi interaksi | Chunking dan beban memori kerja | Gabung |
| 62 | `teslers-law` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/teslers-law/SKILL.md) | Terverifikasi | Psikologi interaksi | Pembagian kompleksitas antara sistem dan pengguna | Gabung |
| 63 | `doherty-threshold` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/doherty-threshold/SKILL.md) | Terverifikasi | Psikologi interaksi | Persepsi latency dan respons cepat | Gabung |
| 64 | `peak-end-rule` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/peak-end-rule/SKILL.md) | Terverifikasi | Psikologi interaksi | Kesan pada puncak dan akhir pengalaman | Gabung |
| 65 | `zeigarnik-effect` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/zeigarnik-effect/SKILL.md) | Terverifikasi | Psikologi interaksi | Progres, interupsi dan kelanjutan tugas | Gabung |
| 66 | `serial-position-effect` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/interaction-design/skills/serial-position-effect/SKILL.md) | Terverifikasi | Psikologi interaksi | Urutan item dan daya ingat | Gabung |

## UX Strategy

| No. | Skill | Sumber individual | Status verifikasi | Kategori | Fokus | Aksi |
| ---: | --- | --- | --- | --- | --- | --- |
| 67 | `information-architecture` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ux-strategy/skills/information-architecture/SKILL.md) | Terverifikasi | Arsitektur informasi | Taksonomi, label, model konten dan sitemap | Serupa |
| 68 | `design-brief` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ux-strategy/skills/design-brief/SKILL.md) | Terverifikasi | Strategi desain | Brief, batasan dan kriteria sukses | Mandiri |
| 69 | `design-principles` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ux-strategy/skills/design-principles/SKILL.md) | Terverifikasi | Strategi desain | Prinsip untuk memutuskan trade-off | Mandiri |
| 70 | `content-strategy` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ux-strategy/skills/content-strategy/SKILL.md) | Terverifikasi | Strategi konten | Model konten, kepemilikan dan voice | Mandiri |
| 71 | `experience-map` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ux-strategy/skills/experience-map/SKILL.md) | Terverifikasi | Pemetaan pengalaman | Ekosistem lintas produk dan kanal | Serupa |
| 72 | `competitive-analysis` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ux-strategy/skills/competitive-analysis/SKILL.md) | Terverifikasi | Strategi desain | Perbandingan pola dan gap kompetitor | Mandiri |
| 73 | `service-blueprint` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ux-strategy/skills/service-blueprint/SKILL.md) | Terverifikasi | Pemetaan pengalaman | Frontstage, backstage dan sistem pendukung | Serupa |
| 74 | `business-design` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ux-strategy/skills/business-design/SKILL.md) | Terverifikasi | Strategi bisnis | Finansial, posisi pasar dan nilai bisnis desain | Pendukung |
| 75 | `north-star-vision` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ux-strategy/skills/north-star-vision/SKILL.md) | Terverifikasi | Strategi desain | Visi arah produk jangka panjang | Mandiri |
| 76 | `opportunity-framework` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ux-strategy/skills/opportunity-framework/SKILL.md) | Terverifikasi | Strategi desain | Prioritas peluang berdasarkan nilai dan usaha | Mandiri |
| 77 | `metrics-definition` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ux-strategy/skills/metrics-definition/SKILL.md) | Terverifikasi | Pengukuran UX | Definisi metrik UX dan KPI | Mandiri |
| 78 | `stakeholder-alignment` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ux-strategy/skills/stakeholder-alignment/SKILL.md) | Terverifikasi | Kolaborasi | Peran, hak keputusan dan rencana komunikasi | Pendukung |
| 79 | `ux-writing` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/designer-toolkit/skills/ux-writing/SKILL.md) | Terverifikasi | UX writing | Microcopy, error message, CTA dan empty state | Mandiri |

## UX Research

| No. | Skill | Sumber individual | Status verifikasi | Kategori | Fokus | Aksi |
| ---: | --- | --- | --- | --- | --- | --- |
| 80 | `affinity-diagram` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-research/skills/affinity-diagram/SKILL.md) | Terverifikasi | Sintesis riset | Klaster temuan lintas sumber | Serupa |
| 81 | `behavioural-analytics` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-research/skills/behavioural-analytics/SKILL.md) | Terverifikasi | Analitik UX | Interpretasi funnel, retention dan event | Mandiri |
| 82 | `card-sort-analysis` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-research/skills/card-sort-analysis/SKILL.md) | Terverifikasi | Arsitektur informasi | Analisis hasil card sort | Serupa |
| 83 | `diary-study-plan` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-research/skills/diary-study-plan/SKILL.md) | Terverifikasi | Riset pengguna | Studi longitudinal dan diary prompts | Mandiri |
| 84 | `empathy-map` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-research/skills/empathy-map/SKILL.md) | Terverifikasi | Model pengguna | Peta Says, Thinks, Does, Feels | Serupa |
| 85 | `interview-script` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-research/skills/interview-script/SKILL.md) | Terverifikasi | Riset pengguna | Panduan wawancara dan kualitas pertanyaan | Mandiri |
| 86 | `jobs-to-be-done` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-research/skills/jobs-to-be-done/SKILL.md) | Terverifikasi | Model pengguna | Motivasi dan hasil yang dicari pengguna | Serupa |
| 87 | `journey-map` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-research/skills/journey-map/SKILL.md) | Terverifikasi | Pemetaan pengalaman | Perjalanan satu persona lintas touchpoint | Serupa |
| 88 | `qual-quant-triangulation` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-research/skills/qual-quant-triangulation/SKILL.md) | Terverifikasi | Sintesis riset | Menguji pertentangan bukti kualitatif dan kuantitatif | Serupa |
| 89 | `research-repository` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-research/skills/research-repository/SKILL.md) | Terverifikasi | Operasi riset | Repositori temuan, tag dan reuse | Pendukung |
| 90 | `summarize-interview` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-research/skills/summarize-interview/SKILL.md) | Terverifikasi | Sintesis riset | Ringkasan, kutipan dan temuan satu wawancara | Serupa |
| 91 | `survey-design` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-research/skills/survey-design/SKILL.md) | Terverifikasi | Riset pengguna | Kuesioner, skala dan sampling | Mandiri |
| 92 | `usability-test-plan` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-research/skills/usability-test-plan/SKILL.md) | Terverifikasi | Uji usability | Rencana studi dan kriteria peserta | Gabung |
| 93 | `user-persona` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-research/skills/user-persona/SKILL.md) | Terverifikasi | Model pengguna | Persona komposit berbasis bukti | Mandiri |

## Wireframing, Prototyping & Testing

| No. | Skill | Sumber individual | Status verifikasi | Kategori | Fokus | Aksi |
| ---: | --- | --- | --- | --- | --- | --- |
| 94 | `wireframe-spec` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/prototyping-testing/skills/wireframe-spec/SKILL.md) | Terverifikasi | Wireframe | Blok konten, placement dan anotasi | Mandiri |
| 95 | `user-flow-diagram` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/prototyping-testing/skills/user-flow-diagram/SKILL.md) | Terverifikasi | Prototipe | Alur layar, percabangan dan titik keputusan | Mandiri |
| 96 | `prototype-strategy` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/prototyping-testing/skills/prototype-strategy/SKILL.md) | Terverifikasi | Prototipe | Pemilihan fidelitas dan metode | Mandiri |
| 97 | `parallel-concepts` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/prototyping-testing/skills/parallel-concepts/SKILL.md) | Terverifikasi | Eksplorasi konsep | Pengembangan beberapa solusi paralel | Gabung |
| 98 | `concept-selection` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/prototyping-testing/skills/concept-selection/SKILL.md) | Terverifikasi | Eksplorasi konsep | Seleksi dan dokumentasi alternatif | Gabung |
| 99 | `heuristic-evaluation` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/prototyping-testing/skills/heuristic-evaluation/SKILL.md) | Terverifikasi | Evaluasi UX | Audit usability oleh reviewer ahli | Serupa |
| 100 | `a-b-test-design` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/prototyping-testing/skills/a-b-test-design/SKILL.md) | Terverifikasi | Eksperimen | Hipotesis, variasi, ukuran sampel dan durasi | Mandiri |
| 101 | `click-test-plan` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/prototyping-testing/skills/click-test-plan/SKILL.md) | Terverifikasi | Uji usability | First-click dan findability | Gabung |
| 102 | `accessibility-test-plan` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/prototyping-testing/skills/accessibility-test-plan/SKILL.md) | Terverifikasi | Aksesibilitas | Rencana uji teknologi bantu dan pengguna | Mandiri |
| 103 | `test-scenario` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/prototyping-testing/skills/test-scenario/SKILL.md) | Terverifikasi | Uji usability | Skenario tugas dan kriteria keberhasilan | Gabung |

## Design Critique & Quality Assurance

| No. | Skill | Sumber individual | Status verifikasi | Kategori | Fokus | Aksi |
| ---: | --- | --- | --- | --- | --- | --- |
| 104 | `design-critique` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-ops/skills/design-critique/SKILL.md) | Terverifikasi | Review desain | Fasilitasi kritik desain bersama tim | Mandiri |
| 105 | `critique-visual-hierarchy` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/visual-critique/skills/critique-visual-hierarchy/SKILL.md) | Terverifikasi | Kritik visual | Fokus, alur pandang dan bobot visual | Gabung |
| 106 | `critique-composition` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/visual-critique/skills/critique-composition/SKILL.md) | Terverifikasi | Kritik visual | Balance, ruang kosong dan ritme | Gabung |
| 107 | `critique-typography` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/visual-critique/skills/critique-typography/SKILL.md) | Terverifikasi | Kritik visual | Keterbacaan, skala dan kepatuhan token | Gabung |
| 108 | `critique-color` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/visual-critique/skills/critique-color/SKILL.md) | Terverifikasi | Kritik visual | Kontras, koherensi palet dan semantik warna | Gabung |
| 109 | `critique-affordance` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/visual-critique/skills/critique-affordance/SKILL.md) | Terverifikasi | Kritik visual | Discoverability, state dan kejelasan CTA | Gabung |
| 110 | `critique-brand-consistency` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/visual-critique/skills/critique-brand-consistency/SKILL.md) | Terverifikasi | Kritik visual | Konsistensi terhadap mood, voice dan token | Gabung |
| 111 | `critique-information-density` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/visual-critique/skills/critique-information-density/SKILL.md) | Terverifikasi | Kritik visual | Kepadatan, scanning dan prioritas informasi | Gabung |
| 112 | `design-qa-checklist` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-ops/skills/design-qa-checklist/SKILL.md) | Terverifikasi | QA desain | Kecocokan implementasi dengan desain | Serupa |
| 113 | `design-review-process` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-ops/skills/design-review-process/SKILL.md) | Terverifikasi | Operasi desain | Tahapan review dan kriteria persetujuan | Mandiri |
| 114 | `design-debt-audit` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-ops/skills/design-debt-audit/SKILL.md) | Terverifikasi | Audit design debt | Inventaris dan prioritas inkonsistensi | Mandiri |

## Design Operations & Handoff

| No. | Skill | Sumber individual | Status verifikasi | Kategori | Fokus | Aksi |
| ---: | --- | --- | --- | --- | --- | --- |
| 115 | `handoff-spec` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-ops/skills/handoff-spec/SKILL.md) | Terverifikasi | Handoff | Ukuran, perilaku, aset, state dan edge case | Serupa |
| 116 | `design-rationale` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/designer-toolkit/skills/design-rationale/SKILL.md) | Terverifikasi | Komunikasi desain | Dokumentasi bukti dan alasan keputusan | Pendukung |
| 117 | `design-sprint-plan` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-ops/skills/design-sprint-plan/SKILL.md) | Terverifikasi | Operasi desain | Fasilitasi sprint eksplorasi sampai uji | Pendukung |
| 118 | `team-workflow` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-ops/skills/team-workflow/SKILL.md) | Terverifikasi | Kolaborasi | Ritme, ritual dan alur kerja tim | Pendukung |
| 119 | `version-control-strategy` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-ops/skills/version-control-strategy/SKILL.md) | Terverifikasi | Tata kelola sistem | Versi file desain, library dan token | Pendukung |
| 120 | `design-impact-reporting` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-ops/skills/design-impact-reporting/SKILL.md) | Terverifikasi | Pengukuran UX | Pelaporan dampak desain untuk stakeholder | Pendukung |
| 121 | `design-negotiation` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/designer-toolkit/skills/design-negotiation/SKILL.md) | Terverifikasi | Kolaborasi | Negosiasi kualitas, scope dan waktu | Pendukung |
| 122 | `presentation-deck` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/designer-toolkit/skills/presentation-deck/SKILL.md) | Terverifikasi | Komunikasi desain | Deck untuk review, keputusan atau showcase | Pendukung |
| 123 | `case-study` | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/designer-toolkit/skills/case-study/SKILL.md) | Terverifikasi | Portofolio | Narasi proses dan bukti hasil untuk audiens eksternal | Pendukung |

## Analisis tumpang tindih dan usulan penggabungan

**Cara membaca tabel**. **Kategori** adalah label singkat untuk sortir. **Fokus** mencatat kapan skill dipakai atau hasil yang dibuat. **Aksi** adalah usulan kurasi. **Gabung** berarti satu pintu masuk dengan prosedur atau referensi terpisah sesuai kebutuhan. **Serupa** berarti ada irisan dan sebaiknya ada pemilihan atau rujukan silang. **Mandiri** berarti pemicu atau hasil kerjanya cukup berbeda. **Pendukung** berarti berguna secara kondisional. **Di luar inti** berarti hasil utamanya di luar desain antarmuka, riset UX, atau handoff. Nomor merujuk ke baris pada tabel di atas.

Penilaian memakai spesifikasi skill lokal, terutama pemicu, prosedur, hasil, dan batas penggunaan yang ditulis pembuatnya. Usulan penggabungan masih berupa rancangan. Perilaku skill di Hermes belum diuji.

### Bisa dilebur

| Kelompok | Skill | Rancangan penggabungan |
| --- | --- | --- |
| Tata letak adaptif | 14–15, 20 | Satu alur dengan tiga bagian. Buat grid halaman, tetapkan skala jarak komponen, lalu uji adaptasi viewport dan input. |
| Tipografi antarmuka | 16, 22 | Masukkan panjang baris dan pengujian responsif sebagai bagian dari spesifikasi skala teks. |
| Warna dan tema | 17, 19, 36 | Satu skill dengan mode palet dasar, adaptasi dark mode, dan arsitektur tema multi-merek atau high contrast. Pertahankan pemetaan peran semantik di seluruh mode. |
| Persepsi visual | 13, 24–31 | Jadikan hierarki visual pintu masuk. Simpan Gestalt dan efek persepsi sebagai referensi penerapan. Pertahankan peringatan bahwa polish bisa menutupi friksi. |
| Token dan penamaan | 32, 37 | Gunakan satu prosedur token dengan referensi penamaan untuk token, komponen, dan layer. Audit token 33 tetap punya pemicu sendiri. |
| Dokumentasi design system | 34–35, 40 | Satu skill dokumentasi dengan pilihan template untuk komponen, pola, atau fondasi. Pertahankan perbedaan API satu komponen dan solusi lintas komponen. |
| Motion UI | 38, 45–46 | Satu pintu masuk dengan bagian standar motion, penyetelan satu animasi, dan spesifikasi perilaku. Bagian mikrointeraksi tetap mencakup trigger, aturan, feedback, dan mode. |
| Status UI | 48–51 | Modelkan state dan transisi, lalu pilih pola feedback, loading, atau pemulihan error. Simpan pola dan template sebagai referensi terpisah. |
| Psikologi interaksi | 58–66 | Satukan sebagai referensi yang dipanggil berdasarkan masalah, seperti target aksi, beban pilihan, penantian, atau kelanjutan tugas. Pertahankan hubungan tiap prinsip dengan pola desain dan bukti yang perlu diuji. |
| Eksplorasi konsep | 97–98 | Satu alur dari menyusun alternatif hingga memilih dengan kriteria yang ditetapkan sebelum evaluasi. |
| Uji usability | 92, 101, 103 | Mulai dari rencana studi. Panggil template skenario atau first-click sesuai pertanyaan riset. Pertahankan perbedaan ukuran keberhasilan pertama klik dan keberhasilan seluruh tugas. |
| Kritik visual | 105–111 | Satu skill review screen dengan tujuh lensa yang dapat dipilih. Referensi brand untuk 110 tetap bersyarat pada sumber brand. Skill 104 tetap menjalankan sesi kritik bersama tim. |

### Mirip atau saling terkait

| Topik | Skill | Pemicu pembeda |
| --- | --- | --- |
| Alur Figma | 1–2, 4–6, 115 | 1 menghasilkan kode, 2 menghasilkan screen editable, 4 menjalankan operasi canvas, 5 menghasilkan mapping Code Connect, 6 menyusun aturan repo, dan 115 menghasilkan spesifikasi untuk engineering. Pakai pintu masuk bersama jika dibutuhkan dengan pemilihan berdasarkan hasil. |
| Arah visual frontend | 7, 9, 11–12 | 7 panduan umum, 11 berfokus website perusahaan, 12 punya workflow desain hingga polish, dan 9 memberi pencarian data via skrip. Pilih satu panduan utama per tugas. 9 bisa tetap menjadi sumber referensi. |
| Riset dan artefak pemahaman pengguna | 71, 73, 84, 86–87, 93 | Experience map lintas kanal, journey map satu persona, dan service blueprint mencakup proses internal. Empathy map, persona, dan jobs-to-be-done menjawab pertanyaan yang berbeda tentang pengguna. Bisa memakai pemilih metode bersama. |
| Sintesis bukti | 80–81, 88–90 | 90 merangkum satu wawancara, 80 mengelompokkan banyak sumber, 81 membaca perilaku di data, dan 88 menguji data yang bertentangan. 89 menyimpan temuan agar dapat ditemukan kembali. Gunakan rantai kerja sesuai bukti yang tersedia. |
| Struktur dan navigasi | 52, 55, 67, 82, 94–96 | 82 menghasilkan bukti pengelompokan, 67 menetapkan struktur informasi, 52 menentukan mekanisme navigasi, 55 melayani pencarian, 94 menyusun layar, 95 memetakan perpindahan layar, dan 96 memilih fidelitas. |
| Desain interaksi | 23, 46–47, 53–57, 58–66, 79 | Konvensi platform dan prinsip psikologi memberi dasar. Gestur, form, onboarding, search, dan percakapan tetap dipanggil sesuai deliverable. UX writing menangani kata-kata yang tampil pada pola tersebut. |
| Review, audit, dan QA | 10, 33, 44, 99, 102, 104–114 | 10 memeriksa kode web, 33 memeriksa token, 44 mencari temuan WCAG sekarang, 99 menilai usability secara heuristik, 102 merencanakan uji aksesibilitas, 104 memfasilitasi sesi tim, 105–111 mengkritik screen, 112 memeriksa kesesuaian build, 113 menetapkan gerbang review, dan 114 menginventarisasi utang desain. Output dan bukti tiap pemeriksaan perlu tetap jelas. |
| Tata kelola dan dampak | 41–42, 77–78, 113, 116–121 | Tata kelola library, adopsi, cara kerja tim, versi file, alasan keputusan, dan pelaporan dampak dapat saling menaut. Pertahankan pemicu yang berbeda antara menentukan metrik dan melaporkan hasilnya. |

### Di luar inti dan pendukung khusus

- **8 · canvas-design** menghasilkan poster dan karya visual statis PNG/PDF. Relevan untuk desain grafis. Untuk canvas Figma yang berisi layer dan komponen editable, gunakan alur Figma.
- **3 · user-context** mengelola konteks tersimpan untuk plugin Product Design, termasuk file state dan skrip preflight. Tempatkan sebagai utilitas kontekstual bila menjalankan workflow yang mengandalkannya.
- **74 · business-design** mendukung diskusi nilai bisnis dan keputusan dengan stakeholder.
- **122 · presentation-deck** dan **123 · case-study** mendukung presentasi dan portofolio hasil desain.
- **18 · illustration-style**, **21 · data-visualization**, **23 · platform-conventions**, dan **43 · localization-design** tetap relevan untuk UI ketika deliverable membutuhkan ilustrasi, grafik, UI native, atau dukungan beberapa lokal.

### Dependensi yang perlu dipertahankan saat mengadaptasi

- **Figma**. 2 memakai 4 untuk penulisan canvas. 1, 5, dan 6 memerlukan kemampuan Figma MCP sesuai operasi masing-masing.
- **Frontend**. 9 mengandalkan skrip pencarian dan data lokal. 10 merujuk ke salinan panduan Vercel. 12 mempunyai setup, mode, dan perintah sendiri. Pertahankan rujukan ini jika panduan tersebut dipakai dalam skill gabungan.
- **Evaluasi**. Kritik visual, uji pengguna, audit aksesibilitas, dan QA implementasi punya standar bukti berbeda. Penggabungan navigasi antarprosedur tetap perlu menjaga jenis bukti dan metadata hasil masing-masing.
