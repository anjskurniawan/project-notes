# Konfigurasi Forge

**Profil:** `forge` · **Snapshot:** **2026-12-01T14:14+07:00**

Catatan peran: [[Forge]]. Daftar tim dan perbandingan alat: [[Konfigurasi Tim Hermes]].

## Pengaturan tersimpan

Lokasi sumber relatif terhadap `%HERMES_HOME%`. YAML ini adalah ringkasan pengaturan tersimpan dengan redaksi, bukan file untuk diimpor. Kredensial dan detail privat tidak disalin.

- Sumber: `profiles/forge/config.yaml`. Persona: `SOUL.md` di direktori profil yang sama.
- Store `auth.json` lokal: tidak ada di direktori profil (tidak membuktikan tidak bisa memakai autentikasi runtime).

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
  - no_mcp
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
mcp_servers: {}
skills:
  auto_load:
  - creative-universe-build
approvals:
  mode: manual
  single_query_mode: deny
  unattended_mode: deny
  cron_mode: deny
  mcp_reload_confirm: true
```
