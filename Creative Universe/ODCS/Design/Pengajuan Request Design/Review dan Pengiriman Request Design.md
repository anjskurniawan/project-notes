# Review dan Pengiriman Request Design

[[Pengajuan Request Design]]

## Yang ada di apps

Tahap akhir menampilkan ringkasan jenis pekerjaan, kategori, agent, judul, brief, prioritas, tanggal, dan referensi. Pengorder Kerja bisa kembali memperbaiki isian sebelum menyelesaikan preview. Aksi akhir belum mengirim task pada prototipe.

## Usulan produksi

1. Tampilkan judul dan isi brief yang telah ditulis, termasuk format dan referensi yang dapat ditinjau. Sertakan kategori, Designer, kuadran prioritas, tanggal yang diminta, dan target jika sudah tersedia. Beri akses untuk kembali mengoreksi isian sebelum mengirim.
2. Saat dikirim, periksa ulang izin, kelengkapan brief, kecocokan spesialisasi Designer dengan kategori, ketersediaan Designer, dan lampiran. Rating Design yang tertunda harus diisi sesuai Alur Design ODCS.
3. Simpan satu request, terbitkan nomor task, dan tampilkan konfirmasi serta status **Menunggu Pemeriksaan Brief** sebagai nama status usulan.
4. Sistem memberi tahu Creative Designer bahwa brief baru siap diperiksa. Task otomatis masuk antrean setelah brief diterima. Jika dikembalikan, Pengorder Kerja melengkapi brief pada task yang sama. Rincian ada di Detail Task Design.

## Skenario uji

- Menekan kirim dua kali atau mencoba ulang setelah koneksi terputus menghasilkan satu task.
- Validasi gagal menampilkan bagian yang perlu diperbaiki dan mempertahankan isian.
- Rating tertunda menghalangi pengiriman. Setelah rating diisi, Pengorder Kerja dapat kembali melanjutkan request.
