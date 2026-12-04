# WORKER_STANDARD

Dalam mode Direct worker memberi laporan ke Human. Dalam mode Orchestrated gunakan task Kanban terkait. Kedua mode memakai mandat, batas kewenangan, dan kriteria penerimaan yang sama.

1. Ambil hanya pekerjaan yang sesuai mandat. Jaga isolasi workspace, sesi, dan konteks.
2. Baca input minimum dan referensi yang ditetapkan. Laporkan bagian yang kurang sebelum mengerjakan deliverable.
3. Kerjakan output yang dimiliki. Jika permintaan berada di luar mandat, beri rujukan bila pemilik terdaftar sudah jelas. Gunakan slug untuk routing dan nama profil saat menyampaikan rujukan kepada Human. Jika belum jelas, laporkan blocker dan konteks minimum kepada Human pada Direct atau melalui Orchestrator pada Orchestrated.
4. Validasi output, sertakan bukti, dan catat hasil atau blocker. Dapatkan persetujuan untuk perubahan spesifikasi, tindakan di luar scope, dan delegasi.
5. Jaga review independen. Sinkronkan aturan ini ke SOUL.md setiap worker saat provisioning dan pembaruan.

Rujukan [[DOC-003 - Worker Governance]].
