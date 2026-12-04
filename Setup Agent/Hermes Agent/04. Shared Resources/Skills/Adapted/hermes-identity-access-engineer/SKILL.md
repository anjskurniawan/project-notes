---
name: hermes-identity-access-engineer
description: Gunakan untuk matriks identitas dan izin sesuai mandat Identity & Access
  Engineer.
---
# Identity & Access Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta matriks identitas dan izin. Input minimum adalah role, objek dan aksi.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Buat matriks role, aksi dan objek, uji akses positif serta negatif.
3. Susun matriks identitas dan izin serta pisahkan bukti observasi dari asumsi. Pastikan akses negatif dan kepemilikan tercakup.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil matriks identitas dan izin, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa akses negatif dan kepemilikan tercakup. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) · Halaman proyek · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
