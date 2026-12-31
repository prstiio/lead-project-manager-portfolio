# 16. SaaS GEO

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Tool to check whether AI assistants mention a brand (Generative Engine Optimization). Requirements document in Indonesian.

Platform ini membantu tim memantau apakah sebuah merek disebut dalam jawaban mesin AI, lalu menyusun konten dan laporannya.

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | PRD dan SRS lengkap, versi publik |
| Hasil sejauh ini | Sebagian |
| Tahap | Kebutuhan siap, produk belum dibangun |
| Isi | 14 kebutuhan fungsional, 5 nonfungsional, 5 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** SRS (14 kebutuhan fungsional) dan panduan teknis.
- **Belum:** Aplikasi dan klien.
- **Kenapa:** Audit manual harus membuktikan minat lebih dulu.
- **To do:**
  - [ ] Lakukan satu audit manual
  - [ ] Dapatkan satu klien berbayar
  - [ ] Bangun bagian pencatatan lebih dulu

## Bagian A. PRD (analis bisnis)

### Masalah

- Pemeriksaan manual tersebar di spreadsheet dan tangkapan layar.
- Laporan bulanan memakan waktu.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Data satu tempat | Semua pemeriksaan punya tanggal, mesin, dan bukti |
| Laporan cepat | Ringkasan bulanan dibuat dari data |
| Biaya kecil | Memakai paket gratis atau murah |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Manajer project | Status tiap klien | Dashboard dan tugas |
| Analis | Daftar pertanyaan | Catatan visibilitas |
| Penulis | Tugas konten | Alur konten |
| Klien | Hasil bulanan | Laporan baca |

### Lingkup

- **Versi pertama:** klien, pertanyaan, pencatatan hasil, konten, tugas, laporan.
- **Belum termasuk:** pengambilan otomatis jawaban AI, penagihan, aplikasi ponsel, dan pembuat konten sendiri.

### Aturan bisnis

1. Pengambilan otomatis yang melanggar syarat layanan tidak dilakukan.
2. Setiap hasil punya bukti dan tanggal.
3. Klien hanya melihat datanya sendiri.
4. Laporan tidak menjanjikan peringkat.

## Bagian B. SRS (analis sistem)

### Arsitektur

Aplikasi Next.js dengan Prisma dan PostgreSQL, login berbasis peran, serta penyimpanan berkas untuk bukti dan laporan.

### Alur utama

1. Tim menyusun daftar pertanyaan.
2. Tim memeriksa jawaban di beberapa mesin AI dan menyimpan bukti.
3. Konten dibuat dan diterbitkan.
4. Laporan bulanan dibagikan.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini. Tanda – berarti prioritas belum ditetapkan.

#### Akses

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-AUTH-01 | User dapat login dengan email + password atau Google OAuth | – |
| FR-AUTH-02 | Role-based access control (Admin, Team, Client) | – |
| FR-AUTH-03 | Session timeout dan logout aman | – |

#### Klien

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-CLI-01 | CRUD data klien (nama, website, industri, contact person) | – |
| FR-CLI-02 | Setiap klien punya list target prompt dan status package (Audit / Starter / Retainer) | – |
| FR-CLI-03 | Upload dokumen (brief, brand guideline) | – |

#### Pertanyaan dan visibilitas

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-PRM-01 | Input dan manage list prompt per klien | – |
| FR-PRM-02 | Catat hasil check manual: apakah brand muncul, posisi, screenshot, tanggal, engine | – |
| FR-PRM-03 | Dashboard ringkasan citation rate per klien per periode | – |

#### Konten

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-CNT-01 | Buat content item (judul, target prompt, status, assignee, deadline) | – |
| FR-CNT-02 | Status flow: Idea → Draft → Review → Published → Tracked | – |
| FR-CNT-03 | Link ke URL published content | – |

#### Laporan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-RPT-01 | Generate ringkasan bulanan (jumlah prompt tracked, citation rate, content published) | – |
| FR-RPT-02 | Export sederhana ke PDF atau shareable link | – |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Kinerja | Halaman dashboard load &lt; 3 detik pada koneksi standar Indonesia. |
| NFR-02 | Keamanan | HTTPS, password hashing (bcrypt/argon2), input validation, CSRF protection. |
| NFR-03 | Biaya | Memakai paket layanan gratis atau murah pada fase pertama |
| NFR-04 | Pemeliharaan | Kode modular, dokumentasi README, bisa di-maintain oleh 1–2 developer. |
| NFR-05 | Kapasitas | Cukup untuk 20–30 klien aktif tanpa redesign besar. |

### Data inti

| Data | Isi |
| --- | --- |
| User | peran |
| Client | merek, situs, paket |
| Prompt | pertanyaan, prioritas, status |
| VisibilityCheck | mesin, tanggal, disebut, posisi, bukti |
| ContentItem, Task | status, penanggung jawab, tenggat |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Klien membuka data klien lain | Ditolak |
| UAT-02 | Tambah klien, pertanyaan, dan hasil | Ringkasan berubah sesuai data |
| UAT-03 | Pindahkan status konten | Papan dan riwayat berubah |
| UAT-04 | Buat laporan bulanan | Jumlah pertanyaan dan tingkat sebutan sama dengan data |
| UAT-05 | Pasang di komputer pengembang baru | Berjalan dalam satu hari dari panduan |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Pemeriksaan tersebar | FR-PRM-01, FR-PRM-02 | UAT-02 |
| Laporan lama | FR-RPT-01, FR-RPT-02 | UAT-04 |
| Data klien terpisah | FR-AUTH-02 | UAT-01 |

## Bagian C. Rencana (manajer project)

### Fase

| Fase | Hasil kerja |
| --- | --- |
| 0. Audit manual | Satu audit dengan spreadsheet |
| 1. Inti | Klien, pertanyaan, hasil |
| 2. Konten dan laporan | Alur dan ekspor |
| 3. Lanjutan | Pemantauan lebih otomatis |

### Risiko

| Risiko | Dampak | Penanganan |
| --- | --- | --- |
| Jawaban AI berubah-ubah | Data tidak stabil | Ulangi pemeriksaan dan catat tanggal |
| Alat dibuat sebelum ada klien | Waktu terbuang | Mulai dari audit manual |
| Janji hasil berlebihan | Sengketa | Lingkup layanan tertulis |

### Keputusan

| Keputusan | Alasan |
| --- | --- |
| Alat internal dulu | Belum terbukti ada pembeli perangkat lunaknya |
| Pemeriksaan manual | Mematuhi syarat layanan |

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat.

Draf dibantu AI. Lingkup, prioritas, dan keputusan ditetapkan dan ditinjau oleh saya.
