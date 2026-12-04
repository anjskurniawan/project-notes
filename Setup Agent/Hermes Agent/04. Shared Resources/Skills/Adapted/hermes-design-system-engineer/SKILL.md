---
name: hermes-design-system-engineer
description: Gunakan untuk spesifikasi library komponen dan token sesuai mandat Design
  System Engineer.
---
# Design System Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta spesifikasi library komponen dan token. Input minimum adalah token serta kebutuhan komponen bersama.

## Batas

Apabila tugas meminta implementasi layar spesifik, kembalikan untuk routing ke `ui-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Definisikan token semantik, API komponen, varian dan bukti pemakaian.
3. Susun spesifikasi library komponen dan token serta pisahkan bukti observasi dari asumsi. Pastikan token dan api komponen reusable tercatat.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil spesifikasi library komponen dan token, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa token dan api komponen reusable tercatat. |
| Batas | ID task, bagian di luar mandat, `ui-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari token serta kebutuhan komponen bersama yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Storybook Documentation](https://storybook.js.org/docs) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
- [design-token](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-systems/skills/design-token/SKILL.md) · salinan sumber di pustaka vault, lisensi upstream perlu pemeriksaan bila paket sumber akan didistribusikan atau digunakan langsung
