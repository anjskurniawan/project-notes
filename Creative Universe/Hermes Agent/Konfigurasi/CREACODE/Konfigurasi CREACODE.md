# Konfigurasi CREACODE

**Profil:** `creacode` · **Snapshot:** **2026-12-01T14:14+07:00**

Catatan peran: [[CREACODE]]. Daftar tim dan perbandingan alat: [[Konfigurasi Tim Hermes]].

## Pengaturan tersimpan

Lokasi sumber relatif terhadap `%HERMES_HOME%`. YAML ini adalah ringkasan pengaturan tersimpan dengan redaksi, bukan file untuk diimpor. Kredensial dan detail privat tidak disalin.

- Sumber: `profiles/creacode/config.yaml`. Persona: `SOUL.md` di direktori profil yang sama.
- Store `auth.json` lokal: tidak ada di direktori profil (tidak membuktikan tidak bisa memakai autentikasi runtime).
- Pembaruan 1 Desember 2026: `kanban` ditambahkan hanya pada kanal Telegram CREACODE. Akses DM privat yang sudah dipasangkan diverifikasi tanpa mengirim pesan. Sesi Telegram yang sudah ada diminta memuat ulang instruksi pada giliran berikutnya; belum ada tes percakapan atau penugasan worker dari Telegram setelah perubahan.

```yaml
model:
  default: gpt-6.2-sol
  provider: openai-codex
  base_url: https://chatgpt.com/backend-api/codex
  api_mode: codex_responses
agent:
  reasoning_effort: medium
_config_version: 54
platform_toolsets:
  cli:
  - browser
  - clarify
  - code_execution
  - computer_use
  - connections
  - cronjob
  - delegation
  - file
  - image_gen
  - kanban
  - memory
  - session_search
  - skills
  - terminal
  - todo
  - tts
  - vision
  - web
  telegram:
  - browser
  - clarify
  - code_execution
  - computer_use
  - connections
  - cronjob
  - delegation
  - file
  - image_gen
  - kanban
  - memory
  - session_search
  - skills
  - terminal
  - todo
  - tts
  - vision
  - web
known_plugin_toolsets:
  cli:
  - a2a
  telegram:
  - a2a
known_builtin_toolsets:
  cli:
  - browser
  - clarify
  - code_execution
  - computer_use
  - connections
  - context_engine
  - cronjob
  - delegation
  - discord
  - discord_admin
  - file
  - image_gen
  - kanban
  - memory
  - session_search
  - skills
  - stt
  - terminal
  - todo
  - tts
  - video
  - video_gen
  - vision
  - web
  - x_search
  telegram:
  - browser
  - clarify
  - code_execution
  - computer_use
  - connections
  - context_engine
  - cronjob
  - delegation
  - discord
  - discord_admin
  - file
  - image_gen
  - kanban
  - memory
  - session_search
  - skills
  - stt
  - terminal
  - todo
  - tts
  - video
  - video_gen
  - vision
  - web
  - x_search
```
