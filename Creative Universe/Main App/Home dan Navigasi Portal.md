# Home dan Navigasi Portal

[[Main App]]

Home adalah halaman awal setelah akses diberikan. Kondisi login, onboarding, dan izin mengikuti Fondasi Portal. Home dibedakan antara User luar Creative dan anggota Creative. User dengan izin Assessment HRD tetap memakai Home User. Susunan awal Home mengikuti peran dengan isi ringkas. Detail pengelolaan akun, kerja tim, atau operasional mengikuti halaman sumber dan dashboard masing-masing.

| Peran | Informasi yang diusulkan di Home | Aksi utama yang dapat ditawarkan sesuai izin |
| --- | --- | --- |
| User luar Creative | Sapaan singkat, pintasan sesuai izin, dan panel Perlu Ditindaklanjuti saat memiliki tindakan yang menunggu. | Buka fitur yang diizinkan atau langsung ke item yang memerlukan tindakan. |
| Creative Designer | Pekerjaan aktif dan tindakan berikutnya sesuai izin. | Buka tugas yang perlu ditangani atau lanjutkan pekerjaan aktif. |
| Creative Video, Content Creator, Video Analyst | Pekerjaan aktif dan tindakan berikutnya sesuai peran dan penugasan. | Buka pekerjaan yang ditugaskan atau lanjutkan tindakan yang menunggu. |
| SPV Design | Sapaan dan pintasan sesuai izin. Tampilkan indikator pengajuan Creative yang menunggu jika ada. | Buka Management Dashboard (/management/) atau section Creative Approvals di dalamnya. |
| Manajer | Sapaan dan pintasan sesuai izin. Tampilkan indikator pengajuan Creative yang menunggu jika ada. | Buka Management Dashboard (/management/) atau section Creative Approvals di dalamnya. |
| Admin | Sapaan dan pintasan sesuai izin. | Buka Dashboard Admin untuk melihat status layanan dan gangguan. |
| User dengan izin Assessment HRD | Home User. | Dapat membuka bagian HRD pada Assessment sesuai izin tambahan. |

## Rancangan awal Home User non-Creative

Home User dimulai dengan sapaan singkat dan pintasan ke fitur yang bisa dipakai akun. Urutkan pintasan berdasarkan kegunaannya untuk User. Messages, Notifikasi, serta akses Bantuan tetap mengikuti navigasi portal.

Tampilkan bagian **Perlu Ditindaklanjuti** ketika ada tindakan yang menunggu pengguna. Contohnya, petugas meminta balasan pada tiket bantuan milik pengguna. Setiap item menyebut tindakan berikutnya dan membuka tujuan langsung sesuai izin. Sembunyikan bagian ini ketika tidak ada tindakan dan sumber data berhasil dimuat. Kondisi gagal dimuat tetap mengikuti aturan status halaman.

## Rancangan awal Home Creative Agent

Pertahankan sapaan dan pintasan sesuai izin. Prioritaskan bagian **Pekerjaan Aktif** untuk membantu anggota melanjutkan pekerjaan yang sedang berjalan. Tampilkan judul, status, dan tindakan berikutnya bila ada. Tambahkan bagian **Perlu Ditindaklanjuti** untuk item yang memang menunggu aksi pengguna. Hindari menampilkan pekerjaan yang sama di kedua bagian jika tindakannya sama.

Ringkasan performa dan nilai dibaca pada halaman detail yang menampilkan periode dan konteksnya. Home berfokus pada pekerjaan aktif dan tindakan berikutnya. Isi daftar mengikuti peran dan penugasan Creative Agent. Manajer dan SPV memiliki kebutuhan ringkasan tersendiri.

## Rancangan awal Home pimpinan Creative

Manajer dan SPV memakai susunan Home yang sama. Prioritaskan sapaan, pintasan ke Management Dashboard (/management/), dan indikator singkat jika ada pengajuan Creative yang menunggu. Indikator atau deep link persetujuan membuka section Creative Approvals di dashboard sesuai izin, bukan route independen. Isi navigasi tetap mengikuti izin. Detail antrean, pekerjaan tim, dan ringkasan performa dibaca melalui Dashboard Pimpinan sesuai cakupan masing-masing.

## Rancangan awal Home Admin

Home Admin berisi sapaan dan pintasan ke Dashboard Admin serta fitur lain yang diizinkan. Status layanan dan gangguan ditampilkan pada Dashboard Admin.

## Navigasi portal

