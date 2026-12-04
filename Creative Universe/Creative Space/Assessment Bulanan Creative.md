# Assessment Bulanan Creative

[[Creative Space]]

Assessment menghasilkan satu penilaian per anggota dan bulan. Manajer tidak menjadi subjek penilaian. SPV dinilai oleh Manajer. Anggota yang masuk atau resign di tengah bulan tetap dinilai untuk rentang aktifnya.

## Pembagian penilai

| Bagian | Wewenang |
| --- | --- |
| Collaborative dan Performance untuk Creative Designer | SPV mengisi sebagai penilai utama. Manajer dapat mengisi bagian yang belum diisi atau mengoreksi nilai dengan alasan tercatat. |
| Collaborative dan Performance untuk role Creative lain, termasuk SPV | Manajer. |
| Presensi dan bagian HRD | User dengan izin Assessment HRD yang diberikan Admin, serta Admin. Keanggotaan di divisi HRD tidak otomatis memberi izin. |
| Penerbitan dan koreksi rapor | Manajer menerbitkan setelah bagian wajib lengkap. Hanya Admin dan Manajer dapat membuka hasil terbit untuk koreksi. Catat alasan dan riwayat, lalu Manajer menerbitkan ulang. |

## Alur

1. Pilih periode dan anggota yang layak dinilai. Gunakan versi rubrik yang berlaku untuk periode tersebut.
2. Penilai mengisi bagian sesuai kewenangannya. Draft boleh berisi nilai kosong. Nol merupakan nilai yang sah.
3. Backend memvalidasi maksimum setiap aspek dan menghitung ulang hasil. Jika dua penilai menyimpan perubahan pada bagian yang sama, tampilkan konflik agar nilai sebelumnya tidak tertimpa.
4. Setelah bagian wajib lengkap, Manajer menerbitkan hasil ke Report Bulanan Creative. Jika ada koreksi, proses penerbitan ulang mempertahankan histori.
5. Penilaian batch tersedia dalam rancangan Dashboard Pimpinan Creative. Ikuti aturan penyimpanan dan penerbitan per anggota di bawah.

## Simpan batch, terbitkan, dan koreksi

1. **Simpan batch.** Pilih periode, anggota, dan aspek yang akan diisi. Pratinjau perubahan per anggota sebelum menyimpan. Periksa ulang izin, kelayakan periode, batas nilai, dan versi data saat menyimpan. Simpan per anggota. Baris yang valid tersimpan, sementara baris yang tidak valid atau bentrok tetap tertunda dengan alasan. Tampilkan hasil per anggota agar penilai dapat memperbaiki baris yang tertunda. Aspek yang tidak dipilih mempertahankan isian yang ada.
2. **Siap terbit.** Assessment menjadi Siap Terbit ketika bagian wajib pada rubrik periode lengkap dan valid. Manajer memilih rapor yang akan diterbitkan. Periksa ulang kelengkapan dan versi tiap anggota saat keputusan disimpan. Rapor yang belum siap tetap pada kondisi sebelumnya dan tidak menahan rapor lain yang siap.
3. **Terbit.** Simpan versi rapor, rubrik, nilai, cakupan periode, dan bukti yang dipakai. Catat Manajer yang menerbitkan dan waktunya. Setelah berhasil, tampilkan versi tersebut di Report dan kirim notifikasi ke anggota bila akses akunnya masih aktif. Pengulangan satu aksi penerbitan memakai hasil yang sama.
4. **Koreksi.** Manajer atau Admin membuka draft koreksi dengan alasan. Penilai memperbarui bagian sesuai wewenangnya, termasuk aturan khusus bagian HRD. Report tetap menampilkan versi terbit terakhir saat draft koreksi masih dikerjakan. Manajer menerbitkan ulang setelah bagian wajib lengkap. Versi baru menjadi rapor aktif dan versi sebelumnya tetap tersedia bagi pengguna berwenang.

Skenario penerimaan mencakup batch dengan satu isian tidak valid, perubahan nilai oleh dua penilai, publikasi pada sebagian anggota, serta koreksi rapor yang tetap dapat dibaca selama versi pengganti belum terbit.

## Rumus versi apps

- **Collaborative** maksimal 30 dan **Performance** maksimal 50, masing-masing terdiri dari lima aspek.
- **HRD** mulai dari 20. Potongan absensi pertama dan kedua masing-masing 3 poin, berikutnya 5 poin. Potongan terlambat pertama dan kedua masing-masing 1 poin, berikutnya 2 poin. Cuti dan izin tercatat tanpa potongan. Skor HRD dapat negatif.
- **Nilai akhir** adalah jumlah ketiga pilar. Grade versi apps adalah Excellent mulai 85, Good mulai 70, dan Needs Review di bawah 70.
- **ODCS** menyediakan bukti pekerjaan sesuai [[Bukti Pekerjaan ODCS untuk Assessment]]. Penilai tetap mengisi aspek menurut kewenangan dan rubrik. Rumus tiga pilar memakai nilai aspek yang tersimpan.

