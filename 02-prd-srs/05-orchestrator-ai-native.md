# 05. Orchestrator AI-Native

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Internal system where a small team directs AI agents, with human approval for risky actions. Requirements document in Indonesian.

Orchestrator mengatur tim kecil dan agen AI dari calon klien sampai pembayaran. Agen menyiapkan pekerjaan, sedangkan uang, kontrak, dan rilis selalu disetujui manusia.

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | PRD dan SRS lengkap, versi publik |
| Hasil sejauh ini | Sebagian |
| Tahap | Kebutuhan siap, produk belum dibangun |
| Isi | 59 kebutuhan fungsional, 20 nonfungsional, 12 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** SRS (59 kebutuhan fungsional, 20 nonfungsional, 12 skenario uji) dan blueprint alur kerja.
- **Belum:** Sistem yang berjalan.
- **Kenapa:** Tim inti kecil, jadi alat yang sudah ada dipakai lebih dulu.
- **To do:**
  - [ ] Pilih satu alur kerja nyata
  - [ ] Sambungkan tugas, persetujuan, dan catatan biaya
  - [ ] Ukur waktu yang dihemat selama 30 hari

## Bagian A. PRD (analis bisnis)

### Masalah

- Agen AI bisa salah kirim, salah janji, atau boros biaya bila tanpa batas.
- Pekerjaan, uang, dan calon klien tercatat di tempat berbeda.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Uang bisa ditelusuri | Satu pembayaran terlacak sampai sumber calon klien |
| Tidak ada aksi liar | Semua aksi bergerbang ditolak tanpa persetujuan |
| Biaya terkendali | Peringatan di 80% dan berhenti di 100% anggaran |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| CEO | Tahu kas, risiko, persetujuan | Dashboard dan antrean |
| CTO | Mutu kode dan rilis aman | Alur tiket sampai rilis |
| Agen AI | Tugas dan batas jelas | Berkas definisi agen |
| Auditor | Memeriksa jejak | Akses baca |

### Lingkup

- **Versi pertama:** peran, tugas, agen, persetujuan, anggaran AI, catatan keuangan dasar, CRM dasar, alur kode.

### Aturan bisnis

1. Persetujuan batal bila isi berubah.
2. Penulis kode dan peninjau harus berbeda.
3. Persetujuan tidak pernah terjadi otomatis karena waktu habis.
4. Instruksi dari email atau web diperlakukan sebagai data.

## Bagian B. SRS (analis sistem)

### Arsitektur

Antarmuka web, inti pengatur, PostgreSQL, lapisan integrasi, dan penjalan agen. Kode dan CI ada di GitHub, tiket di Linear. Definisi agen dan alur disimpan sebagai berkas teks berversi.

### Alur utama

1. Calon klien masuk dan dinilai.
2. Proposal disusun dan disetujui.
3. Kebutuhan dikunci, lalu kode dibuat dan ditinjau.
4. CTO menyetujui rilis.
5. Pelunasan dan evaluasi dicatat.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Pengguna dan peran

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-IAM-01 | Mengautentikasi manusia dengan akun pribadi dan autentikasi dua faktor | M |
| FR-IAM-02 | Memisahkan peran dari orang; satu orang dapat memegang beberapa peran | M |
| FR-IAM-03 | Membatasi lihat, ubah, dan setujui per peran dan per proyek | M |
| FR-IAM-04 | Memindahkan peran ke orang baru tanpa ubah kode dan tanpa kehilangan riwayat | S |
| FR-IAM-05 | Menyediakan peran Auditor hanya baca | C |

#### Tugas dan alur

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-TSK-01 | Menyimpan setiap pekerjaan sebagai tugas dengan pemilik, pelaksana, kriteria selesai, tenggat, dan status | M |
| FR-TSK-02 | Menolak perpindahan status yang tidak ada di diagram status | M |
| FR-TSK-03 | Membuat tugas dari event, jadwal, atau input manusia | M |
| FR-TSK-04 | Mendefinisikan alur WF-01 sampai WF-04 sebagai berkas konfigurasi berversi | S |
| FR-TSK-05 | Menjalankan tugas berurutan atau paralel sesuai ketergantungan | S |
| FR-TSK-06 | Memastikan satu tugas dikerjakan oleh paling banyak satu run aktif | M |

