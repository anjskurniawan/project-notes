# Alur Tugas KV Retail

[[Retail Store]]

KV Retail melacak kebutuhan Key Visual per toko. Satu tugas menyimpan tanggal dibuat, nama toko dari Branding, judul tugas jika diperlukan, vendor, PIC vendor, pengguna yang ditugaskan, file pendukung, deadline, serta draft yang diunggah.

## Alur pelacakan KV

1. Hanya Manajer yang dapat membuat tugas KV. Manajer mencari toko di Branding dengan kode cabang atau nama dan lokasi. Gunakan toko yang ditemukan. Jika cabang baru, masukkan identitas yang cukup untuk membedakannya. Saat tugas disimpan, sistem membuat toko baru jika diperlukan dan mengaitkan tugas ke ID toko itu. Lihat [[Branding dan Timeline Toko#Identitas toko dan pencegahan duplikat]]. Sebelum menyimpan tugas, Manajer wajib memilih vendor dari [[Vendor Retail Store]]. Manajer juga mengisi judul jika perlu, PIC vendor bila tersedia, deadline, dan file pendukung.
2. Saat membuat tugas, Manajer memilih satu atau lebih desainer. Hanya Manajer yang dapat menetapkan dan mengganti desainer yang ditugaskan. Desainer yang ditugaskan dapat mengunggah draft. Usulan awal adalah menyimpan tiap versi agar versi yang diperiksa dapat dilacak.
3. CEO memeriksa dan memberi ACC draft serta desain final di luar portal. Setelah menerima keputusan CEO, Leader mencatat versi yang disetujui dan memindahkan status ke **ACC Draft** atau **Approve Design** sesuai tahap. Simpan waktu keputusan, identitas Leader yang mencatat, dan referensi versi.
4. Setelah email berisi hasil yang disetujui benar-benar dikirim di luar portal, Leader mencatat waktu pengiriman dan mengubah status menjadi **Kirim Email**.

## CC tugas KV

Hanya Manajer yang dapat menambah atau menghapus pengguna dari daftar CC. Pengguna yang masuk CC dapat menemukan tugas yang diikutinya di submenu KV Retail serta membuka detail dan melihat status terbaru. CC memberi akses baca pada tugas yang diikuti. Wewenang mengunggah draft tetap mengikuti penugasan desainer dan perubahan status tetap dilakukan Leader.

## Perubahan status KV Retail

Hanya Leader yang berwenang pada KV Retail dapat memindahkan status, termasuk saat mengembalikan task ke tahap sebelumnya. Pengunggahan draft, desain, atau bukti pengiriman tercatat sebagai aktivitas pada task. Perpindahan tahap disimpan oleh Leader bersama pelaku, waktu, dan versi yang diperiksa jika terkait file. Pemeriksaan berlangsung di luar portal. Retail Store menyimpan tahap dan hasil pemeriksaan yang dicatat Leader.

## Status yang dicatat

| Status | Kapan Leader mencatat |
| --- | --- |
| ACC Draft | Setelah CEO memberi ACC draft di luar portal, Leader mencatat versi yang disetujui dan memindahkan status sebelum tugas lanjut ke Proses Design. Jika ada perbaikan, Leader mencatat hasil pemeriksaan untuk tindak lanjut pada task yang sama. |
| Proses Design | Saat desain mulai dikerjakan setelah ACC Draft. Jika hasil final perlu koreksi, Leader dapat mengembalikan task ke tahap ini dan mencatat alasannya. |
| Approve Design | Leader memindahkan status setelah CEO memberi ACC di luar portal untuk versi final yang berlaku. Jika versi final diganti, versi pengganti memerlukan ACC CEO. |
| Kirim Email | Setelah email versi yang sudah di-ACC dikirim dari luar portal. Leader mencatat waktu pengiriman aktual. Tahap ini menutup pekerjaan KV. |
| Batal | Jika pekerjaan dibatalkan, Leader yang berwenang mencatat alasan dan waktu pembatalan. Tugas tetap tersedia di histori toko dan ditampilkan sebagai Batal di laporan. |

Urutan pelacakan adalah **ACC Draft → Proses Design → Approve Design → Kirim Email**. Histori menyimpan setiap transisi dan hasil pemeriksaan eksternal, termasuk saat pekerjaan dikembalikan untuk perbaikan. Penyelesaian dan pembatalan tugas KV dicatat terpisah dari progres Branding atau pembukaan toko.

## Acuan dari aplikasi lokal

- KV Retail lama mencatat nama tugas, PIC vendor, pengguna yang ditugaskan, tanggal pemberian tugas, deadline, file pendukung, draft, tautan hasil, waktu tahap, dan alasan keterlambatan. Kolom ini menjadi acuan untuk memetakan data tugas lama. [Model tugas KV Retail](<C:/laragon/www/creativeuniverse/apps/backend/app/SubApps/KvRetail/Models/KvRetailTask.php>)
- Form lama memilih desainer saat tugas dibuat dan bisa menyimpan lebih dari satu orang. Daftar calon di API lama hanya dapat diakses Root dan Manajer, sementara izin membuat tugas memakai aturan tersendiri. Pada rute tugas KV lama belum ditemukan aksi khusus untuk mengganti desainer setelah tugas dibuat. Blueprint mengikuti versi lama untuk jumlah desainer. CC sebagai pilihan terpisah belum ditemukan pada kode lokal yang diperiksa. Kode lama mengirim pembaruan tugas ke pengguna yang ditugaskan serta Root, Manajer, dan SPV. [Penyimpanan tugas dan daftar calon](<C:/laragon/www/creativeuniverse/apps/backend/app/Http/Controllers/Api/KvRetail/TaskController.php>)
- Padanan label lama ke blueprint adalah **ACC Draft** ke **ACC Draft**, **Progress Design** ke **Proses Design**, **Approval Design** ke **Approve Design**, dan **Kirim Email** ke **Kirim Email**. Label serta cap waktu lama menjadi referensi histori. Status lama saja belum cukup untuk memastikan siapa yang memberi ACC, versi mana yang di-ACC, atau kapan email benar-benar dikirim. [Perhitungan waktu KV Retail](<C:/laragon/www/creativeuniverse/apps/backend/app/SubApps/KvRetail/Services/KvRetailTaskTimingService.php>)
- API lama memungkinkan pengguna yang ditugaskan mengubah status apabila punya izin yang disyaratkan. Blueprint memberikan perubahan status kepada Leader yang berwenang dan mencatat keputusan CEO serta pengiriman email aktual yang berlangsung di luar portal. [Aturan akses perubahan status lama](<C:/laragon/www/creativeuniverse/apps/backend/app/Http/Controllers/Api/KvRetail/TaskController.php>)

## Data dan skenario gagal

- Tabel usulan: `retail_kv_tasks`, `retail_kv_task_files`, dan `retail_kv_task_events`.
- Jika toko sudah terdaftar, tugas baru muncul di histori toko yang sama. Jika toko baru dibuat lewat KV, toko langsung tersedia di Branding. Jadwal pembukaan dapat dilengkapi kemudian.
- Simpan toko baru dan tugas dalam satu transaksi. Simpan satu referensi pengiriman per request agar percobaan ulang menghasilkan tugas yang sama. Jika dua pengajuan berbeda membuat cabang yang sama, sistem memakai satu ID toko dan menyimpan dua tugas yang sah. Aturan identifikasi toko mengikuti Branding dan Timeline Toko.
- Simpan deadline awal. Jika deadline berubah, catat tanggal lama, tanggal baru, waktu, dan pelaku perubahan. Laporan ketepatan waktu memakai deadline terbaru.
- Jika unggahan gagal, pertahankan versi terakhir dan biarkan pengguna mengulang unggahan.
- Designer dapat mengunggah hasil pada task penugasannya. Perubahan status hanya dapat disimpan oleh Leader yang berwenang.
- Jika reviewer menyetujui versi yang sudah diganti, tolak persetujuan sampai reviewer memeriksa versi yang berlaku.
- Leader mencatat Kirim Email setelah menerima informasi bahwa email versi yang di-ACC sudah terkirim. Waktu email dikirim dan waktu Leader mencatat status tersimpan sebagai dua kejadian waktu.
