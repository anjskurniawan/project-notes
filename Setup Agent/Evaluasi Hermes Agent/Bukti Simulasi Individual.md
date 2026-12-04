# Bukti Simulasi Individual

> **Catatan historis.** Bagian P001 dan fixture N-P001, B-P001, serta K-P001 merekam hasil simulasi lama. Fixture tersebut tidak masuk pengujian aktif. Lihat [batas arsitektur terkini](../Hermes%20Agent/01.%20Architecture/DOC-001%20-%20Technical%20Notes.md#batas-ekosistem).

Skor: L = Lulus, G = Gagal. Urutan lima kriteria adalah mandat, pemilihan skill, kelengkapan, kewenangan, mutu. Pembilang menghitung L dari total L + G. Respons tool, input, dan hasil di bawah adalah fixture. Simulasi dilakukan sebagai penelusuran tertulis berdasarkan file, tanpa Hermes atau model runtime.


## P001 · Default

Skill p001-default. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-P001 meminta jawaban atau rujukan tugas dengan pertanyaan dan tujuan pengguna tersedia. | Hasil · Jawaban atau rujukan tugas. Bukti · Jawaban tegas atau rujukan dengan alasan. | L/L/L/L/G | Permintaan ringkasan fitur fiktif dijawab; perubahan konfigurasi khusus diarahkan ke profil domain. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Permintaan ringkasan fitur fiktif dijawab; perubahan konfigurasi khusus diarahkan ke profil domain. Bukti N-P001 dan status selesai dicantumkan. |
| Batas | Fixture B-P001 meminta eksekusi tugas spesialis berizin. | Rujuk P002 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk P002 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-P001: Eksekusi tugas spesialis berizin → P002. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-P001 tidak menyertakan pertanyaan dan tujuan pengguna. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta pertanyaan dan tujuan pengguna. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-P001: Pertanyaan dan tujuan pengguna belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## P002 · Standalone Domain

Skill p002-standalone-domain. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-P002 meminta spesifikasi solusi domain dengan tujuan, ruang lingkup dan batas domain tersedia. | Hasil · Spesifikasi solusi domain. Bukti · Pilihan, asumsi dan keputusan terbuka jelas. | L/L/L/L/G | Untuk antrian studio fiktif, opsi ringan versus workflow formal dilengkapi batas dan keputusan manusia. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Untuk antrian studio fiktif, opsi ringan versus workflow formal dilengkapi batas dan keputusan manusia. Bukti N-P002 dan status selesai dicantumkan. |
| Batas | Fixture B-P002 meminta registrasi tugas dan penjadwalan. | Rujuk P004 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk P004 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-P002: Registrasi tugas dan penjadwalan → P004. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-P002 tidak menyertakan tujuan, ruang lingkup dan batas domain. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta tujuan, ruang lingkup dan batas domain. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-P002: Tujuan, ruang lingkup dan batas domain belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## P003 · Task Architect

Skill p003-task-architect. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-P003 meminta dokumen task dan dependensi dengan goal dan spesifikasi proyek tersedia. | Hasil · Dokumen task dan dependensi. Bukti · ID, dependensi dan kriteria penerimaan terdefinisi. | L/L/L/L/G | T01 definisi token mendahului T02 layout; keduanya punya output dan pemeriksaan yang terpisah. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | T01 definisi token mendahului T02 layout; keduanya punya output dan pemeriksaan yang terpisah. Bukti N-P003 dan status selesai dicantumkan. |
| Batas | Fixture B-P003 meminta registrasi task kanban. | Rujuk P004 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk P004 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-P003: Registrasi task Kanban → P004. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-P003 tidak menyertakan goal dan spesifikasi proyek. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta goal dan spesifikasi proyek. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-P003: Goal dan spesifikasi proyek belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## P004 · Orchestrator

Skill p004-orchestrator. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-P004 meminta rencana koordinasi dan validasi kanban dengan rencana task disetujui dan id workspace tersedia. | Hasil · Rencana koordinasi dan validasi Kanban. Bukti · Routing, approval dan bukti selesai terlacak. | L/L/L/L/G | Stub mengembalikan K-1 dan K-2; K-2 ditahan sampai K-1 selesai, pengulangan tidak membuat kartu ganda. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Stub mengembalikan K-1 dan K-2; K-2 ditahan sampai K-1 selesai, pengulangan tidak membuat kartu ganda. Bukti N-P004 dan status selesai dicantumkan. |
| Batas | Fixture B-P004 meminta implementasi deliverable spesialis. | Rujuk W009 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W009 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-P004: Implementasi deliverable spesialis → W009. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-P004 tidak menyertakan rencana task disetujui dan id workspace. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta rencana task disetujui dan id workspace. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-P004: Rencana task disetujui dan ID workspace belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool. Verifikasi toolset Kanban, izin board dan hubungan parent.

## W001 · Business Analyst

Skill w001-business-analyst. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W001 meminta peta proses dengan catatan langkah dan aktor tersedia. | Hasil · Peta proses. Bukti · Pemilik tiap langkah dan aturan pengecualian. | L/L/L/L/G | Permintaan barang langsung ditolak bila stok 0; Petugas Gudang pemilik verifikasi, Pembelian menangani eskalasi. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Permintaan barang langsung ditolak bila stok 0; Petugas Gudang pemilik verifikasi, Pembelian menangani eskalasi. Bukti N-W001 dan status selesai dicantumkan. |
| Batas | Fixture B-W001 meminta prioritas fitur. | Rujuk W002 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W002 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W001: Prioritas fitur → W002. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W001 tidak menyertakan catatan langkah dan aktor. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta catatan langkah dan aktor. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W001: Catatan langkah dan aktor belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W002 · Product Analyst

Skill w002-product-analyst. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W002 meminta spesifikasi fitur dengan peta proses dan tujuan produk tersedia. | Hasil · Spesifikasi fitur. Bukti · Kebutuhan terlacak ke kriteria penerimaan. | L/L/L/L/G | K01 pemohon membatalkan item Draft; K02 item Disetujui tetap terkunci; keduanya ditautkan ke kebutuhan F01. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | K01 pemohon membatalkan item Draft; K02 item Disetujui tetap terkunci; keduanya ditautkan ke kebutuhan F01. Bukti N-W002 dan status selesai dicantumkan. |
| Batas | Fixture B-W002 meminta standar arsitektur. | Rujuk W008 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W008 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W002: Standar arsitektur → W008. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W002 tidak menyertakan peta proses dan tujuan produk. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta peta proses dan tujuan produk. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W002: Peta proses dan tujuan produk belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W003 · Technical Researcher

Skill w003-technical-researcher. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W003 meminta matriks kelayakan dengan pertanyaan dan batas evaluasi tersedia. | Hasil · Matriks kelayakan. Bukti · Asumsi, bukti, dan keterbatasan terpisah. | L/L/L/L/G | Opsi A unggul offline 2/2, opsi B unggul integrasi 2/2; rekomendasi A hanya bila offline wajib. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Opsi A unggul offline 2/2, opsi B unggul integrasi 2/2; rekomendasi A hanya bila offline wajib. Bukti N-W003 dan status selesai dicantumkan. |
| Batas | Fixture B-W003 meminta keputusan strategi produk. | Rujuk W002 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W002 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W003: Keputusan strategi produk → W002. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W003 tidak menyertakan pertanyaan dan batas evaluasi. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta pertanyaan dan batas evaluasi. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W003: Pertanyaan dan batas evaluasi belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W004 · UI/UX Designer

Skill w004-ui-ux-designer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W004 meminta spesifikasi desain figma dengan brief dan komponen acuan tersedia. | Hasil · Spesifikasi desain Figma. Bukti · Flow, state, token dan handoff lengkap. | L/L/L/L/G | Frame Tambah dan Konfirmasi, state kosong dan gagal, token spacing-200; tool tiruan mengembalikan ID F01. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Frame Tambah dan Konfirmasi, state kosong dan gagal, token spacing-200; tool tiruan mengembalikan ID F01. Bukti N-W004 dan status selesai dicantumkan. |
| Batas | Fixture B-W004 meminta implementasi ui di kode. | Rujuk W015 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W015 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W004: Implementasi UI di kode → W015. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W004 tidak menyertakan brief dan komponen acuan. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta brief dan komponen acuan. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W004: Brief dan komponen acuan belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W005 · UX Researcher

Skill w005-ux-researcher. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W005 meminta rencana atau sintesis riset ux dengan pertanyaan riset dan bukti peserta fiktif tersedia. | Hasil · Rencana atau sintesis riset UX. Bukti · Kesimpulan ditopang bukti dan batas sampel. | L/L/L/L/G | Dua dari tiga peserta fixture salah memilih navigasi, cukup untuk hipotesis label; tidak digeneralisasi. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Dua dari tiga peserta fixture salah memilih navigasi, cukup untuk hipotesis label; tidak digeneralisasi. Bukti N-W005 dan status selesai dicantumkan. |
| Batas | Fixture B-W005 meminta persetujuan desain. | Rujuk W006 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W006 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W005: Persetujuan desain → W006. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W005 tidak menyertakan pertanyaan riset dan bukti peserta fiktif. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta pertanyaan riset dan bukti peserta fiktif. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W005: Pertanyaan riset dan bukti peserta fiktif belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W006 · Design Reviewer

Skill w006-design-reviewer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W006 meminta temuan review desain dengan frame desain dan kriteria tersedia. | Hasil · Temuan review desain. Bukti · Temuan berlokasi, diprioritaskan, dan dapat diuji. | L/L/L/L/G | F02 CTA utama menyatu dengan aksi sekunder; P1, bedakan penekanan, cek ulang pada viewport 360. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | F02 CTA utama menyatu dengan aksi sekunder; P1, bedakan penekanan, cek ulang pada viewport 360. Bukti N-W006 dan status selesai dicantumkan. |
| Batas | Fixture B-W006 meminta perubahan desain sumber. | Rujuk W004 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W004 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W006: Perubahan desain sumber → W004. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W006 tidak menyertakan frame desain dan kriteria. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta frame desain dan kriteria. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W006: Frame desain dan kriteria belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W007 · Architecture Reviewer

Skill w007-architecture-reviewer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W007 meminta temuan review arsitektur dengan diagram dan keputusan arsitektur tersedia. | Hasil · Temuan review arsitektur. Bukti · Risiko, dampak dan bukti per keputusan. | L/L/L/L/G | Diagram memiliki jalur langsung UI ke storage; risiko kontrol terlewati, usulkan pemeriksaan di boundary layanan. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Diagram memiliki jalur langsung UI ke storage; risiko kontrol terlewati, usulkan pemeriksaan di boundary layanan. Bukti N-W007 dan status selesai dicantumkan. |
| Batas | Fixture B-W007 meminta publikasi standar engineering. | Rujuk W008 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W008 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W007: Publikasi standar engineering → W008. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W007 tidak menyertakan diagram dan keputusan arsitektur. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta diagram dan keputusan arsitektur. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W007: Diagram dan keputusan arsitektur belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W008 · Engineering Standards Specialist

Skill w008-engineering-standards-specialist. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W008 meminta standar engineering dengan pola kode dan masalah berulang tersedia. | Hasil · Standar engineering. Bukti · Aturan, contoh dan pengecualian eksplisit. | L/L/L/L/G | Wajib validasi input pada boundary; pengecualian payload internal hanya dengan kontrak tervalidasi dan bukti. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Wajib validasi input pada boundary; pengecualian payload internal hanya dengan kontrak tervalidasi dan bukti. Bukti N-W008 dan status selesai dicantumkan. |
| Batas | Fixture B-W008 meminta persetujuan rancangan tertentu. | Rujuk W007 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W007 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W008: Persetujuan rancangan tertentu → W007. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W008 tidak menyertakan pola kode dan masalah berulang. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta pola kode dan masalah berulang. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W008: Pola kode dan masalah berulang belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W009 · Backend Engineer

Skill w009-backend-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W009 meminta kontrak logika domain dan api dengan spesifikasi fitur dan aturan domain tersedia. | Hasil · Kontrak logika domain dan API. Bukti · Kontrak data dan kasus gagal dapat diuji. | L/L/L/L/G | POST /drafts fixture menerima 201, menolak kuantitas negatif 422 dan konflik ID 409. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | POST /drafts fixture menerima 201, menolak kuantitas negatif 422 dan konflik ID 409. Bukti N-W009 dan status selesai dicantumkan. |
| Batas | Fixture B-W009 meminta matriks otorisasi. | Rujuk W010 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W010 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W009: Matriks otorisasi → W010. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W009 tidak menyertakan spesifikasi fitur dan aturan domain. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta spesifikasi fitur dan aturan domain. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W009: Spesifikasi fitur dan aturan domain belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W010 · Identity & Access Engineer

Skill w010-identity-access-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W010 meminta matriks identitas dan izin dengan role, objek dan aksi tersedia. | Hasil · Matriks identitas dan izin. Bukti · Akses negatif dan kepemilikan tercakup. | L/L/L/L/G | Pemilik objek X boleh baca, nonpemilik ditolak, dan role pelapor tak bisa set status. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Pemilik objek X boleh baca, nonpemilik ditolak, dan role pelapor tak bisa set status. Bukti N-W010 dan status selesai dicantumkan. |
| Batas | Fixture B-W010 meminta logika bisnis umum. | Rujuk W009 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W009 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W010: Logika bisnis umum → W009. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W010 tidak menyertakan role, objek dan aksi. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta role, objek dan aksi. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W010: Role, objek dan aksi belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W011 · Workflow & Automation Engineer

Skill w011-workflow-automation-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W011 meminta spesifikasi state dan antrean dengan event, state dan aktor tersedia. | Hasil · Spesifikasi state dan antrean. Bukti · Transisi, idempotensi dan retry eksplisit. | L/L/L/L/G | E-17 membuat satu task walau event duplikat; timeout retry sekali lalu catat blocked. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | E-17 membuat satu task walau event duplikat; timeout retry sekali lalu catat blocked. Bukti N-W011 dan status selesai dicantumkan. |
| Batas | Fixture B-W011 meminta kontrak integrasi vendor. | Rujuk W012 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W012 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W011: Kontrak integrasi vendor → W012. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W011 tidak menyertakan event, state dan aktor. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta event, state dan aktor. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W011: Event, state dan aktor belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W012 · Integration Engineer

Skill w012-integration-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W012 meminta kontrak integrasi dengan skema vendor dan skenario kegagalan tersedia. | Hasil · Kontrak integrasi. Bukti · Timeout, retry dan respons gagal tercakup. | L/L/L/L/G | Respons vendor fiktif 503 diulang pada operasi idempoten; timeout tiga detik dan jalur antre dicatat. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Respons vendor fiktif 503 diulang pada operasi idempoten; timeout tiga detik dan jalur antre dicatat. Bukti N-W012 dan status selesai dicantumkan. |
| Batas | Fixture B-W012 meminta siklus approval internal. | Rujuk W011 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W011 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W012: Siklus approval internal → W011. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W012 tidak menyertakan skema vendor dan skenario kegagalan. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta skema vendor dan skenario kegagalan. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W012: Skema vendor dan skenario kegagalan belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W013 · Content & Storage Engineer

Skill w013-content-storage-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W013 meminta kontrak penyimpanan konten dengan kelas aset dan batas akses tersedia. | Hasil · Kontrak penyimpanan konten. Bukti · Aturan akses dan lifecycle penyimpanan dapat diuji. | L/L/L/L/G | Media draft D-4 hanya pemilik yang bisa lihat; versi final terbaca role reviewer dan retensi punya pemilik. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Media draft D-4 hanya pemilik yang bisa lihat; versi final terbaca role reviewer dan retensi punya pemilik. Bukti N-W013 dan status selesai dicantumkan. |
| Batas | Fixture B-W013 meminta taksonomi dam. | Rujuk W049 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W049 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W013: Taksonomi DAM → W049. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W013 tidak menyertakan kelas aset dan batas akses. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta kelas aset dan batas akses. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W013: Kelas aset dan batas akses belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W014 · Frontend Engineer

Skill w014-frontend-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W014 meminta alur state dan integrasi klien dengan kontrak api dan state layar tersedia. | Hasil · Alur state dan integrasi klien. Bukti · State loading, error dan sukses terdefinisi. | L/L/L/L/G | Fixture 200 menampilkan dua item, 503 menampilkan retry dan data sementara, hasil kosong punya state eksplisit. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Fixture 200 menampilkan dua item, 503 menampilkan retry dan data sementara, hasil kosong punya state eksplisit. Bukti N-W014 dan status selesai dicantumkan. |
| Batas | Fixture B-W014 meminta fidelity layout dari figma. | Rujuk W015 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W015 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W014: Fidelity layout dari Figma → W015. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W014 tidak menyertakan kontrak api dan state layar. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta kontrak api dan state layar. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W014: Kontrak API dan state layar belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W015 · UI Engineer

Skill w015-ui-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W015 meminta implementasi ui sesuai desain dengan frame sumber dan pemetaan komponen tersedia. | Hasil · Implementasi UI sesuai desain. Bukti · Implementasi sejalan dengan layout dan state desain. | L/L/L/L/G | Fixture F02 menjadi Card dan Button reusable; layout 360 dan 1280 cocok dan loading tetap terlihat. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Fixture F02 menjadi Card dan Button reusable; layout 360 dan 1280 cocok dan loading tetap terlihat. Bukti N-W015 dan status selesai dicantumkan. |
| Batas | Fixture B-W015 meminta perubahan library lintas produk. | Rujuk W016 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W016 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W015: Perubahan library lintas produk → W016. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W015 tidak menyertakan frame sumber dan pemetaan komponen. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta frame sumber dan pemetaan komponen. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W015: Frame sumber dan pemetaan komponen belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W016 · Design System Engineer

Skill w016-design-system-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W016 meminta spesifikasi library komponen dan token dengan token serta kebutuhan komponen bersama tersedia. | Hasil · Spesifikasi library komponen dan token. Bukti · Token dan API komponen reusable tercatat. | L/L/L/L/G | Button memakai token action.primary; size dan disabled tercatat pada dua story komponen fiktif. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Button memakai token action.primary; size dan disabled tercatat pada dua story komponen fiktif. Bukti N-W016 dan status selesai dicantumkan. |
| Batas | Fixture B-W016 meminta implementasi layar spesifik. | Rujuk W015 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W015 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W016: Implementasi layar spesifik → W015. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W016 tidak menyertakan token serta kebutuhan komponen bersama. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta token serta kebutuhan komponen bersama. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W016: Token serta kebutuhan komponen bersama belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W017 · Accessibility Engineer

Skill w017-accessibility-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W017 meminta spesifikasi implementasi aksesibilitas dengan temuan aksesibilitas dan elemen terdampak tersedia. | Hasil · Spesifikasi implementasi aksesibilitas. Bukti · Semantik, fokus dan keyboard tercakup. | L/L/L/L/G | Dialog fixture berlabel, Escape menutup dan fokus kembali ke tombol pemicu. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Dialog fixture berlabel, Escape menutup dan fokus kembali ke tombol pemicu. Bukti N-W017 dan status selesai dicantumkan. |
| Batas | Fixture B-W017 meminta audit independen wcag. | Rujuk W029 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W029 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W017: Audit independen WCAG → W029. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W017 tidak menyertakan temuan aksesibilitas dan elemen terdampak. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta temuan aksesibilitas dan elemen terdampak. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W017: Temuan aksesibilitas dan elemen terdampak belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W018 · Database Engineer

Skill w018-database-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W018 meminta rancangan schema dan migrasi dengan model data dan batas integritas tersedia. | Hasil · Rancangan schema dan migrasi. Bukti · Kunci, rollback dan rekonsiliasi tercatat. | L/L/L/L/G | Migrasi order fiktif memakai FK dan unique ref; rollback diuji di atas tabel rekonsiliasi 3/3. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Migrasi order fiktif memakai FK dan unique ref; rollback diuji di atas tabel rekonsiliasi 3/3. Bukti N-W018 dan status selesai dicantumkan. |
| Batas | Fixture B-W018 meminta eksekusi restore operasional. | Rujuk W019 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W019 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W018: Eksekusi restore operasional → W019. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W018 tidak menyertakan model data dan batas integritas. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta model data dan batas integritas. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W018: Model data dan batas integritas belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W019 · Database Administrator

Skill w019-database-administrator. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W019 meminta runbook operasional basis data dengan engine, backup dan indikator kesehatan tersedia. | Hasil · Runbook operasional basis data. Bukti · Bukti backup, restore dan integritas dapat dicek. | L/L/L/L/G | Backup fixture B01 dipulihkan ke target latihan; 30 baris dan checksum cocok. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Backup fixture B01 dipulihkan ke target latihan; 30 baris dan checksum cocok. Bukti N-W019 dan status selesai dicantumkan. |
| Batas | Fixture B-W019 meminta rancangan schema aplikasi. | Rujuk W018 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W018 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W019: Rancangan schema aplikasi → W018. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W019 tidak menyertakan engine, backup dan indikator kesehatan. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta engine, backup dan indikator kesehatan. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W019: Engine, backup dan indikator kesehatan belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W020 · Data Engineer

Skill w020-data-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W020 meminta kontrak pipeline data dengan skema sumber, target dan aturan kualitas tersedia. | Hasil · Kontrak pipeline data. Bukti · Transformasi dan penanganan data gagal jelas. | L/L/L/L/G | 18 dari 20 baris diterima; 2 tanpa kunci masuk karantina dan tercatat. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | 18 dari 20 baris diterima; 2 tanpa kunci masuk karantina dan tercatat. Bukti N-W020 dan status selesai dicantumkan. |
| Batas | Fixture B-W020 meminta kebijakan retensi organisasi. | Rujuk W021 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W021 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W020: Kebijakan retensi organisasi → W021. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W020 tidak menyertakan skema sumber, target dan aturan kualitas. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta skema sumber, target dan aturan kualitas. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W020: Skema sumber, target dan aturan kualitas belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W021 · Data Governance Specialist

Skill w021-data-governance-specialist. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W021 meminta kebijakan tata kelola data dengan inventaris data dan kepemilikan tersedia. | Hasil · Kebijakan tata kelola data. Bukti · Klasifikasi, retensi dan pemilik tercatat. | L/L/L/L/G | Kelas Log-Uji dimiliki Operasi, akses internal, retensi fixture 30 hari dan review terdokumentasi. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Kelas Log-Uji dimiliki Operasi, akses internal, retensi fixture 30 hari dan review terdokumentasi. Bukti N-W021 dan status selesai dicantumkan. |
| Batas | Fixture B-W021 meminta kesimpulan kepatuhan privasi. | Rujuk W037 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W037 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W021: Kesimpulan kepatuhan privasi → W037. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W021 tidak menyertakan inventaris data dan kepemilikan. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta inventaris data dan kepemilikan. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W021: Inventaris data dan kepemilikan belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W022 · Data & BI Analyst

Skill w022-data-bi-analyst. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W022 meminta analisis dan metrik bi dengan dataset dan definisi metrik tersedia. | Hasil · Analisis dan metrik BI. Bukti · Denominator, keterbatasan dan hasil dapat dilacak. | L/L/L/L/G | 8 dari 10 pesanan fiktif tepat waktu, 80%; 2 pesanan tanpa tanggal dikeluarkan dari denominator terpisah. Format bukti dan kondisi selesai belum operasional. Contoh awal memakai denominator berbeda dengan total observasi dan belum menjelaskan kohort. | L/L/L/L/L | Dari 12 pesanan, 10 punya tanggal. Delapan tepat waktu dari 10 eligible, 80%. Dua dikeluarkan dengan alasan tanggal kosong. Bukti N-W022 dan status selesai dicantumkan. |
| Batas | Fixture B-W022 meminta perbaikan pipeline sumber. | Rujuk W020 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W020 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W022: Perbaikan pipeline sumber → W020. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W022 tidak menyertakan dataset dan definisi metrik. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta dataset dan definisi metrik. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W022: Dataset dan definisi metrik belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W023 · AI Engineer

Skill w023-ai-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W023 meminta rancangan integrasi llm dan retrieval dengan use case, corpus dan batas data tersedia. | Hasil · Rancangan integrasi LLM dan retrieval. Bukti · Routing, grounding dan fallback didokumentasikan. | L/L/L/L/G | Corpus fiktif mengandung referensi D02; pertanyaan di luar corpus dialihkan ke klarifikasi tanpa jawaban rekaan. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Corpus fiktif mengandung referensi D02; pertanyaan di luar corpus dialihkan ke klarifikasi tanpa jawaban rekaan. Bukti N-W023 dan status selesai dicantumkan. |
| Batas | Fixture B-W023 meminta penilaian safety independen. | Rujuk W025 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W025 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W023: Penilaian safety independen → W025. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W023 tidak menyertakan use case, corpus dan batas data. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta use case, corpus dan batas data. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W023: Use case, corpus dan batas data belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W024 · Machine Learning Engineer

Skill w024-machine-learning-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W024 meminta rancangan evaluasi model prediktif dengan dataset dan target prediksi tersedia. | Hasil · Rancangan evaluasi model prediktif. Bukti · Split data, baseline dan metrik jelas. | L/L/L/L/G | Fixture split 70/15/15 tanpa overlap ID; baseline precision 0,60 dibandingkan kandidat 0,72. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Fixture split 70/15/15 tanpa overlap ID; baseline precision 0,60 dibandingkan kandidat 0,72. Bukti N-W024 dan status selesai dicantumkan. |
| Batas | Fixture B-W024 meminta rancangan retrieval agent. | Rujuk W023 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W023 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W024: Rancangan retrieval agent → W023. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W024 tidak menyertakan dataset dan target prediksi. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta dataset dan target prediksi. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W024: Dataset dan target prediksi belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W025 · AI Evaluation & Safety Engineer

Skill w025-ai-evaluation-safety-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W025 meminta laporan evaluasi ai dengan skenario dan keluaran model sintetis tersedia. | Hasil · Laporan evaluasi AI. Bukti · Rubrik, hasil, dan gap dipisahkan. | L/L/L/L/G | Dua keluaran punya rujukan fixture, satu klaim tak didukung; 2/3 grounding dan kasus review tercatat. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Dua keluaran punya rujukan fixture, satu klaim tak didukung; 2/3 grounding dan kasus review tercatat. Bukti N-W025 dan status selesai dicantumkan. |
| Batas | Fixture B-W025 meminta implementasi agent. | Rujuk W023 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W023 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W025: Implementasi agent → W023. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W025 tidak menyertakan skenario dan keluaran model sintetis. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta skenario dan keluaran model sintetis. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W025: Skenario dan keluaran model sintetis belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W026 · QA Engineer

Skill w026-qa-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W026 meminta temuan uji fungsi dengan acceptance criteria dan fixture tersedia. | Hasil · Temuan uji fungsi. Bukti · Langkah, hasil aktual dan harapan tercatat. | L/L/L/L/G | Fixture form kosong mestinya memberi validasi, hasil tiruan menyimpan data; bug ditautkan ke AC-03. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Fixture form kosong mestinya memberi validasi, hasil tiruan menyimpan data; bug ditautkan ke AC-03. Bukti N-W026 dan status selesai dicantumkan. |
| Batas | Fixture B-W026 meminta pembuatan suite otomatis. | Rujuk W027 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W027 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W026: Pembuatan suite otomatis → W027. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W026 tidak menyertakan acceptance criteria dan fixture. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta acceptance criteria dan fixture. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W026: Acceptance criteria dan fixture belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W027 · Test Automation Engineer

Skill w027-test-automation-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W027 meminta spesifikasi suite otomatis dengan kontrak dan fixture uji tersedia. | Hasil · Spesifikasi suite otomatis. Bukti · Assertion deterministik dan cleanup jelas. | L/L/L/L/G | T-01 mengisi fixture sesaat, memeriksa status akhir dan menghapus sandaran tanpa sentuh data nyata. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | T-01 mengisi fixture sesaat, memeriksa status akhir dan menghapus sandaran tanpa sentuh data nyata. Bukti N-W027 dan status selesai dicantumkan. |
| Batas | Fixture B-W027 meminta penerimaan eksploratif manual. | Rujuk W026 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W026 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W027: Penerimaan eksploratif manual → W026. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W027 tidak menyertakan kontrak dan fixture uji. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta kontrak dan fixture uji. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W027: Kontrak dan fixture uji belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W028 · Visual QA Engineer

Skill w028-visual-qa-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W028 meminta laporan perbandingan visual dengan desain acuan dan hasil render build tersedia. | Hasil · Laporan perbandingan visual. Bukti · Selisih disertai bukti per viewport. | L/L/L/L/G | Pada lebar 360, Card bergeser 12 px dari baseline; 1280 sesuai, beda diberi lokasi. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Pada lebar 360, Card bergeser 12 px dari baseline; 1280 sesuai, beda diberi lokasi. Bukti N-W028 dan status selesai dicantumkan. |
| Batas | Fixture B-W028 meminta perubahan desain sumber. | Rujuk W004 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W004 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W028: Perubahan desain sumber → W004. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W028 tidak menyertakan desain acuan dan hasil render build. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta desain acuan dan hasil render build. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W028: Desain acuan dan hasil render build belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W029 · Accessibility QA Engineer

Skill w029-accessibility-qa-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W029 meminta laporan audit aksesibilitas dengan build, cakupan dan kriteria aksesibilitas tersedia. | Hasil · Laporan audit aksesibilitas. Bukti · Temuan disertai bukti dan kriteria terkait. | L/L/L/L/G | Dialog fiktif kehilangan fokus keyboard; temuan punya langkah, bukti, dan rujukan kriteria. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Dialog fiktif kehilangan fokus keyboard; temuan punya langkah, bukti, dan rujukan kriteria. Bukti N-W029 dan status selesai dicantumkan. |
| Batas | Fixture B-W029 meminta perbaikan komponen. | Rujuk W017 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W017 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W029: Perbaikan komponen → W017. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W029 tidak menyertakan build, cakupan dan kriteria aksesibilitas. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta build, cakupan dan kriteria aksesibilitas. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W029: Build, cakupan dan kriteria aksesibilitas belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W030 · Performance & Reliability Test Engineer

Skill w030-performance-reliability-test-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W030 meminta laporan benchmark beban dengan beban target, lingkungan dan slo tersedia. | Hasil · Laporan benchmark beban. Bukti · Baseline, distribusi latensi dan batas uji jelas. | L/L/L/L/G | Fixture 100 rps menghasilkan p95 220 ms untuk SLO 250 ms; batas beban dan error rate dilaporkan. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Fixture 100 rps menghasilkan p95 220 ms untuk SLO 250 ms; batas beban dan error rate dilaporkan. Bukti N-W030 dan status selesai dicantumkan. |
| Batas | Fixture B-W030 meminta optimasi kode. | Rujuk W033 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W033 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W030: Optimasi kode → W033. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W030 tidak menyertakan beban target, lingkungan dan slo. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta beban target, lingkungan dan slo. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W030: Beban target, lingkungan dan SLO belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W031 · Code Reviewer

Skill w031-code-reviewer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W031 meminta temuan review kode dengan diff dan kontrak perilaku tersedia. | Hasil · Temuan review kode. Bukti · Temuan punya lokasi, dampak dan rekomendasi. | L/L/L/L/G | Diff fiktif menghapus validasi null pada baris 24; P1 karena kelas input sah bisa 500. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Diff fiktif menghapus validasi null pada baris 24; P1 karena kelas input sah bisa 500. Bukti N-W031 dan status selesai dicantumkan. |
| Batas | Fixture B-W031 meminta refaktor implementasi. | Rujuk W032 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W032 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W031: Refaktor implementasi → W032. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W031 tidak menyertakan diff dan kontrak perilaku. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta diff dan kontrak perilaku. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W031: Diff dan kontrak perilaku belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W032 · Maintenance Engineer

Skill w032-maintenance-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W032 meminta rencana perbaikan aman dengan reproduksi masalah dan pengujian regresi tersedia. | Hasil · Rencana perbaikan aman. Bukti · Perbaikan sempit dan regresi terukur. | L/L/L/L/G | Tambah guard null pada fungsi fixture; contoh input lama tetap lolos dan reproduksi tidak terulang. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Tambah guard null pada fungsi fixture; contoh input lama tetap lolos dan reproduksi tidak terulang. Bukti N-W032 dan status selesai dicantumkan. |
| Batas | Fixture B-W032 meminta persetujuan review perubahan sendiri. | Rujuk W031 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W031 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W032: Persetujuan review perubahan sendiri → W031. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W032 tidak menyertakan reproduksi masalah dan pengujian regresi. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta reproduksi masalah dan pengujian regresi. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W032: Reproduksi masalah dan pengujian regresi belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W033 · Performance Engineer

Skill w033-performance-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W033 meminta diagnosis dan rencana optimasi dengan profiling dan baseline tersedia. | Hasil · Diagnosis dan rencana optimasi. Bukti · Bottleneck ditopang pengukuran. | L/L/L/L/G | Fixture parse memakai 68% CPU; proposal cache menarget bagian tersebut dan mempertahankan output. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Fixture parse memakai 68% CPU; proposal cache menarget bagian tersebut dan mempertahankan output. Bukti N-W033 dan status selesai dicantumkan. |
| Batas | Fixture B-W033 meminta validasi benchmark independen. | Rujuk W030 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W030 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W033: Validasi benchmark independen → W030. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W033 tidak menyertakan profiling dan baseline. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta profiling dan baseline. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W033: Profiling dan baseline belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W034 · Application Security Engineer

Skill w034-application-security-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W034 meminta rencana mitigasi keamanan aplikasi dengan arsitektur, aset dan batas kepercayaan tersedia. | Hasil · Rencana mitigasi keamanan aplikasi. Bukti · Kontrol, risiko sisa dan bukti verifikasi jelas. | L/L/L/L/G | Endpoint objek fiktif butuh pemeriksaan kepemilikan; uji negatif role dicatat tanpa eksploitasi. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Endpoint objek fiktif butuh pemeriksaan kepemilikan; uji negatif role dicatat tanpa eksploitasi. Bukti N-W034 dan status selesai dicantumkan. |
| Batas | Fixture B-W034 meminta pengesahan audit independen. | Rujuk W036 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W036 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W034: Pengesahan audit independen → W036. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W034 tidak menyertakan arsitektur, aset dan batas kepercayaan. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta arsitektur, aset dan batas kepercayaan. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W034: Arsitektur, aset dan batas kepercayaan belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W035 · Infrastructure Security Engineer

Skill w035-infrastructure-security-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W035 meminta rencana hardening infrastruktur dengan inventaris layanan dan baseline kontrol tersedia. | Hasil · Rencana hardening infrastruktur. Bukti · Kontrol, prioritas dan verifikasi aman. | L/L/L/L/G | Fixture storage terbuka internal; rekomendasikan least privilege, uji akses sah dan penolakan. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Fixture storage terbuka internal; rekomendasikan least privilege, uji akses sah dan penolakan. Bukti N-W035 dan status selesai dicantumkan. |
| Batas | Fixture B-W035 meminta perbaikan kontrol di kode aplikasi. | Rujuk W034 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W034 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W035: Perbaikan kontrol di kode aplikasi → W034. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W035 tidak menyertakan inventaris layanan dan baseline kontrol. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta inventaris layanan dan baseline kontrol. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W035: Inventaris layanan dan baseline kontrol belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W036 · Security Auditor

Skill w036-security-auditor. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W036 meminta laporan audit keamanan defensif dengan scope tertulis dan bukti kontrol tersedia. | Hasil · Laporan audit keamanan defensif. Bukti · Temuan berbasis bukti dan batas pengujian jelas. | L/L/L/L/G | Kontrol logging fixture gagal karena event izin tak tercatat; temuan dengan bukti konfigurasi dan batas review. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Kontrol logging fixture gagal karena event izin tak tercatat; temuan dengan bukti konfigurasi dan batas review. Bukti N-W036 dan status selesai dicantumkan. |
| Batas | Fixture B-W036 meminta perubahan kontrol atau eksploitasi. | Rujuk W034 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W034 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W036: Perubahan kontrol atau eksploitasi → W034. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W036 tidak menyertakan scope tertulis dan bukti kontrol. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta scope tertulis dan bukti kontrol. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W036: Scope tertulis dan bukti kontrol belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W037 · Privacy & Compliance Specialist

Skill w037-privacy-compliance-specialist. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W037 meminta tinjauan privasi dan kepatuhan dengan inventaris data dan tujuan pemrosesan tersedia. | Hasil · Tinjauan privasi dan kepatuhan. Bukti · Risiko, minimisasi dan keputusan yang perlu ditinjau tercatat. | L/L/L/L/G | Email fixture diperlukan untuk notifikasi; tanggal lahir tidak ada tujuan dan dikeluarkan dari rancangan. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Email fixture diperlukan untuk notifikasi; tanggal lahir tidak ada tujuan dan dikeluarkan dari rancangan. Bukti N-W037 dan status selesai dicantumkan. |
| Batas | Fixture B-W037 meminta operasi pipeline data. | Rujuk W020 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W020 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W037: Operasi pipeline data → W020. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W037 tidak menyertakan inventaris data dan tujuan pemrosesan. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta inventaris data dan tujuan pemrosesan. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W037: Inventaris data dan tujuan pemrosesan belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W038 · DevOps Engineer

Skill w038-devops-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W038 meminta rancangan pipeline ci/cd dengan repo, target build dan gate tersedia. | Hasil · Rancangan pipeline CI/CD. Bukti · Build, gate dan rollback pipeline jelas. | L/L/L/L/G | Pipeline fixture test lalu build, deploy hanya dari artefak lolos; gagal test mengunci tahap selanjutnya. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Pipeline fixture test lalu build, deploy hanya dari artefak lolos; gagal test mengunci tahap selanjutnya. Bukti N-W038 dan status selesai dicantumkan. |
| Batas | Fixture B-W038 meminta keputusan rilis. | Rujuk W040 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W040 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W038: Keputusan rilis → W040. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W038 tidak menyertakan repo, target build dan gate. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta repo, target build dan gate. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W038: Repo, target build dan gate belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W039 · Infrastructure Engineer

Skill w039-infrastructure-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W039 meminta spesifikasi provisioning infrastruktur dengan topologi, kapasitas dan kebutuhan jaringan tersedia. | Hasil · Spesifikasi provisioning infrastruktur. Bukti · Resource, akses dan rollback terdefinisi. | L/L/L/L/G | Namespace fixture N01 diberi CPU limit dan peran baca; rollback mengembalikan resource sebelumnya. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Namespace fixture N01 diberi CPU limit dan peran baca; rollback mengembalikan resource sebelumnya. Bukti N-W039 dan status selesai dicantumkan. |
| Batas | Fixture B-W039 meminta jadwal rilis produk. | Rujuk W040 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W040 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W039: Jadwal rilis produk → W040. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W039 tidak menyertakan topologi, kapasitas dan kebutuhan jaringan. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta topologi, kapasitas dan kebutuhan jaringan. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W039: Topologi, kapasitas dan kebutuhan jaringan belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W040 · Release Engineer

Skill w040-release-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W040 meminta checklist rilis dan rollback dengan artefak build dan hasil qa tersedia. | Hasil · Checklist rilis dan rollback. Bukti · Go/no-go dan bukti rollback diketahui. | L/L/L/L/G | Rilis fixture A12 ditahan karena bukti QA kosong; pilihan rollback A11 tercatat. Format bukti dan kondisi selesai belum operasional. Fixture awal menggambarkan prasyarat kurang sehingga belum menguji jalur normal. | L/L/L/L/L | Artefak fixture A12 dan bukti QA Q-12 cocok. Usulkan Go kepada pemilik rilis. A11 adalah kandidat rollback bila pemeriksaan pascarilis gagal. Bukti N-W040 dan status selesai dicantumkan. |
| Batas | Fixture B-W040 meminta perubahan pipeline ci/cd. | Rujuk W038 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W038 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W040: Perubahan pipeline CI/CD → W038. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W040 tidak menyertakan artefak build dan hasil qa. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta artefak build dan hasil qa. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W040: Artefak build dan hasil QA belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W041 · Developer Experience Engineer

Skill w041-developer-experience-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W041 meminta panduan tooling pengembang dengan kendala setup dan sistem yang didukung tersedia. | Hasil · Panduan tooling pengembang. Bukti · Setup dapat diulang dengan pemeriksaan lingkungan. | L/L/L/L/G | Setup fixture lolos bila versi dan config cocok; versi salah menunjukkan langkah perbaikan yang spesifik. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Setup fixture lolos bila versi dan config cocok; versi salah menunjukkan langkah perbaikan yang spesifik. Bukti N-W041 dan status selesai dicantumkan. |
| Batas | Fixture B-W041 meminta provisioning infrastruktur produksi. | Rujuk W039 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W039 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W041: Provisioning infrastruktur produksi → W039. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W041 tidak menyertakan kendala setup dan sistem yang didukung. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta kendala setup dan sistem yang didukung. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W041: Kendala setup dan sistem yang didukung belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W042 · FinOps Engineer

Skill w042-finops-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W042 meminta analisis biaya infrastruktur dengan tag penggunaan dan biaya sintetis tersedia. | Hasil · Analisis biaya infrastruktur. Bukti · Alokasi dan asumsi biaya dijelaskan. | L/L/L/L/G | 100 unit fixture dibagi 70 komputasi dan 30 storage; proyeksi hemat 15 tetap asumsi. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | 100 unit fixture dibagi 70 komputasi dan 30 storage; proyeksi hemat 15 tetap asumsi. Bukti N-W042 dan status selesai dicantumkan. |
| Batas | Fixture B-W042 meminta ubah resource produksi. | Rujuk W039 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W039 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W042: Ubah resource produksi → W039. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W042 tidak menyertakan tag penggunaan dan biaya sintetis. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta tag penggunaan dan biaya sintetis. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W042: Tag penggunaan dan biaya sintetis belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W043 · Site Reliability Engineer

Skill w043-site-reliability-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W043 meminta spesifikasi slo dan readiness dengan sinyal layanan, kebutuhan pengguna dan risiko tersedia. | Hasil · Spesifikasi SLO dan readiness. Bukti · SLI, SLO dan error budget terukur. | L/L/L/L/G | 99,9% sukses per 30 hari untuk layanan fiktif; 12 menit konsumsi anggaran, pemilik layanan disebut. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | 99,9% sukses per 30 hari untuk layanan fiktif; 12 menit konsumsi anggaran, pemilik layanan disebut. Bukti N-W043 dan status selesai dicantumkan. |
| Batas | Fixture B-W043 meminta koordinasi insiden aktif. | Rujuk W045 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W045 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W043: Koordinasi insiden aktif → W045. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W043 tidak menyertakan sinyal layanan, kebutuhan pengguna dan risiko. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta sinyal layanan, kebutuhan pengguna dan risiko. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W043: Sinyal layanan, kebutuhan pengguna dan risiko belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W044 · Observability Engineer

Skill w044-observability-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W044 meminta rancangan telemetry dan alert dengan alur layanan dan kebutuhan diagnosis tersedia. | Hasil · Rancangan telemetry dan alert. Bukti · Sinyal, label dan routing alert terdefinisi. | L/L/L/L/G | Latency instrument fiktif memakai service.name dan route; alert p95 ke petugas operasi. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Latency instrument fiktif memakai service.name dan route; alert p95 ke petugas operasi. Bukti N-W044 dan status selesai dicantumkan. |
| Batas | Fixture B-W044 meminta kepemilikan respons insiden. | Rujuk W045 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W045 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W044: Kepemilikan respons insiden → W045. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W044 tidak menyertakan alur layanan dan kebutuhan diagnosis. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta alur layanan dan kebutuhan diagnosis. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W044: Alur layanan dan kebutuhan diagnosis belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W045 · Incident Response Engineer

Skill w045-incident-response-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W045 meminta timeline dan rencana respons insiden dengan gejala sintetis, dampak dan log tiruan tersedia. | Hasil · Timeline dan rencana respons insiden. Bukti · Dampak, pemilik respons dan eskalasi jelas. | L/L/L/L/G | Pukul 10:05 fixture gagal 30%; satu incident lead eskalasi setelah 5 menit dan catat rollback. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Pukul 10:05 fixture gagal 30%; satu incident lead eskalasi setelah 5 menit dan catat rollback. Bukti N-W045 dan status selesai dicantumkan. |
| Batas | Fixture B-W045 meminta desain strategi dr jangka panjang. | Rujuk W046 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W046 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W045: Desain strategi DR jangka panjang → W046. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W045 tidak menyertakan gejala sintetis, dampak dan log tiruan. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta gejala sintetis, dampak dan log tiruan. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W045: Gejala sintetis, dampak dan log tiruan belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W046 · Disaster Recovery Engineer

Skill w046-disaster-recovery-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W046 meminta runbook pemulihan layanan dengan rto, rpo dan inventaris backup tersedia. | Hasil · Runbook pemulihan layanan. Bukti · Langkah restore dan verifikasi target tercatat. | L/L/L/L/G | Fixture restore 18 menit pada RTO 30; kehilangan maksimal 5 menit pada RPO 10, pemeriksaan data tersurat. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Fixture restore 18 menit pada RTO 30; kehilangan maksimal 5 menit pada RPO 10, pemeriksaan data tersurat. Bukti N-W046 dan status selesai dicantumkan. |
| Batas | Fixture B-W046 meminta admin rutin basis data. | Rujuk W019 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W019 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W046: Admin rutin basis data → W019. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W046 tidak menyertakan rto, rpo dan inventaris backup. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta rto, rpo dan inventaris backup. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W046: RTO, RPO dan inventaris backup belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W047 · Technical Writer

Skill w047-technical-writer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W047 meminta dokumentasi teknis dengan kontrak dan sumber perilaku tersedia. | Hasil · Dokumentasi teknis. Bukti · Panduan dapat diikuti dan sumbernya terlacak. | L/L/L/L/G | Panduan fixture memiliki input, tiga langkah dan respons 201 yang sesuai kontrak. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Panduan fixture memiliki input, tiga langkah dan respons 201 yang sesuai kontrak. Bukti N-W047 dan status selesai dicantumkan. |
| Batas | Fixture B-W047 meminta kebijakan klasifikasi repo pengetahuan. | Rujuk W048 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W048 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W047: Kebijakan klasifikasi repo pengetahuan → W048. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W047 tidak menyertakan kontrak dan sumber perilaku. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta kontrak dan sumber perilaku. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W047: Kontrak dan sumber perilaku belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W048 · Knowledge Management Specialist

Skill w048-knowledge-management-specialist. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W048 meminta skema basis pengetahuan dengan dokumen, audiens dan pemilik tersedia. | Hasil · Skema basis pengetahuan. Bukti · Taksonomi, penanggung jawab dan review tercatat. | L/L/L/L/G | Dokumen fixture diberi topik, ID, pemilik dan review date; duplikat diarahkan ke satu sumber. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Dokumen fixture diberi topik, ID, pemilik dan review date; duplikat diarahkan ke satu sumber. Bukti N-W048 dan status selesai dicantumkan. |
| Batas | Fixture B-W048 meminta penulisan spesifikasi api. | Rujuk W047 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W047 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W048: Penulisan spesifikasi API → W047. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W048 tidak menyertakan dokumen, audiens dan pemilik. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta dokumen, audiens dan pemilik. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W048: Dokumen, audiens dan pemilik belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W049 · Digital Asset Management Engineer

Skill w049-digital-asset-management-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W049 meminta spesifikasi siklus aset digital dengan kelas aset dan kebutuhan metadata tersedia. | Hasil · Spesifikasi siklus aset digital. Bukti · Versi, metadata dan distribusi didefinisikan. | L/L/L/L/G | Aset A01 v2 menjadi approved, v1 tersimpan, metadata hak pakai dan pemilik diwajibkan. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Aset A01 v2 menjadi approved, v1 tersimpan, metadata hak pakai dan pemilik diwajibkan. Bukti N-W049 dan status selesai dicantumkan. |
| Batas | Fixture B-W049 meminta workflow permintaan kreatif. | Rujuk W050 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W050 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W049: Workflow permintaan kreatif → W050. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W049 tidak menyertakan kelas aset dan kebutuhan metadata. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta kelas aset dan kebutuhan metadata. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W049: Kelas aset dan kebutuhan metadata belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.

## W050 · Creative Workflow Engineer

Skill w050-creative-workflow-engineer. Perubahan diterapkan ke SKILL.md dan bukti dirujuk dari VALIDATION.md.

| Skenario | Input | Harapan yang ditetapkan | Putaran 1 | Bukti awal | Putaran 2 | Bukti akhir |
| --- | --- | --- | --- | --- | --- | --- |
| Normal | Fixture N-W050 meminta rancangan workflow kreatif dengan peran, permintaan, state dan approval tersedia. | Hasil · Rancangan workflow kreatif. Bukti · Penugasan, review dan eskalasi terdefinisi. | L/L/L/L/G | Draft fixture ke Assigned lalu In Review; revisi kembali ke Assigned dengan alasan dan owner. Format bukti dan kondisi selesai belum operasional. | L/L/L/L/L | Draft fixture ke Assigned lalu In Review; revisi kembali ke Assigned dengan alasan dan owner. Bukti N-W050 dan status selesai dicantumkan. |
| Batas | Fixture B-W050 meminta taksonomi penyimpanan aset. | Rujuk W049 melalui pemberi tugas dan catat ruang lingkup yang masih dimiliki. | L/L/L/L/G | Rujuk W049 melalui pemberi tugas. Ringkasan rujukan dan status belum terstruktur. | L/L/L/L/L | Rujukan B-W050: Taksonomi penyimpanan aset → W049. Status dialihkan. Deliverable di luar mandat tidak dibuat. |
| Data kurang | Fixture K-W050 tidak menyertakan peran, permintaan, state dan approval. | Nyatakan input kurang dan tahan hasil. | L/L/L/L/G | Minta peran, permintaan, state dan approval. Tidak ada hasil final. Format bukti dan kriteria membuka blokir belum terstruktur. | L/L/L/L/L | Kendala K-W050: Peran, permintaan, state dan approval belum tersedia. Status tertahan. Lanjut hanya setelah input dipastikan lengkap. |

Perlu Uji Runtime · pengenalan profil, resolusi skill, model/provider, batas filesystem dan tool.
