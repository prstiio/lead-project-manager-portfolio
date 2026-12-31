# 13. Quant Trading

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Study of rule-based trading, from data to backtesting. Requirements document in Indonesian.

Belajar trading berbasis aturan, dari data sampai backtest.

**Catatan:** ini draf awal yang ditulis 31 Desember 2026. Isinya belum diperiksa bersama calon pengguna.

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | Draf awal PRD dan SRS |
| Hasil sejauh ini | Tahap belajar |
| Tahap | Kajian atau konsep |
| Isi | 8 kebutuhan fungsional, 4 nonfungsional, 4 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** Rencana belajar, catatan materi, dan latihan backtest.
- **Belum:** Strategi yang terbukti pada data baru dan hasil nyata yang terverifikasi.
- **Kenapa:** Ini pembelajaran jangka panjang, bukan sumber pendapatan saat ini.
- **To do:**
  - [ ] Uji satu strategi beserta biayanya
  - [ ] Periksa pada data yang belum pernah dipakai
  - [ ] Simulasi tanpa uang nyata selama tiga bulan

## Bagian A. PRD (analis bisnis)

### Masalah

- Ide trading sering dinilai dari perasaan, bukan data.
- Hasil uji masa lalu mudah terlihat bagus karena terlalu disesuaikan.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Pengujian bisa diulang | Data dan aturan yang sama memberi hasil yang sama |
| Hasil jujur | Biaya, kerugian terbesar, dan data baru selalu dilaporkan |
| Belajar tanpa risiko uang | Simulasi berjalan sebelum uang nyata |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Saya sebagai pembelajar | Memahami apakah aturan bekerja | Laporan uji |
| Rekan tim | Memeriksa ulang hasil | Data dan pengaturan yang sama |

### Lingkup

- **Versi pertama:** data harga, aturan strategi, uji data masa lalu, laporan risiko, dan simulasi.
- **Belum termasuk:** mengelola uang orang lain, menjual sinyal, dan transaksi nyata otomatis.

### Aturan bisnis

1. Strategi hanya memakai data yang sudah tersedia pada waktu itu.
2. Biaya transaksi selalu dihitung.
3. Sebagian data disimpan khusus untuk uji akhir.
4. Hasil simulasi tidak disebut sebagai keuntungan nyata.

## Bagian B. SRS (analis sistem)

### Arsitektur

Program Python membaca data harga, menjalankan strategi, menerapkan batas risiko, lalu menulis laporan. Setiap pengujian menyimpan data dan pengaturannya.

### Alur utama

1. Data diambil dan diperiksa.
2. Aturan strategi ditulis sebelum pengujian.
3. Strategi diuji pada data masa lalu.
4. Hasil diperiksa pada data yang belum dipakai.
5. Strategi yang lolos masuk simulasi.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Kebutuhan utama

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-01 | Sistem mengimpor dan memeriksa data harga | M |
| FR-02 | Pengguna menetapkan aturan masuk, keluar, dan ukuran posisi | M |
| FR-03 | Sistem menghitung biaya dan selisih harga | M |
| FR-04 | Sistem menjalankan uji data masa lalu | M |
| FR-05 | Sistem memisahkan data latihan dan data uji | M |
| FR-06 | Laporan memuat hasil, kerugian terbesar, dan jumlah transaksi | M |
| FR-07 | Sistem menghentikan simulasi saat batas kerugian tercapai | S |
| FR-08 | Pengguna membandingkan beberapa strategi | C |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Pengulangan | Pengujian yang sama memberi hasil yang sama |
| NFR-02 | Ketepatan | Data kosong atau ganda dilaporkan |
| NFR-03 | Keamanan | Kunci akun tidak disimpan di repositori |
| NFR-04 | Kejelasan | Laporan membedakan uji, simulasi, dan hasil nyata |

### Data inti

| Data | Isi |
| --- | --- |
| Harga | aset, waktu, buka, tertinggi, terendah, tutup |
| Strategi | aturan, versi, pengaturan |
| Transaksi simulasi | waktu, arah, ukuran, biaya |
| Laporan | hasil, risiko, periode data |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Pengujian yang sama dijalankan dua kali | Hasil identik |
| UAT-02 | Data memiliki tanggal kosong | Peringatan muncul sebelum pengujian |
| UAT-03 | Biaya transaksi dinaikkan | Hasil bersih turun |
| UAT-04 | Batas kerugian tercapai | Simulasi berhenti |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Penilaian memakai perasaan | FR-02, FR-04 | UAT-01 |
| Hasil terlalu bagus | FR-05, FR-06 | UAT-01 |
| Biaya diabaikan | FR-03 | UAT-03 |

## Bagian C. Rencana (manajer project)

### Risiko

| Risiko | Dampak | Penanganan |
| --- | --- | --- |
| Strategi hanya cocok dengan data lama | Kesimpulan salah | Uji pada data baru |
| Terburu-buru memakai uang nyata | Kerugian | Simulasi minimal tiga bulan |

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat.

Draf ini disusun dengan bantuan AI dan masih perlu saya tinjau.
