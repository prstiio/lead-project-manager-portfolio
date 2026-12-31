# 01. NILOTrace EUDR

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Traceability platform that helps exporters prove land origin under the EU deforestation regulation (EUDR). Requirements document in Indonesian.

NILOTrace membantu eksportir menyiapkan bukti asal lahan sesuai regulasi deforestasi Uni Eropa (EUDR).

![Mockup NILOTrace dengan data contoh](../04-images/01-nilotrace.png)

*Mockup NILOTrace dengan data contoh.*

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | PRD dan SRS lengkap, versi publik |
| Hasil sejauh ini | Sebagian |
| Tahap | Prototipe atau aplikasi |
| Isi | 126 kebutuhan fungsional, 15 nonfungsional, 23 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** PRD dan SRS (126 kebutuhan fungsional, 23 skenario uji), mockup layar, dan formulir survei yang bisa dicoba.
- **Belum:** Platformnya sendiri, uji coba, dan klien.
- **Kenapa:** Penyiapan data didahulukan, dan platform menyusul setelah permintaannya terbukti.
- **To do:**
  - [ ] Periksa data contoh satu eksportir
  - [ ] Cek ulang jadwal EUDR terbaru
  - [ ] Bangun platform hanya setelah permintaan berulang

## Bagian A. PRD (analis bisnis)

### Masalah

- Regulasi ditulis untuk ahli hukum, sedangkan pengembang butuh aturan yang bisa diuji.
- Data petani dan kebun tersebar, formatnya beragam, dan sering kurang presisi.
- Barang patuh dan tidak patuh mudah tercampur di gudang.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Data kebun siap dipakai pembeli | Minimal 95% plot lolos validasi saat serah terima |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Eksportir atau agregator | Bukti asal yang diterima pembeli | Paket data per lot |
| Petugas lapangan | Mencatat kebun tanpa internet | Formulir dan aplikasi lapangan |
| Petugas kepatuhan | Menilai risiko dan legalitas | Ruang kerja uji tuntas |
| Pembeli Uni Eropa | Memeriksa asal barang | GeoJSON dan portal baca |

### Lingkup

- **Versi pertama:** validasi data plot, daftar perbaikan, penautan plot ke lot, paket data per lot, formulir survei.
- **Belum termasuk:** pengajuan pernyataan langsung ke sistem Uni Eropa, analitik satelit buatan sendiri, dan akun klien.

### Aturan bisnis

1. Plot di atas 4 hektare, selain ternak, wajib berupa poligon.
2. Koordinat minimal 6 angka desimal dengan acuan WGS84.
3. Lot patuh tidak boleh digabung dengan lot tidak patuh.
4. Pembelian yang melebihi taksiran panen kebun diberi peringatan atau ditahan.
5. Sistem hanya menandai risiko. Keputusan akhir ditandatangani manusia yang berwenang.
6. Persetujuan petani dicatat sebelum data pribadi dan lokasi diambil.

## Bagian B. SRS (analis sistem)

### Arsitektur

Aplikasi web dan aplikasi lapangan yang bisa dipakai tanpa internet memanggil satu API. Data disimpan di PostgreSQL dengan PostGIS, dan tiap klien terpisah lewat row-level security. Analisis peta berjalan di pekerja Python terpisah melalui antrean.

### Alur utama

1. Kualifikasi calon klien dan audit sampel data.
2. Impor data, validasi geometri, lalu buat daftar perbaikan.
3. Klien memperbaiki data dan sistem memvalidasi ulang.
4. Plot yang lolos ditautkan ke lot.
5. Petugas menilai risiko dan legalitas, lalu pemeriksa kedua menyetujui.
6. Sistem membuat paket bukti dan menyimpan versinya.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Tenant dan identitas

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-TEN-01 | Sistem mendukung multi-tenant dengan isolasi data per tenant (row-level security). | M |
| FR-TEN-02 | Registrasi tenant, verifikasi email, pemilihan paket langganan. | M |
| FR-TEN-03 | RBAC; peran kustom dapat dibuat tenant_admin. | M |
| FR-TEN-04 | Autentikasi email+password, Multi-Factor Authentication (TOTP), dan SSO (SAML/OIDC) untuk Enterprise. | M (SSO: S) |
| FR-TEN-05 | Pembatasan akses berbasis wilayah (field_agent hanya melihat desa/area tugas). | M |
| FR-TEN-06 | Audit log tak dapat diubah untuk setiap create/update/delete/approve/export. | M |
| FR-TEN-07 | Disamarkan: rincian internal perusahaan | S |

