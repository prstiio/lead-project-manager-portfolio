# 10. Distributor e-Meterai

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Portal to buy and apply electronic stamps on digital documents. Requirements document in Indonesian.

Portal ini membantu pengguna membeli dan membubuhkan meterai elektronik pada dokumen digital.

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | PRD dan SRS lengkap, versi publik |
| Hasil sejauh ini | Ditahan |
| Tahap | Kebutuhan siap, produk belum dibangun |
| Isi | 34 kebutuhan fungsional, 8 nonfungsional, 7 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** SRS (34 kebutuhan fungsional).
- **Belum:** Aplikasi.
- **Kenapa:** Produk lain didahulukan.
- **To do:**
  - [ ] Selesaikan tinjauan internal
  - [ ] Wawancara calon pembeli
  - [ ] Putuskan lanjut atau berhenti

## Bagian A. PRD (analis bisnis)

### Masalah

- Pembubuhan manual lambat untuk dokumen dalam jumlah besar.
- Perusahaan perlu menyambungkan meterai ke sistem dokumennya.
- Reseller perlu laporan dan harga yang rapi.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Pembelian cepat | Di bawah 5 detik, di luar waktu API distributor |
| Semua transaksi bisa diaudit | 100% punya jejak |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Personal | Beli satuan | Pembelian dan pembubuhan |
| Perusahaan | Volume besar | Unggah massal dan API |
| Reseller | Jual ulang | Harga dan komisi |
| Admin | Kepatuhan | Persetujuan dan audit |

### Lingkup

- **Versi pertama:** akun terverifikasi, pembelian satuan, pembubuhan PDF, verifikasi, laporan, audit.

### Aturan bisnis

1. Nomor seri hanya berasal dari distributor resmi.
2. Kegagalan pembubuhan tidak boleh menghabiskan nomor seri tanpa pemulihan.
3. Dokumen pengguna disimpan sesuai batas waktu yang disetujui.

## Bagian B. SRS (analis sistem)

### Arsitektur

Aplikasi web memakai layanan penyedia meterai. Dokumen disimpan terenkripsi, dan permintaan yang gagal dicoba ulang tanpa pembelian ganda.

### Alur utama

1. Pengguna diverifikasi.
2. Pengguna membeli meterai.
3. Sistem meminta nomor seri ke distributor.
4. Pengguna mengunggah dokumen dan memilih posisi.
5. Dokumen final diarsipkan dan bisa diverifikasi.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Akun

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-1.1 | Daftar sebagai personal, perusahaan, atau reseller | M |
| FR-1.2 | Verifikasi identitas dan dokumen usaha | M |
| FR-1.3 | Masuk dua langkah untuk perusahaan dan reseller | M |
| FR-1.4 | Peran dan hak akses | M |

#### Saldo dan pembayaran

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-2.1 | Isi saldo lewat VA, dompet digital, atau kartu | S |
| FR-2.2 | Riwayat transaksi dan mutasi | M |
| FR-2.3 | Tagihan dan dokumen pajak otomatis | S |
| FR-2.4 | Pencocokan otomatis dengan payment gateway | M |

#### Pembelian

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-3.1 | Pembelian satuan | M |
| FR-3.2 | Pembelian massal lewat CSV | S |
| FR-3.3 | Permintaan nomor seri ke API distributor resmi | M |
| FR-3.4 | Penyimpanan nomor seri dan statusnya | M |

#### Pembubuhan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-4.1 | Unggah PDF | M |
| FR-4.2 | Atur posisi manual atau dari template | M |
| FR-4.3 | Tanda tangan digital tersertifikasi bila diperlukan | C |
| FR-4.4 | Kode QR untuk verifikasi | M |
| FR-4.5 | Unduh dan arsip dokumen final | M |

#### Reseller

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-5.1 | Harga per tingkat | S |
| FR-5.2 | Dashboard komisi dan penjualan | S |
| FR-5.3 | Logo dan domain sendiri | C |
| FR-5.4 | Batas kuota dan kredit | S |

#### API perusahaan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-6.1 | API pembelian dan pembubuhan | S |
| FR-6.2 | Dokumentasi dan pengelolaan kunci | S |
| FR-6.3 | Webhook status | S |
| FR-6.4 | Batas laju dan log per kunci | S |

#### Verifikasi, laporan, dan bantuan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-7.1 | Halaman cek keaslian tanpa login | M |
| FR-8.1 | Laporan penjualan, kuota, dan stok | M |
| FR-8.2 | Ekspor Excel, CSV, PDF | S |
| FR-8.3 | Panel persetujuan akun, harga, dan pemantauan | M |
| FR-8.4 | Jejak audit semua transaksi | M |
| FR-9.1 | Notifikasi pembelian, pembubuhan, dan saldo rendah | S |
| FR-9.2 | Notifikasi masa berlaku bila ada | C |
| FR-10.1 | Tiket atau obrolan bantuan | S |
| FR-10.2 | Panduan dan tanya jawab | M |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Keamanan | TLS 1.2+, enkripsi data, perlindungan OWASP Top 10 |
| NFR-02 | Kinerja | Pembelian di bawah 5 detik di luar API distributor |
| NFR-03 | Kapasitas | Tahan lonjakan musiman dengan antrean |
| NFR-04 | Ketersediaan | 99,5% |
| NFR-05 | Audit | Log transaksi tidak bisa diubah |
| NFR-06 | Kepatuhan | Aturan bea meterai dan pelindungan data |
| NFR-07 | Kemudahan | Nyaman di ponsel dan desktop |
| NFR-08 | Keterhubungan | API REST dan JSON |

### Data inti

| Data | Isi |
| --- | --- |
| User, Organisasi | peran, status verifikasi |
| Order, Payment | jumlah, status, bukti |
| StampSerial | nomor, status, dokumen |
| Document | berkas, posisi, hasil, masa simpan |
| Reseller, Commission | tingkat, kuota, komisi |
| AuditLog | pelaku, dokumen, waktu |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Beli satu meterai | Nomor seri tersimpan dengan status belum dipakai |
| UAT-02 | API distributor gagal setelah bayar | Pesanan tertunda, dicoba ulang, tidak terbeli dua kali |
| UAT-03 | Bubuhkan ke PDF | Dokumen final terunduh dan QR terbaca |
| UAT-04 | Pakai nomor seri yang sudah terpakai | Ditolak |
| UAT-05 | Cek nomor seri tidak dikenal | Muncul keterangan tidak ditemukan |
| UAT-06 | Akun belum terverifikasi membeli massal | Ditolak |
| UAT-07 | Ubah log transaksi | Tidak tersedia jalurnya |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Dokumen banyak | FR-3.2, FR-6.1 | UAT-02 |
| Keaslian | FR-4.4, FR-7.1 | UAT-03, UAT-05 |
| Kepatuhan | FR-1.2, FR-8.4 | UAT-06, UAT-07 |

## Bagian C. Rencana (manajer project)

Rencana kerja, risiko, dan keputusan project ini tidak dimuat karena bersifat internal.

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat.

Draf dibantu AI. Lingkup, prioritas, dan keputusan ditetapkan dan ditinjau oleh saya.
