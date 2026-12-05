# Vendor Retail Store

[[Retail Store]]

Vendor yang digunakan di Retail Store adalah **Fushion** dan **Mireco**.

## Pemakaian di tugas KV

1. Saat membuat tugas KV, Manajer wajib memilih Fushion atau Mireco dari daftar sebelum menyimpan tugas.
2. Simpan vendor pilihan sebagai relasi ke data vendor. Catat PIC vendor sebagai kontak pada tugas jika informasinya tersedia.
3. Tampilkan vendor pada detail dan histori tugas. Usulan validasi adalah menolak pilihan vendor di luar daftar.

## Data kontak

Katalog vendor ada pada tabel usulan `retail_vendors`. Pada `retail_kv_tasks`, `vendor_id` menunjuk vendor dan `vendor_pic` menyimpan PIC sebagai kontak opsional per tugas. Vendor wajib dipilih sejak tugas dibuat. Akses portal mengikuti izin akun internal.
