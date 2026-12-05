# PROFILE_STANDARD

## Identitas profil

- `name` adalah nama yang digunakan dalam dokumentasi, komunikasi, dan tampilan. Pada Hermes native, `profile.yaml` field `display_name` harus sama persis dengan `name` (termasuk kapitalisasi).
- `slug` adalah identitas teknis kanonis pada PROFILE.md dan [[Profile Registry]]. Gunakan slug yang deskriptif, unik di seluruh blueprint, dan sesuai pola lowercase kebab-case `^[a-z0-9]+(-[a-z0-9]+)*$`. Gunakan slug ini dalam rujukan teknis antarprofil.
- Ubah hanya metadata tampilan ketika nama tampilan berubah. Pertahankan slug, direktori native, sesi, dan referensi Kanban. Penambahan atau penghapusan profil hanya mengubah entri yang bersangkutan. Jangan gunakan kembali slug profil yang dipensiunkan atau menambahkan field ID profil terpisah.

Setiap spesifikasi juga mencatat mandat, input minimum, kondisi routing, output, batas kewenangan, sumber skill, dan kriteria penerimaan. PROFILE.md adalah entry point internal dan SOUL.md menyatakan mandat runtime. Registrasi versi spesifikasi terpisah dari registrasi pemasangan. Profil default bawaan Hermes Desktop dikonfigurasi secara terpisah dari ekosistem ini.

## Kelengkapan spesifikasi

File minimum adalah PROFILE.md, SOUL.md, config.yaml, .env.example, SKILL_REGISTRY.md, VALIDATION.md, CHANGELOG.md, memories/USER.md, dan memories/MEMORY.md. Blokir provisioning jika model, provider, dependensi artefak, atau identitas target belum ditentukan. Blokir aktivasi bila autentikasi efektif, akses, dan kesiapan runtime belum terbukti untuk tugas yang dimaksud. Arsip, dokumen evaluasi, dan metadata internal tetap menjadi referensi vault. Periksa [[PROVISIONING]].

## Metadata routing worker

Identitas, domain, skill dan kebutuhan tool berasal dari front matter PROFILE.md. Tabel spesifikasi menjadi sumber utama mandat dan deliverable, input, batas kepemilikan, dan kriteria penerimaan. Bagian routing menyimpan sinyal, kapabilitas pendukung, alat atau akses bersyarat, dan relasi kolaborasi yang mungkin relevan. Spesialisasi tetap mengizinkan pekerjaan pendukung dalam scope.

Gunakan collaboration_hints untuk memperluas pencarian. Lewati profil yang sudah tidak tersedia dan periksa kecocokan hasil untuk kandidat lain. Profile Registry mengindeks sumber dan tidak menduplikasi metadata routing. Bukti kesiapan runtime dicatat terpisah.
