# 11. Platform NILO Web2/Web3 (termasuk HERO)

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Company profile website that combines a normal website with Web3 features. Requirements document in Indonesian.

Situs NILO memperkenalkan perusahaan kepada calon klien dan menyediakan lapisan Web3 yang terpisah. Bagian publik dikerjakan lebih dulu.

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | PRD dan SRS lengkap, versi publik |
| Hasil sejauh ini | Sebagian, sedang dikerjakan |
| Tahap | Prototipe atau aplikasi |
| Isi | 37 kebutuhan fungsional, 8 nonfungsional, 8 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** SRS, prototipe interaktif, dan situs yang pernah tayang pada November 2026. Pengujian web dan pengembangan Web3 masih berjalan.
- **Belum:** Fitur on-chain yang terverifikasi dan audit keamanan.
- **Kenapa:** Situs melayani pengunjung lebih dulu; fitur Web3 menyusul setelah diuji.
- **To do:**
  - [ ] Selesaikan perbaikan situs
  - [ ] Jalankan dan catat uji pada situs asli
  - [ ] Pakai jaringan uji sampai diaudit

## Bagian A. PRD (analis bisnis)

### Masalah

- Calon klien belum punya tempat memeriksa profil dan layanan.
- Pengunjung awam bingung dengan istilah Web3.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Situs dipercaya | Produk yang belum ada diberi label "Segera" |
| Situs cepat | Halaman di bawah 2 detik |
| Web3 aman | Tidak ada fitur dana sebelum audit dan kajian hukum |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Pengunjung | Paham layanan | Beranda, layanan, kontak |
| Calon klien | Menghubungi | Formulir kontak |
| Pengguna dompet kripto | Masuk tanpa kata sandi | Koneksi dompet |
| Admin | Memperbarui isi | CMS |

### Lingkup

- **Versi pertama:** beranda, tentang, layanan, blog, kontak, dan pratinjau koneksi dompet.

### Aturan bisnis

1. Situs tidak menyimpan kunci pribadi pengguna.
2. Semua transaksi dikonfirmasi pengguna di dompetnya.
3. Kontrak pintar diaudit sebelum jaringan utama.
4. Identitas visual dibuat sendiri; situs lain hanya acuan pola fungsi.

## Bagian B. SRS (analis sistem)

### Arsitektur

Web React dan TypeScript, API Node.js, PostgreSQL, dan CMS. Lapisan Web3 terpisah dan memakai jaringan uji.

### Alur utama

1. Pengunjung membuka beranda dan layanan.
2. Pengunjung mengirim formulir kontak.
3. Pengguna Web3 menghubungkan dompet dan menandatangani pesan masuk.
4. Bila jaringan salah, sistem menawarkan pindah jaringan.
5. Dompet terputus, halaman publik tetap berfungsi.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini. Tanda – berarti prioritas belum ditetapkan.

#### Situs NILO v1.0

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-001 | Tombol Connect Wallet: Tombol "Connect Wallet" muncul di navbar kanan atas; Klik tombol → muncul modal RainbowKit dengan pilihan wallet; Support wallet: MetaMask, Coinbase Wallet, WalletConnect | – |
| FR-002 | SIWE (Sign-In With Ethereum): Setelah wallet connect, user diminta tanda tangan pesan di wallet mereka; Ini seperti "verifikasi bahwa kamu memang pemilik wallet ini"; Server generate nonce (kode acak sekali pakai, expired 10 menit) | – |
| FR-003 | Network Switching: Jika user di jaringan salah (Ethereum mainnet, Polygon, dll); Muncul banner: "Kamu perlu pindah ke Base L2 untuk fitur ini"; Tombol "Switch Network" → auto-switch via Wagmi | – |
| FR-004 | Disamarkan: rincian internal perusahaan | – |
| FR-005 | Disamarkan: rincian internal perusahaan | – |
| FR-006 | Disamarkan: rincian internal perusahaan | – |
| FR-007 | Disamarkan: rincian internal perusahaan | – |
| FR-008 | Disamarkan: rincian internal perusahaan | – |
| FR-009 | Disamarkan: rincian internal perusahaan | – |
| FR-010 | Disamarkan: rincian internal perusahaan | – |
| FR-011 | Disamarkan: rincian internal perusahaan | – |
| FR-012 | Disamarkan: rincian internal perusahaan | – |
| FR-013 | Disamarkan: rincian internal perusahaan | – |
| FR-014 | Disamarkan: rincian internal perusahaan | – |
| FR-015 | Disamarkan: rincian internal perusahaan | – |
| FR-016 | Disamarkan: rincian internal perusahaan | – |
| FR-017 | Disamarkan: rincian internal perusahaan | – |
| FR-018 | Homepage: Hero section: animasi headline + tagline + tombol CTA; Counter real-time: total proyek, klien, TVL pool (data dari on-chain); Preview layanan (3-4 kartu layanan unggulan) | – |
| FR-019 | Halaman Tentang Kami: Profil perusahaan, nilai-nilai, dan cerita founding; Profil tim dengan foto, nama, role, dan link sosial; Timeline pencapaian perusahaan (dikelola via CMS) | – |
| FR-020 | Disamarkan: rincian internal perusahaan | – |
| FR-021 | Blog & Insights: Artikel dikelola via Sanity.io CMS (antarmuka ramah newbie); Kategori: Tech, Web3, AI, Workflow, Case Study; Fitur: search, filter kategori, estimasi waktu baca, penulis | – |
| FR-022 | Halaman Kontak: Form Web2 standar: nama, email, pesan, budget; Alternatif: tombol "Ajukan On-Chain" untuk wallet user (redirect ke NILO Request); Link sosial: GitHub, LinkedIn, Twitter/X, Discord, Telegram | – |

