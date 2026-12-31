# 06. Solo Orchestra

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** AI-assisted operations package for solo founders and small agencies. Requirements document in Indonesian.

Paket operasional berbantuan AI untuk pendiri tunggal dan agensi kecil.

**Catatan:** ini draf awal yang ditulis 31 Desember 2026. Isinya belum diperiksa bersama calon pengguna.

![Desain halaman Solo Orchestra](../04-images/06-solo-orchestra.png)

*Desain halaman Solo Orchestra.*

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | Draf awal PRD dan SRS |
| Hasil sejauh ini | Belum |
| Tahap | Blueprint atau mockup |
| Isi | 8 kebutuhan fungsional, 4 nonfungsional, 4 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** Blueprint produk dan desain halaman jual.
- **Belum:** Pemasangan komponen, pengujian, dan pelanggan.
- **Kenapa:** Minat pasar harus terbukti sebelum dibangun.
- **To do:**
  - [ ] Wawancara 10 calon pelanggan
  - [ ] Pilih satu segmen
  - [ ] Jalankan satu uji coba dengan catatan biaya

## Bagian A. PRD (analis bisnis)

### Masalah

- Pendiri tunggal mengerjakan penjualan, administrasi, dan layanan sekaligus.
- Alat AI yang terpisah sulit diawasi.
- Tindakan otomatis tanpa persetujuan bisa merugikan usaha.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Pekerjaan rutin berkurang | Waktu sebelum dan sesudah dicatat |
| Pemilik tetap memegang kendali | Semua tindakan berisiko menunggu persetujuan |
| Mudah dimulai | Satu alur kerja berjalan pada minggu pertama |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Pendiri tunggal | Pekerjaan rutin lebih ringan | Alur siap pakai |
| Agensi kecil | Tugas klien lebih rapi | Papan tugas dan catatan |
| Staf | Tahu apa yang perlu diperiksa | Antrean persetujuan |

### Lingkup

- **Versi pertama:** satu jenis usaha, papan tugas, basis pengetahuan, draf dari AI, dan persetujuan.
- **Belum termasuk:** pembayaran otomatis, tanda tangan otomatis, dan banyak jenis usaha sekaligus.

### Aturan bisnis

1. AI hanya membuat draf untuk pesan keluar, uang, dan kontrak.
2. Pemilik bisa menghentikan semua otomasi kapan saja.
3. Data satu pelanggan tidak dipakai untuk pelanggan lain.
4. Pemakaian AI berhenti saat batas anggaran tercapai.

## Bagian B. SRS (analis sistem)

### Arsitektur

Rangkaian alat siap pakai untuk tugas, pengetahuan, otomasi, dan model AI. Komponen dipilih setelah lisensi dan keamanannya diperiksa.

### Alur utama

1. Pemilik mengisi profil usaha dan aturan kerja.
2. Permintaan masuk menjadi tugas.
3. AI menyiapkan draf dari pengetahuan usaha.
4. Pemilik menyetujui atau memperbaiki.
5. Hasil dan biaya dicatat.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Kebutuhan utama

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-01 | Pemilik mengisi profil usaha, layanan, dan aturan | M |
| FR-02 | Sistem mengubah pesan masuk menjadi tugas | M |
| FR-03 | AI membuat draf dari pengetahuan yang disetujui | M |
| FR-04 | Tindakan berisiko menunggu persetujuan | M |
| FR-05 | Pemilik menghentikan semua otomasi | M |
| FR-06 | Sistem mencatat pemakaian dan biaya AI | M |
| FR-07 | Sistem mengirim ringkasan harian | S |
| FR-08 | Pemilik memasang paket alur untuk jenis usahanya | S |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Keamanan | Setiap alat hanya mendapat akses yang diperlukan |
| NFR-02 | Privasi | Data tiap pelanggan terpisah |
| NFR-03 | Portabilitas | Data bisa diekspor dalam format terbuka |
| NFR-04 | Kemudahan | Bisa dipakai tanpa kemampuan coding |

### Data inti

| Data | Isi |
| --- | --- |
| Profil usaha | layanan, gaya bahasa, aturan |
| Tugas | sumber, status, pemilik |
| Draf dan persetujuan | isi, versi, keputusan |
| Pemakaian AI | tugas, jumlah, biaya |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | AI ingin mengirim pesan ke pelanggan | Pesan menunggu persetujuan |
| UAT-02 | Draf diubah setelah disetujui | Persetujuan batal |
| UAT-03 | Tombol berhenti ditekan | Tidak ada otomasi baru yang berjalan |
| UAT-04 | Batas biaya tercapai | Permintaan AI berikutnya ditolak |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Pekerjaan menumpuk | FR-02, FR-03 | UAT-01 |
| Otomasi tanpa kendali | FR-04, FR-05 | UAT-01, UAT-02, UAT-03 |
| Biaya tidak terlihat | FR-06 | UAT-04 |

## Bagian C. Rencana (manajer project)

### Risiko

| Risiko | Dampak | Penanganan |
| --- | --- | --- |
| Jawaban AI salah | Pelanggan salah informasi | Persetujuan manusia dan sumber jawaban |
| Terlalu banyak alat | Sulit dipasang | Mulai dari satu alur |

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat.

Draf ini disusun dengan bantuan AI dan masih perlu saya tinjau.
