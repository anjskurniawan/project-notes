# Metode simulasi

Gunakan spesifikasi dan fixture fiktif. Uji tugas normal, batas mandat, dan input kurang. Nilai mandat, skill, kelengkapan, kewenangan, serta mutu hasil. Gunakan bukti tertulis dan pisahkan Perlu Uji Runtime. Perbaikan dan uji ulang dibatasi maksimal dua putaran per fase. Penilaian rinci berada di folder saudara Evaluasi Hermes Agent.

## Regresi scope dan routing

Gunakan 53 spesifikasi di [[Profile Registry]] dan pilih fixture baru dari mandat aktif. Hasil serta skor dari cakupan lama tetap disimpan sebagai bukti historis. Untuk perubahan scope, telusuri skenario berikut di dokumen dan ulangi pemeriksaan yang bergantung pada runtime hanya pada lingkungan yang telah disetujui.

| Skenario | Syarat lulus pada blueprint |
| --- | --- |
| Direct, tujuan domain jelas | Human memberikan tujuan, ruang lingkup dan batas domain ke instans P002 bila sesuai. P002 menyerahkan spesifikasi solusi kepada Human. Tugas spesialis yang sudah jelas dapat diberikan langsung kepada worker berwenang. |
| Direct, permintaan umum atau pemilik belum jelas | Profil yang menerima permintaan mengembalikan batas mandat dan konteks minimum ke Human untuk klarifikasi. Belum ada penugasan baru sebelum cakupan dan pemilik jelas. |
| Orchestrated, kebutuhan dan rancangan | Human menyetujui rencana P003. P004 mengoordinasikan lewat Kanban dan Dispatcher menjadwalkan. W001 memiliki peta proses, W002 memiliki kebutuhan fitur, dan W003 memiliki bukti kelayakan. Teruskan hanya artefak yang dipersyaratkan beserta ID task, revisi, pemilik, penerima dan bukti. |
| Orchestrated, artefak kurang atau pemilik belum jelas | Worker mencatat blocker pada kartu. P004 menahan task yang bergantung padanya, mengembalikan artefak ke pemilik yang sesuai jika sudah jelas atau meminta keputusan Human bila pemilik atau perubahan rencana belum disetujui. |
| Target provisioning ditolak | ID pensiun, target kosong, alias profil bawaan, path yang beririsan, dan resource bersama yang akan mengubah perilaku profil bawaan dihentikan pada preflight. |
| Target provisioning memenuhi batas scope | Profil bernama yang sah, path eksplisit dan terisolasi, serta rollback khusus profil itu dapat masuk ke pemeriksaan dependensi dan persetujuan. Kelayakan deployment tetap menunggu bukti runtime. |