Navbar dipakai bersama pada halaman portal yang sudah login. Tampilkan Home, menu **Aplikasi**, Messages, Notifikasi, dan menu Akun sesuai izin. Tautan dashboard tersedia untuk peran yang berhak. Menu Akun mengelompokkan My Profile (/account/), Settings (/account/settings/), bantuan, dan keluar. Perubahan divisi yang diizinkan berada di Settings, tanpa route atau menu halaman Departemen tersendiri. Menu Aplikasi dapat dibuka dari halaman mana pun yang memakai navbar, termasuk lewat keyboard atau ketukan.

Daftar aplikasi Home dan menu Aplikasi memakai katalog yang sama. Aplikasi yang bisa dibuka memiliki tautan. Aplikasi yang biasanya diizinkan tetapi sementara dinonaktifkan dapat tampil dengan keterangan dan tanpa tautan aktif. Aplikasi yang belum dirilis atau di luar izin pengguna disembunyikan. Jika pengguna belum punya aplikasi, tetap sediakan fitur portal yang dapat dipakai. Favorit dan riwayat aplikasi ditunda.

Tautan internal yang dibuka sebelum login dikembalikan ke tujuan setelah login jika pengguna sudah menyelesaikan onboarding dan masih berhak. Gunakan identitas objek yang divalidasi backend. Jika tujuan hilang atau akses berubah, buka Home dengan penjelasan singkat. Login tidak mengulang aksi yang mengubah data. Persetujuan ketika halaman tunggu terbuka serta perubahan peran aktif langsung membuka Home sesuai peran terbaru.

## Navigasi dan kondisi halaman

1. Backend menentukan modul dan aksi yang diizinkan. Home menampilkan informasi sesuai peran aktif dan cakupan data. Home mengikuti role utama. Izin tambahan Assessment HRD tidak mengubah Home User. Susunan awal masing-masing peran tercatat di atas.
2. Pisahkan pintu masuk aplikasi dari daftar tindakan pribadi. Setiap ringkasan mengarah ke objek atau daftar yang memilikinya. Tentukan tempat kembali saat pengguna berpindah antarmodul.
3. Bedakan **belum ada pekerjaan**, **fitur belum tersedia**, **data gagal dimuat**, dan **akses tidak tersedia**. Satu ringkasan yang gagal tidak perlu menghalangi Home jika bagian lain masih dapat dibuka.
4. Deep link dari notifikasi membuka tujuan hanya setelah pemeriksaan sesi dan izin. Jika tujuan tidak tersedia, tampilkan bantuan navigasi dan pertahankan akses ke portal.

## Data dan kriteria penerimaan

Home membaca role, izin, katalog modul, dan ringkasan dari sumbernya. Usulan awal memakai kode modul dan tautan tujuan stabil. Jangan menggandakan status task atau angka dashboard sebagai data Home. Uji pengguna tanpa modul, perubahan role saat Home terbuka, notifikasi ke objek arsip, sumber statistik gagal, dan tampilan di layar kecil.

## Riwayat usulan review Main App

Dasar keputusan berlaku sesuai jawaban pengguna. Catatan usulan di bawah merekam tahap review sebelumnya. Rancangan di atas menjadi acuan perilaku Home dan navigasi.

- **HOM-01** — Dasar keputusan: Home dibedakan antara User luar Creative dan anggota Creative. User dengan izin Assessment HRD tetap memakai Home User. Isi panel, urutan aksi, dan variasi Creative Video, Content Creator, serta Video Analyst dibahas pada desain halaman.
- **HOM-02** — Dasar keputusan: Home mengikuti role utama. Izin Assessment HRD ditambahkan kepada User dan tidak membuat Home atau role baru. Kebutuhan multi-role lain belum ada.
- **HOM-03** — **Usulan.** Home menjadi titik kembali yang tetap. Daftar Sub App menampilkan modul yang boleh dibuka. Pintasan berada di konteks kerja pengguna. Favorit dan riwayat modul diputuskan pada desain halaman.
- **HOM-04** — Dasar keputusan: dokumen menyiapkan semua modul tanpa menetapkan urutan rilis. Usulan: tampilkan status sementara jika modul yang biasanya dapat diakses sedang dimatikan. Modul di luar izin disembunyikan. Jika tidak ada Sub App, Home tetap dapat menawarkan fitur bersama sesuai izin.
- **HOM-05** — **Usulan.** contoh tautan adalah notifikasi yang membuka detail task ketika sesi habis. Setelah login, kembali ke tujuan jika onboarding selesai, data masih ada, dan izin berlaku. Jika arsip masih boleh dibaca, buka arsip. Jika tujuan tidak tersedia, arahkan ke daftar modul atau Home dengan keterangan.
- **HOM-06** — **Usulan.** indikator notifikasi dan tindakan yang menunggu diperbarui setelah ada peristiwa. Ringkasan statistik bisa dimuat ulang dari sumber. Jumlah item per panel dibahas saat desain halaman.


