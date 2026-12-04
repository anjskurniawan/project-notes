# Revisi Task Design

[[Detail Task Design]]

Tab Revisi memuat putaran revisi, detail permintaan, dan hasil tindak lanjut. Preview `apps` menampilkan tiap putaran yang bisa dibuka, dengan catatan, status, dan orang yang ditugaskan.

1. Catat siapa yang meminta revisi, versi output yang dirujuk, alasan, waktu, dan Creative Designer yang mengerjakannya.
2. Revisi minor Pengorder Kerja memakai kuota kategori yang tersimpan saat brief di-ACC. Revisi internal dari SPV Design atau Manajer tidak mengurangi kuota. Lihat [[Kategori Design#Pengaturan batas revisi minor per kategori]].
3. Jika kuota habis, permintaan tetap diterima Designer untuk ditinjau. Pengerjaan lanjutan diajukan sebagai task baru untuk persetujuan Leader.
4. Hubungkan revisi yang dikerjakan dengan versi hasil baru. Usulan status adalah menunggu keputusan, diproses, ditolak, dan selesai.

Gunakan aturan pemakaian kuota di Alur Design ODCS. Usulan awal adalah percobaan kirim ulang atau komentar tambahan pada revisi yang sama tidak menambah putaran.

## Revisi sesuai SOP

- **Revisi SPV sebelum penyerahan pertama.** SPV mengembalikan desain ke Designer pada tahap produksi yang sama. Designer memperbaiki dan mengirim kembali untuk review. Putaran ini masuk SLA kategori yang sedang berjalan dan tidak memakai kuota revisi Pengorder.
- **Revisi client atau Pengorder Kerja.** Setelah versi pertama yang lolos review diterima, Pengorder dapat meminta revisi lanjutan pada task yang sama. Designer memperbaiki hasil dan mengirim versi baru melalui review SPV sebelum diserahkan kembali. Tahap ini berada di luar SLA awal. Setelah disetujui Pengorder, ikuti keputusan cetak dan verifikasi serah terima pada [[Alur Design ODCS]]. Acuan SOP.DSI.CRP.02 Rev.00 bagian 8 langkah 4–9.

## Penjadwalan revisi minor Pengorder Kerja

1. Revisi minor berjalan di task yang sama dan merujuk versi yang dikomentari. Pengorder mengirim catatan dalam satu putaran. Revisi dalam kuota diteruskan langsung ke Designer. Revisi di atas kuota mengikuti [[#Pengajuan task baru karena revisi]].
2. Setelah catatan jelas dan persetujuan tambahan tersedia bila diperlukan, Designer menetapkan estimasi jam. Revisi tercatat sebagai pekerjaan siap antre pada task yang sama. Setelah task aktif selesai, pilih pekerjaan berdasarkan kuadran. Dalam kuadran yang sama, dahulukan revisi siap daripada order baru. Jika ada beberapa revisi siap di kuadran yang sama, dahulukan yang lebih dulu siap antre. Waktu masuk task asli tetap tersimpan sebagai histori. Untuk percepatan revisi client yang perlu menjeda task aktif, gunakan keputusan Leader melalui Urgent Request. Revisi internal SPV mengikuti [[Alur Design ODCS#Pengerjaan saat menunggu review SPV]].
3. Estimasi revisi memakai kapasitas harian Designer yang sama dengan produksi baru. Revisi belum memakai kapasitas selama menunggu persetujuan atau klarifikasi. Cek pekerjaan yang sudah punya komitmen sebelum menempatkan revisi. Jika penempatan berisiko menggeser komitmen, Leader menentukan langkahnya dan deadline yang tercatat tetap berlaku.
4. Sistem menampilkan estimasi selesai revisi secara terpisah dari deadline produksi awal. Designer mengirim versi baru ke SPV. Setelah ACC internal, versi baru dibuka untuk Pengorder. Penyelesaian mengikuti verifikasi serah terima sesuai SOP.

**Contoh A–D.** Hasil A sudah diserahkan, B sedang dikerjakan, dan C lalu D sudah mengantre. Ketika revisi A siap masuk antrean, gunakan kuadran A dan dahulukan revisi dalam kuadran tersebut. B tetap berjalan.

- Jika A, C, dan D satu kuadran, urutannya **B → revisi A → C → D**.
- Jika kuadran A lebih tinggi dari C dan D, urutannya **B → revisi A → C → D**.
- Jika C berkuadran lebih tinggi dari A, sedangkan D satu kuadran dengan A, urutannya **B → C → revisi A → D**.

Tampilkan perkiraan selesai revisi dari posisi antrean dan estimasi kerja. Alokasikan jam revisi dari kuota Designer pada jadwal pengerjaannya. Pencapaian SLA awal A tetap tercatat.

### Jika jam revisi melebihi kapasitas yang tersisa

Selisih antara jatah SLA produksi awal dan waktu penyerahan pertama tetap dicatat sebagai hasil SLA awal. Jam yang sebelumnya dialokasikan lalu tidak terpakai kembali menjadi kapasitas umum. Jam itu bisa dipakai untuk revisi apabila masih tersedia sesuai jam kerja dan urutan antrean. Seluruh durasi revisi tetap dicatat pada putaran revisinya.

Jika estimasi revisi melebihi kapasitas yang masih tersedia, jadwalkan ke slot berikutnya tanpa mengambil jam yang sudah dialokasikan ke pekerjaan lain. Revisi dapat dibagi antarhari jika bisa dikerjakan bertahap. Jika perlu dikerjakan utuh, cari slot yang cukup. Saat durasi aktual melebihi estimasi, perbarui perkiraan sisa kerja dan estimasi penyerahan revisi. Percepatan yang memengaruhi task lain mengikuti keputusan Leader. Jika jumlah putaran melampaui kuota kategori, gunakan pengajuan task baru. Kekurangan jam kerja saja ditangani lewat penjadwalan.

Contoh: SLA awal 4 jam dan versi pertama diserahkan dalam 3 jam. Revisi client butuh 2 jam. Jika Designer masih punya 1 jam kosong yang bisa dipakai hari ini, jadwalkan 1 jam hari ini dan 1 jam pada slot berikutnya, jika revisi dapat dibagi. Jika masih ada 2 jam kosong hari ini, keduanya bisa dijadwalkan hari ini. Hasil SLA awal tetap 3 dari 4 jam.

Kuota revisi menyatakan jumlah putaran per kategori. Kapasitas harian menyatakan jam kerja yang tersedia.

## Saat usulan task baru ditolak

Jika Leader menolak usulan task baru karena kuota revisi habis, simpan alasan penolakan. Jika versi terakhir sudah sesuai brief dan serah terima terverifikasi, Leader dapat menutup task sebagai **Selesai**. Versi terakhir yang lolos SPV menjadi hasil akhir. Jika masih ada proses cetak atau verifikasi serah terima, selesaikan tahap itu. Catat penutupan oleh SPV pada riwayat tanpa membentuk ACC Pengorder yang belum diberikan.

Jika SPV menemukan hasil belum sesuai brief, kembalikan untuk koreksi internal pada task yang sama. Jika Pengorder meminta perubahan ruang lingkup, Designer dapat menggunakan jalur **Ajukan Task Baru** dengan persetujuan Leader. Penolakan karena kuota habis tidak memicu pembuatan task baru secara otomatis.

## Pengajuan task baru karena revisi

Revisi mayor dan revisi minor lanjutan setelah kuota habis memakai tombol **Ajukan Task Baru** pada task asal. Usulan pembeda untuk revisi mayor adalah perubahan tujuan, konsep, brief yang disepakati, atau penambahan output. Revisi minor di atas kuota tetap sampai ke Designer sebagai permintaan yang bisa ditinjau sebelum diusulkan. Koreksi untuk memenuhi brief asal tetap ditangani pada task asal walaupun butuh waktu lebih lama. Lama pengerjaan dan jumlah putaran dicatat sebagai ukuran tersendiri.

1. Hanya Designer yang ditugaskan pada task asal yang dapat membuka formulir melalui tombol tersebut dan mengirim usulan. Formulir membawa referensi task dan versi asal. Designer mengisi permintaan revisi dan alasan pengajuan. Catat apakah pemicunya perubahan ruang lingkup atau kuota revisi yang sudah habis.
2. Usulan menunggu keputusan Manajer Creative Production atau SPV Design. Selama belum disetujui, usulan belum masuk antrean dan belum menggunakan kapasitas.
3. Setelah disetujui, ODCS membuat satu task baru yang tertaut dengan task asal. Usulan yang ditolak tetap tercatat beserta alasan. Task baru mengikuti pemeriksaan brief, kategori, kuadran, deadline, dan SLA sesuai pekerjaan baru. Kuota mulai dialokasikan setelah ACC brief dan task masuk antrean.
4. Saat persetujuan Leader berhasil membuat task baru, ODCS otomatis menandai task asal **Selesai** dalam tindakan yang sama. Catat alasan bahwa pekerjaan dilanjutkan di task baru dan tautkan kedua task. Simpan SLA serta histori task asal. Rekap jumlah pekerjaan menghitung task asal dan task baru sebagai dua task terpisah. Status ini mencatat perpindahan pekerjaan tanpa mencatat ACC client atau verifikasi serah terima yang belum terjadi. Jika usulan ditolak atau gagal membuat task baru, ODCS mempertahankan status task asal. Leader dapat menindaklanjuti penolakan menurut aturan penutupan di atas. Pengorder mengisi satu rating setelah task baru selesai. ODCS menampilkan rating itu pada task baru dan task asal yang tertaut dengan merujuk penilaian yang sama. Sebelum task baru selesai, penutupan otomatis task asal tidak membuat rating tertunda atau menahan pengiriman request Design berikutnya.
