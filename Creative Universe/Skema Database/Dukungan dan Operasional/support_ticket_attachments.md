# support_ticket_attachments

[[Tabel Dukungan dan Operasional]]

Migrasi 000016 menyimpan satu lampiran privat per tiket. ticket_id adalah PK dan FK ke support_tickets. Metadata meliputi file_name, mime_type, size_bytes, storage_key unik, dan sha256. File berada pada disk lokal privat di folder support-tickets. API detail hanya mengembalikan nama, tipe, dan ukuran.