## Implementasi lokal Home terminal

- Setelah login, terminal membaca `GET /api/home`. Akun Doran dengan onboarding belum selesai langsung masuk ke alur pengisian atau status onboarding. Setelah kembali, pengguna dapat membuka ulang status atau keluar. Messages, Notifikasi, dan Pengaturan Akun tersedia setelah onboarding selesai.
- Home menampilkan sapaan, menu sesuai izin, dan jumlah notifikasi belum dibaca dari data penerima. Admin, Manajer, dan SPV Design mendapat tautan dan jumlah permohonan Creative yang menunggu. Akses daftar dan detail akun tetap khusus Admin lokal. Saat kembali ke Home, terminal meminta ulang data sehingga perubahan role atau onboarding berlaku dalam sesi yang sama.
- Home User tetap berlaku bagi akun User yang memiliki izin tambahan Assessment HRD. Daftar Sub App dan ringkasan kerja menunggu modul sumber. Jumlah nol berarti belum ada item. Jika query ringkasan gagal, terminal menampilkan Gagal dimuat.
- Menu `creative:terminal` memakai daftar pilihan tunggal: panah atas/bawah untuk memindahkan tanda `[x]`, Enter untuk memilih. Konfirmasi memakai daftar Ya/Tidak. Jika terminal tidak mendukung mode ini, gunakan nomor yang ditampilkan. Isian seperti login, ID, pencarian, dan alasan tetap berupa teks.
- Uji lokal memakai SQLite. Suite Laravel lulus 44 tes dan 410 assertion. Uji terminal Windows (ConPTY) dengan basis data terisolasi memverifikasi login Admin lokal, pemilihan Dashboard Admin dari Home, Status operasional, dan pembatalan dengan Ctrl+C. Jalur cadangan angka juga diperiksa pada prompt metode login. Home untuk akun Doran belum dicoba secara interaktif pada pemeriksaan ini.


Home Admin lokal sudah memiliki pintasan **Dashboard Admin** melalui aksi `admin_dashboard`. Manajer dan SPV membuka persetujuan Creative melalui pintasan mereka sendiri.


Home juga menampilkan **Dashboard Pimpinan Creative** untuk Manajer dan SPV Design yang telah menyelesaikan onboarding. Pintasan persetujuan Creative tetap tersedia.

## Akses Help and Support lokal

Home menambahkan aksi `help_and_support` setelah onboarding selesai. Terminal membuka panduan singkat, pembuatan laporan, dan Tiket saya. Petugas mengakses antrean dari dashboard sesuai role.

## Perubahan peran saat portal terbuka

Saat peran utama pengguna berubah dan sesi masih berlaku, halaman yang terbuka langsung beralih ke Home sesuai peran baru. Menu dan ringkasan memuat akses baru. Berlaku tanpa klik atau refresh manual.

## Katalog dan kelanjutan tujuan Home API

Home API sekarang mengembalikan katalog Main App sesuai aksi yang diizinkan, serta entri Sub App yang diketahui cakupannya dengan status not_released dan daftar aksi kosong. Contohnya, SPV melihat ODCS Design tanpa Produksi Video dan Foto. User dengan izin Assessment HRD tetap memakai Home User. Retail Store dan akses respons Form menunggu matriks aksi yang ditetapkan. Katalog tidak memberikan izin ke data objek.

Untuk melanjutkan setelah login, klien menyimpan pasangan target_type dan target_id lalu mengirimkannya kembali ke GET /api/home. Backend mengembalikan onboarding_required, unavailable, atau available dengan path API relatif dan metode yang ditetapkan server. Cakupan objek diperiksa ulang, termasuk objek yang dirujuk notifikasi. Pemeriksaan resume tidak menandai dibaca dan tidak mengulang aksi yang sebelumnya terputus. Saat pilihan tidak tersedia, klien memakai Home.

## Katalog navigasi dari database

`GET /api/home` membaca `modules` dan izin `view`/`navigation` per role. Status item membedakan `available`, `disabled`, `not_released`, dan `unavailable`. Hanya item `available` memiliki aksi buka. `modules_status: unavailable` berarti katalog gagal dibaca; Home tetap mengirim `actions` dan `summary`. Akun dalam onboarding mendapat katalog kosong. Izin Assessment HRD pada User hanya menampilkan modul yang belum dirilis. Katalog tidak memberikan akses API; pemeriksaan dilakukan oleh endpoint pemilik. Kontrak `actions` lama tidak berubah.
