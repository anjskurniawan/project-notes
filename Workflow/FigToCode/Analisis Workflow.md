# Analisis Workflow FigToCode

Status: analisis dan usulan untuk pilot; SOP di README belum diganti, source tidak diubah.

## Temuan

1. SOP lama menjadikan scope, inventaris dan cek source sebagai tiga gerbang, padahal untuk satu instance target lapisannya bisa dibaca bersamaan. Inventaris mendalam berguna untuk section kompleks, bukan syarat sebelum render pertama.
2. Alur lama berangkat dari membaca layer lalu menulis ulang, bukan mencoba output React bawaan FigCraft. Itu menduplikasi penerjemahan untuk properti yang generator sudah bisa berikan. Uji baca lokal `inspect.code`: layer teks Header `8694` memberikan JSX dan CSS berisi copy, lebar 240 px, SF Pro 11/14 px dan token; instance Header `8697` yang sudah tersambung memberikan import React proyek dan `showSubtitle={false}`. Output generik masih membawa lebar contoh tetap dan copy literal, bukan otomatis komponen reusable.
3. Audit menyeluruh terlalu dini. Overview Agent Table membutuhkan pemeriksaan kolom, data dan scroll; Header statis tidak membutuhkan matriks interaksi. Tetapkan uji dari risiko perubahan dan jalankan setelah ada render pertama yang bisa dibandingkan.
4. Code Connect tetap wajib untuk komponen produk, tetapi pemetaan dan readback bisa dibatch di akhir, bukan mengulang inventaris dari awal. Waktu yang hilang belum diukur; ini diagnosis dari alur dan hasil yang tercatat, bukan benchmark.

## Usulan pilot di `/admin/dashboard/test`

1. **Ambil kode:** pilih satu placed instance yang disetujui dan ambil snippet React; cek export proyek yang ditunjuk bila sudah connected.
2. **Render dan adaptasi:** pakai export yang sudah ada; untuk yang belum connected, render hasil generator lalu ubah hanya yang perlu, misalnya hardcode menjadi props, layout fixed menjadi fluid bila desain memang reflow, dan ganti duplikasi dengan primitive proyek. Kembali ke layer mentah hanya jika ada detail yang hilang atau hasil render menyimpang.
3. **Bandingkan dan tautkan:** satu perbandingan pada ukuran referensi, tambah uji hanya untuk variant/interaksi/risiko yang ada. Jika jadi komponen produk, batch Code Connect serta verifikasi export dan snippet instance; lint/build sebagai gerbang akhir, bukan per eksperimen kecil.

Pencatatan tetap dibuat saat langkah berlangsung, tetapi cukup satu baris per tindakan bermakna, ditambah selisih dan percobaan yang mengubah keputusan. Untuk pilot, ukur waktu sampai render pertama, jumlah pembacaan ulang, jumlah koreksi, dan waktu sampai lolos pemeriksaan. Jangan mengubah SOP sebelum pilot ada hasil.