## Dampak keterlambatan pada penilaian Designer

Gunakan riwayat tugas untuk membedakan penyebab keterlambatan. Keterlambatan akibat faktor di luar kendali Designer, termasuk pergeseran atau interupsi karena Urgent Request yang diputuskan Leader, dicatat di rapor dan tidak mengubah nilai Designer. Ukuran keterlambatan operasional tetap memakai deadline awal. Jika penyebabnya gabungan, Leader yang berwenang menilai anggota meninjau waktu masuk antrean, deadline awal, waktu selesai, catatan kerja dan jeda, serta keputusan Urgent Request. Catat alasan dan referensi kejadian. Hanya bagian keterlambatan yang didukung bukti sebagai tanggung jawab Designer yang boleh memengaruhi nilai. Tandai bagian yang belum bisa dipastikan sebagai belum terverifikasi. Jika SPV menjadi Designer pada task yang dinilai, Manajer menilai sesuai pembagian wewenang.

Skenario penerimaan: jika task terlambat karena interupsi urgent dan ada keterlambatan lain dari pengerjaan Designer, kedua penyebab tetap tercatat. Nilai hanya memperhitungkan bagian yang terbukti menjadi tanggung jawab Designer.

## Masa aktif parsial dan kelengkapan rapor

- Satu anggota tetap memiliki satu Assessment per bulan. Ambil irisan bulan dengan riwayat keanggotaan dan role yang dapat dinilai. Anggota yang masuk, pindah divisi, atau resign di tengah bulan tetap masuk daftar periode jika ada rentang aktif yang dapat dinilai. Hari di luar masa aktif atau saat memegang role Manajer tidak masuk cakupan.
- Jika ada beberapa rentang karena perubahan role atau keluar lalu kembali, catat tiap rentang secara terpisah dalam Assessment bulan yang sama. SPV mengisi bukti dan penilaian bagian Designer sesuai cakupannya. Untuk beberapa role yang dapat dinilai dalam satu bulan, Manajer menyatukan penilaian akhir memakai rubrik periode tersebut serta menyimpan alasan dan kontribusi penilai.
- Pakai bagian wajib dari rubrik untuk menentukan kesiapan terbit. Jika masa aktif pendek dan bukti belum cukup untuk mengisi bagian wajib, simpan draft dengan penanda **Data Belum Cukup** dan alasan. Nilai kosong tetap kosong. Nilai nol hanya dicatat jika ditetapkan penilai sesuai rubrik. Kesiapan ditinjau per anggota.
- Rapor periode parsial dapat diterbitkan saat bagian wajib lengkap. Tampilkan tanggal aktif yang dinilai. Jika terdapat jeda keanggotaan, tampilkan rentang yang berlaku. Izin presensi dan penerbitan tetap mengikuti pembagian penilai.

Rancangan tabel ada di [[Tabel Penilaian Creative]]. Hitung presensi dan bukti kerja sesuai rentang yang dinilai. Simpan rentang dan role periode pada versi rapor terbit.

### Skenario periode parsial

- Anggota mulai pada pertengahan bulan. Assessment memakai data sejak tanggal efektif aktif. Jika bagian wajib lengkap, rapor menyebut masa aktif yang dinilai.
- Anggota pindah divisi sebelum akhir bulan. Ia tetap dapat dinilai untuk masa aktif. Hari setelah perpindahan tidak dihitung sebagai absensi dalam Assessment Creative.
- Anggota berpindah dari Designer ke role Creative lain dalam bulan yang sama. Histori role dan bukti tiap rentang tetap tersedia. Manajer menyatukan hasil dalam satu rapor.
- Satu anggota belum punya bukti untuk bagian wajib. Assessment anggota itu tersimpan sebagai draft Data Belum Cukup. Rapor lain yang lengkap dapat diterbitkan.

## Pratinjau dashboard lokal

Dashboard Pimpinan menampilkan pratinjau baca-saja anggota aktif dengan rentang keanggotaan yang beririsan pada bulan pilihan. Cakupan Manajer meliputi SPV dan Creative Agent. Cakupan SPV hanya Designer. Pratinjau ini memakai data role saat ini. Blueprint akses histori menggunakan role pada periode penilaian dan izin akun saat ini. Lihat [[Report Bulanan Creative#Histori keanggotaan dan rapor]]. Rubrik, nilai, presensi dan bagian HRD, koreksi, batch, dan penerbitan belum terhubung.