#### Pemasok

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-SUP-01 | CRUD entitas pemasok: petani perorangan, kelompok tani, koperasi, pengepul, perkebunan, pemasok perusahaan. | M |
| FR-SUP-02 | Atribut petani: nama, NIK (terenkripsi), jenis kelamin, alamat, desa/kecamatan/kabupaten/provinsi (kode Kemendagri), telepon, foto, keanggotaan koperasi. | M |
| FR-SUP-03 | Hierarki pemasok (petani → kelompok → koperasi → eksportir) dengan relasi banyak-ke-banyak. | M |
| FR-SUP-04 | Pencatatan persetujuan (consent) penggunaan & pembagian data pribadi, termasuk pembagian ke pembeli Uni Eropa. | M |
| FR-SUP-05 | Deteksi duplikasi petani (NIK, nama + desa + tanggal lahir). | M |
| FR-SUP-06 | Impor massal dari Excel/CSV dengan template dan laporan error per baris. | M |
| FR-SUP-07 | Status pemasok: aktif, ditangguhkan, diblokir (dengan alasan). | M |

#### Plot dan peta

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-PLT-01 | Setiap plot memiliki: ID unik, pemilik/pengelola, komoditas, geometri (Point/Polygon/MultiPolygon), luas (ha, dihitung otomatis secara geodesik), tahun tanam, status kepemilikan, sumber data, akurasi GPS. | M |
| FR-PLT-02 | Input geometri melalui: (a) GPS walk mobile, (b) gambar di peta web, (c) impor GeoJSON/KML/KMZ/Shapefile/CSV lat-long. | M |
| FR-PLT-03 | Validasi geometri otomatis: presisi ≥ 6 desimal, CRS WGS84, poligon tertutup, tidak self-intersecting, minimal 3 titik unik, orientasi ring sesuai RFC 7946, tidak berada di laut/badan air, berada di dalam batas negara yang dinyatakan. | M |
| FR-PLT-04 | Aturan EUDR: plot non-sapi dengan luas > 4 ha wajib poligon; sistem memblokir status "EUDR-eligible" untuk plot > 4 ha berupa titik. Plot berupa titik tanpa luas diberi peringatan (EUDR Information System memberi default 4 ha). | M |
| FR-PLT-05 | Disamarkan: rincian internal perusahaan | M |
| FR-PLT-06 | Disamarkan: rincian internal perusahaan | M |
| FR-PLT-07 | Riwayat versi geometri; setiap perubahan butuh alasan dan tercatat di audit log. | M |
| FR-PLT-08 | Peta interaktif: basemap satelit, layer plot berwarna per status, filter, cluster, pencarian. | M |
| FR-PLT-09 | Status plot: DRAFT → VALIDATED → ANALYZED → APPROVED / NEEDS_REVIEW / REJECTED. | M |
| FR-PLT-10 | Perbaikan geometri semi-otomatis (snap, simplify dengan batas toleransi, hapus spike). | S |

#### Aplikasi lapangan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-MOB-01 | Operasi offline penuh: registrasi petani, plot, dokumen, survei, pembelian. | M |
| FR-MOB-02 | GPS walk dengan indikator akurasi real-time, pause/resume, minimum interval titik, penolakan titik akurasi buruk (> ambang). | M |
| FR-MOB-03 | Penyimpanan peta offline (tile basemap per area tugas). | M |
| FR-MOB-04 | Foto bergeotag + timestamp untuk plot, dokumen, dan petani. | M |
| FR-MOB-05 | Kuesioner dinamis (legalitas, FPIC, tenaga kerja, praktik budidaya) yang dikonfigurasi dari web. | M |
| FR-MOB-06 | Sinkronisasi dua arah dengan resolusi konflik (last-writer-wins + antrean review untuk konflik geometri). | M |
| FR-MOB-07 | Tanda tangan digital/cap jempol petani untuk consent. | S |
| FR-MOB-08 | Cetak/scan kartu QR petani untuk identifikasi cepat saat pembelian. | S |

