# creative_assessments

[[Tabel Penilaian Creative]]

Penilaian bulanan untuk satu anggota Creative.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| creative_profile_id | bigint | Tidak | FK |
| rubric_id | bigint | Tidak | FK |
| period | date | Tidak | — |
| eligible_from | date | Tidak | — |
| eligible_until | date | Tidak | — |
| status | varchar(40) | Tidak | — |
| version | integer | Tidak | — |
| published_by_user_id | bigint | Ya | FK |
| published_at | datetime | Ya | — |

## Aturan data

Relasi ke creative_profiles, creative_assessment_rubrics, dan users. Unik per profil dan bulan. Periode parsial menggunakan irisan masa aktif dan role yang layak dinilai dengan bulan. Tanggal awal dan akhir merangkum cakupan. Simpan rentang aktif diskret serta role tiap rentang jika ada jeda atau pergantian. Penanda Data Belum Cukup dan alasannya mengikuti Assessment per anggota. Lihat [[Assessment Bulanan Creative#Masa aktif parsial dan kelengkapan rapor]]. Akses histori memeriksa role pada periode rapor dan izin akun saat membaca. Lihat [[Report Bulanan Creative#Histori keanggotaan dan rapor]]. Assessment menggunakan tahap Draft, Siap Terbit, dan Terbit. Draft koreksi memiliki versi sendiri. Alur penerbitan mempertahankan referensi versi terbit aktif sampai versi pengganti berhasil diterbitkan. Hanya hasil terbit yang dapat dibaca rekan sesuai izin. Setiap versi terbit menyimpan ringkasan bukti yang dipakai dan referensi task atau kejadian ODCS yang dapat ditelusuri sesuai izin. Lihat [[Bukti Pekerjaan ODCS untuk Assessment]].
