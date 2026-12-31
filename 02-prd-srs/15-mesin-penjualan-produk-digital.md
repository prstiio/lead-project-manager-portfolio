# 15. Mesin Penjualan Produk Digital

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Workflow from content to payment, with targets and measurement. Requirements document in Indonesian.

Dokumen ini mengubah pemasaran menjadi alur yang bisa diukur, dari calon pembeli sampai pembayaran.

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | PRD dan SRS lengkap, versi publik |
| Hasil sejauh ini | Sebagian, sedang dikerjakan |
| Tahap | Kebutuhan siap, produk belum dibangun |
| Isi | 43 kebutuhan fungsional, 9 nonfungsional, 7 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** SRS (43 kebutuhan fungsional), naskah penjualan, dan konten media sosial yang sudah tayang.
- **Belum:** Pencatatan calon pembeli, dashboard, dan penjualan pertama.
- **Kenapa:** Produk pertama harus siap sebelum alat penjualan dibangun.
- **To do:**
  - [ ] Jual produk pertama ke jaringan kecil
  - [ ] Catat calon pembeli di spreadsheet
  - [ ] Otomatiskan yang berulang saja

## Bagian A. PRD (analis bisnis)

### Masalah

- Konten dibuat tanpa tahu mana yang menghasilkan pembeli.
- Calon pembeli terlambat dibalas.
- Iklan mudah menghabiskan uang sebelum penawaran terbukti.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Respons cepat | 90% calon pembeli dibalas dalam 5 menit pada jam kerja |
| Sumber jelas | Setiap calon pembeli bisa dilacak sampai hasil akhirnya |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Pemilik | Keputusan mingguan | Dashboard |
| Pemasar | Jadwal dan hasil konten | Kalender dan pelacakan |
| Penjual | Tindak lanjut | Daftar calon pembeli |
| Afiliator | Komisi | Tautan unik |

### Lingkup

- **Versi pertama:** satu produk, konten organik, halaman jual, daftar calon pembeli, tautan bayar, sasaran mingguan.
- **Belum termasuk:** iklan besar, banyak produk sekaligus, dan promosi kripto.

### Aturan bisnis

1. Tidak ada iklan sebelum penawaran, bukti, dan alur penjualan siap.
2. Satu produk dan satu kanal utama pada satu waktu.
3. Penjualan yang gagal wajib punya alasan.
4. Pesan hanya untuk orang yang menyetujui.

## Bagian B. SRS (analis sistem)

### Arsitektur

Halaman jual mengirim calon pembeli ke daftar CRM. n8n memberi tahu penanggung jawab, dan pembayaran memperbarui status. Dashboard membaca data yang sama.

### Alur utama

1. Riset dan wawancara calon pembeli.
2. Pesan dan konten disusun.
3. Pengunjung masuk ke halaman jual.
4. Calon pembeli dicatat dan dibalas.
5. Pembayaran diterima dan pembeli dibimbing.
6. Hasil ditinjau tiap minggu.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini.

#### Merek

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-BR-01 | Sistem menyimpan brand brief per produk: ICP, janji hasil, pesan inti, tone, bukti. | M |
| FR-BR-02 | Perpustakaan aset (logo, warna, template, testimoni, studi kasus) dengan versi dan label produk. | S |
| FR-BR-03 | Papan bukti sosial: setiap testimoni/studi kasus punya sumber dan izin tayang. | S |

#### Konten

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-CT-01 | Kalender konten mingguan per kanal dengan pilar, status (ide, draft, review, terjadwal, terbit), dan penanggung jawab. | M |
| FR-CT-02 | Generator UTM standar (sumber, medium, kampanye, konten) agar atribusi konsisten. | M |
| FR-CT-03 | Alur review dan persetujuan sebelum terbit; checklist kepatuhan (klaim, kebijakan iklan). | S |
| FR-CT-04 | Pelacakan performa per aset (jangkauan, ER, klik, lead) terhubung ke KPI. | S |

