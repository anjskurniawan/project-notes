# SKILL_STANDARD

Kurasi berdasarkan pemicu, input, metode, dependensi, output, dan bukti. Catat nama skill, sumber, versi, lisensi, slug profil pemakai, governance, dan status validasi. Pertahankan salinan sumber sesuai izin. Simpan prosedur adaptasi terpisah. Simpan aset, skrip, dan referensi yang diperlukan dengan jalur relatif.

Lakukan pencarian, audit, adaptasi, validasi, registrasi, dan pemeliharaan. Protected memerlukan persetujuan manusia. Managed melalui review dan validasi. Adaptive dapat diperbarui dalam batas yang disetujui. Pertahankan versi sebelumnya untuk pemulihan. Skill mengikuti kewenangan profil. Saat menghapus paket adaptasi, verifikasi bahwa registry profil, prosedur skill lain, dan template aktif tidak lagi bergantung padanya. Pertahankan catatan provenance dan simulasi historis melalui riwayat Git dan laporan evaluasi.

Pastikan nama folder paket sama dengan `name` pada front matter SKILL.md. Gunakan nama itu dalam `shared_skills`, registry lokal, [[Skill Registry]], dan `required_skills` pada task yang memerlukannya. Periksa nama ganda pada direktori skill target sebelum deployment.

Rujukan [[DOC-004 - Skill & Context Engineering]].

Untuk discovery, baca nama skill dan metadata pemilik. Muat hanya skill yang diperlukan pada profil penerima. Berbagi artefak dan referensi selektif diperbolehkan dalam scope. Hindari menautkan seluruh direktori skill profil lain atau memindahkan memory antarprofil.
