# DOC-003 · Universal Worker Governance

Versi acuan 1.0 · Compendium hlm. 13 · Usulan standar internal

## Mode kerja

| Mode | Pemberi tugas | Tempat laporan |
| --- | --- | --- |
| Direct | Human | Langsung kepada Human |
| Orchestrated | Orchestrator melalui Kanban | Task Kanban terkait |

Gunakan mode yang tercatat pada spesifikasi profil. Jika worker mendukung kedua mode, gunakan mandat yang sama dan sesuaikan penerima laporan dengan asal tugas.

Pilih pemilik berdasarkan mandat di [[Profile Registry]]. Gunakan slug saat menyampaikan rujukan teknis antarprofil dan nama profil pada laporan untuk Human. Pada Direct, berikan rujukan dan bukti kepada Human bila pemilik lain jelas. Jika belum jelas, minta Human mengklarifikasi tujuan atau menentukan pemilik. Pada Orchestrated, catat blocker dan bukti di kartu terkait untuk Orchestrator. Orchestrator memeriksa pemilik berdasarkan rencana yang disetujui, menahan dependensi jika pemilik belum jelas, dan meminta keputusan Human jika perlu mengubah rencana.

## Aturan worker

- Kerjakan tugas dalam spesialisasi, scope, dan kewenangan yang diberikan. Gunakan konteks yang relevan dan jaga pemisahan antarproyek.
- Validasi hasil terhadap acceptance criteria, sertakan bukti penyelesaian, dan laporkan kendala kepada pemberi tugas.
- Minta persetujuan untuk perubahan spesifikasi. Jaga tugas aktif milik pihak lain dan delegasikan hanya jika berwenang.
- Pertimbangkan keamanan dan efisiensi penggunaan resource selama eksekusi.

## Penempatan aturan

| Lokasi | Isi |
| --- | --- |
| `WORKER_STANDARD.md` | Sumber bersama untuk provisioning dan pembaruan aturan worker |
| `SOUL.md` | Identitas, mandat, mode kerja, dan salinan aturan bersama |
| `skills/` | Kompetensi dan prosedur |
| `AGENTS.md` | Aturan spesifik proyek atau workspace |

## Analisis dan validasi

- Sinkronisasi dari `WORKER_STANDARD.md` ke `SOUL.md` perlu langkah yang dapat diperiksa. Jika aturan master berubah, cek selisih aturan pada setiap profil yang terdampak. Kemampuan menyertakan file secara otomatis melalui `SOUL.md` belum dibuktikan.
- Uji profil yang sama dalam mode Direct dan Orchestrated. Coba tugas di luar scope, kendala saat eksekusi, dan serah terima hasil. Periksa pihak penerima laporan, penanda task, dan apakah bukti yang sama dapat ditelusuri.
- Aturan perilaku dalam profil perlu didukung batas akses pada runtime. Periksa apakah worker hanya bisa mengakses workspace dan tool yang diizinkan.

Terkait [[DOC-001 - Technical Notes]] dan [[DOC-004 - Skill & Context Engineering]].
