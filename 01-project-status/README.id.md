# Project: yang terlaksana, yang belum, dan langkah berikutnya

[English version](README.md) · [Dokumen PRD dan SRS](../02-prd-srs/README.id.md) · [Halaman utama](../README.id.md)

Ini 18 inisiatif yang saya kerjakan di NILO sebagai Lead Project Manager. **Belum ada yang punya pelanggan berbayar.** Status per 31 Desember 2026.

## Ringkasan

| Tahap | Jumlah |
| --- | --- |
| Prototipe atau aplikasi | 5 |
| Kebutuhan siap, produk belum dibangun | 6 |
| Blueprint atau mockup | 3 |
| Kajian atau konsep | 4 |

"Sebagian" berarti analisis atau prototipenya selesai, tetapi produknya belum terbukti di pasar.

| No | Project | Tahap | Hasil sejauh ini |
| --- | --- | --- | --- |
| 1 | [NILOTrace EUDR](../02-prd-srs/01-nilotrace-eudr.id.md) | Prototipe atau aplikasi | Sebagian |
| 2 | [NILO Field Services](../02-prd-srs/02-nilo-field-services.id.md) | Blueprint atau mockup | Belum |
| 3 | [NILO Monitor](../02-prd-srs/03-nilo-monitor.id.md) | Blueprint atau mockup | Belum |
| 4 | [AI Life Assistant Orchestra](../02-prd-srs/04-ai-life-assistant-orchestra.id.md) | Prototipe atau aplikasi | Sebagian |
| 5 | [Orchestrator AI-Native](../02-prd-srs/05-orchestrator-ai-native.id.md) | Kebutuhan siap, produk belum dibangun | Sebagian |
| 6 | [Solo Orchestra](../02-prd-srs/06-solo-orchestra.id.md) | Blueprint atau mockup | Belum |
| 7 | [LoopSampah](../02-prd-srs/07-loopsampah.id.md) | Kebutuhan siap, produk belum dibangun | Sebagian |
| 8 | [FitTap (ERP gym)](../02-prd-srs/08-fittap-erp-gym.id.md) | Prototipe atau aplikasi | Sebagian |
| 9 | [Olagon AI Gateway](../02-prd-srs/09-olagon-ai-gateway.id.md) | Kebutuhan siap, produk belum dibangun | Ditahan |
| 10 | [Distributor e-Meterai](../02-prd-srs/10-distributor-e-meterai.id.md) | Kebutuhan siap, produk belum dibangun | Ditahan |
| 11 | [Platform NILO Web2/Web3 (termasuk HERO)](../02-prd-srs/11-nilo-web2-web3.id.md) | Prototipe atau aplikasi | Sebagian, sedang dikerjakan |
| 12 | [Kelola Homestay](../02-prd-srs/12-kelola-homestay.id.md) | Prototipe atau aplikasi | Sebagian |
| 13 | [Quant Trading](../02-prd-srs/13-quant-trading.id.md) | Kajian atau konsep | Tahap belajar |
| 14 | [Prop Firm](../02-prd-srs/14-prop-firm.id.md) | Kajian atau konsep | Ditahan |
| 15 | [Mesin Penjualan Produk Digital](../02-prd-srs/15-mesin-penjualan-produk-digital.id.md) | Kebutuhan siap, produk belum dibangun | Sebagian, sedang dikerjakan |
| 16 | [SaaS GEO](../02-prd-srs/16-saas-geo.id.md) | Kebutuhan siap, produk belum dibangun | Sebagian |
| 17 | [Payment Web3 B2B](../02-prd-srs/17-payment-web3-b2b.id.md) | Kajian atau konsep | Ditahan |
| 18 | [NILO Agri Suite (FarmCloud, FarmRetail, Trade, Pay)](../02-prd-srs/18-nilo-agri-suite.id.md) | Kajian atau konsep | Belum |

## Rincian

### 1. NILOTrace EUDR

[Baca PRD dan SRS](../02-prd-srs/01-nilotrace-eudr.id.md)

