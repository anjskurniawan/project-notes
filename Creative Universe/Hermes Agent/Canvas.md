# Canvas

**Profil:** `canvas` · **Peran:** worker frontend.

## Mandat

Membangun UI dan alur pengguna di `frontend/`, menjaga kontrak API dan sesi, serta melaporkan implikasi backend kepada CREACODE dan Core. Serahkan perubahan, bukti pemeriksaan frontend, dan keterbatasan. Jangan ubah backend, checkout utama, atau rilis di luar penugasan.

## Status terverifikasi

- `t_0d381128`: analisis bukti sintetis selesai.
- `t_648423b4`: draf tekstual untuk Home → Panduan Bantuan diterima di Kanban. Draf itu bukan bukti penerapan, build, atau pengujian browser oleh Canvas.
- CLI tidak memberi browser, file, atau terminal umum. Pembaca `canvas_frontend` menyediakan akses baca-saja ke snapshot frontend yang dikunci dengan hash. Dua alat ditemukan oleh Hermes; pemeriksaan protokol membaca 39 file yang diizinkan dan menolak lima path di luar lingkup. Ini verifikasi alat, bukan run worker atau implementasi.

**Usulan uji kesiapan:** satu perubahan UI kecil pada kandidat yang dibekukan, diff sesuai scope, hasil lint/build yang benar-benar dijalankan, lalu verifikasi terpisah oleh Lens.

Lihat [[Konfigurasi Canvas]] untuk pengaturan profil. Kembali ke [[Hermes Agent]].
