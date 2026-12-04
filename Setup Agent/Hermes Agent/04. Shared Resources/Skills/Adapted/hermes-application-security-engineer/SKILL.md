---
name: hermes-application-security-engineer
description: Gunakan untuk rencana mitigasi keamanan aplikasi sesuai mandat Application
  Security Engineer.
---
# Application Security Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta rencana mitigasi keamanan aplikasi. Input minimum adalah arsitektur, aset dan batas kepercayaan.

## Batas

Apabila tugas meminta pengesahan audit independen, kembalikan untuk routing ke `security-auditor`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Petakan trust boundary dan kontrol, beri mitigasi serta verifikasi defensif.
3. Susun rencana mitigasi keamanan aplikasi serta pisahkan bukti observasi dari asumsi. Pastikan kontrol, risiko sisa dan bukti verifikasi jelas.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil rencana mitigasi keamanan aplikasi, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa kontrol, risiko sisa dan bukti verifikasi jelas. |
| Batas | ID task, bagian di luar mandat, `security-auditor` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari arsitektur, aset dan batas kepercayaan yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) · Halaman proyek · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
