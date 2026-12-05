# Retail Store

[[Creative Universe]]

Retail Store adalah pengembangan dari sistem KV Retail yang sudah dipakai. Tugas KV tetap menjadi alur kerja inti untuk mencatat penugasan, draft, status, dan pengiriman hasil. Branding menambahkan katalog cabang dan timeline pembukaan. Setiap cabang memiliki ID tetap yang menghubungkan riwayat beberapa tugas KV dengan agenda pembukaan dan progres Branding. Pemeriksaan, keputusan ACC, dan pengiriman email berlangsung di luar portal. Leader mencatat hasil serta perubahan status KV di portal. Lingkup awalnya mencakup tugas **KV Retail** dan **Branding dan Timeline Toko**.

## Catatan

- [[Alur Tugas KV Retail]] — pencatatan tugas, PIC vendor, penugasan, file, draft, dan status.
- [[Vendor Retail Store]] — daftar vendor dan pencatatan PIC pada tugas KV.
- [[Branding dan Timeline Toko]] — timeline tahunan dan bulanan, jadwal pembukaan, serta progres tahap per toko.
- [[Ringkasan Performa KV Retail]] — progres, ketepatan waktu, dan hambatan dari riwayat status.

## Cara kerja

1. Hanya Manajer yang dapat membuat tugas KV. Saat membuat tugas, Manajer memilih nama toko dari daftar Branding. Jika belum ada, penyimpanan tugas otomatis membuat data toko di Branding dan menghubungkan tugas ke toko tersebut.
2. Manajer memilih satu atau lebih desainer saat tugas KV dibuat dan memegang wewenang untuk mengubah penugasan. Tim menyelesaikan dan meninjau tugas di KV Retail. Hanya Manajer yang dapat mengubah daftar CC. Pengguna dalam daftar CC dapat mengikuti tugasnya di submenu KV Retail. Satu toko dapat mempunyai beberapa tugas KV dengan histori yang sama berdasarkan ID toko. Lihat [[Branding dan Timeline Toko#Identitas toko dan pencegahan duplikat]].
3. Tim membuka histori per toko untuk melihat tugas KV, perubahan tugas, jadwal pembukaan, dan progres branding yang tercatat. Perubahan jadwal pembukaan dan perubahan deadline tugas dicatat sebagai keputusan terpisah.
4. Manajer, SPV, dan akun yang diberi izin lihat ringkasan performa KV dapat membuka [[Ringkasan Performa KV Retail]]. Hanya Manajer yang dapat memberi dan mencabut izin lihat laporan per akun.

## Keputusan sebelum implementasi

Seluruh pengelolaan katalog cabang, jadwal, dan progres Store Branding dipegang Manajer sesuai [[Branding dan Timeline Toko]]. Timeline dapat dilihat oleh Manajer, SPV, dan pengguna yang diberi izin lihat Store Branding oleh Manajer. Manajer bisa langsung memberi atau mencabut izin tersebut. CEO memeriksa dan menyetujui draft serta desain final di luar portal. Leader mencatat hasil pemeriksaan dan mengubah status di setiap tahap KV. PIC vendor dicatat sebagai kontak pada tugas KV. Rincian tabel ada di Tabel Retail Store pada Skema Database.