#### Analisis deforestasi

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-DEF-01 | Analisis otomatis setiap plot VALIDATED (asinkron via antrean). | M |
| FR-DEF-02 | Overlay terhadap baseline hutan per 31 Desember 2020 (JRC GFC 2020 sebagai default; dapat ditambah peta nasional). Hitung % luas plot yang merupakan hutan pada 2020. | M |
| FR-DEF-03 | Overlay kehilangan tutupan pohon setelah 31 Desember 2020 (Hansen GFC tahunan) dan alert mendekati real-time (RADD/GLAD). Hitung luas & % kehilangan. | M |
| FR-DEF-04 | Overlay kawasan hutan negara, kawasan konservasi/WDPA, lahan gambut, dan wilayah adat (bila dataset tersedia) untuk sinyal risiko legalitas. | M |
| FR-DEF-05 | Disamarkan: rincian internal perusahaan | M |
| FR-DEF-06 | Disamarkan: rincian internal perusahaan | M |
| FR-DEF-07 | Penampil citra sebelum/sesudah (Sentinel-2 komposit 2020 vs terbaru) dengan slider swipe. | M |
| FR-DEF-08 | Review manual: compliance officer dapat menimpa hasil (override) dengan justifikasi & lampiran bukti (mis. tanaman agroforestri, bukan deforestasi). | M |
| FR-DEF-09 | Disamarkan: rincian internal perusahaan | S |
| FR-DEF-10 | Monitoring berkala (mingguan/bulanan) seluruh plot aktif; notifikasi bila alert baru muncul. | S |
| FR-DEF-11 | Disamarkan: rincian internal perusahaan | C |

#### Legalitas

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-LEG-01 | Checklist legalitas per plot/pemasok berdasarkan 8 kategori hukum negara produsen (Pasal 2(40) EUDR): (1) hak penggunaan lahan, (2) perlindungan lingkungan, (3) aturan kehutanan termasuk pemanenan kayu, (4) hak pihak ketiga, (5) hak tenaga kerja, (6) hak asasi manusia, (7) FPIC masyarakat adat, (8) pajak, antikorupsi, perdagangan & kepabeanan. | M |
| FR-LEG-02 | Pustaka jenis dokumen Indonesia yang dapat dikonfigurasi: SHM, SKT/Surat Keterangan Tanah, Girik, HGU, STDB, SPPL/izin lingkungan, IUP, SVLK/V-Legal, sertifikat ISPO/RSPO, NPWP, NIB, dsb. | M |
| FR-LEG-03 | Unggah dokumen (PDF/JPG) dengan metadata: nomor, penerbit, tanggal terbit, kedaluwarsa, plot/pemasok terkait. | M |
| FR-LEG-04 | Notifikasi dokumen akan kedaluwarsa (60/30/7 hari). | M |
| FR-LEG-05 | Skor kelengkapan legalitas per plot dan per shipment. | M |
| FR-LEG-06 | OCR + ekstraksi field otomatis dari dokumen. | C |

#### Pembelian dan lot

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-PRC-01 | Pencatatan transaksi pembelian: tanggal, pemasok, plot asal (wajib, satu atau lebih), komoditas, bentuk produk (cherry, gabah, biji kering, TBS, lateks, log), kuantitas, harga, kualitas, titik pembelian. | M |
| FR-PRC-02 | Disamarkan: rincian internal perusahaan | M |
| FR-PRC-03 | Pembelian hanya dari plot APPROVED yang diberi flag lot EUDR_ELIGIBLE; pembelian lain tercatat sebagai NON_EUDR. | M |
| FR-PRC-04 | Generasi ID lot unik + label QR/barcode. | M |
| FR-PRC-05 | Tanda terima digital untuk petani (cetak/SMS/WhatsApp). | S |
| FR-PRC-06 | Pembelian dari pengepul/pemasok perantara dengan daftar plot kontributor. | M |

#### Gudang

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-INV-01 | Master gudang/lokasi/bin. | M |
| FR-INV-02 | Penerimaan lot (goods receipt), transfer antar gudang, penyesuaian stok dengan alasan. | M |
| FR-INV-03 | Segregasi: sistem mencegah penggabungan lot EUDR_ELIGIBLE dengan NON_EUDR atau tanpa asal. Model mass balance tidak diterima untuk status EUDR. | M |
| FR-INV-04 | Penggabungan (merge) & pemecahan (split) lot dengan pewarisan daftar plot proporsional. | M |
| FR-INV-05 | Saldo stok real-time per lot, gudang, status EUDR. | M |
| FR-INV-06 | Pelacakan susut (shrinkage) dan toleransi. | S |

