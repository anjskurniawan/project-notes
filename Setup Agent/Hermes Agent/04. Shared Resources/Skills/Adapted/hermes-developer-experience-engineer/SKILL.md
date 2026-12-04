---
name: hermes-developer-experience-engineer
description: Gunakan untuk panduan tooling pengembang sesuai mandat Developer Experience
  Engineer.
---
# Developer Experience Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta panduan tooling pengembang. Input minimum adalah kendala setup dan sistem yang didukung.

## Batas

Apabila tugas meminta provisioning infrastruktur produksi, kembalikan untuk routing ke `infrastructure-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Dokumentasikan prasyarat, pemeriksaan setup dan satu jalur diagnosis.
3. Susun panduan tooling pengembang serta pisahkan bukti observasi dari asumsi. Pastikan setup dapat diulang dengan pemeriksaan lingkungan.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil panduan tooling pengembang, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa setup dapat diulang dengan pemeriksaan lingkungan. |
| Batas | ID task, bagian di luar mandat, `infrastructure-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari kendala setup dan sistem yang didukung yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [GitHub Actions Documentation](https://docs.github.com/en/actions) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
