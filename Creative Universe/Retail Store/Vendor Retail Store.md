# Vendor Retail Store

[[Retail Store]]

Vendor yang digunakan di Retail Store adalah **Fushion** dan **Mireco**.

## Pemakaian di tugas KV

1. Saat mencatat vendor pada tugas KV, pilih Fushion atau Mireco dari daftar.
2. Simpan vendor pilihan sebagai relasi ke data vendor. Catat PIC vendor secara terpisah jika informasinya tersedia.
3. Tampilkan vendor pada detail dan histori tugas. Usulan validasi adalah menolak pilihan vendor di luar daftar.

## Data dan keputusan terbuka

Katalog vendor ada pada tabel usulan `retail_vendors`. Pada `retail_kv_tasks`, `vendor_id` menunjuk vendor dan `vendor_pic` tetap menjadi kolom kontak sementara. Tentukan apakah vendor wajib saat tugas dibuat dan apakah PIC cukup disimpan per tugas atau perlu daftar kontak per vendor.
