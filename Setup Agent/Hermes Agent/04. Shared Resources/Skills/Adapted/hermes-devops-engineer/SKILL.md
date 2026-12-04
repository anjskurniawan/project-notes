---
name: hermes-devops-engineer
description: Gunakan untuk rancangan pipeline ci/cd sesuai mandat DevOps Engineer.
---
# DevOps Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta rancangan pipeline ci/cd. Input minimum adalah repo, target build dan gate.

## Batas

Apabila tugas meminta keputusan rilis, kembalikan untuk routing ke `release-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Tentukan job, gate, artefak dan jalur rollback.
3. Susun rancangan pipeline ci/cd serta pisahkan bukti observasi dari asumsi. Pastikan build, gate dan rollback pipeline jelas.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil rancangan pipeline ci/cd, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa build, gate dan rollback pipeline jelas. |
| Batas | ID task, bagian di luar mandat, `release-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari repo, target build dan gate yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [GitHub Actions Documentation](https://docs.github.com/en/actions) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