#### Pengolahan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-PRO-01 | Order pengolahan: input lot → output produk dengan rasio konversi (mis. cherry→green bean, TBS→CPO+PKO, biji kakao→nib/pasta, log→kayu gergajian). | M |
| FR-PRO-02 | Pewarisan plot asal dari input ke output (forward & backward traceability). | M |
| FR-PRO-03 | Validasi yield: output di luar rentang rasio wajar → peringatan. | M |
| FR-PRO-04 | Pemetaan produk ke HS code Annex I EUDR. | M |

#### Penjualan dan pengiriman

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-SHP-01 | Master pembeli (termasuk importir Uni Eropa: nama, alamat, EORI number, email). | M |
| FR-SHP-02 | Kontrak penjualan & shipment: lot yang dialokasikan, HS code, deskripsi produk (termasuk nama ilmiah untuk kayu), kuantitas (massa bersih, volume, unit), negara produksi, kontainer, B/L, tanggal. | M |
| FR-SHP-03 | Agregasi otomatis seluruh plot kontributor dan periode produksi untuk shipment. | M |
| FR-SHP-04 | Blokir finalisasi shipment ke Uni Eropa bila ada lot tanpa asal plot, plot REJECTED/HIGH belum dimitigasi, atau legalitas tidak lengkap. | M |
| FR-SHP-05 | Penyimpanan nomor referensi DDS dan nomor verifikasi dari operator hilir/hulu (Downstream operator wajib menyimpan nomor referensi pertama). | M |

#### Uji tuntas

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-DDW-01 | Workspace per shipment/batch dengan tiga tahap: Informasi (Pasal 9), Penilaian Risiko (Pasal 10), Mitigasi (Pasal 11). | M |
| FR-DDW-02 | Checklist Pasal 9 otomatis terisi dari data ERP: deskripsi & HS code, kuantitas, negara produksi, geolokasi semua plot, tanggal/rentang produksi, pemasok, pembeli, bukti bebas deforestasi, bukti legalitas. | M |
| FR-DDW-03 | Disamarkan: rincian internal perusahaan | M |
| FR-DDW-04 | Pencatatan mitigasi (Pasal 11): permintaan informasi tambahan, survei/audit lapangan independen, citra resolusi tinggi, peningkatan kapasitas pemasok; tiap tindakan punya pemilik, tenggat, bukti, status. | M |
| FR-DDW-05 | Persetujuan bertingkat (maker–checker) sebelum shipment dinyatakan NEGLIGIBLE. | M |
| FR-DDW-06 | Disamarkan: rincian internal perusahaan | M |
| FR-DDW-07 | Pengulangan penilaian otomatis bila data dasar berubah (plot berubah, alert baru, dokumen kedaluwarsa). | S |

#### Ekspor pernyataan uji tuntas

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-DDS-01 | Ekspor GeoJSON (FeatureCollection, RFC 7946) sesuai spesifikasi EUDR Information System, termasuk properti yang disyaratkan (mis. ProducerName, ProducerCountry, ProductionPlace, Area untuk titik). | M |
| FR-DDS-02 | Validasi ukuran file & pemecahan otomatis bila melebihi batas unggah sistem Uni Eropa. | M |
| FR-DDS-03 | Paket bukti (ZIP): GeoJSON, ringkasan due diligence PDF, hasil analisis per plot, daftar dokumen legalitas, jejak audit. | M |
| FR-DDS-04 | Integrasi API EUDR Information System (lingkungan acceptance & production) untuk submit, amend, retract, dan cek status DDS menggunakan kredensial operator milik klien. | S |
| FR-DDS-05 | Penyimpanan nomor referensi DDS dan verification number; tautan ke shipment & customs declaration. | M |
| FR-DDS-06 | Dukungan simplified declaration identifier (untuk rantai pasok dari micro/small primary operator di negara low-risk) sebagai referensi hulu. | S |

#### Portal pembeli

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-BUY-01 | Berbagi paket shipment ke pembeli via tautan aman berbatas waktu + akun buyer_guest. | S |
| FR-BUY-02 | Peta read-only plot kontributor, ringkasan risiko, unduh GeoJSON & dokumen. | S |
| FR-BUY-03 | Pembeli dapat mengajukan permintaan informasi tambahan (thread). | S |
| FR-BUY-04 | Kontrol privasi: masking data pribadi petani sesuai consent. | S |