#### Halaman jual

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-LP-01 | Template landing page per produk dengan blok: janji hasil, bukti, demo, harga, FAQ, CTA. | M |
| FR-LP-02 | Form lead dan tombol WhatsApp yang menangkap UTM, perangkat, dan consent. | M |
| FR-LP-03 | Pemasangan pixel/conversion API dan event standar (view, lead, checkout, purchase). | M |
| FR-LP-04 | Dukungan uji A/B untuk judul dan CTA; laporan CVR per varian. | S |
| FR-LP-05 | Pemantauan kecepatan halaman dan tampilan mobile. | S |

#### Iklan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-AD-01 | Registri kampanye: tujuan, audiens, kreatif, budget harian/bulanan, target CPL. | M |
| FR-AD-02 | Impor biaya dan hasil harian dari platform iklan (manual CSV di fase 1, API di fase 2). | M |
| FR-AD-03 | Aturan kill/scale otomatis berupa rekomendasi dan peringatan | S |
| FR-AD-04 | Hard cap budget; peringatan saat 80% dan 100% terpakai. | M |

#### Calon pembeli

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-CRM-01 | Pencatatan lead dari form, WhatsApp, dan impor; deduplikasi berdasarkan nomor/email. | M |
| FR-CRM-02 | Skor lead berdasarkan profil, sumber, dan perilaku; penetapan otomatis ke MQL/SQL. | S |
| FR-CRM-03 | Pipeline dengan tahap sesuai 4.3, catatan, riwayat, dan stempel waktu perpindahan. | M |
| FR-CRM-04 | Notifikasi lead baru ke penanggung jawab dan alarm jika belum direspons dalam 5 menit jam kerja. | M |
| FR-CRM-05 | Urutan follow-up (WhatsApp/email) otomatis dengan opt-in dan opsi berhenti. | S |
| FR-CRM-06 | Segmentasi dan tag per produk, sumber, dan tahap. | S |

#### Penutupan penjualan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-CL-01 | Pembuatan penawaran/invoice dari template per produk. | M |
| FR-CL-02 | Tautan pembayaran (QRIS/VA/e-wallet) dan pencatatan status bayar otomatis. | M |
| FR-CL-03 | Perpustakaan jawaban keberatan (harga, kepercayaan, waktu, kompetitor) yang dapat dipanggil dari CRM. | S |
| FR-CL-04 | Pencatatan Closed Lost wajib dengan alasan; laporan win/loss per produk. | M |
| FR-CL-05 | Penjadwalan demo dan pengingat otomatis untuk menaikkan show rate. | S |

#### Pelanggan baru dan lama

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-ON-01 | Urutan onboarding per produk (hari 0, 1, 3, 7) dan pelacakan aktivasi. | M |
| FR-ON-02 | Pelacakan penggunaan, churn, dan pemicu penawaran upgrade. | S |
| FR-ON-03 | Survei NPS/CSAT otomatis dan permintaan testimoni setelah momen sukses. | S |

#### Afiliasi

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-AF-01 | Pendaftaran mitra dan pembuatan link/kode unik. | S |
| FR-AF-02 | Pelacakan klik, lead, dan penjualan per mitra; komisi hanya untuk penjualan valid. | S |
| FR-AF-03 | Dasbor mitra, aturan komisi, dan pencatatan pembayaran komisi. | C |

#### Sasaran dan ukuran

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-OK-01 | Pembuatan Objective dan Key Result per kuartal, per produk, dan per pemilik. | M |
| FR-OK-02 | Key Result dapat ditautkan ke metrik sistem (lead, CPL, close rate, CAC, aktivasi) sehingga nilai terisi otomatis. | M |
| FR-OK-03 | Check-in mingguan: nilai terkini, skor kepercayaan 0-10, catatan hambatan. | M |
| FR-OK-04 | Dasbor funnel dari impresi hingga closing dengan filter produk, kanal, dan periode. | M |
| FR-OK-05 | Perhitungan CAC, LTV, LTV/CAC, ROAS, dan payback otomatis. | S |
| FR-OK-06 | Peringatan saat KPI keluar ambang (CPL tinggi, respons lambat, close rate turun). | S |
| FR-OK-07 | Penilaian OKR akhir kuartal (0,0-1,0) dan ekspor laporan. | S |

