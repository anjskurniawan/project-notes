# Branding dan Timeline Toko

[[Retail Store]]

Branding memantau kesiapan pembukaan toko sepanjang tahun. Dari ringkasan tahunan, tim dapat memilih bulan, melihat toko yang direncanakan buka, lalu membuka detail sebuah toko untuk mengetahui tahap yang selesai, sedang berjalan, atau terlambat. Branding menjadi sumber daftar nama toko untuk KV Retail. Jika toko belum terdaftar saat tugas KV disimpan, sistem otomatis menambahkan toko ke daftar Branding.

## Alur timeline

1. Pilih tahun. Timeline menampilkan Januari sampai Desember dan jumlah toko dengan pembukaan terjadwal pada tiap bulan.
2. Pilih bulan. Tampilkan daftar toko, tanggal rencana buka, status, dan progres masing-masing. Jika ada beberapa toko, masing-masing tetap bisa diperiksa secara terpisah.
3. Pilih toko. Lihat rencana buka, tanggal aktual jika sudah buka, daftar tahap, dan tugas KV terkait yang boleh diakses.
4. Petugas memperbarui jadwal dan kemajuan tahap. Ringkasan bulanan dan tahunan mengikuti data toko serta tahapan yang tercatat.

## Histori per toko

Setiap toko memiliki satu histori berdasarkan ID toko. Dari histori tersebut, tim dapat melihat tugas KV lama dan baru, versi draft dan perubahan tugas sesuai izin, serta jadwal pembukaan dan tahap Branding yang tercatat. Nama atau lokasi yang dikoreksi tetap menggunakan ID yang sama sehingga riwayat utuh.

Toko yang dibuat otomatis dari KV langsung tersedia dalam daftar Branding. Jika tanggal buka belum diisi, toko tampil sebagai belum terjadwal dan belum masuk hitungan bulan pembukaan.

Usulan pencegahan duplikat adalah memakai kode cabang yang stabil jika tersedia. Bila belum ada kode, tetapkan aturan pencocokan nama dan lokasi. Cabang dengan nama mirip perlu dibedakan sebelum pengguna menyimpan tugas.

## Tahap pembukaan

| Tahap dari referensi | Apa yang dipantau |
| --- | --- |
| Desain & Produksi Branding | Persiapan desain dan produksi aset. Tautkan tugas KV yang relevan melalui data toko. |
| Instalasi di Lokasi | Pemasangan branding di toko dan apakah pemasangan selesai sesuai jadwal. |
| Serah Terima Toko | Penyelesaian proses serah terima. |
| Publikasi Opening | Pelaksanaan publikasi pembukaan. |

Nama tahap mengikuti referensi. Urutan yang wajib, petugas yang bertanggung jawab, tenggat per tahap, dan kemungkinan tahap tambahan masih perlu diputuskan. Usulan awal untuk progres toko adalah jumlah tahap wajib yang selesai dibagi jumlah tahap wajib yang berlaku. Gunakan bobot setara sampai ada alasan operasional untuk membedakannya.

## Ringkasan yang diusulkan

| Indikator | Dasar hitung |
| --- | --- |
| Total toko | Toko unik dengan jadwal pembukaan dalam tahun yang dipilih. Kelompok bulan menggunakan tanggal rencana buka terbaru. |
| On Progress | Toko yang sudah mulai menjalani tahap pembukaan dan belum menyelesaikan seluruh tahap wajib. |
| Terlambat | Penanda tambahan ketika tahap dengan tenggat belum selesai setelah tenggatnya, atau tanggal rencana buka telah lewat dan tanggal aktual belum tercatat. Karena dapat beririsan dengan On Progress, angka ini tidak dijumlahkan sebagai status terpisah. |
| Selesai | Usulan awal adalah semua tahap wajib selesai. Toko sudah dibuka ditunjukkan oleh tanggal buka aktual agar publikasi yang belum selesai tetap terlihat. |
| Perbandingan tahun lalu | Bandingkan total toko dengan periode yang setara bila data tersedia. |

## Data dan skenario gagal

- `retail_stores` menyimpan identitas toko, `retail_store_openings` menyimpan rencana dan tanggal aktual pembukaan, dan `retail_opening_stages` menyimpan progres tiap tahap.
- Jika jadwal berubah bulan, pindahkan pembukaan ke bulan rencana terbaru dan pertahankan riwayat perubahan. Tinjau deadline KV terkait sebelum mengubahnya.
- Jika toko belum memiliki tanggal buka, tampilkan di daftar belum terjadwal. Bulan tanpa jadwal menampilkan nol toko.
- Jika satu toko punya beberapa tugas KV, seluruh tugas muncul dalam histori toko yang sama dan toko dihitung satu kali di ringkasan. Menyelesaikan satu tugas KV tidak otomatis menyelesaikan tahap Desain & Produksi Branding.
- Jika bulan memiliki beberapa toko dengan progres berbeda, tampilkan status masing-masing. Jika diperlukan satu ringkasan bulan, tentukan dulu rumus agregasinya.

## Keputusan sebelum implementasi

Tentukan siapa yang memelihara jadwal dan progres, tahap mana yang wajib, apakah toko batal ikut dihitung, serta apakah satu toko dapat memiliki lebih dari satu agenda pembukaan.
