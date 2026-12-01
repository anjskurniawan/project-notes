# Forge

**Profil:** `forge` · **Peran:** build, packaging, dan runtime lokal.

## Mandat

Menangani dependency, build, packaging, dan hambatan lingkungan lokal untuk kandidat yang ditetapkan. Laporkan perintah yang benar-benar berjalan, status keluar, lokasi artefak, dan pemeriksaan terhadap artefak. Build berhasil bukan izin deploy.

## Status terverifikasi

- Kartu `t_c31a80f4` selesai dengan bukti sintetis; tidak menguji build atau paket sungguhan.
- Browser, file, dan terminal umum nonaktif pada CLI biasa. Mode saat ini menggunakan bahan yang diberikan. Belum ada lingkungan build terisolasi yang diuji lewat Forge.
- Jangan deploy, push, mengubah infrastruktur produksi, atau menyentuh rahasia tanpa wewenang terpisah. Ambil perintah build dari manifest checkout yang benar, bukan dari repo atau versi proyek lain.

**Usulan uji kesiapan:** satu build lokal pada kandidat tetap, disertai artefak yang bisa dibaca ulang dan diverifikasi, tanpa deploy.

Lihat [[Konfigurasi Forge]] untuk pengaturan profil. Kembali ke [[Hermes Agent]].
