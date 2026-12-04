---
name: hermes-finops-engineer
description: Gunakan untuk analisis biaya infrastruktur sesuai mandat FinOps Engineer.
---
# FinOps Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta analisis biaya infrastruktur. Input minimum adalah tag penggunaan dan biaya sintetis.

## Batas

Apabila tugas meminta ubah resource produksi, kembalikan untuk routing ke `infrastructure-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Alokasikan biaya, cek batas data, perkirakan dampak opsi.
3. Susun analisis biaya infrastruktur serta pisahkan bukti observasi dari asumsi. Pastikan alokasi dan asumsi biaya dijelaskan.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil analisis biaya infrastruktur, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa alokasi dan asumsi biaya dijelaskan. |
| Batas | ID task, bagian di luar mandat, `infrastructure-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari tag penggunaan dan biaya sintetis yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [FinOps Framework](https://www.finops.org/framework/) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
