# Tabel Notifikasi

[[Katalog Skema Database]]

Peristiwa notifikasi, penerima, dan status baca.

## Tabel

- [[notifications]] — Peristiwa yang menghasilkan pemberitahuan.
- [[notification_recipients]] — Penerima dan status baca per pengguna.

## Implementasi lokal

Tabel `notifications` dan `notification_recipients` dibuat melalui migrasi lokal `2026_11_26_000011_create_notification_center`. Status pengiriman realtime belum dicatat dalam tabel terpisah.
- [[notification_broadcast_failures]] — Retry sinyal realtime dan bukti kegagalan.
