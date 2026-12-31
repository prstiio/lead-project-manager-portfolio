# 02. NILO Field Services

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Land mapping service with field surveyors and data quality checks. Requirements document in Indonesian.

Jasa pemetaan lahan dengan surveyor lapangan dan pemeriksaan mutu data.

**Catatan:** ini draf awal yang ditulis 31 Desember 2026. Isinya belum diperiksa bersama calon pengguna.

![Mockup NILO Field Services dengan data contoh](../04-images/02-field-services.png)

*Mockup NILO Field Services dengan data contoh.*

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | Draf awal PRD dan SRS |
| Hasil sejauh ini | Belum |
| Tahap | Blueprint atau mockup |
| Isi | 8 kebutuhan fungsional, 4 nonfungsional, 4 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** Model layanan, dan mockup order kerja dengan data contoh.
- **Belum:** Tim surveyor, pekerjaan lapangan, dan klien berbayar.
- **Kenapa:** Permintaan harus terbukti sebelum membentuk tim lapangan.
- **To do:**
  - [ ] Cari satu uji coba berbayar
  - [ ] Uji formulir survei di lapangan
  - [ ] Ukur jumlah plot nyata per hari

## Bagian A. PRD (analis bisnis)

### Masalah

- Data kebun sering tidak lengkap dan sulit diperiksa ulang.
- Pekerjaan surveyor di banyak desa sulit dipantau dari kantor.
- Data yang salah baru diketahui setelah surveyor pulang.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Data lapangan bisa dipakai | Setiap plot lolos pemeriksaan sebelum diserahkan |
| Kemajuan terlihat | Status per desa diperbarui setiap hari kerja |
| Pekerjaan bisa dibuktikan | Setiap plot punya petugas, waktu, dan foto |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Klien | Data kebun yang rapi | Laporan kemajuan dan serah terima |
| Koordinator | Membagi dan memantau tugas | Papan order kerja |
| Surveyor | Tugas jelas dan bisa bekerja tanpa internet | Daftar tugas dan formulir |
| Pemeriksa data | Menemukan kesalahan lebih awal | Antrean pemeriksaan |

### Lingkup

- **Versi pertama:** order kerja, pembagian surveyor, pengumpulan data, pemeriksaan mutu, dan laporan kemajuan.
- **Belum termasuk:** analisis satelit, pembayaran otomatis, dan aplikasi untuk petani.

### Aturan bisnis

1. Satu plot dikerjakan oleh satu surveyor pada satu waktu.
2. Data pribadi diambil setelah pemilik lahan setuju.
3. Pemeriksa tidak boleh memeriksa hasil kerjanya sendiri.
4. Plot yang ditolak wajib punya alasan dan dikembalikan ke surveyor.

## Bagian B. SRS (analis sistem)

### Arsitektur

Web untuk koordinator dan pemeriksa, serta formulir lapangan yang menyimpan data di perangkat sampai internet tersedia. Data plot memakai struktur yang sama dengan NILOTrace.

### Alur utama

1. Koordinator membuat order kerja per desa.
2. Surveyor menerima tugas dan mengumpulkan data.
3. Data dikirim saat internet tersedia.
4. Pemeriksa menerima atau mengembalikan data.
5. Klien menerima laporan dan data akhir.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Kebutuhan utama

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-01 | Koordinator membuat order kerja berisi wilayah, target plot, dan tenggat | M |
| FR-02 | Koordinator menugaskan surveyor ke desa | M |
| FR-03 | Surveyor mencatat pemilik, batas plot, foto, dan persetujuan | M |
| FR-04 | Formulir menyimpan data tanpa internet lalu mengirimnya | M |
| FR-05 | Sistem memeriksa kelengkapan dan bentuk plot | M |
| FR-06 | Pemeriksa menerima atau mengembalikan data dengan alasan | M |
| FR-07 | Dashboard menampilkan kemajuan per desa dan surveyor | S |
| FR-08 | Sistem membuat laporan serah terima | S |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Ketahanan | Data tidak hilang saat internet putus atau aplikasi ditutup |
| NFR-02 | Privasi | Data pribadi hanya terlihat oleh petugas yang ditugaskan |
| NFR-03 | Kemudahan | Formulir nyaman di ponsel layar kecil |
| NFR-04 | Jejak kerja | Setiap perubahan mencatat pelaku dan waktu |

### Data inti

| Data | Isi |
| --- | --- |
| Order kerja | wilayah, target, tenggat, status |
| Penugasan | surveyor, desa, jumlah plot |
| Plot | batas, luas, foto, status pemeriksaan |
| Pemeriksaan | hasil, alasan, pemeriksa |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Surveyor mengisi data tanpa internet | Data tersimpan dan terkirim saat tersambung |
| UAT-02 | Plot dikirim tanpa persetujuan pemilik | Ditolak dengan pesan jelas |
| UAT-03 | Pemeriksa mengembalikan plot | Surveyor melihat alasan perbaikannya |
| UAT-04 | Semua plot satu desa diterima | Kemajuan desa menjadi 100% |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Data tidak lengkap | FR-03, FR-05 | UAT-02 |
| Kerja lapangan sulit dipantau | FR-07 | UAT-04 |
| Kesalahan terlambat diketahui | FR-06 | UAT-03 |

## Bagian C. Rencana (manajer project)

### Risiko

| Risiko | Dampak | Penanganan |
| --- | --- | --- |
| Internet dan medan sulit | Jadwal mundur | Kerja tanpa internet dan target harian yang wajar |
| Kualitas antarsurveyor berbeda | Data harus diulang | Pelatihan singkat dan pemeriksaan sejak hari pertama |

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat.

Draf ini disusun dengan bantuan AI dan masih perlu saya tinjau.