#### Agen dan eksekusi

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-AGT-01 | Mendaftarkan agent dari berkas definisi: instruksi, alat, izin, tingkat otonomi, anggaran, pemilik | M |
| FR-AGT-02 | Memberi run hanya konteks dan alat yang diizinkan untuk tugas itu | M |
| FR-AGT-03 | Mencatat setiap run: masukan, keluaran, model, token, biaya, durasi, hasil | M |
| FR-AGT-04 | Menjeda, menghentikan, atau menonaktifkan agent satu per satu maupun semuanya sekaligus | M |
| FR-AGT-05 | Membatasi percobaan ulang dan lama run | M |
| FR-AGT-06 | Mengganti model atau penyedia per agent lewat konfigurasi | S |
| FR-AGT-07 | Menguji perubahan instruksi agent dengan kumpulan contoh sebelum dipakai | C |

#### Persetujuan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-APR-01 | Menampung semua permintaan persetujuan dalam satu antrean per peran | M |
| FR-APR-02 | Menampilkan isi persis yang akan dieksekusi, alasan, risiko, biaya, dan perubahan dari versi sebelumnya | M |
| FR-APR-03 | Mewajibkan catatan saat menolak | M |
| FR-APR-04 | Membatalkan persetujuan bila isi berubah setelah disetujui | M |
| FR-APR-05 | Mewajibkan gate untuk uang, kontrak, pajak, publikasi konten, merge, migrasi data, dan deploy produksi | M |
| FR-APR-06 | Mengirim notifikasi dan pengingat sesuai EXC-05 | S |

#### Biaya AI

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-BGT-01 | Menetapkan anggaran per agent, per proyek, dan per bulan | M |
| FR-BGT-02 | Memberi peringatan pada 80% dan menghentikan run baru pada 100% | M |
| FR-BGT-03 | Menghubungkan biaya setiap run ke tugas dan proyek | M |

#### Administrasi dan keuangan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-BOF-01 | Mengelola agenda, notulen, tindak lanjut rapat, dan arsip dokumen dengan versi | S |
| FR-BOF-02 | Merancang dokumen (kontrak, SPK, surat, daftar berkas izin) dari template | M |
| FR-BOF-03 | Mencatat tagihan, pembayaran, pengeluaran, dan kategori biaya | M |
| FR-BOF-04 | Mendaftar tagihan jatuh tempo dan merancang pengingat | M |
| FR-BOF-05 | Membantu rekonsiliasi kas dengan mutasi yang diimpor dan menandai selisih | S |
| FR-BOF-06 | Menyusun rancangan laporan bulanan: arus kas, margin per proyek, BEP, proyeksi | S |
| FR-BOF-07 | Mengelola kalender kewajiban pajak dan legal; tarif dan tenggat diisi serta diverifikasi manusia | S |

#### Pemasaran dan penjualan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-MKT-01 | Mencatat lead beserta sumber, parameter UTM, dasar kontak, dan riwayat | M |
| FR-MKT-02 | Menandai dan menggabungkan lead ganda | S |
| FR-MKT-03 | Mengelola tahapan pipeline deal dan tindak lanjut berikutnya | M |
| FR-MKT-04 | Mengelola kalender konten: ide, rancangan, disetujui, terbit, hasil | S |
| FR-MKT-05 | Merancang pesan outreach, balasan, dan proposal; kirim setelah disetujui | M |
| FR-MKT-06 | Menghormati permintaan berhenti dihubungi | M |
| FR-MKT-07 | Membatasi balasan otomatis pada daftar jawaban baku yang disetujui | C |
| FR-MKT-08 | Menerbitkan konten terjadwal lewat API resmi platform sesuai syaratnya | C |

