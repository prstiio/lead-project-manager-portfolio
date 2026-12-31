# 09. Olagon AI Gateway

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** One API key for several AI models with prepaid local-currency credit. Requirements document in Indonesian.

Olagon memberi pengembang satu kunci API untuk beberapa model AI dengan kredit prabayar.

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | PRD dan SRS lengkap, versi publik |
| Hasil sejauh ini | Ditahan |
| Tahap | Kebutuhan siap, produk belum dibangun |
| Isi | 20 kebutuhan fungsional, 5 nonfungsional, 7 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** Rancangan usaha dan kebutuhan (20 kebutuhan fungsional).
- **Belum:** Layanan umum yang terverifikasi dan pelanggan.
- **Kenapa:** Produk lain didahulukan.
- **To do:**
  - [ ] Selesaikan tinjauan internal
  - [ ] Uji ketepatan tagihan
  - [ ] Putuskan lanjut atau berhenti

## Bagian A. PRD (analis bisnis)

### Masalah

- Pengembang sulit membayar API luar negeri tanpa kartu kredit internasional.
- Tagihan token bisa naik tanpa peringatan.
- Kunci tersebar dan biaya per proyek tidak jelas.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Cepat dipakai | Permintaan pertama maksimal 10 menit setelah daftar |
| Pengguna aktif | 20% pendaftar berhasil memanggil API |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Pengembang mandiri | Bayar rupiah dan mulai cepat | Kredit prabayar |
| Software house | Biaya per klien | Kunci per proyek |
| Tim perusahaan | Kontrol dan faktur | Peran dan log |
| Admin | Cegah penyalahgunaan | Batas dan penonaktifan |

### Lingkup

- **Versi pertama:** akun, kunci, dua penyedia model, kredit prabayar, batas belanja, dan dashboard.

### Aturan bisnis

1. Isi permintaan tidak disimpan kecuali pengguna menyetujui.

## Bagian B. SRS (analis sistem)

### Arsitektur

Gerbang API meneruskan permintaan ke penyedia, mencatat token, dan memotong kredit. Data disimpan di PostgreSQL, batas laju di Redis, dan dashboard dibuat dengan React.

### Alur utama

1. Pengguna mendaftar dan membuat kunci.
2. Pengguna mengisi kredit.
3. Aplikasi mengirim permintaan.
4. Gerbang memeriksa kunci, batas, dan kredit.
5. Jawaban diteruskan, lalu token dan biaya dicatat.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Akun dan kunci

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-01 | Pengguna mendaftar dan memverifikasi email | M |
| FR-02 | Pengguna membuat, menamai, dan mencabut kunci per proyek | M |
| FR-03 | Kunci hanya ditampilkan sekali dan disimpan dalam bentuk teracak | M |
| FR-04 | Pengguna membatasi belanja dan alamat IP per kunci | M |

#### Gerbang permintaan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-05 | Satu alamat API menerima format yang umum dipakai pengembang | M |
| FR-06 | Sistem meneruskan permintaan ke model yang dipilih, termasuk jawaban bertahap | M |
| FR-07 | Sistem membatasi laju per kunci dan paket | M |
| FR-08 | Disamarkan: rincian internal perusahaan | S |
| FR-09 | Jawaban yang sama bisa diambil dari simpanan bila diaktifkan | C |

#### Kredit dan tagihan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-10 | Pengguna mengisi kredit lewat QRIS, VA, atau dompet digital | M |
| FR-11 | Kredit dipotong menurut token yang benar-benar terpakai | M |
| FR-12 | Permintaan ditolak bila kredit atau batas belanja habis | M |
| FR-13 | Harga per model tampil sebelum dipakai | M |
| FR-14 | Notifikasi pembayaran ganda tidak menambah kredit dua kali | M |
| FR-15 | Pengguna mengunduh bukti bayar | S |

#### Pemantauan dan admin

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-16 | Dashboard menampilkan token dan biaya per kunci, proyek, dan hari | M |
| FR-17 | Admin mengatur model, harga, dan batas | M |
| FR-18 | Admin menonaktifkan akun yang menyalahgunakan | M |
| FR-19 | Halaman status menampilkan gangguan | S |
| FR-20 | Pengguna perusahaan memiliki peran tim dan log audit | S |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Kinerja | Tambahan waktu gerbang di bawah 100 ms untuk 95% permintaan |
| NFR-02 | Ketersediaan | 99,5% |
| NFR-03 | Ketepatan | Selisih catatan token dengan penyedia maksimal 1% |
| NFR-04 | Keamanan | Kunci teracak, TLS, batas laju, log admin |
| NFR-05 | Privasi | Hanya data pemakaian yang disimpan secara bawaan |

### Data inti

| Data | Isi |
| --- | --- |
| User, Team | peran, status |
| ApiKey | hasil acak, batas, proyek |
| Model, Price | penyedia, harga, berlaku mulai |
| UsageEvent | token, biaya, waktu, status |
| CreditLedger, Payment | masuk, keluar, saldo, bukti |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Panggil API dengan kunci sah | Jawaban diterima dan pemakaian tercatat |
| UAT-02 | Pakai kunci yang dicabut | Ditolak |
| UAT-03 | Kredit habis | Ditolak dan saldo tidak minus |
| UAT-04 | Notifikasi bayar terkirim dua kali | Kredit bertambah satu kali |
| UAT-05 | Penyedia gagal menjawab | Galat jelas dan kredit tidak dipotong |
| UAT-06 | Batas belanja proyek tercapai | Hanya proyek itu yang berhenti |
| UAT-07 | Bandingkan 1.000 pemakaian dengan data penyedia | Selisih sesuai NFR-03 |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Sulit membayar | FR-10 | UAT-04 |
| Tagihan mengejutkan | FR-04, FR-12 | UAT-03, UAT-06 |
| Biaya per proyek | FR-02, FR-16 | UAT-01, UAT-06 |

## Bagian C. Rencana (manajer project)

Rencana kerja, risiko, dan keputusan project ini tidak dimuat karena bersifat internal.

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat. Sebanyak 1 kebutuhan disamarkan.

Draf dibantu AI. Lingkup, prioritas, dan keputusan ditetapkan dan ditinjau oleh saya.
