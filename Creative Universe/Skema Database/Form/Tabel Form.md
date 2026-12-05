# Tabel Form

[[Katalog Skema Database]] · [[Form]]

Rancangan logis untuk penerbitan versi, pengisian, dan pengelolaan respons. Tabel dan tipe fisik dapat dipilih saat implementasi. Kolom tanpa tanda opsional wajib saat baris terkait dibuat.

| Tabel | Kolom inti | Kunci dan aturan |
| --- | --- | --- |
| forms | id bigint, public_key varchar, owner_user_id bigint, status varchar, published_version_id bigint opsional, submission_mode varchar, allow_response_edit bool, opens_at datetime opsional, closes_at datetime opsional | PK id, public_key unik dan sulit ditebak. Status dan mode pengisian berlaku saat membuka atau mengirim. |
| form_versions | id bigint, form_id bigint, version_no int, definition json, published_by_user_id bigint opsional, published_at datetime opsional | Unik Form dan nomor versi. Definition menyimpan bagian, ID stabil pertanyaan dan pilihan, urutan, jenis, validasi, logika, dan pesan konfirmasi. Versi terbit dipertahankan. |
| form_access_grants | id bigint, form_id bigint, user_id bigint, permission varchar, granted_by_user_id bigint, granted_at datetime, ended_at datetime opsional | Maksimum satu izin aktif sejenis per akun dan Form. Bedakan edit draft, baca respons, dan ekspor. |
| form_responses | id bigint, form_id bigint, form_version_id bigint, respondent_user_id bigint opsional, submission_key varchar, submitted_at datetime, updated_at datetime | FK versi harus menunjuk Form yang sama. Unik pasangan Form dan akun jika diisi pada mode Wajib login. Unik pasangan Form dan submission_key untuk percobaan kirim ulang. |
| form_answers | response_id bigint, question_key varchar, value json | PK gabungan. Referensi pertanyaan berasal dari versi yang dipakai respons. Simpan dan validasi hanya jawaban yang relevan pada jalur pengisian. |
| form_response_edit_tokens | id bigint, response_id bigint, token_hash varchar, created_at datetime, revoked_at datetime opsional | Usulan untuk Form Tanpa login yang mengizinkan edit. Simpan hash token, periksa opsi edit dan status Form pada tiap akses, dan batasi token pada satu respons. |

## Aturan simpan

- Saat menerbitkan, validasi struktur dan logika lalu pindahkan referensi versi aktif. Respons lama tetap menggunakan versi yang diisi.
- Jika versi berubah sebelum pengiriman pertama, terapkan rancangan awal [[Pengalaman Pengisian Form]] dan arahkan pengisi ke versi terbaru. Saat mengedit respons, validasi versi respons semula.
- Simpan respons dan jawaban dalam satu transaksi. Dua tab dengan akun yang sama hanya menghasilkan satu respons untuk Form yang mewajibkan login, termasuk setelah terbit versi baru. Pengiriman ulang akibat timeout mengembalikan konfirmasi respons yang sudah tersimpan.
- Identitas akun untuk pembatasan dipakai secara internal. Nama atau email yang diminta sebagai pertanyaan mengikuti konfigurasi Form. Penerapan retensi, notifikasi respons, dan lampiran masih mengikuti lingkup pada [[Respons dan Akses Form]].
