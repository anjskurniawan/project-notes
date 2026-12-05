# CHANGELOG

## 2026-12-05 · Baseline deployment Windows native

- Catat 52 profil terpasang: 4 pilot dan 48 nonaktif. Standalone Domain tetap template; status desain profil tidak berubah.
- Pin shared OAuth native `openai-codex`, `gpt-6.2-sol`, effort `high` untuk dua profil inti dan `medium` untuk 50 worker. Sinkronkan aturan `display_name` tanpa perubahan slug.
- Pisahkan provisioning dan aktivasi; catat known issues lifecycle Kanban dan HOLD rollout di luar pilot. Tidak ada perubahan runtime atau pengujian baru pada revisi dokumentasi ini.

## 1.0 draft · identitas profil

- Gunakan nama tampilan dan slug kanonis pada 53 spesifikasi. Seluruh slug profil dan mandat yang sudah ada tetap.
- Selaraskan nama skill adaptasi, registry, routing, handoff, pemetaan dependensi, dan pemilihan target provisioning. ID operasional dan bukti evaluasi historis dipertahankan.

## 1.0 draft · revisi scope pra-deploy

- Keluarkan spesifikasi Default dan skill adaptasi yang hanya dipakai olehnya. Scope menjadi 53 spesifikasi dan 53 skill adaptasi.
- Tetapkan routing Direct melalui Human dan eskalasi Orchestrated melalui Orchestrator. Mandat dan pemilik artefak profil yang tersisa tetap.
- Batasi provisioning dan rollback pada profil bernama yang diotorisasi. Evaluasi sebelum revisi scope dipertahankan sebagai bukti historis.

## 1.0 draft · fondasi

Fondasi pra-deploy mencakup standar, profil inti, inventaris worker, serta proses kurasi dan evaluasi. Lihat [[Roadmap]] dan [[Deployment Registry]].

## Rancangan orkestrasi otonom

- Terapkan discovery kapabilitas, otorisasi awal, dan recovery bertahap dengan bukti.
- Pisahkan pemeriksaan sumber native, kesiapan runtime, dan penerimaan pilot. Pertahankan dokumen evaluasi lama sebagai arsip.
