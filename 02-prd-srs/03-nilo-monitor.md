# 03. NILO Monitor

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Subscription that watches mapped plots for possible deforestation alerts. Requirements document in Indonesian.

Langganan yang memantau plot terpetakan dari kemungkinan deforestasi.

**Catatan:** ini draf awal yang ditulis 31 Desember 2026. Isinya belum diperiksa bersama calon pengguna.

![Mockup NILO Monitor dengan data contoh](../04-images/03-monitor.png)

*Mockup NILO Monitor dengan data contoh.*

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | Draf awal PRD dan SRS |
| Hasil sejauh ini | Belum |
| Tahap | Blueprint atau mockup |
| Isi | 8 kebutuhan fungsional, 4 nonfungsional, 4 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** Model layanan, dan mockup pemeriksaan peringatan dengan data contoh.
- **Belum:** Peringatan yang berjalan, sambungan data satelit, dan pelanggan.
- **Kenapa:** Membutuhkan plot terpetakan dari dua project di atas.
- **To do:**
  - [ ] Kumpulkan plot nyata pertama
  - [ ] Uji peringatan di area kecil
  - [ ] Hitung peringatan yang keliru

## Bagian A. PRD (analis bisnis)

### Masalah

- Perubahan tutupan lahan sulit dipantau satu per satu.
- Peringatan dari satelit belum tentu berarti pembukaan lahan.
- Keputusan pemeriksaan sering tidak punya catatan.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Peringatan cepat diperiksa | Setiap peringatan punya status dan penanggung jawab |
| Keputusan bisa ditelusuri | Semua keputusan punya alasan dan bukti |
| Peringatan keliru berkurang | Jumlahnya dicatat setiap bulan |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Petugas kepatuhan | Tahu plot yang perlu diperiksa | Daftar peringatan |
| Manajer pasokan | Ringkasan risiko | Dashboard dan laporan |
| Petugas lapangan | Lokasi pemeriksaan | Tugas dengan peta |

### Lingkup

- **Versi pertama:** daftar plot, peringatan berkala, pemeriksaan, keputusan, dan laporan bulanan.
- **Belum termasuk:** pemrosesan citra buatan sendiri dan keputusan hukum otomatis.

### Aturan bisnis

1. Peringatan adalah tanda awal, bukan bukti pelanggaran.
2. Hanya petugas berwenang yang boleh menutup peringatan.
3. Peringatan yang ditutup wajib punya alasan dan bukti.
4. Sumber dan tanggal data selalu ditampilkan.

## Bagian B. SRS (analis sistem)

### Arsitektur

Pekerjaan terjadwal mencocokkan plot dengan sumber peringatan. Hasilnya masuk ke antrean pemeriksaan di web.

### Alur utama

1. Plot terverifikasi dimasukkan.
2. Sistem mencari peringatan baru secara berkala.
3. Petugas membandingkan citra sebelum dan sesudah.
4. Petugas mengonfirmasi, menutup, atau meminta cek lapangan.
5. Laporan bulanan dibuat.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Kebutuhan utama

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-01 | Pengguna memasukkan plot yang sudah diperiksa | M |
| FR-02 | Sistem mencocokkan plot dengan peringatan baru secara berkala | M |
| FR-03 | Sistem membuat daftar peringatan dengan tingkat prioritas | M |
| FR-04 | Petugas membandingkan citra sebelum dan sesudah | M |
| FR-05 | Petugas mengonfirmasi atau menutup peringatan dengan alasan | M |
| FR-06 | Petugas membuat tugas cek lapangan | S |
| FR-07 | Sistem mengirim notifikasi peringatan baru | S |
| FR-08 | Sistem membuat laporan bulanan | S |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Keterlacakan | Setiap hasil menyimpan sumber dan tanggal data |
| NFR-02 | Keandalan | Pekerjaan yang gagal dicoba ulang dan dilaporkan |
| NFR-03 | Keamanan | Klien hanya melihat plotnya sendiri |
| NFR-04 | Kejelasan | Tampilan membedakan peringatan dan hasil terkonfirmasi |

### Data inti

| Data | Isi |
| --- | --- |
| Plot | batas, komoditas, pemilik data |
| Peringatan | sumber, tanggal, area, prioritas |
| Keputusan | status, alasan, bukti, petugas |
| Laporan | periode, ringkasan |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Peringatan baru berada di dalam plot | Masuk antrean dengan sumber dan tanggal |
| UAT-02 | Peringatan berada di luar semua plot | Tidak masuk antrean klien |
| UAT-03 | Peringatan ditutup tanpa alasan | Ditolak |
| UAT-04 | Klien A membuka plot klien B | Akses ditolak |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Sulit memantau satu per satu | FR-02, FR-03 | UAT-01, UAT-02 |
| Keputusan tanpa catatan | FR-05 | UAT-03 |

## Bagian C. Rencana (manajer project)

### Risiko

| Risiko | Dampak | Penanganan |
| --- | --- | --- |
| Peringatan keliru | Petugas membuang waktu | Pemeriksaan citra sebelum cek lapangan |
| Data tertutup awan | Peringatan terlambat | Tampilkan tanggal data dan batas keyakinannya |

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat.

Draf ini disusun dengan bantuan AI dan masih perlu saya tinjau.
