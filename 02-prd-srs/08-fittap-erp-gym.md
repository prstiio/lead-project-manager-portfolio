# 08. FitTap (ERP gym)

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Membership, payment, and card check-in for small gyms. Requirements document in Indonesian.

FitTap memakai kartu yang sudah dimiliki member sebagai kartu masuk gym. Sistem tidak membaca NIK atau biodata.

![Demo FitTap dengan data contoh](../04-images/08-fittap.png)

*Demo FitTap dengan data contoh.*

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | PRD dan SRS lengkap, versi publik |
| Hasil sejauh ini | Sebagian |
| Tahap | Prototipe atau aplikasi |
| Isi | 18 kebutuhan fungsional, 6 nonfungsional, 9 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** SRS (18 kebutuhan fungsional) dan demo web.
- **Belum:** Uji dengan kartu dan alat baca asli, serta mitra gym.
- **Kenapa:** Hasil uji perangkat menentukan apakah ide ini layak.
- **To do:**
  - [ ] Beli satu alat baca dan uji 20 kartu
  - [ ] Tinjau kalimat persetujuan data
  - [ ] Uji coba di satu gym

## Bagian A. PRD (analis bisnis)

### Masalah

- Gym kecil butuh check-in murah tanpa mencetak kartu baru.
- Pintu harus bekerja walau internet mati.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Masuk cepat | Pintu terbuka di bawah 1,5 detik |
| Tahan gangguan | Sekitar 5.000 catatan tersimpan saat internet mati |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Pemilik gym | Tahu siapa aktif dan sudah bayar | Dashboard dan paket |
| Staf | Daftar dan perpanjang cepat | Aplikasi admin |
| Member | Masuk tanpa kartu baru | e-KTP atau QR |

### Lingkup

- **Versi pertama:** satu pintu, member, paket, pencatatan bayar manual, check-in, mode tanpa internet.
- **Belum termasuk:** verifikasi NIK ke Dukcapil, pembayaran otomatis, dan banyak cabang.

### Aturan bisnis

1. Kartu tidak didaftarkan tanpa persetujuan member.
2. Member yang sama tidak bisa masuk ulang dalam 2 menit.
3. Catatan masuk disimpan 12 bulan lalu dianonimkan.

## Bagian B. SRS (analis sistem)

### Arsitektur

Perangkat pintu, aplikasi ponsel, dan web admin memakai satu layanan pusat. Data tiap gym terpisah, dan rincian pengamanannya disamarkan.

### Alur utama

1. Member menempelkan kartu.
2. Sistem memeriksa kartu dan langganan.
3. Pintu terbuka atau alasan penolakan tampil.
4. Catatan masuk muncul di dashboard.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Tenant dan member

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-01 | Pemilik gym mendaftar dan mendapat ruang data terpisah | M |
| FR-02 | Pemilik membuat cabang, paket, dan akun staf dengan peran owner, admin, staff | M |
| FR-03 | Staf mencatat member; persetujuan data wajib tersimpan sebelum kartu didaftarkan | M |
| FR-04 | Staf memotret member untuk pemeriksaan visual | M |

#### Kartu dan perangkat

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-05 | Disamarkan: rincian internal perusahaan | M |
| FR-06 | Sistem menerima kartu cadangan dan QR yang berganti tiap 30 detik | S |
| FR-07 | Disamarkan: rincian internal perusahaan | M |
| FR-08 | Admin mencabut kartu hilang dan perangkat yang dicuri | M |

#### Check-in

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-09 | Sistem memeriksa kartu, langganan, kuota, jam akses, lalu jeda masuk ulang secara berurutan | M |
| FR-10 | Pintu terbuka 3 detik bila lolos; alasan ditampilkan bila ditolak | M |
| FR-11 | Pintu tetap memutuskan dari daftar lokal saat internet mati | M |
| FR-12 | Catatan masuk yang tertunda dikirim setelah tersambung | M |
| FR-13 | Tombol keluar membuka pintu tanpa internet | M |

