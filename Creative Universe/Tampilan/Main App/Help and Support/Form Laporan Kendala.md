# Form Laporan Kendala

ID **CMP-032** · **Draf**

- **Pemakaian** — Help and Support dan aksi Laporkan Kendala Login.
- **Kebutuhan dan interaksi** — Tiket biasa meminta fitur terkait, ringkasan, deskripsi, langkah kejadian opsional, dan satu lampiran privat opsional sampai 20 MiB. Tiket login meminta uraian kendala, email, dan WhatsApp. Kedua formulir menampilkan nomor tiket setelah berhasil. Tiket login berhenti pada layar konfirmasi.
- **Acuan kebutuhan** — Help and Support.

## Status implementasi terminal

Form mengirim kode fitur, ringkasan, deskripsi, dan langkah kejadian opsional. Satu UUID dipakai kembali saat pengiriman ulang dengan isi yang sama. Setelah berhasil, terminal menampilkan nomor tiket dan membuka detail. Bukti dapat dikirim lewat percakapan tertaut setelah penugasan.

## Lampiran pada formulir terminal

Pengguna mengisi path lampiran jika diperlukan. Pengiriman memakai multipart. Detail tiket menyediakan Unduh lampiran tanpa menimpa file tujuan.
