# Tabel Dukungan dan Operasional

[[Katalog Skema Database]]

Tiket, riwayat penanganan, audit, dan pemeriksaan layanan.

## Tabel

- [[support_tickets]] — Tiket bantuan yang masuk ke dashboard dan bisa ditautkan ke chat.
- [[support_ticket_events]] — Riwayat perubahan dan tindak lanjut tiket.
- [[support_ticket_attachments]] — Bukti privat yang disertakan saat melapor.
- [[operational_audit_events]] — Audit katalog tindakan operasional; sudah diterapkan di SQLite lokal.
- [[operational_settings]] — Flag login Admin lokal yang dapat dipulihkan dari shell; sudah diterapkan di SQLite lokal.
- [[service_checks]] — Riwayat pemeriksaan kesehatan layanan untuk Overview; sudah diterapkan di SQLite lokal.

- [[account_access_events]] — audit penangguhan dan pengaktifan kembali akun.

- [[account_admin_events]] — audit perubahan role, izin, sesi, kredensial lokal, dan profil akun.
- [[jobs]] — Antrean persisten internal Laravel untuk driver database.