#### Langganan dan laporan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-14 | Staf mendaftarkan dan memperpanjang langganan serta mencatat pembayaran tunai atau QRIS | M |
| FR-15 | Dashboard menampilkan ringkasan hari ini dan riwayat masuk | M |
| FR-16 | Member meminta ekspor atau penghapusan data | M |
| FR-17 | Pembayaran otomatis lewat payment gateway | C |
| FR-18 | Pengingat perpanjangan lewat WhatsApp | C |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Kinerja | Keputusan lokal di bawah 200 ms; total di bawah 1,5 detik |
| NFR-02 | Keamanan | Disamarkan: rincian internal perusahaan |
| NFR-03 | Privasi | Mengikuti UU Pelindungan Data Pribadi; NIK dan biometrik tidak dibaca |
| NFR-04 | Ketahanan | Pintu bekerja tanpa internet dan punya cadangan daya |
| NFR-05 | Isolasi | Data antargym terpisah dan diuji otomatis |
| NFR-06 | Keselamatan | Disamarkan: rincian internal perusahaan |

### Data inti

| Data | Isi |
| --- | --- |
| tenants, branches, profiles | gym, cabang, staf |
| members | kode, nama, foto, waktu persetujuan |
| Kartu | jenis, status |
| plans, subscriptions, payments | durasi, kuota, jam akses, pembayaran |
| devices | jenis, versi, terakhir aktif |
| access_logs | keputusan, sumber, waktu |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Kartu terdaftar dengan langganan aktif | Pintu terbuka dan catatan tersimpan |
| UAT-02 | Langganan habis | Ditolak dengan alasan masa berlaku |
| UAT-03 | Internet mati, kartu ada di daftar lokal | Pintu terbuka; catatan terkirim saat tersambung |
| UAT-04 | Daftar kartu tanpa persetujuan | Ditolak |
| UAT-05 | Kartu dicabut admin | Ditolak setelah sinkron berikutnya |
| UAT-06 | Tempel ulang dalam 2 menit | Ditolak karena jeda masuk |
| UAT-07 | Staf gym A membuka data gym B | Akses ditolak |
| UAT-08 | Disamarkan: rincian internal perusahaan | Disamarkan: rincian internal perusahaan |
| UAT-09 | e-KTP asli tipe A dan B | Keduanya terbaca; ini uji penentu sebelum dijual |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Tanpa kartu baru | FR-05, FR-06 | UAT-01, UAT-09 |
| Internet mati | FR-11, FR-12 | UAT-03 |
| Data kependudukan | FR-03, FR-05, FR-16 | UAT-04 |
| Keselamatan | FR-13 | UAT-08 |

## Bagian C. Rencana (manajer project)

### Fase

| Fase | Hasil kerja |
| --- | --- |
| 1. Uji meja | Kartu asli dan alat terbaca |
| 2. Aplikasi dan server | Alur daftar sampai masuk |
| 3. Uji satu gym | Dipakai harian |
| 4. Berlangganan | Bayar otomatis, banyak cabang |

### Risiko

| Risiko | Dampak | Penanganan |
| --- | --- | --- |
| Sebagian e-KTP tidak terbaca | Produk tidak bisa dijual | Uji dua tipe kartu sebelum janji ke klien |
| Kebocoran data | Pelanggaran hukum | Hanya hasil acak yang disimpan |

### Keputusan

| Keputusan | Alasan |
| --- | --- |
| NIK tidak dibaca | Perlu kerja sama resmi dan berisiko tinggi |
| Satu cabang lebih dulu | Membatasi biaya dan kerumitan |

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat. Sebanyak 2 kebutuhan disamarkan.

Draf dibantu AI. Lingkup, prioritas, dan keputusan ditetapkan dan ditinjau oleh saya.
