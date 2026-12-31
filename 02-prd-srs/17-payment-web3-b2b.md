# 17. Payment Web3 B2B

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Idea for business payments using stablecoins. Requirements document in Indonesian.

Gagasan pembayaran antarbisnis memakai stablecoin.

**Catatan:** ini draf awal yang ditulis 31 Desember 2026. Isinya belum diperiksa bersama calon pengguna.

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | Draf awal PRD dan SRS |
| Hasil sejauh ini | Ditahan |
| Tahap | Kajian atau konsep |
| Isi | 6 kebutuhan fungsional, 3 nonfungsional, 3 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** Konsep awal serta draf pertama PRD dan SRS.
- **Belum:** Produk.
- **Kenapa:** Hanya kajian. Tidak ada yang ditawarkan ke umum.
- **To do:**
  - [ ] Selesaikan tinjauan internal
  - [ ] Putuskan lanjut atau berhenti

## Bagian A. PRD (analis bisnis)

### Masalah

- Pembayaran antarbisnis lintas negara bisa lambat dan sulit dilacak.
- Tagihan dan pembayaran sering tidak cocok.
- Kesalahan alamat tujuan sulit dibatalkan.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Status jelas | Setiap tagihan menampilkan status pembayarannya |
| Pencocokan mudah | Pembayaran terhubung ke tagihan |
| Kesalahan berkurang | Jumlah, jaringan, dan alamat dikonfirmasi |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Penerbit tagihan | Tahu tagihan sudah dibayar | Halaman tagihan |
| Pembayar | Detail pembayaran yang benar | Halaman bayar |
| Bagian keuangan | Pencocokan | Laporan transaksi |

### Lingkup

- **Versi pertama:** tagihan, pembayaran di jaringan uji, status, dan laporan.
- **Belum termasuk:** dana nyata, penyimpanan dana pengguna, dan penukaran mata uang.

### Aturan bisnis

1. Purwarupa hanya berjalan di jaringan uji.
2. Sistem tidak menyimpan kunci pribadi pengguna.
3. Pembayaran dengan jumlah atau jaringan yang salah ditandai.
4. Satu transaksi hanya dipakai untuk satu tagihan.

## Bagian B. SRS (analis sistem)

### Arsitektur

Web membuat tagihan, pengguna membayar dari dompetnya, lalu layanan pembaca blok mencocokkan transaksi dengan tagihan.

### Alur utama

1. Penerbit membuat tagihan.
2. Pembayar memeriksa detail.
3. Pembayar menyetujui transaksi di dompetnya.
4. Sistem menunggu konfirmasi jaringan.
5. Status tagihan berubah.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Kebutuhan utama

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-01 | Pengguna membuat tagihan dengan jumlah dan tenggat | M |
| FR-02 | Pembayar melihat jumlah, jaringan, dan alamat tujuan | M |
| FR-03 | Pembayar menyetujui transaksi di dompetnya sendiri | M |
| FR-04 | Sistem mencocokkan transaksi dengan tagihan | M |
| FR-05 | Sistem menandai pembayaran kurang, lebih, atau salah jaringan | M |
| FR-06 | Pengguna mengunduh laporan transaksi | S |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Keamanan | Kunci pribadi tidak pernah diminta |
| NFR-02 | Keandalan | Transaksi yang sama tidak dihitung dua kali |
| NFR-03 | Kejelasan | Biaya dan jaringan tampil sebelum persetujuan |

### Data inti

| Data | Isi |
| --- | --- |
| Tagihan | pihak, jumlah, tenggat, status |
| Transaksi | kode, jaringan, jumlah, waktu |
| Pencocokan | tagihan, transaksi, hasil |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Pembayaran sesuai tagihan | Status menjadi lunas |
| UAT-02 | Jumlah kurang | Status menjadi kurang bayar |
| UAT-03 | Transaksi yang sama dikirim dua kali | Dihitung satu kali |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Status sulit dilacak | FR-04 | UAT-01 |
| Tagihan tidak cocok | FR-04, FR-05 | UAT-01, UAT-02 |

## Bagian C. Rencana (manajer project)

Rencana kerja, risiko, dan keputusan project ini tidak dimuat karena bersifat internal.

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat.

Draf ini disusun dengan bantuan AI dan masih perlu saya tinjau.
