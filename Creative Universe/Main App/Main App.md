# Main App

[[Creative Universe]]

Main App adalah portal bersama Creative Universe. **Home** mengarahkan pengguna ke pekerjaan dan modul yang diizinkan. Fitur bersama menangani percakapan, pemberitahuan, akun, dan bantuan. Kedua dashboard menyediakan konteks pengelolaan sesuai wewenang. Status dan data pekerjaan tetap berasal dari modul yang menjalankan prosesnya.

## Navigasi dan layanan bersama

- [[Home dan Navigasi Portal]] — halaman awal per peran, akses modul, dan fallback.
- [[Percakapan Langsung dan Grup Task]] — chat langsung, grup task ODCS, percakapan tiket, media, dan arsip.
- [[Pusat Notifikasi]] — peristiwa, penerima, status baca, dan tujuan.
- [[Pengaturan Akun]] — profil, sesi perangkat, keamanan, dan preferensi.
- [[Help and Support]] — panduan penggunaan, tiket, penugasan, serta tindak lanjut.

## Dashboard

- [[Dashboard Pimpinan Creative]] — Management Dashboard (/management/): antrean keputusan, Creative Approvals, tiket, rekam jejak tim, dan pengelolaan Creative Space sesuai izin.
- [[Dashboard Admin dan Operasional]] — Admin Dashboard (/admin/): status layanan, Creative Approvals, audit, pengelolaan akses, dan maintenance.

Creative Approvals merupakan section bersama kedua dashboard, dengan izin per aksi sesuai role. Tidak ada route persetujuan independen.

## Acuan blueprint

Pakai bagian rancangan dan aturan pada tiap catatan sebagai acuan Main App. Catatan implementasi dan hasil review lama tetap tersedia untuk menelusuri perilaku yang pernah dibuat.

| Lintas fitur | Aturan |
| --- | --- |
| Navigasi | Home mengikuti peran utama. Navbar memakai katalog yang sama dan hanya membuka tujuan yang diizinkan. |
| Hak akses | Backend memeriksa akun, peran atau izin tambahan, tindakan, cakupan objek, dan status terbaru. Home, badge, ringkasan, dan dashboard memakai cakupan yang sama. |
| Data dan pemberitahuan | Modul sumber menyimpan status dan histori. Pesan, notifikasi, dan tindakan penting menangani percobaan ulang tanpa membuat data ganda. |
| Peran Admin | Admin memiliki wewenang sistem. Manajer dan SPV menangani pengelolaan rutin Creative sesuai hierarki. Akses Dashboard Admin tetap khusus Admin. |
| Verifikasi | Gunakan [[Skenario Uji Akun dan Akses]] untuk memeriksa alur, hak akses, dan kegagalan lintas fitur. Kontrak teknis Doran, hosting, dan verifikasi penyiaran tetap dirinci di [[Spesifikasi Teknis dan Deployment]]. |

## Review dan keputusan

Arsip review 52 jawaban tersimpan di folder Draft dengan judul Daftar Pertanyaan Main App. Keputusan dan usulan yang relevan dirujuk dari setiap catatan fitur.

## Hubungan antarfitur

| Peristiwa | Jalur yang diikuti |
| --- | --- |
| Login dan onboarding selesai | Fondasi Portal menetapkan akses. Home menampilkan modul serta tindakan sesuai izin. |
| Objek menunggu tindakan | Modul sumber menyimpan status dan menentukan pihak yang perlu bertindak. Notifikasi dan Home menautkan ke sumber. |
| Pengguna melaporkan kendala | Help and Support menyimpan satu tiket. Dashboard menangani tiket sesuai cakupan. Tiket biasa menyediakan percakapan di Messages. Tiket login ditindaklanjuti lewat kontak pelapor. |
| Pengguna mengubah profil atau perangkat | Pengaturan Akun memanggil aturan akun dan sesi dari Fondasi Portal. |
| Pimpinan meninjau operasi tim | Dashboard membaca rekam kerja dari Sub App dan Assessment dari Creative Space sesuai cakupan. |
