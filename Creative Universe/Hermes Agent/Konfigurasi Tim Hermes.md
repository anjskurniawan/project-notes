# Konfigurasi Tim Hermes

Snapshot baca-saja: **2026-12-01T14:14+07:00**. Ini referensi terpusat untuk lima profil tim Creative Universe, bukan file konfigurasi untuk diimpor.

**Cara membaca:** YAML di bawah merekam pengaturan yang tersimpan, dengan redaksi. Kunci yang tidak ditulis oleh profil bukan berarti dinonaktifkan; bisa berasal dari pengaturan bawaan runtime, gateway, atau konteks penugasan. Tabel alat berasal dari CLI yang benar-benar dipanggil pada saat snapshot, bukan dari tebakan atas YAML. Gate akses, isolasi dan kesiapan eksekusi harus diuji terpisah.

Nilai kredensial, token, ID pribadi/kanal, prompt bebas, dan detail koneksi sensitif tidak disalin. Tidak ada dump `.env`, `auth.json`, isi sesi, atau isi memori. Bagian yang diringkas atau disembunyikan diberi tanda.

## Ringkasan profil

| Profil | Model / provider tersimpan | Approval eksplisit | Browser / Terminal / File / Kanban pada CLI | Autoload eksplisit |
| --- | --- | --- | --- | --- |
| [[CREACODE]] (`creacode`) | `gpt-6.2-sol` / `openai-codex` | tidak ditulis | aktif / aktif / aktif / aktif | tidak ditulis |
| [[Canvas]] (`canvas`) | `gpt-6.2-sol` / `openai-codex` | manual | nonaktif / nonaktif / nonaktif / nonaktif | creative-universe-frontend |
| [[Core]] (`core`) | `gpt-6.2-sol` / `openai-codex` | tidak ditulis | aktif / aktif / aktif / nonaktif | tidak ditulis |
| [[Forge]] (`forge`) | `gpt-6.2-sol` / `openai-codex` | manual | nonaktif / nonaktif / nonaktif / nonaktif | creative-universe-build |
| [[Lens]] (`lens`) | `gpt-6.2-sol` / `openai-codex` | manual | nonaktif / nonaktif / nonaktif / nonaktif | creative-universe-qa |

## Board, gateway, dan monitor

- Lead aktif: `creacode`. Board proyek: `creative-universe` (sebutkan eksplisit saat operasi Kanban).
- Kartu QA `t_b21b2dd6` saat snapshot: `blocked`, assignee `lens`, batas percobaan tersimpan `1`. Status kartu tidak membuktikan tes lulus.
- Kanban yang tidak aktif pada chat CLI biasa bukan bukti alat lifecycle tidak tersedia ketika worker dipanggil dispatcher. Eksposur dispatcher dan isolasi workspace harus diverifikasi pada run nyata.
- Gateway yang dilaporkan Agent Monitor: `Online`. Daftar profil tim yang tampil online: `canvas`, `core`, `creacode`, `forge`, `lens`.
- Agent Monitor: `http://127.0.0.1:8769/`. `Online` bukan tanda agent sedang bekerja. Monitor juga tidak selalu mendeteksi sesi CLI yang aktif. Tidak ada klaim toolset Desktop: CLI yang terpasang tidak mengenali `desktop` sebagai argumen `tools list --platform`, walau beberapa file menyimpan entri dengan nama itu.
- Acuan proyek: repo aplikasi `C:/laragon/www/creative-universe-new` dan guidebook proyek terpisah. Persetujuan, autentikasi, dan akses tidak diubah oleh snapshot ini.

## Toolset efektif menurut CLI

Baris Telegram CREACODE diperbarui setelah pengaktifan Kanban pada 1 Desember 2026. Ini hasil pemeriksaan konfigurasi, bukan penugasan Telegram yang sudah diuji.

| Profil | CLI | Telegram |
| --- | --- | --- |
| `creacode` | `web`, `browser`, `terminal`, `file`, `code_execution`, `vision`, `image_gen`, `tts`, `skills`, `todo`, `kanban`, `memory`, `session_search`, `connections`, `clarify`, `delegation`, `cronjob`, `computer_use` | `web`, `browser`, `terminal`, `file`, `code_execution`, `vision`, `image_gen`, `tts`, `skills`, `todo`, `kanban`, `memory`, `session_search`, `connections`, `clarify`, `delegation`, `cronjob`, `computer_use` |
| `canvas` | `canvas_frontend` (baca snapshot frontend; diverifikasi 1 Desember 2026) | tidak ada toolset aktif menurut resolver konfigurasi |
| `core` | `web`, `browser`, `terminal`, `file`, `code_execution`, `vision`, `image_gen`, `tts`, `skills`, `todo`, `memory`, `session_search`, `connections`, `clarify`, `delegation`, `cronjob`, `computer_use` | `web`, `browser`, `terminal`, `file`, `code_execution`, `vision`, `image_gen`, `tts`, `skills`, `todo`, `memory`, `session_search`, `connections`, `clarify`, `delegation`, `cronjob`, `computer_use` |
| `forge` | tidak ada toolset aktif | tidak ada toolset aktif |
| `lens` | tidak ada toolset aktif | tidak ada toolset aktif |

## Konfigurasi tersimpan per profil

Kelima profil memakai model `gpt-6.2-sol` pada snapshot ini. Folder dipisah menurut profil agar perbedaan pengaturan tiap agent tetap terlihat.

- [[Konfigurasi CREACODE]]
- [[Konfigurasi Canvas]]
- [[Konfigurasi Core]]
- [[Konfigurasi Forge]]
- [[Konfigurasi Lens]]

Kembali ke [[Hermes Agent]]. Alur penggunaan: [[Alur Kerja dan Verifikasi Agent]].
