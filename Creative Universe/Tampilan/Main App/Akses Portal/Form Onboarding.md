# Form Onboarding

ID **CMP-030** · **Draf**

- **Pemakaian** — Onboarding.
- **Kebutuhan dan interaksi** — Isi nama lengkap otomatis jika tersedia dari Doran dan izinkan koreksi ringan. Jika isian jauh berbeda, tampilkan kesalahan pada kolom nama dan beri kesempatan memperbaikinya sebelum lanjut. Jika tidak tersedia, buka langkah awal yang hanya menampilkan kolom nama lengkap kosong dan wajib diisi. Setelah nama valid, buka langkah berikutnya untuk memilih divisi dari katalog Creative Universe dan mengisi nomor WhatsApp sebelum menetapkan jalur akses. Permohonan yang ditolak mengarahkan pengguna mengulang onboarding saat login berikutnya.
- **Acuan kebutuhan** — Onboarding dan Persetujuan Creative.

## Riwayat implementasi isian otomatis Doran

Untuk onboarding Doran, hanya username dan email diisi otomatis dari respons login. Username mengikuti identitas Doran. Email valid tersedia dari sesi sebagai prefill dan kosong jika tidak tersedia atau tidak valid. Pengguna tetap mengisi nama lengkap, divisi, dan WhatsApp. Kode divisi dari API tidak digunakan untuk mengisi pilihan otomatis.
