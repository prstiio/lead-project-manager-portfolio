# 18. NILO Agri Suite (FarmCloud, FarmRetail, Trade, Pay)

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Idea for a set of farm business tools in four parts. Requirements document in Indonesian.

Gagasan rangkaian alat usaha tani dalam empat bagian.

**Catatan:** ini draf awal yang ditulis 31 Desember 2026. Isinya belum diperiksa bersama calon pengguna.

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | Draf awal PRD dan SRS |
| Hasil sejauh ini | Belum |
| Tahap | Kajian atau konsep |
| Isi | 8 kebutuhan fungsional, 4 nonfungsional, 4 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** Konsep serta draf pertama PRD dan SRS.
- **Belum:** Validasi pengguna dan prototipe.
- **Kenapa:** Produk lain didahulukan.
- **To do:**
  - [ ] Uraikan masalah satu kelompok tani
  - [ ] Pilih satu dari empat bagian
  - [ ] Periksa draf bersama pengguna

## Bagian A. PRD (analis bisnis)

### Masalah

- Catatan tanam, panen, dan penjualan sering terpisah.
- Petani sulit mengetahui biaya dan hasil per lahan.
- Stok hasil panen dan pesanan pembeli tidak selalu cocok.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Catatan jadi satu | Panen, stok, dan penjualan bisa ditelusuri |
| Biaya terlihat | Setiap lahan punya catatan biaya dan hasil |
| Mulai kecil | Satu kelompok tani memakai satu bagian lebih dulu |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Petani | Mencatat dengan mudah | FarmCloud |
| Toko tani | Stok dan penjualan | FarmRetail |
| Pembeli | Mencari hasil panen | Trade |
| Pengurus kelompok | Catatan pembayaran | Pay |

### Lingkup

- **Versi pertama:** FarmCloud untuk catatan lahan, kegiatan, biaya, dan panen.
- **Belum termasuk:** FarmRetail, Trade, dan Pay sampai FarmCloud terbukti dipakai.

### Aturan bisnis

1. Setiap panen terhubung ke satu lahan.
2. Stok terjual tidak boleh melebihi stok tersedia.
3. Data petani hanya dibagikan setelah ia setuju.
4. Pay hanya mencatat pembayaran pada tahap awal.

## Bagian B. SRS (analis sistem)

### Arsitektur

Empat bagian memakai data pengguna, lahan, dan produk yang sama. Setiap bagian bisa diaktifkan terpisah.

### Alur utama

1. Petani mencatat lahan.
2. Kegiatan dan biaya dicatat selama musim tanam.
3. Hasil panen menjadi stok.
4. Stok dijual melalui toko atau pembeli.
5. Pembayaran dicatat.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Kebutuhan utama

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-01 | FarmCloud: petani mencatat lahan dan tanaman | M |
| FR-02 | FarmCloud: petani mencatat kegiatan dan biaya | M |
| FR-03 | FarmCloud: petani mencatat panen per lahan | M |
| FR-04 | FarmCloud: sistem merangkum biaya dan hasil | M |
| FR-05 | FarmRetail: toko mencatat stok dan penjualan | S |
| FR-06 | Trade: petani menawarkan hasil panen dan menerima pesanan | C |
| FR-07 | Trade: pembeli melihat asal hasil panen | C |
| FR-08 | Pay: pengurus mencatat pembayaran dan sisa tagihan | C |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Kemudahan | Bahasa sederhana dan tombol besar di ponsel |
| NFR-02 | Ketahanan | Catatan bisa dibuat tanpa internet |
| NFR-03 | Privasi | Petani menentukan data yang dibagikan |
| NFR-04 | Modularitas | Setiap bagian bisa dipakai terpisah |

### Data inti

| Data | Isi |
| --- | --- |
| Lahan | lokasi umum, luas, tanaman |
| Kegiatan | jenis, tanggal, biaya |
| Panen dan stok | lahan, jumlah, mutu |
| Penjualan dan pembayaran | pembeli, jumlah, status |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Panen dicatat tanpa memilih lahan | Ditolak |
| UAT-02 | Penjualan melebihi stok | Ditolak |
| UAT-03 | Catatan dibuat tanpa internet | Tersimpan dan terkirim kemudian |
| UAT-04 | Petani belum setuju berbagi data | Pembeli tidak melihat data pribadinya |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Catatan terpisah | FR-01, FR-03 | UAT-01 |
| Biaya tidak diketahui | FR-02, FR-04 | UAT-03 |
| Stok dan pesanan tidak cocok | FR-05, FR-06 | UAT-02 |

## Bagian C. Rencana (manajer project)

### Risiko

| Risiko | Dampak | Penanganan |
| --- | --- | --- |
| Petani tidak sempat mencatat | Data kosong | Catatan sesingkat mungkin dan pendampingan |
| Empat bagian dibuat sekaligus | Tidak ada yang selesai | Mulai dari FarmCloud |

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat.

Draf ini disusun dengan bantuan AI dan masih perlu saya tinjau.