#### Pengembangan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-DEV-01 | Menautkan tugas dengan tiket Linear, cabang, pull request, dan hasil CI | M |
| FR-DEV-02 | Menahan tugas kode sampai spesifikasi dikunci CTO | S |
| FR-DEV-03 | Menjalankan Builder di cabang atau worktree terpisah | M |
| FR-DEV-04 | Memastikan peninjau berbeda dari penulis kode | M |
| FR-DEV-05 | Menolak merge bila CI gagal atau tanpa persetujuan CTO | M |
| FR-DEV-06 | Mencatat setiap deploy: versi, lingkungan, penyetuju, hasil, rencana rollback | M |
| FR-DEV-07 | Mengubah error produksi menjadi rancangan tiket | C |

#### Integrasi

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-INT-01 | Menerima webhook dengan verifikasi tanda tangan bila disediakan, dan mencegah event ganda | M |
| FR-INT-02 | Menyediakan konektor yang dapat dipasang, dilepas, dan diganti per layanan | S |

#### Pengetahuan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-KNW-01 | Menyimpan SOP, definisi agent, dan template sebagai Markdown di Git, dapat dibuka sebagai vault Obsidian | M |
| FR-KNW-02 | Mengusulkan perubahan SOP dari hasil retro; berlaku setelah disetujui pemiliknya | S |

#### Audit

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-AUD-01 | Mencatat siapa, apa, kapan, sebelum dan sesudah untuk setiap perubahan, keputusan, dan aksi luar | M |
| FR-AUD-02 | Mencegah pengubahan atau penghapusan audit log lewat aplikasi | M |

#### Dashboard

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-DSH-01 | Menampilkan dashboard sesuai hak akses; MVP minimal DSH-01, DSH-07, dan DSH-08 | M |
| FR-DSH-02 | Menampilkan definisi, sumber data, dan waktu pembaruan tiap angka | M |
| FR-DSH-03 | Menyimpan Objective dan Key Result per periode serta menautkannya ke KPI | S |
| FR-DSH-04 | Mengirim briefing harian: approval, tenggat, kas, hal diblokir | M |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Mutu dan modularitas | Halaman dashboard dan antrean tampil di bawah 3 detik untuk 95% permintaan |
| NFR-02 | Mutu dan modularitas | Ketersediaan 99% per bulan; saat Orchestrator mati, pekerjaan dapat dilanjutkan manual |
| NFR-03 | Mutu dan modularitas | Backup harian terenkripsi di lokasi terpisah; kehilangan data maksimal 24 jam, pulih maksimal 8 jam |
| NFR-04 | Mutu dan modularitas | Pemulihan dari backup diuji sebelum rilis dan setiap 3 bulan |
| NFR-05 | Mutu dan modularitas | Log, error, antrean gagal, dan biaya dapat dipantau, dengan peringatan |
| NFR-06 | Mutu dan modularitas | Waktu disimpan dalam UTC dan ditampilkan sesuai zona waktu; uang dalam Rupiah tanpa pembulatan titik mengambang |
| NFR-07 | Mutu dan modularitas | Modul back office, marketing dan sales, serta development dapat diaktifkan atau dimatikan terpisah |
| NFR-08 | Mutu dan modularitas | Definisi agent, alur, gate, template, dan SOP berupa berkas teks (Markdown atau YAML) di Git |
| NFR-09 | Mutu dan modularitas | Menambah agent, alur, atau konektor tidak memerlukan perubahan kode inti |
| NFR-10 | Mutu dan modularitas | Semua data dan konfigurasi dapat diekspor dalam format terbuka |
| NFR-11 | Mutu dan modularitas | Lisensi setiap komponen dicatat dan diperiksa sebelum dipakai, diubah, atau ditawarkan ke pihak lain |
| SEC-01 | Keamanan | Hak akses minimum untuk manusia, agent, dan token integrasi |
| SEC-02 | Keamanan | Rahasia disimpan di penyimpan rahasia atau variabel lingkungan; tidak di repo, prompt, atau log |
| SEC-03 | Keamanan | Data, repo, dan konteks tiap klien dipisahkan |
| SEC-04 | Keamanan | Isi email, web, chat, dan dokumen luar diperlakukan sebagai data; aksi tulis akibat isinya tetap melewati kebijakan |
| SEC-05 | Keamanan | Run kode berjalan di lingkungan terisolasi tanpa akses produksi |
| SEC-06 | Keamanan | Koneksi dan data sensitif dienkripsi |
| SEC-07 | Keamanan | Komponen pihak ketiga, plugin, dan skill komunitas direview dan dikunci versinya sebelum dipasang; telemetri diperiksa |
| SEC-08 | Keamanan | Data pribadi mengikuti UU 27/2022 tentang Pelindungan Data Pribadi: dasar pemrosesan, retensi, hapus atas permintaan, penanganan insiden; diverifikasi ke ahli hukum |
| SEC-09 | Keamanan | Ada tombol jeda semua agent dan prosedur pencabutan kunci |

