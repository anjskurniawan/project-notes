---
name: hermes-release-engineer
description: Gunakan untuk checklist rilis dan rollback sesuai mandat Release Engineer.
---
# Release Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta checklist rilis dan rollback. Input minimum adalah artefak build dan hasil qa.

## Batas

Apabila tugas meminta perubahan pipeline ci/cd, kembalikan untuk routing ke `devops-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Cek provenance artefak dan QA, buat keputusan dan rollback.
3. Susun checklist rilis dan rollback serta pisahkan bukti observasi dari asumsi. Pastikan go/no-go dan bukti rollback diketahui.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil checklist rilis dan rollback, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa go/no-go dan bukti rollback diketahui. |
| Batas | ID task, bagian di luar mandat, `devops-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari artefak build dan hasil qa yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [GitHub Actions Documentation](https://docs.github.com/en/actions) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
