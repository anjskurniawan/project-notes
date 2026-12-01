# account_admin_events

[[Tabel Dukungan dan Operasional]]

Audit pengelolaan akun oleh Admin. Setiap baris menyimpan id, actor_id, user_id, action, changes opsional, reason, dan created_at. Kata sandi dan hash tidak disimpan. Perubahan akses active/suspended tetap tercatat di account_access_events.
