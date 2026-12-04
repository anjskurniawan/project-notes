# Provisioning Hermes Agent

## Batas target

Provisioning berlaku untuk profil bernama yang diturunkan dari spesifikasi aktif di [[Profile Registry]]. Profil default bawaan Hermes Desktop adalah General Personal Assistant yang dikelola terpisah. Jangan menjadikannya target, profil sumber untuk penyalinan state aktif, atau fallback jika identitas tujuan belum ditentukan.

## Preflight dan persetujuan

1. Human memilih ID aktif serta menyatakan versi Hermes, slug profil bernama, lokasi tujuan, dan workspace. Untuk template Standalone, tentukan domain dan slug instans yang disetujui.
2. Tolak permintaan untuk `default`, ID yang sudah dipensiunkan, tujuan kosong, atau alias yang merujuk ke profil bawaan. Jika runtime memakai profil aktif saat target kosong, hentikan. Pastikan versi target mendukung pemilihan profil bernama secara eksplisit pada setiap operasi.
3. Resolusikan path tujuan, workspace dan lokasi tulis resource sampai lokasi aktual, termasuk symlink. Periksa juga konfigurasi global, lokasi bersama, backup dan rollback. Hentikan jika operasi dapat menulis ke profil bawaan, mengubah resource yang dipakai profil bawaan, atau jika isolasinya belum bisa dibuktikan.
4. Baca PROFILE.md, SOUL.md, config.yaml, SKILL_REGISTRY.md, VALIDATION.md, dan kebutuhan environment. Periksa YAML, model/provider, toolset, akses, resolusi skill, bukti validasi, dan benturan pada profil bernama yang dipilih.
5. Ajukan daftar tujuan tulis, rencana pemasangan, hasil preflight, dan rencana rollback pada profil yang sama untuk persetujuan Human. Hentikan jika ada konflik atau prasyarat belum ditentukan.

## Tahap deployment terpisah

Pada tahap yang diberi izin, terapkan artefak native hanya pada profil bernama yang disetujui. Batasi perubahan konfigurasi, SOUL.md, USER.md, MEMORY.md, skills, kredensial, dan sesi pada scope yang telah disetujui. Profil bawaan beserta file, resource, dan state-nya berada di luar scope persetujuan blueprint ini. Verifikasi konfigurasi pada target yang sama dan catat hasil di [[Deployment Registry]]. Ajukan usulan perubahan dari runtime ke master melalui review.

Rujukan [[DOC-005 - Provisioning Standard]], [[PROFILE_STANDARD]], [[WORKER_STANDARD]], dan [[SKILL_STANDARD]].
