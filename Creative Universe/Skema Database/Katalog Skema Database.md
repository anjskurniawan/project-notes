# Katalog Skema Database

[[Creative Universe]]

Katalog usulan tabel Main App dan Sub App yang sudah dirinci. Setiap catatan tabel berisi tujuan, kolom, tipe logis, kunci, relasi, dan aturan data. PK berarti primary key, FK berarti foreign key, dan UQ berarti unique. Nama serta tipe fisik mengikuti engine database dan migrasi yang nanti dipilih.

Lihat [[ERD Creative Universe]] untuk diagram relasi antartabel per area.

## Kelompok tabel

- [[Tabel Akun dan Autentikasi]] — Identitas pengguna, divisi, sesi, dan preferensi.
- [[Tabel Role dan Izin]] — Katalog role, penetapan role, modul, dan izin per aksi.
- [[Tabel Onboarding dan Profil Creative]] — Proses masuk pertama, persetujuan Creative, profil kerja, dan spesialisasi.
- [[Tabel Percakapan]] — Percakapan, peserta, pesan, lampiran, dan referensi internal.
- [[Tabel Notifikasi]] — Peristiwa notifikasi, penerima, dan status baca.
- [[Tabel Dukungan dan Operasional]] — Tiket, riwayat penanganan, audit, dan pemeriksaan layanan.

- [[Tabel ODCS]] — tugas Design, Video dan Foto, review, kapasitas, produksi, dan histori.
- [[Tabel Form]] — formulir, versi, izin, respons, dan opsi edit.
- [[Tabel Retail Store]] — toko, jadwal dan tahap pembukaan, vendor, tugas KV, file, dan riwayat tugas.

- [[Tabel Penilaian Creative]] — rubrik, Assessment bulanan, nilai, presensi, dan histori koreksi.

## Keputusan lanjutan

Tabel bisnis Sub App yang belum dirinci, jadwal Calendar, integrasi metrik ODCS ke hasil evaluasi Creative, dan konfigurasi operasional tambahan dirinci setelah alur dan sumber datanya ditetapkan. Lihat Spesifikasi Teknis dan Deployment untuk keputusan engine dan deployment.
