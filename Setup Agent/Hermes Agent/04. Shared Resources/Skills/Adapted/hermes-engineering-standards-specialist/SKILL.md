---
name: hermes-engineering-standards-specialist
description: Gunakan untuk standar engineering sesuai mandat Engineering Standards
  Specialist.
---
# Engineering Standards Specialist · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta standar engineering. Input minimum adalah pola kode dan masalah berulang.

## Batas

Apabila tugas meminta persetujuan rancangan tertentu, kembalikan untuk routing ke `architecture-reviewer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Ambil pola berulang, beri aturan normatif, contoh dan pengecualian.
3. Susun standar engineering serta pisahkan bukti observasi dari asumsi. Pastikan aturan, contoh dan pengecualian eksplisit.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil standar engineering, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa aturan, contoh dan pengecualian eksplisit. |
| Batas | ID task, bagian di luar mandat, `architecture-reviewer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari pola kode dan masalah berulang yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final) · SP 800-218 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
