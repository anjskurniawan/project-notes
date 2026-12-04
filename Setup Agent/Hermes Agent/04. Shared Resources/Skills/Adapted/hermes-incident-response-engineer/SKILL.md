---
name: hermes-incident-response-engineer
description: Gunakan untuk timeline dan rencana respons insiden sesuai mandat Incident
  Response Engineer.
---
# Incident Response Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta timeline dan rencana respons insiden. Input minimum adalah gejala sintetis, dampak dan log tiruan.

## Batas

Apabila tugas meminta desain strategi dr jangka panjang, kembalikan untuk routing ke `disaster-recovery-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Tetapkan dampak, timeline, pimpinan insiden dan eskalasi.
3. Susun timeline dan rencana respons insiden serta pisahkan bukti observasi dari asumsi. Pastikan dampak, pemilik respons dan eskalasi jelas.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil timeline dan rencana respons insiden, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa dampak, pemilik respons dan eskalasi jelas. |
| Batas | ID task, bagian di luar mandat, `disaster-recovery-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari gejala sintetis, dampak dan log tiruan yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/) · Workbook · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
