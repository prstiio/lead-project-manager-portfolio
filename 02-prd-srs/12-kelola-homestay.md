# 12. Kelola Homestay

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Reservations, guests, rooms, and finance in one page. Requirements document in Indonesian.

Kelola Homestay menyatukan reservasi, tamu, kamar, dan uang masuk dalam satu halaman. Aplikasinya sudah berjalan dengan data contoh, tetapi belum ada catatan pemakaian oleh pengelola.

![Aplikasi Kelola Homestay dengan data contoh](../04-images/12-kelola-homestay.png)

*Aplikasi Kelola Homestay dengan data contoh.*

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | PRD dan SRS lengkap, versi publik |
| Hasil sejauh ini | Sebagian |
| Tahap | Prototipe atau aplikasi |
| Isi | 20 kebutuhan fungsional, 4 nonfungsional, 7 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** Aplikasi web berjalan dengan data contoh, serta PRD dan SRS (20 kebutuhan).
- **Belum:** Pelaksanaan uji terima dan homestay yang memakainya.
- **Kenapa:** Butuh akun pengguna dan aturan data tamu sebelum dipakai nyata.
- **To do:**
  - [ ] Jalankan tujuh skenario uji
  - [ ] Tambah peran pemilik dan staf
  - [ ] Coba di satu homestay selama 30 hari

## Bagian A. PRD (analis bisnis)

### Masalah

- Catatan di buku atau obrolan membuat kamar dipesan ganda.
- Tagihan yang belum lunas mudah terlewat.
- Pemilik tidak tahu laba per kamar.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Tidak ada pesanan ganda | 0 bentrok |
| Tagihan terlihat | Semua sisa bayar muncul di dashboard |
| Laporan mudah | Laporan bulan berjalan tanpa hitung manual |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Pemilik | Tahu laba dan okupansi | Laporan |
| Penjaga | Atur tamu harian | Reservasi dan kalender |
| Tamu | Kamar pasti tersedia | Pencegahan bentrok |

### Lingkup

- **Versi pertama:** satu homestay, reservasi harian, kamar, tamu, uang, laporan, modul sendiri.
- **Belum termasuk:** banyak cabang, pembayaran otomatis, dan sambungan platform pemesanan.

### Aturan bisnis

1. Tanggal keluar harus setelah tanggal masuk.
2. Reservasi maksimal 14 malam.
3. Reservasi batal tidak menahan kamar.
4. Pembayaran tetap tercatat walau reservasi dihapus.
5. Total sama dengan jumlah malam dikali tarif ditambah biaya lain.

## Bagian B. SRS (analis sistem)

### Arsitektur

Aplikasi satu halaman yang menyimpan data di basis data terkelola dan memperbarui tampilan langsung. Bila basis data tidak tersedia, data hanya bertahan di tampilan itu dan pengguna diberi tahu.

### Alur utama

1. Pengelola membuka kalender dan memilih tanggal kosong.
2. Data tamu diisi.
3. Sistem memeriksa bentrok dan menghitung total.
4. Tamu masuk, membayar, lalu keluar.
5. Laporan bulanan terbentuk.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Reservasi

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-01 | Pengelola membuat reservasi dengan tamu, kamar, tanggal, tarif, dan biaya tambahan | M |
| FR-02 | Sistem menolak kamar yang bentrok tanggalnya dan menyebut tamu serta tanggalnya | M |
| FR-03 | Sistem menolak sewa lebih dari 14 malam | M |
| FR-04 | Status bergerak dari dipesan, menginap, selesai, atau batal | M |
| FR-05 | Pembayaran di muka dan pelunasan dicatat per reservasi | M |
| FR-06 | Pengelola mencari dan menyaring reservasi | M |

#### Tamu dan kamar

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-07 | Pengelola menyimpan data tamu dan riwayat menginap | M |
| FR-08 | Tamu yang punya reservasi tidak bisa dihapus | M |
| FR-09 | Pengelola mengatur tipe, kapasitas, tarif, dan status kamar | M |
| FR-10 | Kalender 21 hari menampilkan kamar kosong, terisi, dan perawatan | M |
| FR-11 | Kamar dalam perawatan tidak bisa dipesan | M |

#### Uang dan laporan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-12 | Pemasukan dan pengeluaran dicatat per kategori dan cara bayar | M |
| FR-13 | Dashboard menampilkan okupansi, kedatangan, dan tagihan belum lunas | M |
| FR-14 | Laporan bulanan menampilkan laba, okupansi, dan hasil per kamar | M |
| FR-15 | Data transaksi diunduh sebagai CSV | M |

#### Penyesuaian

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-16 | Pengelola menyembunyikan menu tanpa menghapus data | M |
| FR-17 | Pengelola membuat modul sendiri dengan kolom pilihan | M |

#### Usulan sebelum dipakai umum

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-18 | Akun dan peran pemilik serta staf | S |
| FR-19 | Persetujuan dan masa simpan data identitas tamu | S |
| FR-20 | Sambungan ke kalender platform pemesanan | C |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Kemudahan | Nyaman di layar ponsel dan mendukung mode gelap |
| NFR-02 | Keamanan | Masukan pengguna diamankan sebelum ditampilkan |
| NFR-03 | Kejujuran status | Pengguna diberi tahu saat data belum tersimpan |
| NFR-04 | Privasi | Data identitas tamu perlu batas akses dan masa simpan sebelum dipakai nyata |

### Data inti

| Data | Isi |
| --- | --- |
| rooms | nama, tipe, kapasitas, tarif, status |
| guests | nama, kontak, identitas, asal |
| reservations | tamu, kamar, masuk, keluar, total, status |
| transactions | jenis, kategori, jumlah, reservasi |
| features, entries | modul dan isian sendiri |
| settings | nama homestay |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Pesan kamar pada tanggal yang terisi | Ditolak dengan nama tamu dan tanggal |
| UAT-02 | Pesan 15 malam | Ditolak |
| UAT-03 | 3 malam x Rp250.000 + Rp50.000 | Total Rp800.000 |
| UAT-04 | Bayar sebagian | Sisa muncul di dashboard |
| UAT-05 | Hapus tamu yang punya reservasi | Ditolak |
| UAT-06 | Batalkan reservasi | Kamar kembali kosong |
| UAT-07 | Unduh laporan bulan | Jumlah sama dengan layar |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Pesanan ganda | FR-02, FR-10 | UAT-01, UAT-06 |
| Tagihan terlewat | FR-05, FR-13 | UAT-04 |
| Laba tidak diketahui | FR-14, FR-15 | UAT-07 |

## Bagian C. Rencana (manajer project)

### Fase

| Fase | Hasil kerja |
| --- | --- |
| 1. Uji terima | Tujuh skenario dijalankan |
| 2. Satu homestay | Dipakai 30 hari |
| 3. Paket jasa | Pasang dan rawat |

### Risiko

| Risiko | Dampak | Penanganan |
| --- | --- | --- |
| Data identitas tamu | Pelanggaran privasi | Kurangi data dan batasi akses |
| Pesanan dari platform lain | Tetap bisa bentrok | Masukkan manual dulu lalu sambungkan |
| Satu akun dipakai bersama | Tidak jelas siapa mengubah | Peran dan log |

### Keputusan

| Keputusan | Alasan |
| --- | --- |
| Batas 14 malam | Aplikasi ditujukan untuk sewa harian |
| Modul bisa dibuat sendiri | Kebutuhan tiap homestay berbeda |

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat.

Draf dibantu AI. Lingkup, prioritas, dan keputusan ditetapkan dan ditinjau oleh saya.
