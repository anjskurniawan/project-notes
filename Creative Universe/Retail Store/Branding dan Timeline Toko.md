# Branding dan Timeline Toko

[[Retail Store]]

Branding memantau kesiapan pembukaan toko sepanjang tahun. Dari ringkasan tahunan, tim dapat memilih bulan, melihat toko yang direncanakan buka, lalu membuka detail sebuah toko untuk mengetahui tahap yang selesai, sedang berjalan, atau terlambat. Branding menjadi sumber daftar nama toko untuk KV Retail. Jika toko belum terdaftar saat tugas KV disimpan, sistem otomatis menambahkan toko ke daftar Branding.

Hanya Manajer yang mengelola Store Branding, termasuk membuat atau mengoreksi data cabang, mengatur agenda dan tahap pembukaan, mencatat progres, serta menyelesaikan atau membatalkan agenda. Timeline dapat dilihat oleh Manajer, SPV, dan akun yang diberi izin lihat Store Branding. SPV dan akun dengan izin lihat memiliki akses baca. Hanya Manajer yang bisa langsung memberi atau mencabut izin lihat per akun. Saat detail toko menampilkan tugas KV terkait, akses tiap tugas mengikuti aturan KV Retail.

## Alur timeline

1. Pilih tahun. Timeline menampilkan Januari sampai Desember dan jumlah toko dengan pembukaan terjadwal pada tiap bulan.
2. Pilih bulan. Tampilkan daftar toko, tanggal rencana buka, status, dan progres masing-masing. Jika ada beberapa toko, masing-masing tetap bisa diperiksa secara terpisah.
3. Pilih toko. Lihat rencana buka, tanggal aktual jika sudah buka, daftar tahap, dan tugas KV terkait yang boleh diakses.
4. Manajer mencatat perubahan jadwal dan kemajuan tahap berdasarkan proses di lapangan. Ringkasan bulanan dan tahunan mengikuti data yang tercatat.

## Acuan dari aplikasi lokal

Aplikasi lokal Creative Universe punya modul KV Retail dengan data berpusat pada tugas. Modelnya menyimpan nama tugas, PIC vendor, penugasan, file, dan deadline. Model tugas KV lama belum memiliki relasi ke ID toko. Dari penelusuran kode aktif, belum ditemukan modul khusus untuk timeline pembukaan atau tahapan Branding. [Model tugas KV Retail](<C:/laragon/www/creativeuniverse/apps/backend/app/SubApps/KvRetail/Models/KvRetailTask.php>)