- **Apa:** Platform ketertelusuran yang membantu eksportir membuktikan asal lahan sesuai regulasi deforestasi Uni Eropa (EUDR).
- **Terlaksana:** PRD dan SRS (126 kebutuhan fungsional, 23 skenario uji), mockup layar, dan formulir survei yang bisa dicoba.
- **Belum:** Platformnya sendiri, uji coba, dan klien.
- **Kenapa:** Penyiapan data didahulukan, dan platform menyusul setelah permintaannya terbukti.
- **To do:**
  - [ ] Periksa data contoh satu eksportir
  - [ ] Cek ulang jadwal EUDR terbaru
  - [ ] Bangun platform hanya setelah permintaan berulang

### 2. NILO Field Services

[Baca PRD dan SRS](../02-prd-srs/02-nilo-field-services.id.md)

- **Apa:** Jasa pemetaan lahan dengan surveyor lapangan dan pemeriksaan mutu data.
- **Terlaksana:** Model layanan, dan mockup order kerja dengan data contoh.
- **Belum:** Tim surveyor, pekerjaan lapangan, dan klien berbayar.
- **Kenapa:** Permintaan harus terbukti sebelum membentuk tim lapangan.
- **To do:**
  - [ ] Cari satu uji coba berbayar
  - [ ] Uji formulir survei di lapangan
  - [ ] Ukur jumlah plot nyata per hari

### 3. NILO Monitor

[Baca PRD dan SRS](../02-prd-srs/03-nilo-monitor.id.md)

- **Apa:** Langganan yang memantau plot terpetakan dari kemungkinan deforestasi.
- **Terlaksana:** Model layanan, dan mockup pemeriksaan peringatan dengan data contoh.
- **Belum:** Peringatan yang berjalan, sambungan data satelit, dan pelanggan.
- **Kenapa:** Membutuhkan plot terpetakan dari dua project di atas.
- **To do:**
  - [ ] Kumpulkan plot nyata pertama
  - [ ] Uji peringatan di area kecil
  - [ ] Hitung peringatan yang keliru

### 4. AI Life Assistant Orchestra

[Baca PRD dan SRS](../02-prd-srs/04-ai-life-assistant-orchestra.id.md)

- **Apa:** Asisten untuk rencana, kebiasaan, dan evaluasi diri berkala.
- **Terlaksana:** SRS (86 kebutuhan fungsional, 21 skenario uji), prototipe web, dan uji otomatis yang tercatat lulus pada Desember 2026.
- **Belum:** Rilis umum dan pengguna nyata.
- **Kenapa:** Rilis umum menunggu produk digital yang lebih sederhana terbukti diminati.
- **To do:**
  - [ ] Selesaikan uji terima
  - [ ] Coba dengan kelompok kecil
  - [ ] Putuskan setelah hasil penjualan produk pertama

### 5. Orchestrator AI-Native

[Baca PRD dan SRS](../02-prd-srs/05-orchestrator-ai-native.id.md)

- **Apa:** Sistem internal agar tim kecil mengarahkan agen AI, dengan persetujuan manusia untuk tindakan berisiko.
- **Terlaksana:** SRS (59 kebutuhan fungsional, 20 nonfungsional, 12 skenario uji) dan blueprint alur kerja.
- **Belum:** Sistem yang berjalan.
- **Kenapa:** Tim inti kecil, jadi alat yang sudah ada dipakai lebih dulu.
- **To do:**
  - [ ] Pilih satu alur kerja nyata
  - [ ] Sambungkan tugas, persetujuan, dan catatan biaya
  - [ ] Ukur waktu yang dihemat selama 30 hari

### 6. Solo Orchestra

[Baca PRD dan SRS](../02-prd-srs/06-solo-orchestra.id.md)

- **Apa:** Paket operasional berbantuan AI untuk pendiri tunggal dan agensi kecil.
- **Terlaksana:** Blueprint produk dan desain halaman jual.
- **Belum:** Pemasangan komponen, pengujian, dan pelanggan.
- **Kenapa:** Minat pasar harus terbukti sebelum dibangun.
- **To do:**
  - [ ] Wawancara 10 calon pelanggan
  - [ ] Pilih satu segmen
  - [ ] Jalankan satu uji coba dengan catatan biaya

