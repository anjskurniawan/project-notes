# Review dan Pengiriman Request Design

[[Pengajuan Request Design]]

## Yang ada di apps

Tahap akhir menampilkan ringkasan jenis pekerjaan, kategori, agent, judul, brief, prioritas, tanggal, dan referensi. Pengorder Kerja bisa kembali memperbaiki isian sebelum menyelesaikan preview. Aksi akhir belum mengirim task pada prototipe.

## Usulan produksi

1. Tampilkan judul dan isi brief yang telah ditulis, termasuk format dan referensi yang dapat ditinjau. Sertakan kategori, Designer, kuadran prioritas, mode deadline, tanggal yang dipilih jika mode manual, dan target jika sudah tersedia. Beri akses untuk kembali mengoreksi isian sebelum mengirim.
2. Saat dikirim, periksa ulang izin, kelengkapan brief, kecocokan spesialisasi Designer dengan kategori, serta lampiran. Gunakan kapasitas Designer untuk menghitung tanggal, termasuk saat Designer sedang cuti, sakit, atau antreannya penuh. Rating Design yang tertunda harus diisi sesuai Alur Design ODCS.
3. Simpan satu request, terbitkan nomor task, dan tampilkan konfirmasi serta status **Menunggu Pemeriksaan Brief** sebagai nama status usulan.
4. Sistem memberi tahu Creative Designer bahwa brief baru siap diperiksa. Task otomatis masuk antrean dan mulai memakai kuota setelah Designer memberi ACC brief. Selama brief masih dibahas, kapasitas belum dialokasikan. Jika dikembalikan sebelum ACC, Pengorder Kerja melengkapi brief pada task yang sama. Sesudah ACC, Pengorder Kerja hanya bisa membaca versi yang disetujui. Rincian ada di Detail Task Design.

## Skenario uji

- Menekan kirim dua kali atau mencoba ulang setelah koneksi terputus menghasilkan satu task.
- Validasi gagal menampilkan bagian yang perlu diperbaiki dan mempertahankan isian.
- Rating tertunda menghalangi pengiriman. Setelah rating diisi, Pengorder Kerja dapat kembali melanjutkan request.
