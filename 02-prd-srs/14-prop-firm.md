# 14. Prop Firm

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Study of a business that funds traders who pass an evaluation. Requirements document in Indonesian.

Kajian usaha yang mendanai trader yang lulus evaluasi.

**Catatan:** ini draf awal yang ditulis 31 Desember 2026. Isinya belum diperiksa bersama calon pengguna.

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | Draf awal PRD dan SRS |
| Hasil sejauh ini | Ditahan |
| Tahap | Kajian atau konsep |
| Isi | 6 kebutuhan fungsional, 3 nonfungsional, 3 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** Kajian awal serta draf pertama PRD dan SRS.
- **Belum:** Produk.
- **Kenapa:** Hanya kajian. Tidak ada yang ditawarkan ke umum.
- **To do:**
  - [ ] Selesaikan tinjauan internal
  - [ ] Putuskan lanjut atau berhenti

## Bagian A. PRD (analis bisnis)

### Masalah

- Calon trader butuh aturan evaluasi yang jelas.
- Batas risiko harus diterapkan sama untuk semua peserta.
- Keputusan lulus atau gagal harus bisa diperiksa.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Aturan jelas | Peserta melihat semua batas sebelum mulai |
| Penilaian adil | Setiap keputusan punya bukti |
| Risiko terpantau | Pelanggaran batas langsung tercatat |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Peserta | Tahu aturan dan posisinya | Halaman kemajuan |
| Pengelola risiko | Melihat pelanggaran | Dashboard risiko |
| Admin | Memeriksa keputusan | Jejak audit |

### Lingkup

- **Versi pertama:** simulasi evaluasi, aturan risiko, dan halaman kemajuan untuk kajian internal.
- **Belum termasuk:** penerimaan peserta umum, dana nyata, dan pembayaran.

### Aturan bisnis

1. Kajian hanya memakai akun simulasi.
2. Aturan tidak berubah di tengah evaluasi.
3. Setiap pelanggaran menyimpan waktu dan angkanya.
4. Keputusan akhir diperiksa manusia.

## Bagian B. SRS (analis sistem)

### Arsitektur

Mesin aturan membaca transaksi simulasi, menghitung risiko, dan menampilkan hasilnya di dashboard.

### Alur utama

1. Aturan evaluasi ditetapkan.
2. Transaksi simulasi dibaca.
3. Sistem menghitung batas risiko.
4. Pelanggaran dicatat.
5. Petugas memeriksa hasil akhir.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Kebutuhan utama

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-01 | Admin menetapkan aturan evaluasi berversi | M |
| FR-02 | Sistem membaca transaksi simulasi | M |
| FR-03 | Sistem menghitung kerugian harian dan total | M |
| FR-04 | Sistem mencatat pelanggaran aturan | M |
| FR-05 | Peserta melihat kemajuan dan sisa batas | S |
| FR-06 | Admin memeriksa dan mengesahkan hasil | M |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Ketepatan | Perhitungan bisa diulang dari data transaksi |
| NFR-02 | Audit | Perubahan aturan dan keputusan tercatat |
| NFR-03 | Keamanan | Peserta hanya melihat datanya sendiri |

### Data inti

| Data | Isi |
| --- | --- |
| Aturan evaluasi | versi dan batas |
| Akun simulasi | peserta, status |
| Transaksi | waktu, ukuran, hasil |
| Keputusan | status, bukti, pemeriksa |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Batas kerugian harian terlewati | Pelanggaran tercatat pada waktu yang benar |
| UAT-02 | Aturan diubah di tengah evaluasi | Evaluasi berjalan tetap memakai versi lama |
| UAT-03 | Peserta membuka data peserta lain | Akses ditolak |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Aturan kurang jelas | FR-01, FR-05 | UAT-02 |
| Keputusan harus bisa diperiksa | FR-04, FR-06 | UAT-01 |

## Bagian C. Rencana (manajer project)

Rencana kerja, risiko, dan keputusan project ini tidak dimuat karena bersifat internal.

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat.

Draf ini disusun dengan bantuan AI dan masih perlu saya tinjau.