### 7. LoopSampah

[Baca PRD dan SRS](../02-prd-srs/07-loopsampah.id.md)

- **Apa:** Bank sampah digital dan pasar limbah nonorganik.
- **Terlaksana:** PRD, SRS (16 kebutuhan fungsional), dan Business Model Canvas.
- **Belum:** Aplikasi dan mitra bank sampah.
- **Kenapa:** Lokasi uji coba dan mitra belum pasti.
- **To do:**
  - [ ] Tetapkan satu lokasi uji coba
  - [ ] Amati kerja harian bank sampah
  - [ ] Bangun pencatatan setoran dan saldo lebih dulu

### 8. FitTap (ERP gym)

[Baca PRD dan SRS](../02-prd-srs/08-fittap-erp-gym.id.md)

- **Apa:** Keanggotaan, pembayaran, dan check-in kartu untuk gym kecil.
- **Terlaksana:** SRS (18 kebutuhan fungsional) dan demo web.
- **Belum:** Uji dengan kartu dan alat baca asli, serta mitra gym.
- **Kenapa:** Hasil uji perangkat menentukan apakah ide ini layak.
- **To do:**
  - [ ] Beli satu alat baca dan uji 20 kartu
  - [ ] Tinjau kalimat persetujuan data
  - [ ] Uji coba di satu gym

### 9. Olagon AI Gateway

[Baca PRD dan SRS](../02-prd-srs/09-olagon-ai-gateway.id.md)

- **Apa:** Satu kunci API untuk beberapa model AI dengan kredit prabayar rupiah.
- **Terlaksana:** Rancangan usaha dan kebutuhan (20 kebutuhan fungsional).
- **Belum:** Layanan umum yang terverifikasi dan pelanggan.
- **Kenapa:** Produk lain didahulukan.
- **To do:**
  - [ ] Selesaikan tinjauan internal
  - [ ] Uji ketepatan tagihan
  - [ ] Putuskan lanjut atau berhenti

### 10. Distributor e-Meterai

[Baca PRD dan SRS](../02-prd-srs/10-distributor-e-meterai.id.md)

- **Apa:** Portal pembelian dan pembubuhan meterai elektronik untuk dokumen digital.
- **Terlaksana:** SRS (34 kebutuhan fungsional).
- **Belum:** Aplikasi.
- **Kenapa:** Produk lain didahulukan.
- **To do:**
  - [ ] Selesaikan tinjauan internal
  - [ ] Wawancara calon pembeli
  - [ ] Putuskan lanjut atau berhenti

### 11. Platform NILO Web2/Web3 (termasuk HERO)

[Baca PRD dan SRS](../02-prd-srs/11-nilo-web2-web3.id.md)

- **Apa:** Situs profil perusahaan yang menggabungkan web biasa dengan fitur Web3.
- **Terlaksana:** SRS, prototipe interaktif, dan situs yang pernah tayang pada November 2026. Pengujian web dan pengembangan Web3 masih berjalan.
- **Belum:** Fitur on-chain yang terverifikasi dan audit keamanan.
- **Kenapa:** Situs melayani pengunjung lebih dulu; fitur Web3 menyusul setelah diuji.
- **To do:**
  - [ ] Selesaikan perbaikan situs
  - [ ] Jalankan dan catat uji pada situs asli
  - [ ] Pakai jaringan uji sampai diaudit

### 12. Kelola Homestay

[Baca PRD dan SRS](../02-prd-srs/12-kelola-homestay.id.md)

- **Apa:** Reservasi, tamu, kamar, dan keuangan dalam satu halaman.
- **Terlaksana:** Aplikasi web berjalan dengan data contoh, serta PRD dan SRS (20 kebutuhan).
- **Belum:** Pelaksanaan uji terima dan homestay yang memakainya.
- **Kenapa:** Butuh akun pengguna dan aturan data tamu sebelum dipakai nyata.
- **To do:**
  - [ ] Jalankan tujuh skenario uji
  - [ ] Tambah peran pemilik dan staf
  - [ ] Coba di satu homestay selama 30 hari

### 13. Quant Trading