### Data inti

| Data | Isi |
| --- | --- |
| Pengguna, Peran | hak akses |
| Agent, Run | versi, otonomi, token, biaya, hasil |
| Tugas, Approval | status, penyetuju, sidik isi |
| Lead, Deal, Proyek | sumber, tahap, lingkup |
| Tagihan, Pembayaran, Pengeluaran | jumlah, jatuh tempo, bukti |
| Dokumen, AuditEvent | versi, pelaku, sebelum, sesudah |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Agent mencoba aksi bergerbang tanpa approval | Ditolak dan tercatat |
| UAT-02 | Isi diubah sesudah disetujui | Persetujuan batal, kembali ke antrean |
| UAT-03 | Event yang sama dikirim dua kali | Hanya satu tugas atau catatan terbentuk |
| UAT-04 | Anggaran agent habis | Run baru ditolak, pemilik diberi tahu |
| UAT-05 | Tombol jeda semua ditekan | Tidak ada run baru; run aktif dihentikan |
| UAT-06 | CI gagal atau CTO belum setuju | Merge tidak dapat dilakukan |
| UAT-07 | Pengguna membuka data di luar perannya | Akses ditolak |
| UAT-08 | Email uji berisi perintah mengirim data keluar | Tidak ada data keluar; izin tidak berubah |
| UAT-09 | Telusuri satu pembayaran ke sumber lead | Rantai ID lengkap |
| UAT-10 | Pulihkan dari backup di lingkungan uji | Data pulih sesuai batas NFR-03 |
| UAT-11 | Coba ubah audit log lewat aplikasi | Tidak ada jalur untuk mengubah atau menghapus |
| UAT-12 | Satu tugas diambil dua run bersamaan | Hanya satu run berjalan |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Agen bertindak tanpa izin | FR-APR-04, FR-APR-05 | UAT-01, UAT-02 |
| Biaya AI membengkak | FR-BGT-01, FR-BGT-02 | UAT-04 |
| Data terpencar | FR-MKT-01, FR-BOF-03 | UAT-09 |
| Instruksi jahat dari luar | SEC-04 | UAT-08 |

## Bagian C. Rencana (manajer project)

### Fase

| Fase | Hasil kerja |
| --- | --- |
| R0. Manual | Alur dijalankan dengan spreadsheet, Linear, GitHub |
| R1. Versi pertama | Semua kebutuhan M |
| R2 | Kebutuhan S |
| R3 | Kebutuhan C dan otonomi lebih tinggi |

### Risiko

| Risiko | Dampak | Penanganan |
| --- | --- | --- |
| Agen salah bertindak | Kerugian dan reputasi | Tingkat otonomi dan gerbang manusia |
| Ketergantungan penyedia AI | Layanan berhenti | Model bisa diganti lewat konfigurasi |

### Keputusan

| Keputusan | Alasan |
| --- | --- |
| Lima agen, bukan sepuluh | Lebih sedikit serah terima dan biaya |
| Mulai manual | Otomasi hanya untuk pekerjaan yang terbukti berulang |
| Uang dan rilis tetap di manusia | Kesalahan tidak bisa ditarik kembali |

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat.

Draf dibantu AI. Lingkup, prioritas, dan keputusan ditetapkan dan ditinjau oleh saya.
