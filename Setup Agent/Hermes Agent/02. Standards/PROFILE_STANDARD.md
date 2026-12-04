# PROFILE_STANDARD

## Identitas profil

- `name` adalah nama yang digunakan dalam dokumentasi, komunikasi, dan tampilan.
- `slug` adalah identitas teknis kanonis pada PROFILE.md dan [[Profile Registry]]. Gunakan slug yang deskriptif, unik di seluruh blueprint, dan sesuai pola lowercase kebab-case `^[a-z0-9]+(-[a-z0-9]+)*$`. Gunakan slug ini dalam rujukan teknis antarprofil.
- Pertahankan slug ketika nama tampilan berubah. Penambahan atau penghapusan profil hanya mengubah entri yang bersangkutan. Jangan gunakan kembali slug profil yang dipensiunkan atau menambahkan field ID profil terpisah.

Setiap spesifikasi juga mencatat mandat, input minimum, kondisi routing, output, batas kewenangan, sumber skill, dan kriteria penerimaan. PROFILE.md adalah entry point internal dan SOUL.md menyatakan mandat runtime. Registrasi versi spesifikasi terpisah dari registrasi pemasangan. Profil default bawaan Hermes Desktop dikonfigurasi secara terpisah dari ekosistem ini.

## Kelengkapan spesifikasi

File minimum adalah PROFILE.md, SOUL.md, config.yaml, .env.example, SKILL_REGISTRY.md, VALIDATION.md, CHANGELOG.md, memories/USER.md, dan memories/MEMORY.md. Blokir deployment jika model, provider, akses, dependensi, atau identitas profil target belum ditentukan. Arsip, dokumen evaluasi, dan metadata internal tetap menjadi referensi vault. Periksa [[PROVISIONING]].