#### Laporan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-RPT-01 | Dashboard: jumlah petani/plot per status, % volume traceable, distribusi skor risiko, peta panas alert. | S |
| FR-RPT-02 | Laporan tahunan sistem due diligence (Pasal 12) dalam template yang dapat disunting. | S |
| FR-RPT-03 | Ekspor data (CSV/XLSX/GeoJSON/Shapefile). | M |
| FR-RPT-04 | Penyimpanan seluruh data & bukti minimal 5 tahun sejak tanggal DDS. | M |

#### Integrasi

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-INT-01 | REST API publik (OpenAPI 3.1) + webhook (plot.approved, alert.created, shipment.finalized, dds.submitted). | C |
| FR-INT-02 | Disamarkan: rincian internal perusahaan | C |
| FR-INT-03 | Integrasi dashboard/sistem data komoditas nasional Indonesia bila API resmi tersedia. | C |
| FR-INT-04 | Disamarkan: rincian internal perusahaan | C |
| FR-INT-05 | Disamarkan: rincian internal perusahaan | C |

#### Alat internal kesiapan data (dipakai tim sebelum platform)

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| KD-FR-01 | Membuat ruang kerja per klien dengan data terisolasi dari klien lain | M |
| KD-FR-02 | Login pengguna dengan peran (Analis, Developer, Penguji, Pemilik bisnis) dan hak akses per peran | M |
| KD-FR-03 | Log audit untuk setiap impor, perubahan, ekspor, dan penghapusan (siapa, kapan, apa) | M |
| KD-FR-04 | Impor CSV dan Excel dengan pemetaan kolom ke kamus data klien | M |
| KD-FR-05 | Impor GeoJSON dan KML; KML dikonversi ke GeoJSON | M |
| KD-FR-06 | Menyimpan berkas sumber asli tanpa diubah, dengan checksum | S |
| KD-FR-07 | Laporan impor: baris diterima, ditolak, dan alasannya | M |
| KD-FR-08 | Memeriksa koordinat: rentang lintang dan bujur, urutan [bujur, lintang], minimal 6 desimal, indikasi format derajat-menit-detik yang terbaca sebagai desimal | M |
| KD-FR-09 | Memeriksa geometri: tipe Point, Polygon, atau MultiPolygon; poligon tertutup dengan minimal 4 pasang koordinat; tanpa garis saling silang; tanpa lubang; tanpa titik kembar setelah pembulatan 6 desimal | M |
| KD-FR-10 | Disamarkan: rincian internal perusahaan | M |
| KD-FR-11 | Disamarkan: rincian internal perusahaan | M |
| KD-FR-12 | Memeriksa kelengkapan: ID plot, komoditas, negara produksi (ISO2), kelompok tani atau pemasok; setiap lot punya minimal satu plot | M |
| KD-FR-13 | Disamarkan: rincian internal perusahaan | S |
| KD-FR-14 | Memeriksa lokasi berada di wilayah Indonesia dan sesuai provinsi atau kabupaten yang dinyatakan | S |
| KD-FR-15 | Disamarkan: rincian internal perusahaan | M |
| KD-FR-16 | Daftar perbaikan per plot: status (gagal, peringatan, lolos), alasan terstandar, tindakan yang disarankan; ekspor ke Excel atau PDF untuk PIC klien | M |
| KD-FR-17 | Impor hasil perbaikan, validasi ulang, riwayat versi per plot | M |
| KD-FR-18 | Grafik kemajuan perbaikan per minggu | S |
| KD-FR-19 | Model lot: kode, komoditas, volume (kg), tanggal, tujuan, daftar plot sumber | M |
| KD-FR-20 | Penautan plot ke lot (banyak ke banyak); lot tidak dapat dirilis bila ada plot yang gagal validasi | M |
| KD-FR-21 | Impor catatan lot dari Excel | S |
| KD-FR-22 | Paket per lot berisi GeoJSON (properti ProductionPlace, Area, ProducerCountry), CSV daftar plot, dan ringkasan (jumlah plot, luas, status validasi, tanggal, versi aturan) | M |
| KD-FR-23 | Paket diberi nomor versi dan hash; perubahan membuat versi baru, versi lama tetap tersimpan | M |
| KD-FR-24 | Memecah paket otomatis bila melewati batas ukuran data geolokasi atau jumlah produser per komoditas dari sistem tujuan | S |
| KD-FR-25 | Dashboard proyek: total plot, persen lolos, jumlah per kategori kesalahan, jumlah lot siap | M |
| KD-FR-26 | Peta interaktif dengan warna berdasarkan status | S |
| KD-FR-27 | Ekspor arsip proyek (data, laporan, log) untuk serah terima | M |
| KD-FR-28 | Penghapusan permanen data klien sesuai perjanjian, dengan bukti penghapusan | M |
| KD-FR-29 | Disamarkan: rincian internal perusahaan | C |
| KD-FR-30 | Pengajuan DDS ke Information System dan portal akses klien (SaaS) | W |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Kinerja | Halaman web P95 &lt; 2 detik; render peta 10.000 plot &lt; 3 detik (vector tiles). |
| NFR-02 | Kinerja | Analisis deforestasi per plot P95 &lt; 5 menit; batch 10.000 plot &lt; 6 jam. |
| NFR-03 | Kinerja | Pembuatan paket shipment dengan 5.000 plot &lt; 2 menit. |
| NFR-04 | Skalabilitas | Mendukung ≥ 1.000 tenant dan ≥ 5 juta plot; worker geospasial dapat diskalakan horizontal. |
| NFR-05 | Ketersediaan | SLA 99,5% (Growth), 99,9% (Enterprise); RPO ≤ 1 jam, RTO ≤ 4 jam. |
| NFR-06 | Keamanan | TLS 1.2+, enkripsi at-rest AES-256, enkripsi field-level untuk NIK & dokumen identitas; kepatuhan OWASP ASVS Level 2. |
| NFR-07 | Keamanan | Row-Level Security PostgreSQL per tenant; uji penetrasi tahunan. |
| NFR-08 | Privasi | Kepatuhan UU PDP 27/2022 & GDPR: consent, hak akses/hapus (dengan pengecualian kewajiban retensi 5 tahun EUDR), Data Processing Agreement. |
| NFR-09 | Auditabilitas | Audit log append-only, ditandatangani hash berantai; retensi ≥ 5 tahun. |
| NFR-10 | Reproducibility | Setiap hasil analisis menyimpan versi dataset, versi algoritma, parameter. |
| NFR-11 | Usability | Bahasa Indonesia & Inggris; mobile app dapat digunakan agen dengan pelatihan ≤ 2 jam. |
| NFR-12 | Offline | Mobile app berfungsi offline ≥ 30 hari, sinkron data ≥ 5.000 record tanpa kehilangan. |
| NFR-13 | Interoperabilitas | Disamarkan: rincian internal perusahaan |
| NFR-14 | Maintainability | Cakupan uji unit ≥ 70% pada modul inti (PLT, DEF, DDW, INV); CI/CD otomatis. |
| NFR-15 | Observability | Logging terstruktur, metrics, tracing (OpenTelemetry), alert on-call. |

