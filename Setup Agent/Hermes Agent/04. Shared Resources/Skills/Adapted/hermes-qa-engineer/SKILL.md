---
name: hermes-qa-engineer
description: Gunakan untuk temuan uji fungsi sesuai mandat QA Engineer.
---
# QA Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta temuan uji fungsi. Input minimum adalah acceptance criteria dan fixture.

## Batas

Apabila tugas meminta pembuatan suite otomatis, kembalikan untuk routing ke `test-automation-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Ubah kriteria menjadi skenario, catat aktual dan harapan.
3. Susun temuan uji fungsi serta pisahkan bukti observasi dari asumsi. Pastikan langkah, hasil aktual dan harapan tercatat.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil temuan uji fungsi, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa langkah, hasil aktual dan harapan tercatat. |
| Batas | ID task, bagian di luar mandat, `test-automation-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari acceptance criteria dan fixture yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [GOV.UK · Writing user stories](https://www.gov.uk/service-manual/agile-delivery/writing-user-stories) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
