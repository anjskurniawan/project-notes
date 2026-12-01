# Form Laporan Kendala

ID **CMP-032** · **Draf**

- **Pemakaian** — Help and Support.
- **Kebutuhan dan interaksi** — Mengumpulkan fitur terkait, ringkasan dan detail kendala, lalu memberi pengguna referensi tiket yang dibuat. Bukti tambahan masih usulan.
- **Acuan kebutuhan** — Help and Support.

## Status implementasi terminal

Form mengirim kode fitur, ringkasan, deskripsi, dan langkah kejadian opsional. Satu UUID dipakai kembali saat pengiriman ulang dengan isi yang sama. Setelah berhasil, terminal menampilkan nomor tiket dan membuka detail. Bukti dapat dikirim lewat percakapan tertaut setelah penugasan.

## Lampiran pada formulir terminal

Pengguna mengisi path lampiran jika diperlukan. Pengiriman memakai multipart. Detail tiket menyediakan Unduh lampiran tanpa menimpa file tujuan.
