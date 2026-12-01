# service_checks

Riwayat pemeriksaan kesehatan layanan untuk Overview.

Rujukan alur · `Dashboard Admin dan Operasional` · [[Tabel Dukungan dan Operasional]]

## Kolom yang diimplementasikan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `run_id` | UUID | Tidak | Unik bersama `service_code` |
| `service_code` | `varchar(60)` | Tidak | — |
| `status` | `varchar(30)` | Tidak | — |
| `checked_at` | `datetime` | Tidak | — |
| `result_code` | `varchar(60)` | Ya | — |
| `source` | `varchar(20)` | Tidak | `manual`, `scheduled`, `cli` |
| `actor_user_id` | `bigint` | Ya | FK ke `users.id`, menjadi `NULL` jika akun dihapus |
| `details` | JSON | Ya | Rincian terstruktur per layanan |

## Aturan dan keputusan terbuka

Migrasi `2026_11_27_000012_create_service_checks` diterapkan pada SQLite lokal. Indeks `service_code, checked_at` tersedia; satu run menyimpan satu baris per layanan secara atomik: `database`, `doran`, `queue`, `migrations`, `backup`. Status disimpan sebagai `healthy`, `failed`, `warning`, atau `unavailable`. Sebelum ada run, UI menampilkan **Belum diperiksa**; penanda hasil lama dihitung dari waktu pemeriksaan, bukan disimpan sebagai status.

`actor_user_id` diisi untuk eksekusi manual melalui API dari sesi Admin lokal aktif. Sumber CLI dan scheduler tidak memakai akun pengguna. `details` hanya memuat metadata yang dibutuhkan tampilan. Dilarang menyimpan URL/kredensial DORAN, isi respons, atau lokasi backup. Dashboard mengambil 10 run terbaru; batas retensi fisik belum diputuskan dan tidak ada cleanup otomatis.
