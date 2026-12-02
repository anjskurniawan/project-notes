# Provisioning Hermes Agent

1. Human memilih ID di [[Profile Registry]] dan menyatakan versi target serta workspace.
2. Baca PROFILE.md, SOUL.md, config.yaml, SKILL_REGISTRY.md, VALIDATION.md, dan kebutuhan environment. Selesaikan referensi skill dan izin dari sumbernya.
3. Periksa YAML, format nama, model/provider, toolset, path, akses, status validasi, dan benturan profil tujuan.
4. Tunjukkan rencana pemasangan dan rollback untuk persetujuan Human. Hentikan jika ditemukan konflik atau prasyarat yang belum ditentukan.
5. Pada tahap deploy yang diberi izin, terapkan artefak native sesuai versi target dan verifikasi konfigurasi. Catat hasil di [[Deployment Registry]].
6. Perubahan dari runtime diajukan ke master melalui review. Jaga sumber master selama provisioning.

Rujukan [[DOC-005 - Provisioning Standard]], [[PROFILE_STANDARD]], [[WORKER_STANDARD]], dan [[SKILL_STANDARD]].
