# Form

[[Creative Universe]]

Form adalah Sub App untuk membuat formulir yang dapat dibagikan lewat tautan, membuka pengisian, dan mengelola respons. Admin, Manajer, dan SPV dapat membuat formulir. Pembuat formulir dapat menyusun pertanyaan sendiri, mengatur pertanyaan lanjutan berdasarkan jawaban, dan menguji alurnya sebelum menerbitkan. Pembuat Form memilih mode pengisian per formulir, **Wajib login** atau **Tanpa login**. Pada mode Wajib login, setiap akun Creative Universe dapat mengirim satu respons per formulir. Contoh awal adalah survei internal, pendaftaran kegiatan, dan pengumpulan masukan.

## Cara kerja

1. Pembuat formulir membuat draft, mengatur pertanyaan dan aturan, lalu menguji lewat Preview.
2. Pembuat yang berwenang memilih mode pengisian dan menerbitkan versi.
3. Responden membuka tautan formulir, login jika diwajibkan, mengisi pertanyaan yang relevan, dan menerima konfirmasi setelah respons tersimpan.
4. Pengelola meninjau respons, memfilter hasil, dan menutup pengisian sesuai kebutuhan.

## Catatan

- [[Pembuatan dan Penerbitan Form]] — editor, jenis pertanyaan, logika, preview, dan versi.
- [[Pengalaman Pengisian Form]] — cara menjawab, alur bercabang, validasi, dan pengiriman.
- [[Respons dan Akses Form]] — akses, pengelolaan respons, kebutuhan data, dan skenario uji.

## Usulan rilis awal

Rilis awal mendukung tautan dengan pilihan pengisian wajib login atau tanpa login, dengan editor pertanyaan, bagian, logika tampil atau sembunyi, preview, penerbitan, dan daftar respons. Tawarkan tampilan **berbagian** atau **satu pertanyaan per langkah** jika kedua mode dapat memakai aturan yang sama. Pembuat menentukan apakah nama, email, atau data lain ditanyakan dan apakah jawabannya wajib atau opsional. Pengaturan pertanyaan berlaku pada kedua mode pengisian. Pembuat dapat mengaktifkan opsi edit jawaban setelah dikirim untuk tiap Form. Opsi ini berlaku pada kedua mode login.

## Rancangan awal untuk detail operasional

Pemilik menerbitkan dan menutup Form, sementara editor yang ditunjuk mengubah draft. Daftar respons menyediakan filter tanggal dan versi serta ekspor CSV bagi pengelola yang berizin. Unggahan, template, dan pengaturan tema lanjutan ditunda dari lingkup awal. Rincian penerbitan dan pengelolaan respons ada di catatan terkait.

Form menangani kebutuhan pengumpulan data umum. Pengajuan pekerjaan ODCS, proses Retail Store, dan tiket Help and Support tetap mengikuti alur modulnya. Integrasi yang meneruskan jawaban Form ke modul lain bisa dirancang setelah lingkup dan penanggung jawabnya jelas.

## Referensi interaksi

- [Jotform Form Builder](https://www.jotform.com/products/form-builder/)
- [Jotform Card Forms](https://www.jotform.com/help/494-cards-or-classic-which-one-should-i-use/)
- [Jotform Show or Hide Fields](https://www.jotform.com/help/316-how-to-show-or-hide-fields-base-on-users-answer/)
