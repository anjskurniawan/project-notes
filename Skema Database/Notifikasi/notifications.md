# notifications

Peristiwa yang menghasilkan pemberitahuan.

Rujukan alur · `Pusat Notifikasi` · [[Tabel Notifikasi]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `source_module_code` | `varchar(60)` | Tidak | — |
| `event_type` | `varchar(60)` | Tidak | — |
| `event_reference` | `varchar(150)` | Tidak | — |
| `target_type` | `varchar(60)` | Ya | — |
| `target_id` | `varchar(150)` | Ya | — |
| `title` | `varchar(200)` | Tidak | — |
| `summary` | `text` | Ya | — |
| `created_at` | `datetime` | Tidak | — |

## Aturan dan keputusan terbuka

Usulkan unik pada gabungan sumber, tipe, dan referensi peristiwa agar retry tidak membuat duplikat.

## Implementasi lokal

Tabel dibuat dengan kolom yang tercantum di atas; kombinasi `source_module_code`, `event_type`, dan `event_reference` unik. Pemicu aktif: `messages/message.created`, `onboarding/creative.requested`, `onboarding/creative.approved`, dan `onboarding/creative.rejected`. Target menggunakan `conversation`, `creative_approval`, atau `own_onboarding`; izin target diperiksa saat dibuka. Identitas event dan penerima dibuat dalam transaksi bersama tindakan sumber.
