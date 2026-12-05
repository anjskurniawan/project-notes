# Creative Universe

Creative Universe adalah portal internal PT Doran Sukses Indonesia. Tim Creative membuka alat kerjanya dari satu tempat, dan divisi lain memiliki satu pintu masuk saat membutuhkan bantuan Creative.

## Cara kerja portal

1. Pengguna masuk dengan akun yang sesuai. Autentikasi dan Sesi menjelaskan jalur autentikasi, dan Pengelolaan Akun menjelaskan bagaimana akun diaktifkan serta dikelola.
2. Main App menampilkan fitur bersama dan Sub App sesuai Peran dan Hak Akses pengguna.
3. Pengguna membuka fitur seperti Percakapan Langsung dan Grup Task atau Pusat Notifikasi, atau masuk ke Sub App seperti ODCS, Creative Space, Retail Store, dan Form. Pembagian fitur dan hubungan antarbagian dijelaskan di Struktur Portal dan Modul.

## Blueprint produk

- [[PRD Creative Universe]] — tujuan, kebutuhan lintas modul, hak akses, dan kriteria penerimaan.
- [[ERD Creative Universe]] — model data, relasi, dan pemetaan database lama.

## Peta Creative Universe

- [[Fondasi Portal]] — struktur portal, autentikasi, onboarding, akun, dan hak akses.
- [[Main App]] — percakapan, notifikasi, pengaturan akun, bantuan, dan kedua dashboard.
- [[Tampilan]] — dokumentasi view dan katalog komponen Creative Universe.
- [[Teknis dan Pengujian]] — keputusan implementasi, deployment, dan skenario uji.
- [[ODCS]] — permintaan pekerjaan Creative, penugasan, proses produksi, review, dan histori task.
- [[Creative Space]] — direktori anggota, Report, Assessment, dan review dua implementasi lama.
- [[Retail Store]] — tugas KV, jadwal pembukaan toko, dan ringkasan performa.
- [[Form]] — pembuatan formulir interaktif, pengisian, dan pengelolaan respons.
- [[Katalog Skema Database]] — spesifikasi kolom, kunci, dan relasi per tabel.

## Urutan keputusan

1. **Tentukan cakupan rilis.** Pilih fitur Main App dan Sub App yang dibutuhkan terlebih dahulu. Definisikan bagaimana divisi lain meminta bantuan Creative dan siapa yang menerima permintaan itu. Struktur Portal dan Modul
2. **Tetapkan akses.** Isi matriks peran per modul, termasuk tindakan yang boleh dilakukan dan data yang boleh dilihat. Tetapkan siapa yang menyetujui akun baru. Peran dan Hak Akses · Pengelolaan Akun
3. **Konfirmasi integrasi dan hosting.** Sepakati kontrak API dan ID karyawan bersama IT, lalu verifikasi runtime, database, dan routing pada shared hosting. Autentikasi dan Sesi · Spesifikasi Teknis dan Deployment