### Data inti

| Data | Isi |
| --- | --- |
| Pemasok | jenis, wilayah, persetujuan data |
| Plot | geometri, luas, komoditas, status, versi |
| Hasil analisis | skor, alasan, versi dataset |
| Dokumen legal | jenis, penerbit, masa berlaku |
| Lot | status patuh, daftar plot, jumlah |
| Pengiriman | lot, kode HS, pembeli |
| Kasus uji tuntas | risiko, mitigasi, persetujuan |
| Log audit | pelaku, aksi, sebelum, sesudah |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| AT-01 | Impor plot 5 ha berupa titik (kopi) | Status NEEDS_REVIEW, alasan POLYGON_REQUIRED |
| AT-02 | Poligon self-intersecting | Ditolak dengan pesan lokasi kesalahan |
| AT-03 | Plot 100% hutan pada 2020 dan kehilangan 2 ha pada 2022 | Skor HIGH, plot tidak dapat APPROVED tanpa override + bukti |
| AT-04 | Merge lot EUDR_ELIGIBLE + NON_EUDR | Ditolak |
| AT-05 | Pembelian melebihi yield cap plot | Peringatan/blokir sesuai konfigurasi |
| AT-06 | Shipment dengan 1 lot tanpa plot asal | Finalisasi diblokir |
| AT-07 | Ekspor GeoJSON 3.000 plot | Valid RFC 7946, presisi 6 desimal, diterima lingkungan acceptance TRACES |
| AT-08 | Agen offline 10 hari, 300 plot baru, lalu sinkron | Semua data tersinkron tanpa kehilangan; konflik masuk antrean review |
| AT-09 | Pengguna tenant A mengakses plot tenant B via API | HTTP 404/403, tercatat di audit log |
| AT-10 | Dokumen STDB kedaluwarsa | Notifikasi terkirim; skor legalitas turun; shipment terkait ditandai untuk re-assessment |
| KD-UAT-01 | Impor CSV 100 baris dengan 5 baris berformat salah | 95 diterima, 5 ditolak, laporan impor menyebut alasan tiap baris |
| KD-UAT-02 | Impor KML lalu ekspor GeoJSON | Koordinat identik pada 6 desimal, urutan [bujur, lintang] |
| KD-UAT-03 | Berkas uji referensi: satu plot untuk tiap aturan VR-01 sampai VR-19 | Tiap plot memicu aturan yang benar dengan tingkat yang benar |
| KD-UAT-04 | Poligon valid 3 ha dan titik dengan area 5 ha | Poligon lolos; titik gagal VR-09 |
| KD-UAT-05 | Dua plot tumpang-tindih 30% dan dua plot identik | Peringatan VR-15 dan gagal VR-14 |
| KD-UAT-06 | Ekspor daftar perbaikan, klien memperbaiki 10 plot, impor ulang | 10 plot berubah status; riwayat versi tersimpan |
| KD-UAT-07 | Lot berisi 20 plot, satu di antaranya gagal | Rilis paket ditolak sampai plot diperbaiki |
| KD-UAT-08 | Buat paket data per lot | GeoJSON terbuka di QGIS tanpa galat; properti; hash dan versi tercatat; lolos pemeriksa GeoJSON publik atau lingkungan acceptance bila tersedia |
| KD-UAT-09 | Ubah satu plot setelah paket dirilis | Terbit versi paket baru; versi lama utuh |
| KD-UAT-10 | Developer tanpa penugasan membuka data klien | Ditolak; percobaan tercatat di log audit |
| KD-UAT-11 | Disamarkan: rincian internal perusahaan | Disamarkan: rincian internal perusahaan |
| KD-UAT-12 | Uji beban 5.000 plot | Target kinerja NFR-01 terpenuhi |
| KD-UAT-13 | Pemulihan dari cadangan | Pemulihan penuh dalam 24 jam |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Plot di atas 4 ha wajib poligon | FR-PLT-04, KD-FR-10 | AT-01, KD-UAT-04 |
| Lot tidak boleh tercampur | FR-INV-03, FR-INV-04 | AT-04 |
| Asal harus lengkap | FR-SHP-04, KD-FR-20 | AT-06, KD-UAT-07 |
| Data antarklien terpisah | FR-TEN-01, KD-FR-01 | AT-09, KD-UAT-10 |