#### Otomasi

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-AU-01 | Orkestrasi alur (lead masuk, notifikasi, follow-up, pengingat) melalui n8n atau setara. | M |
| FR-AU-02 | Ringkasan harian dan mingguan KPI dikirim otomatis (WhatsApp/email). | S |
| FR-AU-03 | Log setiap otomasi dan penanganan kegagalan dengan percobaan ulang. | S |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-01 | Keamanan | Autentikasi, role-based access (owner, marketing, sales, mitra), enkripsi saat transit dan diam, audit log perubahan data. |
| NFR-02 | Privasi | Kepatuhan UU Pelindungan Data Pribadi: consent eksplisit, hak hapus/ekspor data, minimalisasi data, opt-out pesan. |
| NFR-03 | Kinerja | Landing page LCP &lt; 2,5 detik pada 4G; dasbor termuat &lt; 3 detik untuk 12 bulan data. |
| NFR-04 | Ketersediaan | Target 99,5% untuk landing page dan form lead; cadangan data harian. |
| NFR-05 | Keandalan data | Atribusi UTM konsisten; deduplikasi lead; idempoten pada webhook pembayaran. |
| NFR-06 | Skalabilitas | Mampu menangani peningkatan 10x lead tanpa perubahan arsitektur besar. |
| NFR-07 | Observabilitas | Log, metrik, dan peringatan untuk otomasi dan integrasi gagal. |
| NFR-08 | Kegunaan | Responsif seluler; antarmuka berbahasa Indonesia; alur kerja harian selesai dalam 15 menit. |
| NFR-09 | Kepatuhan pesan | Pengiriman WhatsApp/email hanya untuk kontak ber-opt-in dan mengikuti kebijakan platform. |

### Data inti

| Data | Isi |
| --- | --- |
| Product, Segment | masalah, janji, bukti |
| ContentAsset, Campaign | kanal, jadwal, hasil |
| Lead, Interaction, Deal | sumber, tahap, alasan |
| Payment, Customer | status, aktivasi |
| AffiliatePartner, Commission | kode, komisi |
| Objective, KeyResult, CheckIn | target, nilai, hambatan |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| UAT-01 | Isi formulir dari tautan berkode | Calon pembeli tercatat lengkap dengan sumbernya |
| UAT-02 | Nomor yang sama mengisi dua kali | Data digabung |
| UAT-03 | Tidak dibalas 5 menit pada jam kerja | Alarm terkirim |
| UAT-04 | Tutup penjualan gagal tanpa alasan | Ditolak |
| UAT-05 | Pembayaran berhasil | Status berubah dan panduan awal terkirim |
| UAT-06 | Anggaran iklan 100% terpakai | Peringatan dan penghentian |
| UAT-07 | Orang meminta berhenti dihubungi | Tidak masuk pengiriman berikutnya |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Konten tak terukur | FR-CT-02, FR-CRM-01 | UAT-01 |
| Respons lambat | FR-CRM-04 | UAT-03 |
| Iklan boros | FR-AD-04 | UAT-06 |

## Bagian C. Rencana (manajer project)

### Fase

| Fase | Hasil kerja |
| --- | --- |
| 2. Bukti dan ulasan | Ulasan jujur, perbaikan pesan |
| 3. Kanal sosial | Jual di akun yang siap |
| 4. Iklan kecil | Uji pesan |

### Risiko

| Risiko | Dampak | Penanganan |
| --- | --- | --- |
| Terlalu banyak kanal | Tidak ada yang tumbuh | Satu kanal utama |
| Klaim kesehatan salah | Merugikan pembaca | Setiap klaim punya sumber |

### Keputusan

| Keputusan | Alasan |
| --- | --- |
| Iklan ditahan | Penawaran belum terbukti |
| Produk utama berganti ke buku | Paling dekat dengan penjualan |

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat.

Draf dibantu AI. Lingkup, prioritas, dan keputusan ditetapkan dan ditinjau oleh saya.
