# Tabel Percakapan

[[Katalog Skema Database]]

Percakapan, peserta, pesan, lampiran, dan referensi internal.

## Tabel

- [[conversations]] — Percakapan langsung atau grup yang merujuk ke task ODCS.
- [[conversation_members]] — Keanggotaan pengguna di percakapan.
- [[messages]] — Pesan yang dikirim ke satu percakapan.
- [[message_attachments]] — Lampiran file, audio, atau tautan dari sebuah pesan.
- [[message_references]] — Referensi pesan ke objek lain dalam Creative Universe.

## Status implementasi lokal

`conversations`, `conversation_members`, `messages`, dan `message_attachments` tersedia untuk percakapan langsung. `message_references` masih rancangan dan belum dibuat dalam database lokal.
- [[conversation_broadcasts]] — Antrean sinyal realtime percakapan.
