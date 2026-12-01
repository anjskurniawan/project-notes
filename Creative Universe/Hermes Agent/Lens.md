# Lens

**Profil:** `lens` · **Peran:** QA independen.

## Mandat

Menguji kandidat yang diserahkan CREACODE, secara independen dari pembuatnya. Bandingkan kebutuhan dengan UI dan perilaku aktual. Laporkan cakupan, langkah, expected versus actual, viewport, serta screenshot dengan keterangan per skenario atau alasan bila bukti tidak tersedia. Lens tidak memperbaiki kandidat atau memberi izin merge dan rilis.

## Status terverifikasi

- `t_559d8a0c`: pilot penilaian bukti sintetis selesai; tidak menjalankan browser.
- `t_b21b2dd6`: audit Main App Next.js, **terblokir, nol percobaan** pada pemeriksaan terakhir. Browser, file, dan terminal umum nonaktif di CLI biasa. Lingkungan dan akses browser yang dibatasi ke kandidat belum terbukti.
- Hasil smoke Laravel dari CREACODE bukan pekerjaan Lens dan bukan hasil audit frontend. Belum ada screenshot aplikasi dari penugasan tersebut.

**Usulan uji kesiapan:** uji satu perjalanan login → Home → Panduan Bantuan → logout di desktop dan mobile dalam lingkungan terisolasi. Periksa bukti di monitor sebelum memperluas ke semua fitur.

Lihat [[Konfigurasi Lens]] untuk pengaturan profil. Kembali ke [[Hermes Agent]].