Gunakan [[Alur Tugas KV Retail#Acuan dari aplikasi lokal]] sebagai referensi untuk histori tugas yang ditautkan ke toko. Saat menelaah data lama, nama tugas dapat dipakai sebagai petunjuk kandidat toko. Cocokkan cabang melalui kode resmi atau nama dan lokasi sebelum mengaitkannya ke ID toko. Jika identitas cabang masih meragukan, tampilkan kandidat untuk ditinjau. Deadline KV dan waktu pengiriman hasil disimpan pada histori tugas, sementara tanggal serta tahap pembukaan dicatat pada agenda toko.

## Histori per toko

Setiap toko memiliki satu histori berdasarkan ID toko. Dari histori tersebut, tim dapat melihat tugas KV lama dan baru, versi draft dan perubahan tugas sesuai izin, serta jadwal pembukaan dan tahap Branding yang tercatat. Nama atau lokasi yang dikoreksi tetap menggunakan ID yang sama sehingga riwayat utuh.

Toko yang dibuat otomatis dari KV langsung tersedia dalam daftar Branding. Jika tanggal buka belum diisi, toko tampil sebagai belum terjadwal dan belum masuk hitungan bulan pembukaan.

## Identitas toko dan pencegahan duplikat

Branding menjadi katalog utama toko. Setiap toko punya ID internal yang tetap. Simpan kode cabang resmi jika tersedia dan gunakan kode itu saat pencarian.

1. Cari kode cabang terlebih dahulu. Jika belum ada kode resmi, cocokkan nama dan lokasi yang sudah diseragamkan untuk pencarian. Pakai lokasi yang cukup jelas, seperti kota dan nama mal atau alamat. Tambahkan unit apabila diperlukan untuk membedakan cabang.
2. Jika toko yang sama ditemukan, gunakan ID yang sudah ada. Nama mirip atau lokasi yang belum cukup membedakan menampilkan kandidat untuk dipilih. Cabang yang berbeda tetap memiliki ID masing-masing.
3. Jika toko benar-benar baru, simpan toko dan tugas KV sebagai satu tindakan. Toko baru langsung muncul di Branding. Agenda pembukaan dapat diisi kemudian dan toko tampil sebagai Belum Terjadwal sampai memiliki tanggal rencana.
4. Perbaikan nama, kode resmi, atau lokasi memakai ID toko yang sama dan tercatat di histori. Jika ada dugaan duplikat pada data lama, Manajer meninjau kandidat sebelum memperbarui hubungan toko dan histori.

## Tahap pembukaan

| Tahap dari referensi | Apa yang dipantau |
| --- | --- |
| Desain & Produksi Branding | Persiapan desain dan produksi aset. Tautkan tugas KV yang relevan melalui data toko. |
| Instalasi di Lokasi | Pemasangan branding di toko dan apakah pemasangan selesai sesuai jadwal. |
| Serah Terima Toko | Penyelesaian proses serah terima. |
| Publikasi Opening | Pelaksanaan publikasi pembukaan. |

Empat tahap tersebut menjadi daftar awal. Manajer mencatat tahap yang berlaku untuk agenda, PIC bila diketahui, dan tenggat tahap bila sudah ada. Tahap yang tidak berlaku dapat ditandai dengan alasan. Manajer memperbarui status berdasarkan progres nyata, termasuk bila tahap berjalan paralel. Persentase progres adalah jumlah tahap wajib yang selesai dibagi jumlah tahap wajib yang berlaku, dengan bobot setara. Jika belum ada tahap wajib yang tercatat, tampilkan progres sebagai belum tersedia.

Manajer menandai agenda **Selesai** setelah seluruh tahap wajib yang berlaku selesai. Tanggal buka aktual mencatat kapan toko benar-benar buka. Penyampaian hasil KV atau perubahan tanggal buka dipertahankan sebagai catatan terpisah dari keputusan penyelesaian Branding.

## Ringkasan timeline

| Indikator | Dasar hitung |
| --- | --- |
| Total toko | Toko unik dengan jadwal pembukaan yang berlaku dalam tahun yang dipilih. Kelompok bulan menggunakan tanggal rencana buka terbaru. Agenda batal tetap di histori dan dikeluarkan dari hitungan jadwal aktif. |
| On Progress | Toko yang sudah mulai menjalani tahap pembukaan dan belum menyelesaikan seluruh tahap wajib. |
| Terlambat | Penanda tambahan ketika tahap dengan tenggat belum selesai setelah tenggatnya, atau tanggal rencana buka telah lewat dan tanggal aktual belum tercatat. Karena dapat beririsan dengan On Progress, angka ini tidak dijumlahkan sebagai status terpisah. |
| Selesai | Manajer menandai Selesai setelah seluruh tahap wajib selesai. Tanggal buka aktual tetap ditampilkan agar toko yang sudah buka dan tahap publikasi yang masih berjalan mudah dilihat. |
| Perbandingan tahun lalu | Bandingkan total toko dengan periode yang setara bila data tersedia. |

## Data dan skenario gagal

- `retail_stores` menyimpan identitas toko, `retail_store_openings` menyimpan rencana dan tanggal aktual pembukaan, dan `retail_opening_stages` menyimpan progres tiap tahap.
- Jika jadwal berubah bulan, tampilkan agenda yang sama pada bulan rencana terbaru. Simpan tanggal lama, tanggal baru, alasan, dan Manajer yang mencatat. Deadline KV tetap tercatat sampai Leader menyimpan perubahan deadline KV secara terpisah.
- Jika toko belum memiliki tanggal buka, tampilkan di daftar belum terjadwal. Bulan tanpa jadwal menampilkan nol toko.
- Jika satu toko punya beberapa tugas KV, seluruh tugas muncul dalam histori toko yang sama dan toko dihitung satu kali di ringkasan. Menyelesaikan satu tugas KV tidak otomatis menyelesaikan tahap Desain & Produksi Branding.
- Jika bulan memiliki beberapa toko dengan progres berbeda, tampilkan status masing-masing. Ringkasan bulan menampilkan jumlah agenda per status dan penanda terlambat. Total toko memakai ID cabang unik.

## Perubahan jadwal dan pembukaan ulang

- Manajer mencatat pembatalan agenda beserta alasan dan waktu. Agenda serta tahap yang sudah dicatat tetap tersedia dalam histori toko. Tugas KV terkait tetap punya statusnya masing-masing.
- Jika toko membuka kembali pada kegiatan yang berbeda, buat agenda baru pada ID toko yang sama. Pergeseran tanggal untuk kegiatan yang sama memakai agenda yang sudah ada.
- Histori mencatat pelaku, waktu, status, dan perubahan jadwal. Perubahan bersamaan memeriksa versi terakhir agar catatan lama tidak menimpa catatan baru.
