# 07. LoopSampah

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Digital waste bank and marketplace for non-organic waste. Requirements document in Indonesian.

LoopSampah mencatat setoran, saldo nasabah, dan penjualan ke pengepul untuk banyak bank sampah dalam satu aplikasi web. Versi pertama mengganti buku catatan dulu, baru membuka pasar.

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | PRD dan SRS lengkap, versi publik |
| Hasil sejauh ini | Sebagian |
| Tahap | Kebutuhan siap, produk belum dibangun |
| Isi | 16 kebutuhan fungsional, 8 nonfungsional, 8 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** PRD, SRS (16 kebutuhan fungsional), dan Business Model Canvas.
- **Belum:** Aplikasi dan mitra bank sampah.
- **Kenapa:** Lokasi uji coba dan mitra belum pasti.
- **To do:**
  - [ ] Tetapkan satu lokasi uji coba
  - [ ] Amati kerja harian bank sampah
  - [ ] Bangun pencatatan setoran dan saldo lebih dulu

## Bagian A. PRD (analis bisnis)

### Masalah

- Setoran dicatat di buku sehingga rawan salah hitung dan sulit dilaporkan.
- Pengepul sulit menemukan pasokan dan harga antarwilayah tidak terbuka.
- Nasabah tidak tahu nilai sampah dan jadwal jemput.
- Internet di lapangan sering putus.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Bank sampah pindah dari buku | 3 bank sampah aktif dalam 90 hari uji |
| Pencatatan cepat | Satu setoran di bawah 30 detik |
| Volume tercatat | 5 ton per bulan |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Admin bank sampah | Mencatat dan melapor | Pencatatan dan laporan otomatis |
| Nasabah | Tahu saldo dan jadwal | Halaman saldo dan permintaan jemput |
| Pengepul | Pasokan stabil | Daftar stok dan tawaran |
| Kurir | Tugas jelas | Daftar jemput dengan bukti foto |
| Produsen | Bukti pengelolaan limbah | Pelacakan batch |

### Lingkup

- **Versi pertama:** nasabah, setoran, harga, saldo, laporan, dan pencatatan tanpa internet.
- **Belum termasuk:** pembayaran digital, pelacakan penuh, dan aplikasi toko.

### Aturan bisnis

1. Satu bank sampah adalah satu tenant dan datanya tidak terlihat oleh tenant lain.
2. Perubahan harga tidak mengubah nilai setoran lama.
3. Penarikan saldo dicatat manual pada versi pertama.
4. Setiap setoran tersimpan tepat satu kali setelah sinkron.

## Bagian B. SRS (analis sistem)

### Arsitektur

Aplikasi web progresif React memakai Supabase untuk login, data, dan foto. Perubahan data memicu n8n untuk notifikasi dan ekspor harian. Semua tabel memuat penanda tenant dan dilindungi row-level security.

### Alur utama

1. Admin memilih nasabah, jenis, dan berat.
2. Sistem mengambil harga yang berlaku dan menghitung nilai.
3. Tanpa internet, data disimpan di perangkat dengan status menunggu.
4. Saat tersambung, data dikirim dan saldo diperbarui.
5. Laporan bulanan dibuat dari setoran dan penarikan.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Akses dan tenant

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-01 | Pengguna masuk dengan hak akses sesuai peran: admin, nasabah, pengepul, kurir, super admin | M |
| FR-02 | Super admin membuat dan menonaktifkan tenant bank sampah | M |

#### Nasabah dan setoran

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-03 | Admin menambah, mengubah, dan menonaktifkan nasabah | M |
| FR-04 | Admin mengatur jenis sampah dan harga per kg dengan riwayat perubahan | M |
| FR-05 | Admin mencatat setoran; nilai dihitung otomatis dan saldo bertambah | M |
| FR-06 | Admin mencatat penarikan saldo | M |
| FR-07 | Sistem membuat laporan bulanan dan mengekspor ke PDF serta Excel | M |
| FR-08 | Nasabah melihat saldo dan riwayat, serta meminta penjemputan | M |
| FR-09 | Setoran tetap bisa dicatat tanpa internet dan disinkronkan kemudian | M |

