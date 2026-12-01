# Konfigurasi Canvas

**Profil:** `canvas` · **Snapshot:** **2026-12-01T14:14+07:00**

Catatan peran: [[Canvas]]. Daftar tim dan perbandingan alat: [[Konfigurasi Tim Hermes]].

## Pengaturan tersimpan

Lokasi sumber relatif terhadap `%HERMES_HOME%`. YAML ini adalah ringkasan pengaturan tersimpan dengan redaksi, bukan file untuk diimpor. Kredensial dan detail privat tidak disalin.

- Sumber: `profiles/canvas/config.yaml`. Persona: `SOUL.md` di direktori profil yang sama.
- Store `auth.json` lokal: tidak ada di direktori profil (tidak membuktikan tidak bisa memakai autentikasi runtime).
- Pembaruan 1 Desember 2026: `canvas_frontend` diizinkan pada CLI. Kebijakan worker Kanban mengambil konfigurasi dasar CLI, tetapi belum ada run sejak pemasangan. Telegram tidak mendapat pembaca menurut resolver pengaturan. Terminal, browser, akses file umum, persetujuan, dan kanal lain tidak diubah.
- Pembaca menunjuk snapshot preflight `preflight-20261201T065513Z-e13f`, HEAD `7af04c3345c7ac06ae42b5656dc05f0e59defebc`, hash manifest `4287fc5fdcd4838dba4eb778656e67ecb1e4df7a2666fdff19511c8dedb7a06b`. Lokasi kode alat relatif terhadap profil: `workspace/frontend-reader/`. Kandidat baru harus dipin ulang oleh operator; alat tidak mengikuti perubahan checkout aktif.

```yaml
model:
  default: gpt-6.2-sol
  provider: openai-codex
  base_url: https://chatgpt.com/backend-api/codex
  api_mode: codex_responses
platform_toolsets:
  acp:
  - no_mcp
  api_server:
  - no_mcp
  bluebubbles:
  - no_mcp
  cli:
  - canvas_frontend
  cron:
  - no_mcp
  desktop:
  - no_mcp
  dingtalk:
  - no_mcp
  discord:
  - no_mcp
  email: '[disembunyikan]'
  feishu:
  - no_mcp
  local:
  - no_mcp
  matrix:
  - no_mcp
  mattermost:
  - no_mcp
  qqbot:
  - no_mcp
  signal:
  - no_mcp
  slack:
  - no_mcp
  telegram:
  - no_mcp
  webhook:
  - no_mcp
  wecom:
  - no_mcp
  wecom_callback:
  - no_mcp
  weixin:
  - no_mcp
  whatsapp:
  - no_mcp
  whatsapp_cloud:
  - no_mcp
agent:
  disabled_toolsets:
  - web
  - search
  - x_search
  - vision
  - video
  - image_gen
  - video_gen
  - computer_use
  - terminal
  - skills
  - browser
  - cronjob
  - file
  - tts
  - todo
  - memory
  - context_engine
  - session_search
  - connections
  - project
  - bot_room
  - desktop_ui
  - onboarding
  - catalog
  - clarify
  - code_execution
  - delegation
  - discord
  - discord_admin
  - feishu_doc
  - feishu_drive
  - debugging
mcp_servers:
  canvas_frontend:
    command: '[Python runtime Hermes]'
    args: '[skrip pembaca, lokasi snapshot, dan hash manifest yang dipin]'
    enabled: true
    timeout: 15
    connect_timeout: 12
    sampling:
      enabled: false
skills:
  auto_load:
  - creative-universe-frontend
approvals:
  mode: manual
  single_query_mode: deny
  unattended_mode: deny
  cron_mode: deny
  mcp_reload_confirm: true
```