#### Pengembangan Web3 lanjutan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-W3-01 | Disamarkan: rincian internal perusahaan | M |
| FR-W3-02 | Disamarkan: rincian internal perusahaan | M |
| FR-W3-03 | Disamarkan: rincian internal perusahaan | M |
| FR-W3-04 | Disamarkan: rincian internal perusahaan | M |
| FR-W3-05 | Disamarkan: rincian internal perusahaan | S |
| FR-W3-06 | Disamarkan: rincian internal perusahaan | M |
| FR-W3-07 | Disamarkan: rincian internal perusahaan | M |
| FR-W3-08 | Disamarkan: rincian internal perusahaan | S |
| FR-W3-09 | Disamarkan: rincian internal perusahaan | S |
| FR-W3-10 | Disamarkan: rincian internal perusahaan | S |
| FR-W3-11 | Disamarkan: rincian internal perusahaan | M |
| FR-W3-12 | Disamarkan: rincian internal perusahaan | S |

#### Halaman perusahaan dan bantuan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-W2-01 | Halaman Company (About, Careers, Blog, Brand Assets) dikelola lewat CMS headless agar non-engineer dapat update konten | S |
| FR-W2-02 | Help Center mendukung pencarian full-text dan kategori artikel | S |
| FR-W2-03 | Bug Bounty page terhubung ke form submission terenkripsi/tervalidasi anti-spam | C |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Kinerja | Halaman di bawah 2 detik; API di bawah 200 ms untuk 95% permintaan |
| NFR-02 | Ketersediaan | 99,9% untuk halaman publik |
| NFR-03 | Kapasitas | 1.000 pengguna bersamaan |
| NFR-04 | Keamanan | Kode masuk sekali pakai 10 menit, batas permintaan, validasi masukan |
| NFR-05 | Kontrak pintar | Audit, jeda darurat, dan persetujuan banyak pihak |
| NFR-06 | Keandalan jaringan | Minimal dua penyedia RPC dengan pengalihan otomatis |
| NFR-07 | Transparansi | Semua biaya tampil sebelum konfirmasi |
| NFR-08 | Pemeliharaan | Cakupan uji minimal 80% kontrak dan 70% komponen |

### Data inti

| Data | Isi |
| --- | --- |
| Halaman, Artikel, Tim | isi dan status terbit |
| KontakMasuk | nama, email, kebutuhan |
| WalletSession | alamat, jaringan, masa berlaku |
| ServiceRequest, Badge | status dan bukti kerja |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Buka semua halaman publik tanpa dompet | Tampil lengkap di ponsel dan desktop |
| UAT-02 | Kirim formulir kontak kosong | Ditolak dengan pesan jelas |
| UAT-03 | Hubungkan dompet di jaringan salah | Muncul tawaran pindah jaringan |
| UAT-04 | Pakai ulang kode masuk yang sudah terpakai | Ditolak |
| UAT-05 | Putuskan dompet | Kembali ke tampilan publik tanpa galat |
| UAT-06 | Periksa daftar produk | Produk belum ada berlabel "Segera" |
| UAT-07 | Disamarkan: rincian internal perusahaan | Disamarkan: rincian internal perusahaan |
| UAT-08 | Satu penyedia RPC mati | Data tetap terbaca lewat penyedia kedua |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Klien butuh profil | FR-018 sampai FR-022 | UAT-01, UAT-02 |
| Awam bingung Web3 | FR-001, FR-003 | UAT-03, UAT-05 |

## Bagian C. Rencana (manajer project)

### Fase

| Fase | Hasil kerja |
| --- | --- |
| 1. Situs publik | Semua halaman Web2 |
| 2. Dompet | Koneksi dan masuk di jaringan uji |
| 3. Fitur dana | Hanya bila dibutuhkan |
| 4. Jaringan utama | Rilis terbatas |

### Risiko

| Risiko | Dampak | Penanganan |
| --- | --- | --- |
| Celah kontrak pintar | Dana hilang | Audit dan jeda darurat |
| Tim pemula butuh waktu lebih lama | Jadwal mundur | Modul kecil dan pustaka teruji |

### Keputusan

| Keputusan | Alasan |
| --- | --- |
| Web2 didahulukan | Lebih dekat dengan kebutuhan calon klien |

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat. Sebanyak 27 kebutuhan disamarkan.

Draf dibantu AI. Lingkup, prioritas, dan keputusan ditetapkan dan ditinjau oleh saya.
