# Alur Tugas KV Retail

[[Retail Store]]

KV Retail melacak kebutuhan Key Visual per toko. Satu tugas menyimpan tanggal dibuat, nama toko dari Branding, judul tugas jika diperlukan, PIC vendor, pengguna yang ditugaskan, file pendukung, deadline, serta draft yang diunggah.

## Alur pelacakan KV

1. Pembuat tugas mencari toko di Branding dengan kode cabang atau nama dan lokasi. Gunakan toko yang ditemukan. Jika cabang baru, masukkan identitas yang cukup untuk membedakannya. Saat tugas disimpan, sistem membuat toko baru jika diperlukan dan mengaitkan tugas ke ID toko itu. Lihat [[Branding dan Timeline Toko#Identitas toko dan pencegahan duplikat]]. Pembuat tugas juga mengisi judul jika perlu, vendor dari daftar Vendor Retail Store, PIC vendor bila tersedia, deadline, dan file pendukung.
2. Pengelola menentukan penanggung jawab. Pengguna yang ditugaskan mengunggah draft. Usulan awal adalah menyimpan tiap versi agar versi yang diperiksa dapat dilacak.
3. CEO memeriksa dan memberi ACC draft serta desain final di luar portal. Setelah menerima keputusan CEO, Leader mencatat versi yang disetujui dan memindahkan status ke **ACC Draft** atau **Approve Design** sesuai tahap. Simpan waktu keputusan, identitas Leader yang mencatat, dan referensi versi.
4. Setelah email berisi hasil yang disetujui benar-benar dikirim di luar portal, Leader mencatat waktu pengiriman dan mengubah status menjadi **Kirim Email**.

## Perubahan status KV Retail

Hanya Leader yang berwenang pada KV Retail dapat memindahkan status, termasuk saat mengembalikan task ke tahap sebelumnya. Pengunggahan draft, desain, atau bukti pengiriman tercatat sebagai aktivitas pada task. Perpindahan tahap disimpan oleh Leader bersama pelaku, waktu, dan versi yang diperiksa jika terkait file. Pemeriksaan berlangsung di luar portal. Retail Store menyimpan tahap dan hasil pemeriksaan yang dicatat Leader.

## Status yang dicatat

| Status | Kapan Leader mencatat |
| --- | --- |
| ACC Draft | Setelah CEO memberi ACC draft di luar portal, Leader mencatat versi yang disetujui dan memindahkan status sebelum tugas lanjut ke Proses Design. Jika ada perbaikan, Leader mencatat hasil pemeriksaan untuk tindak lanjut pada task yang sama. |
| Proses Design | Saat desain mulai dikerjakan setelah ACC Draft. Jika hasil final perlu koreksi, Leader dapat mengembalikan task ke tahap ini dan mencatat alasannya. |
| Approve Design | Leader memindahkan status setelah CEO memberi ACC di luar portal untuk versi final yang berlaku. Jika versi final diganti, versi pengganti memerlukan ACC CEO. |
| Kirim Email | Setelah email versi yang sudah di-ACC dikirim dari luar portal. Leader mencatat waktu pengiriman aktual. Tahap ini menutup pekerjaan KV. |

Urutan pelacakan adalah **ACC Draft → Proses Design → Approve Design → Kirim Email**. Histori menyimpan setiap transisi dan hasil pemeriksaan eksternal, termasuk saat pekerjaan dikembalikan untuk perbaikan. Penyelesaian KV dicatat terpisah dari progres Branding atau pembukaan toko.

## Data dan skenario gagal

- Tabel usulan: `retail_kv_tasks`, `retail_kv_task_files`, dan `retail_kv_task_events`.
- Jika toko sudah terdaftar, tugas baru muncul di histori toko yang sama. Jika toko baru dibuat lewat KV, toko langsung tersedia di Branding. Jadwal pembukaan dapat dilengkapi kemudian.
- Simpan toko baru dan tugas dalam satu transaksi. Simpan satu referensi pengiriman per request agar percobaan ulang menghasilkan tugas yang sama. Jika dua pengajuan berbeda membuat cabang yang sama, sistem memakai satu ID toko dan menyimpan dua tugas yang sah. Aturan identifikasi toko mengikuti Branding dan Timeline Toko.
- Jika deadline berubah, simpan nilai sebelumnya dan pelaku perubahan. Tentukan deadline mana yang dipakai untuk penilaian.
- Jika unggahan gagal, pertahankan versi terakhir dan biarkan pengguna mengulang unggahan.
- Designer dapat mengunggah hasil pada task penugasannya. Perubahan status hanya dapat disimpan oleh Leader yang berwenang.
- Jika reviewer menyetujui versi yang sudah diganti, tolak persetujuan sampai reviewer memeriksa versi yang berlaku.
- Leader mencatat Kirim Email setelah menerima informasi bahwa email versi yang di-ACC sudah terkirim. Waktu email dikirim dan waktu Leader mencatat status tersimpan sebagai dua kejadian waktu.
