# FigToCode · Perbandingan tiga strategi

Pilot frontend: `Creative Universe` → `Test Component` (FigCraft ID `16999`), ikon statis 48 × 48 px. Ketiga hasil dan screenshot referensi tersedia di `/admin/dashboard/test`. Tidak ada log per langkah atau perubahan Code Connect produksi.

| Strategi | Cara | Median ekstraksi, 3 run | Payload teks | Hasil |
|---|---|---:|---:|---|
| A · React + CSS | Ambil JSX/CSS bawaan FigCraft dan pisahkan ke file sandbox | 9,36 ms | 3.481 B | Geometri tepat tanpa koreksi visual |
| B · React + Tailwind | Ambil JSX/Tailwind v4 bawaan FigCraft | 8,44 ms | 3.121 B | Output awal `w-full` menjadi 169 px di sandbox; perbaiki lebar ke 48 px |
| C · Geometri + SVG | Ambil dimensi/warna, ekspor hanya vektor, susun markup minimal | 20,38 ms | 443 B | Geometri tepat; file SVG 1.903 B ditransfer terpisah, tidak masuk payload teks |

Setelah koreksi B, semua hasil sama pada metrik visual ini: ukuran luar 48 × 48 px, ikon kira-kira 20,1 × 20 px dan terpusat, 50 dari 2.304 piksel punya selisih kanal RGB maksimum di atas 12 terhadap PNG FigCraft. Bukan pixel-identical. Latensi di atas hanya pengambilan dari MCP lokal, bukan waktu implementasi end-to-end. Ukuran payload teks adalah proksi konteks, bukan hitungan token aktual. Ikon statis ini tidak menguji state, layout kompleks, atau prop overrides.

**Rekomendasi:** styling React untuk FigToCode wajib menggunakan Tailwind. Gunakan Code Connect lebih dulu bila menunjuk source yang sesuai. Jika belum terhubung, pilih **B (output React + Tailwind FigCraft)** untuk komponen UI dan **C (Tailwind + SVG eksternal)** untuk ikon sederhana. Pada C, ukuran dan posisi hasil pilot dipertahankan saat styling inline diganti dengan utility Tailwind. A tetap baseline historis di sandbox, bukan kandidat implementasi. Cek sizing hasil generator setelah render. Jangan inventaris seluruh dokumen untuk mengekspor satu node; gunakan target ID dan teruskan output besar langsung ke file bila memungkinkan. Naikkan kedalaman inspeksi hanya bila ada selisih yang perlu dijelaskan. Simpan hasil komparasi, bukan log tugas rutin.
