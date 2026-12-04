---
name: hermes-observability-engineer
description: Gunakan untuk rancangan telemetry dan alert sesuai mandat Observability
  Engineer.
---
# Observability Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta rancangan telemetry dan alert. Input minimum adalah alur layanan dan kebutuhan diagnosis.

## Batas

Apabila tugas meminta kepemilikan respons insiden, kembalikan untuk routing ke `incident-response-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Petakan sinyal ke kebutuhan diagnosis, nama atribut dan jalur alert.
3. Susun rancangan telemetry dan alert serta pisahkan bukti observasi dari asumsi. Pastikan sinyal, label dan routing alert terdefinisi.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil rancangan telemetry dan alert, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa sinyal, label dan routing alert terdefinisi. |
| Batas | ID task, bagian di luar mandat, `incident-response-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari alur layanan dan kebutuhan diagnosis yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [OpenTelemetry Signals](https://opentelemetry.io/docs/concepts/signals/) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