#### Pasar dan penjemputan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-10 | Admin mengunggah stok: jenis, perkiraan berat, lokasi | S |
| FR-11 | Pengepul mengirim tawaran, admin menyetujui, sistem menghitung komisi | S |
| FR-12 | Admin menugaskan kurir; kurir mengunggah foto dan lokasi sebagai bukti | S |
| FR-13 | Sistem mengirim notifikasi setoran dan jadwal jemput | S |

#### Pelacakan dan edukasi

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-14 | Sistem membuat kode batch yang menghubungkan setoran dan penjualan | C |
| FR-15 | Produsen melihat asal dan tujuan batch | C |
| FR-16 | Chatbot menjawab panduan pemilahan | C |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Kinerja | Halaman utama di bawah 3 detik pada 4G; satu setoran di bawah 30 detik |
| NFR-02 | Keamanan | HTTPS, akses berbasis peran, isolasi tenant, log perubahan |
| NFR-03 | Privasi | Hanya nama, kontak, dan alamat; mengikuti UU Pelindungan Data Pribadi |
| NFR-04 | Ketersediaan | 99% pada masa uji |
| NFR-05 | Kapasitas | 10 tenant dan 5.000 nasabah tanpa ubah arsitektur |
| NFR-06 | Kompatibilitas | Dua versi terakhir Chrome, layar mulai 360 px |
| NFR-07 | Cadangan | Ekspor data harian |
| NFR-08 | Kemudahan | Bahasa Indonesia sederhana untuk pengguna awam |

### Data inti

| Data | Isi |
| --- | --- |
| tenant | nama, kota, status |
| pengguna dan nasabah | peran, kontak, alamat, saldo |
| jenis_sampah dan harga | kategori, harga per kg, mulai berlaku |
| setoran dan setoran_item | waktu, pencatat, berat, nilai, status sinkron |
| penarikan | jumlah, waktu |
| listing_stok, tawaran, transaksi | berat, harga, komisi, status |
| jemputan | kurir, jadwal, foto, lokasi |
| batch dan audit_log | kode, jejak perubahan |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Harga Rp2.000 per kg, setoran 3,5 kg | Nilai Rp7.000 dan saldo bertambah Rp7.000 |
| UAT-02 | Berat kosong, nol, atau negatif | Ditolak dan kolom yang salah ditunjukkan |
| UAT-03 | Harga naik setelah setoran tersimpan | Nilai setoran lama tetap |
| UAT-04 | Setoran saat internet mati | Tersimpan dengan status menunggu sinkron |
| UAT-05 | Internet kembali | Setiap setoran tercatat tepat satu kali |
| UAT-06 | Admin tenant A membuka data tenant B | Akses ditolak |
| UAT-07 | Tarik saldo melebihi saldo | Ditolak dan saldo tidak berubah |
| UAT-08 | Ekspor laporan bulanan | Total sama dengan jumlah setoran dan penarikan |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Rawan salah hitung | FR-04, FR-05 | UAT-01, UAT-02, UAT-03 |
| Internet putus | FR-09 | UAT-04, UAT-05 |
| Sulit dilaporkan | FR-07 | UAT-08 |
| Data tidak boleh bercampur | FR-01, FR-02 | UAT-06 |

## Bagian C. Rencana (manajer project)

### Fase

| Fase | Hasil kerja |
| --- | --- |
| 1. Uji satu bank sampah | Pencatatan, saldo, laporan |
| 2. Pasar dan jemput | Stok, tawaran, kurir |
| 3. Pelacakan | Batch dan laporan produsen |

### Risiko

| Risiko | Dampak | Penanganan |
| --- | --- | --- |
| Bank sampah enggan pindah dari buku | Uji tidak jalan | Pendampingan awal dan tampilan sesederhana buku |
| Data gagal tersimpan | Saldo salah | Simpan di perangkat dan sinkron tepat satu kali |
| Transaksi di luar platform | Komisi hilang | Tawarkan langganan sebagai pilihan |
| Aturan limbah berubah | Laporan tidak sesuai | Modul laporan dibuat fleksibel |

### Keputusan

| Keputusan | Alasan |
| --- | --- |
| Pencatatan tanpa internet masuk prioritas tertinggi | Setoran terjadi di lapangan |
| Riwayat harga disimpan | Nilai lama harus tetap benar |

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat.

Draf dibantu AI. Lingkup, prioritas, dan keputusan ditetapkan dan ditinjau oleh saya.
