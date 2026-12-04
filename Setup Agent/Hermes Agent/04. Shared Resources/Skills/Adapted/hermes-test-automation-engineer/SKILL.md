---
name: hermes-test-automation-engineer
description: Gunakan untuk spesifikasi suite otomatis sesuai mandat Test Automation
  Engineer.
---
# Test Automation Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta spesifikasi suite otomatis. Input minimum adalah kontrak dan fixture uji.

## Batas

Apabila tugas meminta penerimaan eksploratif manual, kembalikan untuk routing ke `qa-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Tetapkan fixture, assertion stabil, isolasi dan cleanup.
3. Susun spesifikasi suite otomatis serta pisahkan bukti observasi dari asumsi. Pastikan assertion deterministik dan cleanup jelas.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil spesifikasi suite otomatis, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa assertion deterministik dan cleanup jelas. |
| Batas | ID task, bagian di luar mandat, `qa-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari kontrak dan fixture uji yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Playwright Best Practices](https://playwright.dev/docs/best-practices) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
