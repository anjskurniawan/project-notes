# View Messages

[[Tampilan Main App]]

## Tujuan

Memberi akses ke percakapan langsung, grup task yang aktif, dan percakapan tiket sesuai izin.

## Susunan awal yang diusulkan

CMP-006 Navbar Portal dan CMP-028 Navigasi Inbox Messages mendampingi CMP-002 Daftar Percakapan. CMP-012 Panel Thread dan Composer membuka konteks aktif. CMP-013 Panel Chat Baru dan CMP-014 Panel Detail Percakapan ditampilkan sesuai kebutuhan dan izin. CMP-011 Panel Ringkas Messages adalah kandidat pintu masuk.

## Rancangan awal Messages

Tampilkan pencarian percakapan, kotak masuk, Arsip, dan badge belum dibaca. Chat Baru muncul sesuai hak memulai. Thread menyediakan histori bertahap, composer sesuai izin, status pengiriman, dan daftar lampiran privat. Pada layar sempit, tampilkan daftar lalu thread yang dipilih. Pengguna dapat kembali ke daftar tanpa kehilangan draft saat pengiriman gagal.

## Catatan review sebelumnya

Rinci keadaan belum memilih chat, baca saja, chat diarsipkan, dan kirim gagal.

Acuan kebutuhan: Percakapan Langsung dan Grup Task.

## Implementasi terminal lokal

Menu daftar, pindah halaman, dan tindakan percakapan memakai panah atas/bawah lalu Enter. Input bebas tetap dipakai untuk pesan, pencarian, ID, dan path file. Susunan komponen GUI tetap berupa usulan.

## Tampilan web lokal

Rute /messages/ menampilkan daftar percakapan di samping isi chat pada desktop. Pada layar sempit, kedua panel tersusun vertikal. Daftar memuat kotak masuk, arsip, jumlah yang belum dibaca, dan pilihan kontak untuk akun yang dapat memulai chat. Thread menampilkan nama pengirim, pesan, lampiran, penanda dibaca, dan formulir balas ketika percakapan aktif. Daftar dan thread dimuat ulang secara manual.

Alat uji yang meminta ID dan menampilkan respons JSON berada pada panel Pemeriksaan API Pesan di /backend-checks/. Panel memakai izin Pesan dari sesi. Rancangan lanjutan seperti grup task, tindakan referensi, serta detail dan pengaturan percakapan tetap mengikuti catatan komponennya.
