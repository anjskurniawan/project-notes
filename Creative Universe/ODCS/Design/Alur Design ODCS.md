# Alur Design ODCS

[[ODCS]]

Spesifikasi alur Design dari pengajuan hingga rating dan arsip. Acuan alur utama adalah **SOP.DSI.CRP.02 Rev.00 Pembuatan Desain**, berlaku 8 Juni 2026, bagian 8 (halaman 5–7). Antrean, kuota, dan timer mendukung tahapan SOP.

## Rincian Design

- [[Pengajuan Request Design]] — formulir, kategori, kuadran, Designer, draft, dan pengiriman.
- [[Detail Task Design]] — pemeriksaan brief, detail produksi, diskusi, waktu, dan tindakan per peran.

## Alur utama

**New Request → Pilih Design → Pilih kategori dan Designer → Kirim brief → Pemeriksaan brief dan kesepakatan due date → Antrean → Pengerjaan → Review SPV → Review Pengorder Kerja → Cetak bila perlu → Verifikasi serah terima → Selesai → Rating**

| Tahap | Aktor dan tindakan | Hasil |
| --- | --- | --- |
| Pengajuan | Pengorder Kerja memilih Design dari New Request bersama, memilih kategori dan mengisi judul, brief, serta referensi. Kategori menjadi spesialisasi untuk mencocokkan Designer, termasuk SPV Design yang memenuhi syarat. Jika ada dua atau lebih kandidat yang cocok, Pengorder Kerja memilih satu. Cuti, sakit, atau antrean penuh memengaruhi estimasi tanggal. | Setelah request tersimpan, sistem menerbitkan nomor task dan memberi tahu Designer bahwa brief perlu diperiksa. |
| Pemeriksaan brief | Creative Designer yang ditugaskan menerima atau mengembalikan brief dengan alasan. Ia bisa meminta bantuan SPV Design bila perlu eskalasi. | Sebelum ACC, brief yang dikembalikan diperbaiki pada task yang sama. Setelah ACC, brief dikunci bagi Pengorder meski task masih mengantre. Setelah brief lengkap dan target tanggal tersedia, Designer memberi ACC, lalu task otomatis masuk antrean dan mulai memakai kuota harian Designer sesuai [[Matriks Kuadran Design#Kuota harian Designer]]. Grup diskusi task aktif setelah ACC. Untuk deadline manual, Pengorder memilih tanggal aktif di date picker tanpa langkah konfirmasi tambahan. |
| Pengerjaan | Designer yang ditugaskan memilih Mulai Pengerjaan. Sistem menyalakan timer produksi. Designer lalu mengirim versi hasil ke SPV Design. | Pengorder Kerja melihat progres. Pengorder Kerja dan Designer dapat berdiskusi. Admin, Manajer, dan SPV Design dapat membaca sebagai pengawas. |
| Review SPV Design | SPV meninjau versi hasil atau meminta revisi internal. Jika SPV cuti atau sakit, Manajer dapat langsung menangani review yang masih menunggu. SPV tetap dapat meninjau bila mampu. Jika SPV juga menjadi Designer pada task itu, ia dapat memberi ACC internal pada versinya sendiri. Designer mengirim versi berikutnya ke SPV jika perlu revisi. | Revisi internal tetap bagian dari pengerjaan dalam SLA. Setelah lolos review SPV, versi pertama diserahkan kepada Pengorder Kerja dan pencapaian SLA dicatat. |
| Review Pengorder Kerja | Pengorder Kerja punya waktu maksimal 1×24 jam sejak hasil diterima untuk menyetujui atau meminta revisi, sesuai SOP.DSI.CRP.02 Rev.00 bagian 8 langkah 6. Designer menerima catatan revisi. Revisi minor dalam kuota dikerjakan pada task yang sama. Untuk revisi mayor atau revisi minor yang melewati kuota, hanya Designer yang ditugaskan dapat mengajukan task baru. Saat Leader menyetujui dan task baru terbentuk, task asal otomatis Selesai. | Selama task menunggu keputusan, slot Designer tersedia dan Designer langsung melanjutkan task berikutnya yang siap menurut antrean. Hasil revisi kembali ke review SPV sebelum ditampilkan kepada Pengorder Kerja. |
| Cetak dan serah terima | Setelah menyetujui desain, Pengorder Kerja menentukan kebutuhan cetak. Desain yang tidak perlu dicetak langsung masuk verifikasi serah terima softfile. Hanya desain yang perlu dicetak diteruskan ke General Affairs sesuai SOP Pengadaan Barang dan Jasa, lalu Designer memverifikasi serah terima hasil cetak. | Setelah serah terima terverifikasi, task berstatus Selesai. Leader memantau dan mengevaluasi penggunaan hasil. Hasil dan chat tersedia di histori sesuai izin. |
| Rating | Pengorder Kerja memberi rating wajib 1–5 bintang. | Jika rating ditunda, task tetap Selesai. Pengiriman request Design berikutnya ditahan sampai rating diisi. Untuk revisi yang dilanjutkan sebagai task baru, Pengorder memberi satu rating setelah task baru selesai. Nilainya tampil pada task baru dan task asal yang tertaut. |

SPV yang dipilih sebagai Designer menjalankan sendiri pekerjaan Designer pada task tersebut, termasuk pemeriksaan brief, pengerjaan, dan pengiriman versi hasil. SPV dapat memberi ACC internal pada hasilnya sendiri. Tindakan pengawasan lain mengikuti izin yang ditetapkan untuk masing-masing tindakan.

Untuk pekerjaan client eksternal, izin membuat task bagi dirinya sendiri dan mencatat persetujuan client langsung melekat saat Manajer atau SPV Design menetapkan kategori terkait pada Designer. Designer dapat mencatat ACC client tanpa lampiran bukti. ACC yang dicatat diteruskan ke tahap cetak bila perlu dan verifikasi serah terima. Lihat [[Pengajuan Request Design#Task dari client eksternal]].

## Big Project arahan CEO

Big Project adalah pekerjaan desain skala besar dari arahan langsung CEO, sesuai SOP.DSI.CRP.02 Rev.00 bagian 3. Manajer Creative Production atau SPV Design membuat dan mengelola task Big Project langsung di ODCS Design, termasuk milestone, pencatatan keputusan, dan penutupan proyek.

### Alur Big Project di ODCS Design

1. **Catat arahan.** Manajer atau SPV membuka satu task dengan ringkasan arahan CEO. Tanggal target dan rincian output dapat dilengkapi setelah ada kejelasan.
2. **Atur pekerjaan.** Manajer atau SPV menentukan Designer, milestone dan target yang dibutuhkan. Proyek sederhana dapat berjalan dengan satu milestone. Jika arah berubah, PIC, urutan, dan target milestone dapat disesuaikan. Simpan riwayat perubahan agar target awal dan alasan pergeseran tetap bisa ditelusuri.
3. **Review hasil.** Leader meninjau hasil internal. Bila perlu keputusan CEO, Manajer atau SPV menyampaikan hasil lewat kanal yang digunakan dan mencatat keputusan pada task. Milestone lain yang bisa dikerjakan tetap bisa berjalan.
4. **Serah terima.** Verifikasi hasil akhir sesuai jenis output. Untuk desain digital cukup verifikasi serah terima softfile. Manajer atau SPV Design menandai proyek selesai di ODCS setelah serah terima terverifikasi. Jika proyek membutuhkan ACC final dari CEO, tunggu keputusan CEO dan catat ACC di task sebelum menutupnya. Jika arahan CEO tidak mensyaratkan ACC final, Manajer atau SPV Design dapat menyelesaikan proyek setelah verifikasi serah terima.

### Kapasitas Big Project

- **Milestone rencana.** Manajer atau SPV bisa mencatat milestone dan perkiraan target sejak awal. Tahap yang masih menunggu arahan atau belum siap tidak mengunci kuota Designer.
- **Milestone siap dikerjakan.** Designer mengusulkan estimasi berdasarkan ruang lingkup yang sudah jelas. Manajer atau SPV mengonfirmasi PIC, target, dan alokasi jam. Hanya jam yang dikonfirmasi mengurangi kapasitas harian sesuai kalender kerja pada Designer yang ditugaskan, bersama pekerjaan rutin yang sudah dijadwalkan. Milestone dapat dibagi ke beberapa hari.
- **Arahan berubah.** Tinjau ulang sisa jam, PIC, atau target milestone. Saat milestone belum bisa dilanjutkan, lepas sisa slot yang dibatalkan dan pertahankan catatan jam yang sudah terpakai. Jika butuh tambahan jam atau perubahan urutan yang memengaruhi task lain, tampilkan dampaknya untuk keputusan Manajer atau SPV. Deadline task lain tetap tercatat dan penyebab keterlambatan mengikuti aturan audit Design.
- **Contoh.** Pada salah satu hari Senin–Jumat, dari kuota 7 jam, Leader mengalokasikan 3 jam untuk milestone konsep yang siap dikerjakan. Sisa 4 jam tersedia untuk order rutin apabila belum terpakai. Milestone final artwork yang masih menunggu arahan CEO belum mengurangi kapasitas.

## Pengerjaan saat menunggu review SPV

Setelah Designer mengirim hasil ke SPV, hentikan timer kerja aktif task tersebut. Designer dapat mulai task lain sesuai antrean. Waktu tunggu keputusan SPV tercatat terpisah dari waktu kerja Designer. Untuk review sebelum penyerahan pertama, SLA awal tetap berjalan sampai versi yang lolos SPV diserahkan kepada Pengorder.

Saat SPV, atau Manajer yang mengambil alih review, mengirim revisi internal untuk task A, ODCS otomatis menjeda task lain yang sedang dikerjakan oleh Designer yang sama dan menghentikan timer aktifnya. Designer wajib mengerjakan revisi A terlebih dahulu. Jika revisi SPV untuk task C masuk saat revisi A sedang dikerjakan, C menunggu. Selesaikan revisi A dan kirim kembali ke SPV sebelum mulai revisi C. Timer revisi dimulai ketika Designer mulai mengerjakannya. Setelah revisi SPV yang siap dikerjakan selesai dikirim kembali ke SPV, Designer dapat melanjutkan task yang dijeda dengan waktu kerja sebelumnya tetap tercatat. Jeda otomatis merujuk pada revisi SPV yang memicunya. Jeda menghentikan timer kerja B dan deadline SLA B tetap berlaku. Waktu koreksi A tercatat pada task A dan masuk SLA awal A jika dilakukan sebelum penyerahan pertama. Lihat [[Audit Waktu Task Design]].

## Aturan lintas tahap

- **Prioritas dan tanggal.** Kategori merujuk ke Matriks Kuadran Design. Setiap kategori memiliki SLA sendiri. SLA mulai dihitung saat Designer pertama kali memulai pengerjaan. Untuk reassign task aktif karena cuti atau sakit, SLA dihitung dari awal saat Designer pengganti mulai. Lihat [[#Designer cuti atau sakit]]. Sistem menetapkan deadline resmi berdasarkan SLA kategori yang berlaku dan waktu mulai tersebut. Pengorder Kerja memilih deadline otomatis berdasarkan kuadran atau memasukkan tanggal sendiri. Simpan pilihan tersebut secara terpisah dari SLA produksi. Tanggal pilihan sendiri tidak mengubah prioritas antrean tanpa keputusan yang sah. Pemetaan dan nilai SLA per kategori masih perlu dirinci. Perhitungan memakai [[Matriks Kuadran Design#Kuota harian Designer]].
- **Timer.** Designer yang ditugaskan menyalakan timer saat mulai. Ia dapat meminta jeda, dan timer berjalan selama menunggu persetujuan. Manajer dan SPV Design dapat menyetujui jeda atau menjeda langsung. Setelah dijeda, Designer yang ditugaskan melanjutkan pekerjaan dan membuka sesi waktu aktif baru.
- **Kuota revisi.** SPV Design atau Manajer mengatur kuota per kategori. Simpan kuota yang berlaku saat Designer memberi ACC brief. Perubahan kuota kategori berlaku untuk task yang di-ACC setelah perubahan. Revisi Pengorder Kerja dihitung saat pertama kali diajukan dalam satu siklus. Revisi internal SPV dan Manajer tidak mengurangi kuota.
- **Hasil dan izin.** File, tautan web, serta referensi jaringan lokal disimpan per versi hasil. Backend memeriksa peran, penugasan, dan status ketika pengguna membuka data atau melakukan tindakan.
- **Notifikasi dan histori.** Toast mengonfirmasi tindakan pelaku. Notifikasi memberi tahu pengguna terkait. Riwayat task dimulai saat request dikirim, sedangkan audit waktu aktif dimulai saat pekerjaan dikerjakan.

## Data yang perlu terhubung

| Data | Aturan |
| --- | --- |
| Kategori, spesialisasi, dan kuadran | Hubungkan kategori dengan spesialisasi, kuadran, SLA, kebijakan brief, dan kuota revisi. Simpan mode deadline, tanggal yang dipilih jika ada, dasar SLA, dan deadline yang diterapkan pada task agar dapat ditelusuri saat pelaporan. Durasi SLA disimpan saat ACC brief dan dipakai saat menghitung deadline resmi. Lihat [[Matriks Kuadran Design#Perubahan durasi SLA kategori]]. |
| Task, brief, dan assignment | Satu identitas task untuk versi brief, referensi, Designer aktif, dan perubahan penugasan. |
| Sesi waktu dan jeda | Simpan awal dan akhir aktivitas, pemohon jeda, keputusan atasan, dan waktu keputusan. |
| Output, review, dan revisi | Nomor versi unik per task. Review dan revisi merujuk versi yang diperiksa. Sumber revisi membedakan permintaan Pengorder Kerja dan revisi internal. |
| Status, diskusi, dan rating | Pisahkan status selesai dari kewajiban rating. Simpan satu percakapan per task dan histori perubahan sejak submit. |

## Urutan antrean Designer

Kuadran kategori menentukan prioritas dasar. Untuk task pada kuadran yang sama dalam antrean Designer yang sama, dahulukan task yang lebih dulu masuk antrean setelah brief diterima. Jika waktu masuk antrean sama, dahulukan task dengan deadline berlaku yang paling dekat. Tanggal yang diminta Pengorder Kerja tidak dengan sendirinya mengubah urutan. Untuk antrean yang juga berisi revisi, revisi minor yang siap didahulukan dalam kuadran yang sama setelah task aktif selesai. Lihat [[Revisi Task Design#Penjadwalan revisi minor Pengorder Kerja]].

## Designer cuti atau sakit

Jika Designer berhalangan karena cuti atau sakit, keluarkan jam yang tidak tersedia dari kapasitas Designer tersebut. Untuk task yang sudah mengantre, target yang terdampak bisa disesuaikan mengikuti kapasitas dan antreannya. Manajer Creative Production atau SPV Design juga dapat mentransfer task ke Designer lain yang tersedia dan memiliki spesialisasi kategori yang sesuai.

Saat reassign, pertahankan nomor task, brief yang sudah di-ACC, dan riwayat task. Lepaskan alokasi Designer lama dan perhitungkan tugas pada kapasitas serta antrean Designer baru. Cek kembali target deadline dan catat Designer lama dan baru serta penyesuaian yang terjadi. Task yang belum mulai tetap memakai SLA kategori saat Designer pengganti mulai bekerja. Jika task sudah dikerjakan sebelum dipindah karena cuti atau sakit, hitung ulang SLA dari awal dengan durasi penuh kategori saat Designer pengganti memilih **Mulai Pengerjaan**. Simpan sesi kerja dan deadline SLA sebelumnya di riwayat task yang sama.

## Urgent Request

Pengorder Kerja dapat memilih **Urgent Request** untuk meminta percepatan task miliknya yang masih dalam antrean. Pilihan ini memicu peninjauan oleh SPV Design atau Manajer Creative sesuai wewenang. Selama permintaan menunggu, urutan yang sudah berlaku tetap berjalan. Percepatan hanya dipertimbangkan dalam kuadran yang sama, dan task ini tetap berada di belakang task yang berhak didahulukan di kuadran lebih tinggi. Jika SPV adalah Designer yang ditugaskan, Urgent Request tetap masuk kepadanya dan Manajer juga berwenang memutuskan permintaan yang sama. Simpan satu keputusan dan identitas pengambil keputusan. Leader menentukan tindak lanjut setelah melihat task yang akan bergeser dan dampaknya terhadap target yang sudah disepakati. Urgent Request membutuhkan keputusan Leader sebelum ada perubahan antrean. Urgent Request biasa hanya mengubah urutan task yang masih antre. Task aktif tetap berjalan. Jika urgensinya benar-benar membutuhkan interupsi, hanya Leader yang berwenang dapat menjeda task aktif melalui tindakan terpisah. Simpan alasan dan tautkan jeda ke Urgent Request yang memicunya.

**Pilihan tindakan Leader**

- **Setujui percepatan.** Leader menentukan sendiri posisi pengerjaan dalam kuadran yang sama setelah melihat dampaknya.
- **Kerjakan setelah task berikutnya.** Pertahankan task terdepan, lalu kerjakan task urgent sesudahnya dalam batas prioritas kuadran. Contoh pada satu kuadran: A sedang dikerjakan dan antreannya B, C, D. Jika opsi ini dipilih untuk D, urutan pengerjaannya menjadi A, B, D, C.
- **Tolak.** Pertahankan urutan dan sampaikan alasannya.

Leader menilai urgensi tiap task dan memilih urutan secara manual. Status urgent tidak memberi posisi otomatis. Catat keputusan dan posisi yang dipilih. Deadline task yang terdampak tetap berlaku. Jika perubahan urutan atau jeda menyebabkan task terlambat, tampilkan keterlambatan terhadap deadline awal dan alasan Urgent Request yang tercatat pada laporan bulanan operasional Design dan [[Report Bulanan Creative]]. Catat task terdampak dan dampaknya ketika Leader mengambil keputusan.

## Pembatalan task Design

Sebelum Designer memberi ACC brief, Pengorder Kerja dapat langsung membatalkan request miliknya tanpa persetujuan Leader. Tandai request sebagai **Dibatalkan** dan keluarkan brief dari estimasi tanggal otomatis serta manual.

Setelah Designer memberi ACC brief dan task masuk antrean, Pengorder Kerja dapat mengajukan pembatalan pada task miliknya untuk persetujuan Manajer Creative Production atau SPV Design. Selama menunggu keputusan, task tetap pada tahap yang sedang berjalan. Manajer atau SPV Design yang berwenang dapat membatalkan langsung.

Saat pembatalan disetujui atau dilakukan langsung oleh Leader, ubah status menjadi **Dibatalkan**, tutup timer aktif jika ada, dan lepaskan alokasi jam yang belum dipakai. Simpan histori, jam yang sudah dikerjakan, dan keputusan Leader. Jika ditolak, alur task dilanjutkan.

## Transparansi permintaan mendadak

Laporan operasional bulanan menunjukkan pola Urgent Request per Pengorder Kerja dan divisi. Gunakan waktu pengajuan, tanggal yang diminta, keputusan Leader, serta dampak yang tercatat pada task lain. Riwayat faktual membantu membedakan kebiasaan mengajukan mendadak dari keterlambatan pada pekerjaan Designer. Rekap per orang dan divisi tersedia bagi Manajer Creative Production dan SPV Creative Designer sesuai cakupan. Admin dapat menelusuri data sumber melalui wewenang sistemnya. Pengorder Kerja dan Designer tetap memakai akses task atau rapor masing-masing.

## Skenario uji utama

- Pengiriman ulang setelah koneksi putus tetap menghasilkan satu task.
- Brief yang masih dibahas atau dikembalikan memakai nomor task yang sama dan belum menggunakan kuota. Brief yang sudah dikirim dan masih dalam pemeriksaan ikut diperhitungkan untuk memperkirakan deadline otomatis dan ketersediaan tanggal manual dengan durasi SLA kategorinya. SLA resmi tetap dimulai ketika Designer mulai bekerja pada kedua mode. Setelah Designer memberi ACC, task masuk antrean dan mulai mengurangi kuota sesuai kalender kerja Designer. Sistem tidak menghitung request dua kali ketika brief beralih dari pemeriksaan ke antrean. Pengulangan aksi tidak menggandakan alokasi.
- Sebelum Designer mulai bekerja, SLA belum berjalan. Saat pengerjaan pertama dimulai, sistem menghitung deadline resmi dari SLA kategori. Tanggal permintaan tetap menjadi atribut terpisah.
- Untuk dua task baru di kuadran yang sama, task yang masuk antrean lebih dahulu tetap didahulukan meski deadline task berikutnya lebih dekat. Jika waktu masuk sama, deadline yang berlaku paling dekat didahulukan.
- SPV aktif dengan spesialisasi yang sesuai dapat dipilih, menjalankan tindakan Designer, dan memberi ACC internal atas versi hasil task sendiri. Pengorder Kerja tetap memberi keputusan akhir.
- Urgent Request pada task yang dikerjakan SPV dapat diproses oleh SPV atau Manajer. Dua keputusan bersamaan tidak membuat urutan diterapkan dua kali.
- Urgent Request yang masih menunggu muncul untuk pimpinan dan belum mengubah antrean. Task dari kuadran yang lebih tinggi tetap didahulukan.
- Saat Leader memilih Kerjakan setelah task berikutnya untuk D pada contoh di atas, urutan menjadi A, B, D, C. Tidak ada perubahan posisi sebelum keputusan tersimpan. Sesudah keputusan, task A yang sedang dikerjakan dan timernya tetap berjalan.
- Jika benar-benar mendesak, Leader dapat menginterupsi task aktif. Timer task tersebut dijeda dan riwayat mencatat alasannya serta Urgent Request terkait. Designer tidak dapat memicu interupsi darurat sendiri.
- Setelah Urgent Request menggeser atau menjeda task lain, deadline task terdampak tetap sama. Jika task terlambat, laporan operasional Design dan rapor Creative menampilkan penyebab yang tercatat. Keduanya memakai deadline awal dan kejadian yang sama. Keterlambatan di luar kendali Designer tetap terlihat dan tidak mengubah nilainya. User biasa dan Designer tidak dapat membuka rekap seluruh pengaju atau divisi.
- ACC brief membuka satu grup saat task masuk antrean. Ulangi ACC untuk memastikan grup tidak ganda. Mulai Pengerjaan membuka timer dan tetap memakai grup task yang sama. Ulangi aksi mulai untuk memastikan timer tidak ganda.
- Jika Leader memindahkan task aktif karena cuti atau sakit, akhir sesi kerja Designer asal tercatat. SLA kategori penuh dihitung sejak Designer pengganti benar-benar mulai. Riwayat awal tetap ada pada task yang sama.
- Atasan menjeda dan Designer melanjutkan. Durasi jeda tidak tercampur dengan kerja aktif.
- Pengorder Kerja hanya dapat membuka hasil setelah review SPV menyetujuinya. Setelah penyerahan hasil, review Pengorder berjalan pada task tersebut sementara Designer dapat memulai task berikutnya. Waktu tunggu tidak memakai timer atau kuota Designer. Berakhirnya batas review bukan pencatatan ACC.
- Revisi internal sebelum penyerahan pertama masuk SLA kategori tanpa mengurangi kuota revisi Pengorder. Revisi Pengorder setelah penyerahan pertama tidak membuka ulang SLA. Revisi minor yang melewati kuota diterima Designer untuk ditinjau dan, bila dilanjutkan, diajukan sebagai task baru untuk persetujuan Leader.
- ACC Pengorder Kerja pada alur reguler dilanjutkan dengan keputusan cetak dan verifikasi serah terima sebelum task ditandai Selesai.
- Persetujuan usulan task baru karena revisi membuat satu task baru tertaut dan otomatis menyelesaikan task asal. Jika usulan ditolak atau task baru gagal dibuat, task asal tidak otomatis ditutup. Leader menindaklanjuti penolakan sesuai hasil dan status serah terima pada [[Revisi Task Design#Saat usulan task baru ditolak]].
- Rating yang tertunda menghalangi pengiriman request Design baru. Penutupan otomatis saat task baru karena revisi terbentuk tidak membuat rating tertunda pada task asal. Setelah task pengganti selesai, satu rating diminta dan tampil pada kedua task yang tertaut. Rekap jumlah pekerjaan menghitung dua task.

## Kesiapan ODCS Design

Alur utama sudah ditetapkan sebagai blueprint kerja. Pengajuan, penjadwalan, review, revisi, serah terima, rating, dan pembatalan mengikuti aturan pada catatan Design. Manajer atau SPV dapat memindahkan task sesuai lingkup wewenangnya bila penugasan perlu diganti. Penghitungan ulang SLA penuh berlaku untuk reassign task aktif karena cuti atau sakit sesuai aturan di atas.

- **Konfigurasi di production.** Manajer atau SPV Design dapat melengkapi pemetaan kuadran, durasi SLA, pengecualian kuota revisi, pedoman brief, dan spesialisasi Designer setelah web tersedia di production. Isi SLA dan kuadran sebelum kategori terkait dipakai untuk menerima request. Kategori lainnya bisa disiapkan bertahap. Gunakan [[Kategori Design]] dan [[Pemetaan Kategori ke Kuadran Design]] sebagai sumber katalog. Manajer dan SPV Design mengelola konfigurasi yang tersedia di Dashboard Pimpinan Creative. Catat nilai yang belum diverifikasi. Gunakan contoh SLA hanya sebagai simulasi.
- **Rancangan implementasi.** Tentukan format dan batas unggahan, akses referensi jaringan, tampilan dan sumber data ketersediaan. Sumber bukti untuk Assessment mengikuti [[Bukti Pekerjaan ODCS untuk Assessment]]. Aturan kalender libur, perubahan target oleh Leader, serta dampak Urgent Request tetap mengikuti bagian masing-masing.
- **Validasi sebelum dipakai.** Jalankan skenario uji di atas pada kategori pilot, termasuk jadwal yang melintasi Sabtu dan hari libur, chat aktif sejak ACC, revisi SPV yang menjeda task, serta pengajuan task baru yang menutup task asal. Cocokkan konfigurasi kategori yang akan dipakai dengan praktik tim sebelum mengaktifkan kategori tersebut.

## Batas SLA dan penjadwalan revisi

SLA kategori mencakup produksi awal, review SPV, serta pengerjaan revisi internal sampai versi pertama yang lolos SPV diserahkan kepada Pengorder Kerja. Revisi minor oleh client atau Pengorder berjalan setelah penyerahan pertama pada task yang sama, di luar SLA awal. Revisi mayor dan revisi minor yang melewati kuota memakai pengajuan task baru melalui persetujuan Leader. Lihat [[Revisi Task Design#Pengajuan task baru karena revisi]]. Kuota harian sesuai kalender kerja Designer mencakup produksi dan revisi. Revisi minor mengikuti urutan dan kapasitas yang ditetapkan pada catatan penjadwalan. Lihat [[Audit Waktu Task Design#Batas SLA produksi awal]] dan [[Revisi Task Design#Penjadwalan revisi minor Pengorder Kerja]].
