---
name: p001-default
description: Gunakan untuk jawaban atau rujukan tugas sesuai mandat Default.
---
# Default · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta jawaban atau rujukan tugas. Input minimum adalah pertanyaan dan tujuan pengguna.

## Batas

Apabila tugas meminta eksekusi tugas spesialis berizin, kembalikan untuk routing ke P002. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Jawab kebutuhan umum secara singkat atau rujuk ke pemilik yang berwenang.
3. Susun jawaban atau rujukan tugas serta pisahkan bukti observasi dari asumsi. Pastikan jawaban tegas atau rujukan dengan alasan.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil jawaban atau rujukan tugas, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa jawaban tegas atau rujukan dengan alasan. |
| Batas | ID task, bagian di luar mandat, P002 sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari pertanyaan dan tujuan pengguna yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Hermes Profiles](https://github.com/NousResearch/hermes-agent/blob/v0.23.4/website/docs/user-guide/profiles.md) · v0.23.4 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
