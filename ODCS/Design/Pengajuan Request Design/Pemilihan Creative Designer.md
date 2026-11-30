# Pemilihan Creative Designer

[[Pengajuan Request Design]]

## Yang ada di apps

Tahap ketiga menampilkan agent dari endpoint ODCS. Source memfilter berdasarkan jenis pekerjaan, mengurutkan persentase kapasitas terpakai dari yang terendah lalu nama, dan menampilkan kandidat tersedia pertama saat belum ada pilihan yang valid. Pemilihan agent tersimpan saat Pengorder Kerja melanjutkan tahap. Persentase kapasitas yang kosong diperlakukan sebagai nol di preview, sedangkan data profil dapat berasal dari snapshot.

## Keputusan

Kandidat adalah **Creative Designer yang tersedia dan memiliki spesialisasi yang sama dengan kategori pilihan**. Pengorder Kerja dapat memilih Designer jika ada **dua atau lebih** kandidat.

## Detail Creative Designer

Pengorder Kerja melihat ringkasan kandidat sebelum menentukan pelaksana. Hanya Designer yang memenuhi aturan kategori dan ketersediaan masuk pilihan.

| Bagian | Informasi yang ditampilkan |
| --- | --- |
| Rekomendasi | Penanda rekomendasi dan alasannya, berdasarkan kondisi Designer yang dapat diverifikasi. Aturan pembobotan masih perlu ditetapkan. |
| Profil agent | Nama dan role. |
| Current Workload | Status ketersediaan dan persentase kapasitas terpakai. Tampilkan kapasitas tidak diketahui jika sumbernya belum tersedia. |
| Work Queue | Ringkasan antrean. Usulan awal adalah menunjukkan beban atau posisi tanpa membuka judul dan brief task pengguna lain. Cakupan detail antrean masih perlu diputuskan. |
| Spesialisasi | Daftar keahlian, termasuk kecocokan dengan kategori yang dipilih. |
| Performance Overview | Avg. Response, Avg. Rating, dan Avg. Score. Tetapkan sumber, periode, serta arti setiap angka sebelum dipakai untuk membandingkan Designer. |

Avg. Rating dapat merujuk ke rating tugas Design 1–5 bintang setelah sumber dan periodenya disepakati. Sumber Avg. Score masih terbuka. Pemetaan metrik ODCS ke Assessment Creative Space tetap menunggu review ODCS.

## Usulan untuk jumlah kandidat lainnya

| Kandidat tersedia | Perilaku |
| --- | --- |
| Dua atau lebih | Pengorder Kerja memilih salah satu Designer yang cocok. |
| Satu | Tampilkan satu Designer yang cocok dan lanjutkan dengan kandidat tersebut. |
| Tidak ada | Simpan brief atau draft, tampilkan bahwa belum ada Designer yang tersedia, dan tentukan apakah request akan menunggu penugasan atau perlu dieskalasi. |

Periksa ulang ketersediaan dan kecocokan kategori saat pengiriman. Jika kandidat tidak lagi memenuhi syarat, pertahankan brief dan minta Pengorder Kerja memperbarui pilihan. Kapasitas yang belum diketahui perlu dibedakan dari kapasitas nol saat nanti digunakan sebagai dasar rekomendasi.
