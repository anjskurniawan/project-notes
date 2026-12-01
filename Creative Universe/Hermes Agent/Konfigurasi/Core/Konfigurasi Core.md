# Konfigurasi Core

**Profil:** `core` · **Snapshot:** **2026-12-01T14:14+07:00**

Catatan peran: [[Core]]. Daftar tim dan perbandingan alat: [[Konfigurasi Tim Hermes]].

## Pengaturan tersimpan

Lokasi sumber relatif terhadap `%HERMES_HOME%`. YAML ini adalah ringkasan pengaturan tersimpan dengan redaksi, bukan file untuk diimpor. Kredensial dan detail privat tidak disalin.

- Sumber: `profiles/core/config.yaml`. Persona: `SOUL.md` di direktori profil yang sama.
- Store `auth.json` lokal: tidak ada di direktori profil (tidak membuktikan tidak bisa memakai autentikasi runtime).

```yaml
model:
  default: gpt-6.2-sol
  provider: openai-codex
  base_url: https://chatgpt.com/backend-api/codex
  api_mode: codex_responses
agent:
  reasoning_effort: medium
```
