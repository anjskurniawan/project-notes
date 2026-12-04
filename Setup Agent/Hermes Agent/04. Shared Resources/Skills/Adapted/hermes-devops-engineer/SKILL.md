---
name: hermes-devops-engineer
description: Gunakan untuk rancangan pipeline ci/cd sesuai mandat DevOps Engineer.
---
# DevOps Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta rancangan pipeline ci/cd. Input minimum adalah repo, target build dan gate.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Tentukan job, gate, artefak dan jalur rollback.
3. Susun rancangan pipeline ci/cd serta pisahkan bukti observasi dari asumsi. Pastikan build, gate dan rollback pipeline jelas.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil rancangan pipeline ci/cd, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa build, gate dan rollback pipeline jelas. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [GitHub Actions Documentation](https://docs.github.com/en/actions) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