## Bagian C. Rencana (manajer project)

### Fase

| Fase | Hasil kerja |
| --- | --- |
| 0. Kualifikasi | Skor kelayakan calon klien |
| 1. Audit celah | Laporan temuan data |
| 3–5. Kerja dan serah terima | Data bersih, paket per lot, berita acara |
| 6. Platform | Keputusan membangun |

### Risiko

| Risiko | Dampak | Penanganan |
| --- | --- | --- |
| Aturan atau jadwal EUDR berubah | Validasi usang | Aturan disimpan sebagai konfigurasi berversi dan ditinjau tiap kuartal |
| Data klien lebih buruk dari sampel | Jam kerja membengkak | Uji acak 10% data dan batas putaran koreksi |
| Kebocoran data petani | Pelanggaran hukum | Enkripsi, akses berbasis peran, batas penyimpanan |

### Keputusan

| Keputusan | Alasan |
| --- | --- |
| Jasa dijual sebelum platform | Memberi pemasukan dan bukti kebutuhan lebih cepat |
| Manusia tetap memutuskan | Sistem tidak bisa memikul tanggung jawab hukum |

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat. Sebanyak 18 kebutuhan disamarkan.

Draf dibantu AI. Lingkup, prioritas, dan keputusan ditetapkan dan ditinjau oleh saya.
