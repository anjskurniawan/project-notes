# Known Issues

Snapshot 5 Desember 2026 berdasarkan [hasil Windows dan validasi sandbox](https://github.com/anjskurniawan/hermes-sandbox/blob/8e012efb88f83daae3d07e1d0958afb60a00162b/results/LATEST.md). Runtime yang dipasang tetap Hermes native `v0.23.4` (`8fc0374`), tanpa patch sandbox.

| Temuan | Bukti dan dampak | Gerbang sebelum rollout |
| --- | --- | --- |
| False timeout setelah completion | Pada smoke Windows native, dua worker sudah tercatat selesai tetapi kemudian menghasilkan event `timed_out`. Jalur failure dapat memengaruhi counter, retry dan wake, bukan sekadar tampilan. Patch sandbox `09efc23` lulus integrasi deterministik 2/2 dan kartu target live menghasilkan tepat satu wake `completed`. Patch tidak terpasang pada runtime Windows native. | Finalizer terlambat harus no-op setelah completion dan tidak boleh mengubah run atau claim pengganti. Verifikasi tidak ada timeout, retry atau wake kegagalan palsu. |
| Kartu lama `gave_up` dieksekusi ulang | Dalam run live patched, kartu target selesai, tetapi kartu lama dengan failure limit `1` dipromosikan dan dijalankan ulang tanpa instruksi atau unblock. Bukti sesuai dengan pemanggilan `recompute_ready` yang memakai limit default alih-alih limit dispatcher efektif, tetapi sebab itu belum dibuktikan secara terisolasi. | Buktikan bahwa completion tidak dapat membuka kartu lain yang sudah mencapai limit efektif, termasuk pada board yang memiliki riwayat. |

**Keputusan:** provisioning nonaktif tetap PASS; perluasan dispatcher tetap HOLD. Pertahankan batas pilot pada [[Deployment Registry]]. Catatan ini tidak memberi izin untuk memasang patch, mengaktifkan profil, atau menjalankan pengujian tambahan.
