# Pilot QA CREACODE ke Lens

**Status: dijeda.** Jangan jalankan atau lanjutkan uji coba CREACODE untuk worker tanpa permintaan baru dari pemilik proyek. Kartu pilot tetap terblokir. Jeda ini khusus uji coba, bukan larangan menugaskan pekerjaan proyek biasa.

## Tujuan

Buktikan satu penugasan QA yang utuh: CREACODE → Lens → hasil terverifikasi → bukti bisa dibuka dari Agent Monitor. Ini pilot, bukan audit seluruh Main App. Pakai kartu `creative-universe/t_b21b2dd6`; jangan buat duplikat hanya untuk mengganti status.

## Skenario tetap

1. Buka Home sebagai tamu; pastikan aplikasi meminta login sesuai perilaku kandidat.
2. Masuk dengan akun sintetis, buka Home, lalu buka Panduan Bantuan. Pastikan panduan terbuka dalam UI dan datanya sesuai fixture.
3. Logout, lalu buka kembali Home yang dilindungi. Pastikan akses kembali ditolak atau dialihkan ke login sesuai rancangan.
4. Ulangi pada desktop (1440 × 900) dan mobile (390 × 844). Rekam langkah, expected, actual, dan screenshot berlabel per viewport. Jangan menangkap password, token, atau identitas nyata.

## Syarat sebelum melepas kartu

- Kandidat frontend dan Laravel berasal dari baseline yang cocok dengan hash. Artefak `out/` dari checkout aktif tanpa bukti asal tidak boleh dipakai sebagai bukti pilot.
- Pakai database, sesi, dan akun sintetis yang terpisah. Integrasi keluar diblokir atau diarahkan ke sink lokal. Buktikan bahwa akses yang diizinkan berhasil dan akses di luar lingkup ditolak.
- Lens hanya mendapat tindakan runner tetap untuk skenario pilot dan hasilnya; tidak ada input perintah, path, atau URL sembarang. Jangan menambah terminal, browser, atau file umum untuk melewati pembatasan.
- Verifikasi kartu Lens, batas percobaan, dan prosedur rilis yang berlaku. Tanpa prasyarat ini, kartu tetap terblokir. Jika operator melakukan smoke, atribusikan ke operator, bukan Lens.

## Bukti dan waktu

Simpan manifest hasil dan PNG di direktori run audit yang khusus. Catat waktu permintaan, kartu dibuat, Lens mulai, hasil dikembalikan, dan bukti dibaca ulang. Untuk kartu lama yang dipakai ulang, waktu pembuatan historis bukan waktu penugasan ulang; laporkan keduanya secara terpisah. Jangan isi waktu kosong dengan nol. Target keputusan pertama CREACODE dua menit bila jalur siap; laporan pertama maksimal empat baris.

**Lulus pilot** jika run tercatat atas nama Lens, kedua viewport benar-benar diuji, CREACODE dapat memeriksa hasil, dan pengguna bisa membuka bukti dari monitor. Temuan bug tetap sah: keberhasilan rantai kerja berbeda dari semua skenario aplikasi lulus.

## Keputusan terverifikasi · 1 Desember 2026

Setelah instruksi koordinasi diperbarui, sesi pilot CREACODE kembali dengan keputusan HOLD dalam 48 detik. Catatan kartu yang sama sudah dibaca kembali. Tidak ada kartu baru dan Lens masih nol percobaan. Baseline sumber cocok, tetapi belum ada ekspor Next.js dengan bukti asal build yang cocok dan tidak ada sandbox native yang tersedia serta terverifikasi pada pemeriksaan ini. `out/` dari checkout aktif tidak digunakan. Runner belum aktif dan belum ada PNG baru. Hasil PASS sebelumnya hanya untuk Laravel.

Baca [[Alur Kerja dan Verifikasi Agent]] untuk status board dan [[Lens]] untuk batas peran QA.
