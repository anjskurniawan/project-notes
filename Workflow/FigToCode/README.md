# FigToCode

Workflow manual untuk mengubah komponen FigCraft yang sudah disetujui menjadi komponen frontend reusable, menghubungkannya ke source, lalu membuktikan hasilnya di browser. Referensi awal: Creative Universe, page `Monitor`, React/Next.js.

- [Perbandingan tiga strategi](Perbandingan%203%20Strategi.md)
- [Rekap historis Monitor](Log%20Monitor.md)

## Aturan kerja

- Kerjakan satu section per instruksi, berdasarkan ID, bukan nama saja. Nama berulang seperti `Overview` bukan satu section. Pada “lanjut”, cek urutan aktual di page dan berhenti setelah section berikutnya diverifikasi. Tidak ada auto-task tanpa instruksi eksplisit.
- Scope sekarang **frontend saja**. Gunakan fixture dan props untuk verifikasi; status live, koneksi API, push, dan deploy di luar scope. FigCraft adalah acuan tampilan; route, data, dan callback tetap milik frontend.
- **Tidak perlu log task rutin.** Untuk lokasi source, gunakan Code Connect. Simpan hanya hasil benchmark, keputusan yang mengubah workflow, atau selisih yang masih terbuka.
- **Styling React wajib Tailwind.** Reuse komponen yang sudah terhubung lewat Code Connect; untuk komponen baru mulai dari output React + Tailwind FigCraft. Untuk ikon statis, ekspor vektor asli sebagai file `.svg`. Untuk ikon dengan animasi pada path, buat **komponen React inline SVG reusable** dari vektor FigCraft; simpan setiap geometri sekali, pertahankan `viewBox`, terima `className` untuk styling Tailwind, gunakan `currentColor` untuk ikon monokrom dan gunakan props untuk state animasi. Jika animasi hanya menggerakkan ikon sebagai satu benda (misalnya rotasi, skala, opacity), file SVG eksternal tetap cukup. Hindari Base64 dan menggambar ulang ikon. Output React + CSS hanya baseline komparasi.

## Alur FigToCode

1. **Ambil dari FigCraft.** Pilih instance atau section yang diminta. Cek Code Connect dulu; pakai export React yang valid. Jika belum terhubung, ambil output React + Tailwind atau ekspor SVG untuk ikon. Batasi pembacaan ke ID target; cek master, token, dan layer mentah tambahan hanya jika output tidak lengkap atau hasil render berbeda.
2. **Render, lalu adaptasi seperlunya.** Gunakan `/admin/dashboard/test` untuk pilot dan route target untuk integrasi. Ubah bagian yang perlu saja: props alih-alih data hardcode, sizing sesuai desain, state yang relevan, dan reuse komponen yang tersedia. Ikon statis tetap `.svg`; ikon yang perlu animasi internal memakai inline SVG reusable. Jangan menyalin Base64 ke model atau menggandakan source.
3. **Bandingkan dan hubungkan.** Bandingkan browser dengan satu specimen acuan terlebih dahulu. Tambahkan cek responsif, Light/Dark, keyboard atau reduced motion hanya bila relevan. Untuk komponen produk, pasang atau pertahankan Code Connect, verifikasi snippet dari instance dan export nyata, lalu cek lint/build pada batch perubahan yang siap ditutup. Stop setelah scope saat ini selesai.

Untuk komponen kompleks, dalami anatomy, varian, overrides dan aturan layout setelah diketahui informasi mana yang dibutuhkan. Untuk komponen statis, jangan mengarang state atau memaksakan audit interaksi. Pilot membuktikan jalur ini pada ikon statis; belum ada benchmark waktu end-to-end atau biaya token aktual untuk komponen beranimasi.

## Gerbang selesai

Section bisa ditandai **Terverifikasi** ketika semua komponen produk yang masuk scope bisa diimpor ulang, state/appearance relevan sudah diuji, mapping dibaca dari instance dan menunjuk ke export nyata, serta lint/build lulus. Jika masih ada selisih atau uji wajib belum lulus, tandai **Parsial** atau **Tertahan** beserta bukti dan tindakan berikutnya. Pemeriksaan visual tidak membuktikan backend live.
