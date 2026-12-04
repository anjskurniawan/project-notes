# DOC-004 · Agent Skill & Context Engineering

Versi acuan 2.0 · Compendium hlm. 14–20 · Usulan standar internal

## Jenis resource

| Resource | Kegunaan |
| --- | --- |
| Agent skill | Kompetensi, pengetahuan prosedural, dan cara kerja |
| MCP | Akses ke tool, aplikasi, dan data eksternal |
| Plugin | Ekstensi kemampuan agent |
| Prompt library | Instruksi dan metodologi yang dapat dirujuk |
| Knowledge resource | Dokumentasi teknis dan materi referensi |
| Workflow template | Pola otomasi atau integrasi yang dapat diulang |

Urutan pencarian yang diusulkan adalah fitur native Hermes, sumber vendor resmi, proyek open source, komunitas, lalu pengembangan internal. Proses kurasi mengikuti penemuan → audit kualitas, keamanan, lisensi, dan kompatibilitas → adaptasi → validasi → registrasi → pemeliharaan.

Katalog skill menyimpan nama skill, kategori, deskripsi, sumber, versi, lisensi, dependensi, slug profil yang kompatibel, kelas governance, dan status validasi. Paket adaptasi yang sekarang terdaftar memakai nama `hermes-<slug-profil>`. Gunakan `SKILL.md` sebagai instruksi utama. `references/`, `scripts/`, dan `assets/` menyimpan komponen pendukung sesuai kebutuhan.

## Kanal penemuan resource

| Kebutuhan | Contoh kanal dari Compendium |
| --- | --- |
| Skill | Hermes Agent, Agent Skills Standard, Skills.sh, Anthropic Skills, OpenAI Skills, ClawHub, SkillHub, GitHub |
| MCP | Official MCP Registry, MCP Official Servers, Smithery, Glama, PulseMCP, MCP.so, Composio |
| Prompt dan pengetahuan | PromptHub, Prompt Engineering Guide, Context7, DeepWiki |
| Workflow | n8n Templates, Dify Marketplace, Flowise, LangGraph, Hugging Face |
| Komunitas | Nous Research Discord, Hermes GitHub Discussions, LocalLLaMA, Hugging Face Forum, Hacker News |

## Lapisan konteks

| Lokasi | Peran |
| --- | --- |
| `SOUL.md` | Identitas, mandat, perilaku, dan aturan umum |
| `USER.md` dan `MEMORY.md` | Preferensi pengguna dan pengetahuan persisten |
| `skills/` | Metode dan prosedur kerja |
| `AGENTS.md` dan dokumen proyek | Aturan workspace dan konteks domain |
| Dokumen task | Tujuan, scope, dan kriteria penerimaan |
| Kanban, MCP, dan sesi | Status operasional, data atau tool eksternal, dan konteks percakapan |

Pilih referensi sesuai kebutuhan task, muat bertahap, lalu lepaskan konteks yang tidak diperlukan. Pada akhir tugas, simpan hasil, keputusan, dan pembelajaran yang bisa dipakai ulang. Cek relevansi, kelengkapan, konsistensi, aksesibilitas, dan kemudahan pemeliharaan.

## Governance perubahan skill

| Kelas | Otorisasi | Contoh dari Compendium |
| --- | --- | --- |
| Protected | Persetujuan manusia wajib | Standar keamanan dan standar coding |
| Managed | Usulan agent melalui review dan validasi | Task decomposition, metodologi UI/UX, migrasi database |
| Adaptive | Agent dapat memperbarui dalam batas yang telah disetujui | Teknik debugging dan troubleshooting tool |

Alur pembaruan memakai versi disetujui → eksekusi → pembelajaran → usulan revisi → review → validasi → persetujuan sesuai kelas → pembaruan versi. Pertahankan versi sebelumnya supaya bisa dipulihkan. Simpan prosedur yang bisa digunakan kembali, dengan kewenangan tetap dikendalikan oleh mandat profil. Saat pemilik skill dikeluarkan dari scope, periksa registry global, registry profil, dan dependensi transitif. Keluarkan paket adaptasi dari katalog aktif hanya jika semua konsumen aktif sudah teridentifikasi dan tidak ada yang memerlukannya. Keluarkan kredensial dan informasi sensitif dari konten skill.

## Analisis dan validasi

- Bedakan skill yang ditemukan, salinan yang dikurasi, kandidat siap diadopsi, dan versi yang telah lulus uji runtime. [[Verifikasi Skill Figma & UI-UX]] mencatat sumber dan analisis atas 123 kandidat untuk penggunaan umum. Status verifikasi sumber di sana belum mencakup lisensi, dependensi, atau kompatibilitas Hermes.
- Saat melebur skill, pilih satu pintu masuk dengan pemicu yang jelas. Simpan prosedur spesifik dan dependensinya sebagai referensi yang dimuat sesuai task. Lihat usulan penggabungan di catatan audit Figma/UI/UX.
- Compendium mengusulkan `skills.write_approval: true` pada tahap awal. Uji dukungan versi runtime, jalur `skill_manage`, jalur tulis langsung ke filesystem, dan pemulihan versi. Penerapan otomatis ketiga kelas governance belum dibuktikan.
- Uji kualitas dengan task representatif sebelum dan sesudah revisi skill. Periksa perubahan mandat, konflik instruksi, informasi yang keliru, penambahan konteks berlebihan, dan regresi hasil.

Terkait [[DOC-001 - Technical Notes]] dan [[DOC-003 - Worker Governance]].

## Discovery dengan konteks terbatas

Orchestrator membaca [[Profile Registry]], metadata kandidat dan nama pada [[Skill Registry]]. Worker memuat prosedur yang diperlukan oleh task. Handoff membawa artefak, revisi dan bukti minimum. Isolasi memory, sesi dan direktori skill per profil. Persetujuan perubahan skill Protected tetap berlaku. Penggunaan skill yang telah disetujui mengikuti otorisasi task.
