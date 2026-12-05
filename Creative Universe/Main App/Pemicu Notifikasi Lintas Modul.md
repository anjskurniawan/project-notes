# Pemicu Notifikasi Lintas Modul

[[Pusat Notifikasi]]

Rancangan awal untuk menyambungkan tindakan yang sudah tersimpan ke notifikasi portal. Penerima diambil dari izin pada objek sumber. Akses ringkasan, dashboard, atau jadwal hanya memberi hak yang ditetapkan di modul tersebut. Notifikasi tidak menambah hak akses.

| Modul sumber | Pemicu | Penerima dan tujuan |
| --- | --- | --- |
| Fondasi Portal | Permohonan Creative diajukan atau diputuskan | Leader yang berwenang meninjau permohonan. Pemohon melihat hasil atau tujuan masuk yang sesuai keputusan. |
| Help and Support | Tiket diambil, diminta informasi, dilanjutkan, atau diselesaikan | Pelapor membuka tiketnya sesuai aturan [[Help and Support]]. |
| ODCS Design | Brief dikirim atau dikirim ulang | Designer yang ditugaskan membuka pemeriksaan brief. |
| ODCS Design | Brief dikembalikan atau di-ACC | Pengorder membuka brief atau antrean tugasnya. |
| ODCS Design | Urgent Request diajukan atau diputuskan | Leader yang berwenang menerima permintaan. Pengorder menerima hasil keputusan. Designer terdampak diarahkan ke tugas masing-masing jika penugasan atau jadwal berubah. |
| ODCS Design | Versi siap review, revisi dikirim, hasil siap ditinjau, atau pekerjaan selesai dan perlu rating | Reviewer tahap, Designer yang harus menindaklanjuti, atau Pengorder yang berhak sesuai tahap. Tujuan adalah versi, review, atau rating pada tugas tersebut. |
| ODCS Video dan Foto | Brief atau moodboard siap ACC, PIC ditetapkan, sesi berubah, versi siap review, atau hasil siap diserahterimakan | Pihak yang harus menjalankan tahap berikutnya atau PIC yang terdampak. Tujuan adalah tugas atau agenda terkait. Peran mengikuti [[Peran dan Penugasan Video]] dan [[Workflow Produksi Video dan Foto]]. |
| Creative Space | Assessment diterbitkan atau diterbitkan ulang | Anggota yang memiliki hasil terkait membuka versi terbit yang berhak dibaca. |
| Retail Store | Desainer ditugaskan, CC ditambahkan, status KV atau deadline berubah | Beri tahu pengguna yang baru ditugaskan atau masuk CC, serta pengguna penugasan dan CC yang masih berhak saat status atau deadline berubah. Tujuan adalah tugas KV terkait. |
| Store Branding | Perubahan jadwal pembukaan | Rancangan awal menampilkan perubahan di timeline. Notifikasi aktif menunggu keputusan penerima. |
| Form | Form ditayangkan atau respons dikirim | Tautan dibagikan oleh pemilik. Pengisi mendapat konfirmasi pada halaman. Notifikasi respons baru untuk pengelola masih opsional untuk pengembangan lanjutan. |

Simpan satu peristiwa untuk kombinasi sumber, jenis, dan referensi kejadian yang stabil. Simpan satu status baca per penerima. Kirim sinyal setelah perubahan tersimpan dan gunakan ID yang sama saat pemulihan. Sebelum membuka tujuan, periksa kembali akses terkini, khususnya setelah reassign atau pencabutan CC. Isi sensitif tetap dibaca dari modul sumber. Rincian toast ODCS mengikuti [[Notifikasi dan Toast Task Design]].