[Baca PRD dan SRS](../02-prd-srs/13-quant-trading.id.md)

- **Apa:** Belajar trading berbasis aturan, dari data sampai backtest.
- **Terlaksana:** Rencana belajar, catatan materi, dan latihan backtest.
- **Belum:** Strategi yang terbukti pada data baru dan hasil nyata yang terverifikasi.
- **Kenapa:** Ini pembelajaran jangka panjang, bukan sumber pendapatan saat ini.
- **To do:**
  - [ ] Uji satu strategi beserta biayanya
  - [ ] Periksa pada data yang belum pernah dipakai
  - [ ] Simulasi tanpa uang nyata selama tiga bulan

### 14. Prop Firm

[Baca PRD dan SRS](../02-prd-srs/14-prop-firm.id.md)

- **Apa:** Kajian usaha yang mendanai trader yang lulus evaluasi.
- **Terlaksana:** Kajian awal serta draf pertama PRD dan SRS.
- **Belum:** Produk.
- **Kenapa:** Hanya kajian. Tidak ada yang ditawarkan ke umum.
- **To do:**
  - [ ] Selesaikan tinjauan internal
  - [ ] Putuskan lanjut atau berhenti

### 15. Mesin Penjualan Produk Digital

[Baca PRD dan SRS](../02-prd-srs/15-mesin-penjualan-produk-digital.id.md)

- **Apa:** Alur dari konten sampai pembayaran, lengkap dengan sasaran dan ukuran.
- **Terlaksana:** SRS (43 kebutuhan fungsional), naskah penjualan, dan konten media sosial yang sudah tayang.
- **Belum:** Pencatatan calon pembeli, dashboard, dan penjualan pertama.
- **Kenapa:** Produk pertama harus siap sebelum alat penjualan dibangun.
- **To do:**
  - [ ] Jual produk pertama ke jaringan kecil
  - [ ] Catat calon pembeli di spreadsheet
  - [ ] Otomatiskan yang berulang saja

### 16. SaaS GEO

[Baca PRD dan SRS](../02-prd-srs/16-saas-geo.id.md)

- **Apa:** Alat untuk memeriksa apakah asisten AI menyebut sebuah merek (Generative Engine Optimization).
- **Terlaksana:** SRS (14 kebutuhan fungsional) dan panduan teknis.
- **Belum:** Aplikasi dan klien.
- **Kenapa:** Audit manual harus membuktikan minat lebih dulu.
- **To do:**
  - [ ] Lakukan satu audit manual
  - [ ] Dapatkan satu klien berbayar
  - [ ] Bangun bagian pencatatan lebih dulu

### 17. Payment Web3 B2B

[Baca PRD dan SRS](../02-prd-srs/17-payment-web3-b2b.id.md)

- **Apa:** Gagasan pembayaran antarbisnis memakai stablecoin.
- **Terlaksana:** Konsep awal serta draf pertama PRD dan SRS.
- **Belum:** Produk.
- **Kenapa:** Hanya kajian. Tidak ada yang ditawarkan ke umum.
- **To do:**
  - [ ] Selesaikan tinjauan internal
  - [ ] Putuskan lanjut atau berhenti

### 18. NILO Agri Suite (FarmCloud, FarmRetail, Trade, Pay)

[Baca PRD dan SRS](../02-prd-srs/18-nilo-agri-suite.id.md)

- **Apa:** Gagasan rangkaian alat usaha tani dalam empat bagian.
- **Terlaksana:** Konsep serta draf pertama PRD dan SRS.
- **Belum:** Validasi pengguna dan prototipe.
- **Kenapa:** Produk lain didahulukan.
- **To do:**
  - [ ] Uraikan masalah satu kelompok tani
  - [ ] Pilih satu dari empat bagian
  - [ ] Periksa draf bersama pengguna

## Pelajaran

Delapan belas inisiatif terlalu banyak untuk tim inti yang kecil. Sekarang satu produk digital didahulukan. Yang lain menunggu syarat yang jelas.

Harga, modal, nama mitra, kode sumber, dan repositori privat adalah rahasia perusahaan dan tidak dimuat.
