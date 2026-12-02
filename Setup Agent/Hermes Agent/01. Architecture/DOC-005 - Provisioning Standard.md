# DOC-005 · Obsidian Vault & Profile Provisioning Standard

Versi acuan 1.0 · Usulan standar internal

## Pembagian lingkungan

| Lingkungan | Tanggung jawab |
| --- | --- |
| Obsidian | Master spesifikasi, standar, konfigurasi rencana, skill disetujui, dan dasar pengujian |
| GitHub | Version control dan backup |
| Hermes | Provisioning, eksekusi, konfigurasi aktif, kredensial, memory dinamis, sesi, Kanban, dan log |
| NotebookLM | Pembelajaran dan evaluasi konsep |

Obsidian mencatat versi dan keputusan deployment. State aktif dicatat oleh Hermes. Data runtime yang layak dipakai kembali masuk master melalui usulan, review, persetujuan, pembaruan spesifikasi, implementasi, validasi dan registrasi.

## Kontrak profil dan resource

Entry point PROFILE.md memiliki ID, nama, slug, jenis, domain, versi, status, standar, dan dependensi. Status spesifikasi menggunakan draft, review, approved, atau deprecated. Gunakan SOUL.md untuk mandat dan konfigurasi untuk model, tool, serta runtime. Gunakan SKILL_REGISTRY.md, VALIDATION.md, CHANGELOG.md, .env.example, dan template memory sesuai kebutuhan. Folder skills dan plugins menyimpan komponen spesifik profil.

Simpan skill, definisi MCP, plugin, pengetahuan, dan template yang dipakai bersama di Shared Resources. Setiap profil menautkan resource yang dibutuhkan dan versi sumbernya. Provision hanya komponen yang didukung versi target. Vault ini berfungsi sebagai master internal.

## Tata kelola

Human menentukan profil dan menyetujui perubahan runtime. Provisioner membaca [[PROVISIONING]] serta PROFILE.md, menyelesaikan dependensi, menjalankan preflight, melaporkan rencana, menerapkan perubahan yang disetujui, memvalidasi, lalu registrasi. Gunakan akses minimum dan satu profil dalam scope permintaan. Jika ada konflik, spesifikasi kurang, atau profil tujuan sudah terisi, laporkan sebelum melanjutkan. Siapkan rollback dan bukti penerimaan.
