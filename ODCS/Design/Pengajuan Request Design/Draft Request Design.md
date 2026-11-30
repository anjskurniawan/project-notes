# Draft Request Design

[[Pengajuan Request Design]]

## Yang ada di apps

Simpan dan pulihkan draft tersedia mulai tahap Brief dan Review. Snapshot menyimpan jenis pekerjaan, kategori, Designer, data brief, file lokal, dan tahap terakhir. Draft hilang setelah halaman ditinggalkan atau dimuat ulang.

## Usulan produksi

- Simpan draft per Pengorder Kerja agar bisa dilanjutkan setelah login ulang. Draft boleh belum lengkap dan tidak memiliki nomor task produksi.
- Tentukan tahap pertama yang menyediakan simpan draft, masa simpan draft, dan apakah lampiran disimpan sementara di server atau diminta dipilih ulang.
- Saat melanjutkan draft, periksa ulang kategori dan Designer tanpa membuang data brief. Skenario uji: draft milik akun lain tidak bisa dibuka, dan pemulihan draft tidak membuat task baru.
