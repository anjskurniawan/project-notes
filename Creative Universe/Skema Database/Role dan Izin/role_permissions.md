# role_permissions

Izin role per modul, aksi, dan cakupan data.

Rujukan alur · `Peran dan Hak Akses` · [[Tabel Role dan Izin]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `role_id` | `bigint` | Tidak | FK |
| `module_id` | `bigint` | Tidak | FK |
| `action` | `varchar(60)` | Tidak | — |
| `scope` | `varchar(60)` | Tidak | — |

## Relasi

- `role_id` → `roles`
- `module_id` → `modules`

## Aturan dan keputusan terbuka

Unik pada kombinasi role, modul, aksi, dan cakupan. Relasi module_id mengikuti keputusan penyimpanan katalog modul.

Satu record memberi izin pada kombinasi role, modul, aksi, dan cakupan yang ditetapkan. Kepemilikan, penugasan, peserta percakapan, atau cakupan tim diperiksa dari relasi data sumber pada saat akses. Status objek juga diperiksa oleh aturan alur. Cara menggabungkan beberapa role masih perlu diputuskan.

## Skema dan penggunaan terimplementasi

Migrasi katalog menerapkan FK ke `roles` dan `modules`, dengan kombinasi unik `role_id`, `module_id`, `action`, dan `scope`. Penggunaan awal terbatas pada pasangan `view` / `navigation` untuk Home; belum menjadi matriks izin aksi atau cakupan objek.
