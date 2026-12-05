# user_permissions

[[Tabel Role dan Izin]]

Usulan tabel izin tambahan per akun. Kebutuhan yang telah ditetapkan adalah Admin memberi izin Assessment HRD kepada User tanpa mengganti role atau Home.

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| user_id | bigint | Tidak | FK ke users |
| id | bigint | Tidak | PK |
| module_id | bigint | Tidak | FK ke modules jika katalog disimpan di database |
| action | varchar(60) | Tidak | — |
| scope | varchar(60) | Tidak | — |
| granted_by_user_id | bigint | Tidak | FK ke users |
| granted_at | datetime | Tidak | — |
| ended_at | datetime | Ya | — |

Batasi penetapan aktif ganda untuk izin, scope, dan akun yang sama. Izin tambahan HRD mencakup tindakan yang secara eksplisit diberikan untuk bagian HRD pada Assessment. Izin membaca bagian lain tetap perlu ditetapkan.

## Pengelolaan akun melalui terminal

Admin lokal dapat mengelola role, mencabut semua sesi, memberi atau mencabut izin assessment.hrd untuk role User, mereset password identitas lokal, mengoreksi nama/email/WhatsApp atau username lokal, serta membaca riwayat tindakan dari Detail akun. Semua perubahan meminta alasan. Username Doran mengikuti sumber. Pencarian daftar akun mendukung nama/username dan filter akses, role, onboarding, serta divisi. Creative memerlukan persetujuan sebelum role Creative diberikan. Admin sendiri dan role Admin dilindungi dari perubahan role atau reset melalui jalur ini.

## Implementasi saat ini

Implementasi saat ini memakai user_permissions.id, user_id, permission, granted_by_user_id, granted_at, dan ended_at. Nilai permission yang didukung adalah assessment.hrd. Role User menerima izin ini sebagai izin tambahan. GET /api/auth/me mengembalikan izin aktif. Pemindahan divisi atau perubahan ke role selain User mengakhiri izin tersebut.

## Izin Sub App

Pengelolaan izin tambahan di terminal berada di Detail akun → Izin Sub App → Creative Space → Assessment HRD. Pemberian dan pencabutan tetap memakai permission assessment.hrd pada user_permissions. Izin ini hanya untuk akun dengan role User dan tidak mengubah role utama. Pilihan izin Sub App lain ditambahkan setelah kebutuhannya ditetapkan.

## Usulan izin lihat Store Branding

Gunakan izin tambahan per akun untuk pengguna yang ditunjuk mengikuti timeline Store Branding. Manajer dan SPV memiliki akses lihat berdasarkan peran. Izin tambahan memberi akses baca timeline dan detail pembukaan. Akses tugas KV terkait tetap mengikuti aturan KV Retail. Hanya Manajer yang dapat langsung memberi atau mencabut izin lihat per akun.

## Usulan izin lihat Ringkasan Performa KV Retail

Manajer dan SPV memiliki akses berdasarkan peran. Akun lain memperoleh akses baca ringkasan performa KV melalui izin tambahan per akun. Hanya Manajer yang dapat langsung memberi dan mencabut izin lihat laporan per akun.
