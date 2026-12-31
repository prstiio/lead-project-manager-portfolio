# 04. AI Life Assistant Orchestra

[Semua dokumen](README.md) · [Status 18 project](../01-project-status/README.id.md) · [Halaman utama](../README.id.md)

> **In English:** Assistant for planning, habits, and regular self-review. Requirements document in Indonesian.

Aplikasi ini menyatukan agenda, kebiasaan, dan evaluasi untuk enam sisi kesehatan. Skor dihitung dengan aturan tetap, sedangkan AI hanya menjelaskan dan mengusulkan.

## Ringkasan

| Hal | Isi |
| --- | --- |
| Jenis dokumen | PRD dan SRS lengkap, versi publik |
| Hasil sejauh ini | Sebagian |
| Tahap | Prototipe atau aplikasi |
| Isi | 86 kebutuhan fungsional, 10 nonfungsional, 21 skenario uji |
| Peran saya | Menentukan masalah, lingkup, prioritas, dan syarat lanjut, lalu meninjau hasil |

- **Terlaksana:** SRS (86 kebutuhan fungsional, 21 skenario uji), prototipe web, dan uji otomatis yang tercatat lulus pada Desember 2026.
- **Belum:** Rilis umum dan pengguna nyata.
- **Kenapa:** Rilis umum menunggu produk digital yang lebih sederhana terbukti diminati.
- **To do:**
  - [ ] Selesaikan uji terima
  - [ ] Coba dengan kelompok kecil
  - [ ] Putuskan setelah hasil penjualan produk pertama

## Bagian A. PRD (analis bisnis)

### Masalah

- Jadwal, olahraga, ibadah, dan target tersebar di banyak aplikasi.
- Aplikasi kebiasaan mencatat centang tetapi tidak menunjukkan dampaknya.
- Target sering dibuat tanpa melihat waktu dan energi yang tersedia.

### Tujuan dan ukuran

| Tujuan | Ukuran |
| --- | --- |
| Orang bertahan memakai | Minimal 8 dari 20 peserta beta aktif di minggu keempat |
| Ringan dipakai | Cek harian maksimal 30 detik |

### Pengguna

| Pengguna | Kebutuhan | Yang disediakan |
| --- | --- | --- |
| Pekerja produktif | Fokus tanpa kelelahan | Agenda dan mode kerja |
| Atlet amatir religius | Latihan, ibadah, kerja selaras | Agenda mengikuti waktu ibadah |
| Pelajar persiapan tes | Jalur belajar dan ujian | Paket keterampilan |
| Pencari makna | Kebiasaan reflektif | Rencana hidup dan refleksi |

### Lingkup

- **Versi pertama:** akun, rencana hidup, kebiasaan, agenda, pengingat dalam aplikasi, evaluasi, dan profil ideal di web.
- **Belum termasuk:** aplikasi ponsel, desktop, pasar paket keterampilan, dan data Strava untuk AI.

### Aturan bisnis

1. Setiap kebiasaan wajib punya dugaan dampak yang bisa diukur.
2. Bolos dua kali berturut-turut memicu versi minimum, bukan mengulang dari awal.
3. Pada mode bertahan, tantangan baru dibekukan.
4. Dampak tidak ditampilkan sebelum ada 14 hari data.
5. Aplikasi tidak memberi diagnosis medis atau putusan hukum agama.
6. Perubahan program menunggu persetujuan pengguna, kecuali penurunan beban saat mode bertahan.

## Bagian B. SRS (analis sistem)

### Arsitektur

SRS mengusulkan web React, layanan NestJS dan FastAPI, serta PostgreSQL. Prototipe yang berjalan memakai FastAPI dan React. Mesin skor, mode, dampak, dan keputusan terpisah dari model bahasa agar hasilnya bisa diperiksa.

### Alur utama

1. Asesmen awal enam pilar.
2. Pengguna menulis visi dan sasaran.
3. Kebiasaan dan agenda dibuat dengan versi minimum.
4. Pengguna mencatat harian.
5. Sistem mengevaluasi mingguan dan mengusulkan lanjut, kecilkan, atau uji ulang.

### Kebutuhan fungsional

Prioritas: M wajib, S sebaiknya ada, C bisa menyusul, W tidak dikerjakan di versi ini. Tanda – berarti prioritas belum ditetapkan.

#### Metode dan asesmen

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-MTH-01 | Sistem menjalankan siklus RESET-6 sebagai workflow bertahap dengan status per langkah (R, E, S, E, T) yang terlihat di layar "Perjalanan Saya". | M |
| FR-MTH-02 | Holistic Check onboarding: 6 butir inti (0–10 per pilar) + butir lanjutan opsional per pilar; selesai ≤ 5 menit. | M |
| FR-MTH-03 | Baseline 14 hari: sistem mengumpulkan data perangkat dan check-in sebelum menetapkan target hasil, sambil menjalankan tahap Uji kebiasaan. | M |
| FR-MTH-04 | Disamarkan: rincian internal perusahaan | M |
| FR-MTH-05 | Sistem mengidentifikasi pilar pengungkit (skor terendah atau paling berpengaruh pada pilar lain menurut data) dan menyarankannya sebagai prioritas. | S |
| FR-MTH-06 | Instrumen berkala: WHO-5 (2 mingguan), PSS-10 (bulanan, cek lisensi), UCLA-3 (bulanan), SRBAI (per blok per habit), indeks flourishing (kuartalan). | S |
| FR-MTH-07 | Kuesioner "pola otomatis lama" (adaptasi Dispenza): pengguna menandai pikiran, emosi, dan perilaku lama yang ingin ditinggalkan; dipakai di refleksi malam. | C |

#### Rencana hidup

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-BLP-01 | Pengguna menulis dan mengedit visi, misi, nilai, dan tujuan hidup secara bebas, per pilar dan keseluruhan. | M |
| FR-BLP-02 | Tujuan hidup dapat diprogram: setiap tujuan dapat diturunkan menjadi Objective, KR, KPI, habit, dan agenda lewat wizard atau bahasa natural. | M |
| FR-BLP-03 | Saran objektif: AI menilai Blueprint terhadap data (kapasitas waktu, kondisi pilar, riwayat kepatuhan) dan melaporkan konflik, misal "target 15 jam belajar/minggu bertabrakan dengan rata-rata 9 jam waktu luang Anda". Setiap saran mencantumkan data dasar dan keyakinan. | M |
| FR-BLP-04 | Pernyataan diri masa depan (future self) per pilar: deskripsi cara berpikir, merasa, dan bertindak; dipakai di praktik pagi. | S |
| FR-BLP-05 | Riwayat versi Blueprint dan perbandingan antarversi. | S |
| FR-BLP-06 | Cek keselarasan mingguan: persentase waktu/agenda yang mendukung nilai dan OKR vs yang tidak. | S |

#### Sasaran dan hasil kunci

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-OKR-01 | Pengguna membuat Objective per kuartal per pilar (atau lintas pilar) dengan 2–4 KR. | M |
| FR-OKR-02 | Setiap KR wajib terhubung ke KPI Target (baseline, target, tenggat, bobot, MMC). | M |
| FR-OKR-03 | AI memvalidasi OKR: terukur, bertenggat, realistis terhadap kapasitas, aman (guardrail), maksimal 3 Objective prioritas aktif. | M |
| FR-OKR-04 | Skor KR dan Objective dihitung otomatis (0,0–1,0) dan ditampilkan dengan status (on track / at risk / off track). | M |
| FR-OKR-05 | Review kuartal: skor akhir, pelajaran, usulan OKR berikutnya, opsi lanjut/hentikan/ubah. | M |
| FR-OKR-06 | Template OKR per pilar dan per Skill Pack. | S |

#### Kebiasaan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-HAB-01 | Habit memiliki: nama, pilar berbobot, pemicu "jika–maka" (waktu/rutinitas/lokasi), versi minimum, versi ideal, waktu disarankan (default pagi), rating rasa senang, dan Impact Hypothesis wajib. | M |
| FR-HAB-02 | Habit dibuat dari bahasa natural, mis. "mau jalan pagi biar fokus kerja" → habit + hipotesis "jalan pagi → fokus siang naik". | S |
| FR-HAB-03 | Batas habit aktif baru: maks. 3 di mode STABLE/EXPLORE, 0 di mode SURVIVAL. | M |
| FR-HAB-04 | Setiap habit berjalan dalam Challenge Ladder; status tahap, hari ke-, dan syarat naik terlihat. | M |
| FR-HAB-05 | Aturan "jangan bolos 2×": setelah 2 kali bolos berturut-turut, sistem menawarkan versi minimum 3 hari dan menanyakan hambatan; tidak ada reset otomatis. | M |
| FR-HAB-06 | Survei SRBAI 4 butir otomatis di hari 21, 42, 66 dan per blok. | M |
| FR-HAB-07 | Saran habit stacking dan desain lingkungan (mis. "siapkan sepatu malam sebelumnya"). | S |

#### Tantangan bertahap

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-CHL-01 | Tantangan siap pakai: 7 hari, 21 hari, 30 hari, 66 hari, 90 hari, "reset digital" 7–30 hari, dan hard challenge opsional dengan peringatan risiko. | S |
| FR-CHL-02 | Tantangan kustom: durasi, aturan, habit terkait, aturan bolos. | S |

#### Dampak kebiasaan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-IMP-01 | Disamarkan: rincian internal perusahaan | M |
| FR-IMP-02 | Estimasi ditampilkan setelah ≥ 14 hari data dan ≥ 4 hari pada masing-masing kondisi; disertai rentang ketidakpastian dan label "asosiasi personal". | M |
| FR-IMP-03 | Disamarkan: rincian internal perusahaan | S |
| FR-IMP-04 | Personal Experiment ABAB (7+7+7+7 hari): pengguna memilih habit dan indikator; sistem menjadwalkan fase, mengingatkan, dan melaporkan hasil Bayesian (probabilitas efek positif). | S |
| FR-IMP-05 | Kartu dampak di tiap habit: "Hari dengan jalan pagi: fokus siang rata-rata +0,6 (rentang +0,2 s.d. +1,0)". | M |
| FR-IMP-06 | Bila habit tidak menunjukkan dampak setelah tahap Otomatisasi, sistem menyarankan ubah, ganti, atau pertahankan dengan alasan non-KPI (mis. nilai ibadah). | S |
| FR-IMP-07 | Matriks sinergi/konflik antar-pilar: habit yang menaikkan satu pilar tetapi menurunkan pilar lain ditandai. | C |

#### Keputusan evaluasi

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-EVL-16 | Keputusan mode_downshift: bila mode berubah ke SURVIVAL, program dipindahkan ke versi minimum otomatis (auto-apply diizinkan) dengan notifikasi dan opsi batal. | M |
| FR-EVL-17 | Keputusan ladder_up / ladder_extend per habit berdasarkan syarat Challenge Ladder. | M |
| FR-EVL-18 | Keputusan swap_habit bila Impact Score tidak bermakna setelah tahap Otomatisasi dan kepatuhan tinggi. | S |
| FR-EVL-19 | Laporan kuartal menggabungkan skor OKR, Holistic Score, flourishing, dan pelajaran. | M |

#### Praktik harian

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-DLY-01 | Alur pagi: ibadah/hening (sesuai Religion Profile), mental rehearsal 5 menit dipandu audio dari pernyataan future self, niat hari ini, check-in mood/energi. | M |
| FR-DLY-02 | Alur malam: 3 pertanyaan refleksi (baik, pola lama + pemicu, satu perubahan besok), teks atau suara. | M |
| FR-DLY-03 | Pustaka meditasi: napas, syukur, body scan, visualisasi future self; durasi 3–20 menit; dampaknya diukur via IMP. | S |
| FR-DLY-04 | "Hari minimum layak" satu ketuk untuk mode SURVIVAL. | M |

#### Pelatih AI

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-AIC-08 | Format saran wajib: rekomendasi, alasan, data dasar (angka + periode), tujuan yang dirujuk, keyakinan (tinggi/sedang/rendah), alternatif. | M |
| FR-AIC-09 | Coach menyesuaikan gaya per mode: SURVIVAL = suportif dan minimal; STABLE = konsisten; EXPLORE = menantang. | M |
| FR-AIC-10 | Coach menolak memberi diagnosis, fatwa, atau target tubuh tidak aman, dan merujuk ke profesional bila perlu. | M |

#### Profil ideal dan kesenjangan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-IDL-01 | Sistem menyediakan pustaka ideal dasar per pilar: indikator, nilai ideal, arah, sumber data, batas aman, input onboarding, skill Fundamental dan Advance. | M |
| FR-IDL-02 | Pengguna mengisi Ideal Profile per pilar: aspirasi (teks bebas), target pribadi per indikator (opsional), dan prioritas 1–3. Indikator tanpa target pribadi memakai ideal dasar. | M |
| FR-IDL-03 | Guardrail target: target pribadi di luar batas aman ditolak dengan alasan (mis. tidur &lt; 6 jam). Target pribadi yang lebih rendah dari ideal dasar diterima dengan peringatan. | M |
| FR-IDL-04 | Sistem menghitung kondisi kini tiap indikator dari check-in, measurement, dan refleksi 7 hari terakhir. Indikator tanpa data ditandai "belum ada data", bukan dianggap nol. | M |
| FR-IDL-05 | Disamarkan: rincian internal perusahaan | M |
| FR-IDL-06 | Rekomendasi prioritas: pilar dengan gap terbesar (di antara pilar yang punya data) disarankan sebagai fokus; prioritas pengguna menjadi pemecah seri. | M |
| FR-IDL-07 | Skill level pilar 1–5 berdasarkan bukti. Level ditampilkan dengan alasan dan syarat naik berikutnya. | M |
| FR-IDL-08 | Coach menerima gap dan level hanya dari data ai_allowed = true; nilai yang berasal dari sumber terlarang (mis. Strava) tidak ikut dihitung dalam konteks AI. | M |
| FR-IDL-09 | Gap dapat diubah menjadi Objective/KR (satu ketuk) dengan baseline = kondisi kini dan target = ideal. | S |

#### Agenda

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-AGD-01 | Pengguna membuat, mengubah, dan mengarsipkan agenda (judul, jam HH:MM, durasi, pilar opsional). Maksimal 60 agenda aktif per pengguna; mengarsipkan tidak menghapus riwayat status. | – |
| FR-AGD-02 | Tiga jenis agenda: fixed (jam tetap), anchor (mengikuti kegiatan lain, mis. "setelah sholat Subuh"; wajib teks jangkar, jam hanya perkiraan), conditional (hanya berjalan pada mode yang dipilih). | – |
| FR-AGD-03 | Pengulangan: sekali, harian, atau mingguan; interval 1–52, pilihan hari (0 = Senin … 6 = Minggu), tanggal akhir opsional. Aturan yang tidak valid ditolak dengan pesan jelas. | – |
| FR-AGD-04 | Tampilan harian: agenda yang jatuh pada tanggal itu, urut jam, dengan status dan penanda "ditunda oleh mode". | – |
| FR-AGD-05 | Status per kejadian: Selesai, Lewati, atau Ganti, dengan catatan singkat. "Tambah" berarti membuat agenda baru. Status tidak boleh untuk tanggal di masa depan atau tanggal di luar jadwal. | – |
| FR-AGD-06 | Agenda dapat ditautkan ke kebiasaan dan Key Result milik pengguna sendiri. Menandai Selesai pada agenda bertaut kebiasaan ikut mencatat log kebiasaan (dan memperbarui Challenge Ladder). | – |
| FR-AGD-07 | Evaluation Day: satu agenda mingguan "tinjauan mingguan" (Minggu 09:00, esensial) dibuat sekali per pengguna (idempoten). | – |

#### Pengingat

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-NTF-01 | Pengingat tiga tingkat: 0 pengingat awal (default 10 menit sebelum), 1 saatnya melakukan, 2 eskalasi (default 15 menit setelah jam; 0 menonaktifkan). | – |
| FR-NTF-02 | Tunduk pada mode: pada mode bertahan, agenda tidak esensial dan agenda bersyarat di luar modenya ditunda; pengingat yang tersisa menyarankan versi minimum. | – |
| FR-NTF-03 | Pengingat berhenti setelah status Selesai, Lewati, atau Ganti dicatat, dan dianggap kedaluwarsa 180 menit setelah jam agenda. | – |
| FR-NTF-04 | Jam pengguna dikirim klien (?at=HH:MM); bila kosong dipakai jam server (UTC). Notifikasi push dan alarm lokal belum termasuk MVP ini. | – |

#### Evaluasi personal

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-REV-01 | Tiga periode evaluasi: minggu (7 hari), blok (28 hari), kuartal (91 hari), dengan tanggal evaluasi berikutnya. | – |
| FR-REV-02 | Kepatuhan per kebiasaan pada periode itu (hari ini yang belum dicatat tidak dihitung sebagai bolos). | – |
| FR-REV-03 | Mood dan energi periode ini dibandingkan dengan periode sebelumnya yang sama panjang. Laporan menyebutnya perbandingan dua periode, bukan bukti sebab-akibat. | – |
| FR-REV-04 | Skor holistik, skor tiap OKR kuartal berjalan, pilar fokus (gap terbesar terhadap ideal, ), dan ringkasan kepatuhan agenda (selesai, lewati, ganti, belum dicatat). | – |
| FR-REV-05 | Keputusan per kebiasaan memakai aturan , lengkap dengan alasan dan label dampak "asosiasi personal". | – |
| FR-REV-06 | Peringatan kualitas data: bila check-in kurang dari setengah periode (minimal 3 hari), laporan menyatakan hasilnya masih lemah. | – |

#### Paket keterampilan

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-SKP-01 | Katalog Skill Pack bawaan: Bahasa Inggris (umum, TKBI, TOEFL ITP, IELTS), Produktivitas & Deep Work, Public Speaking, Programming/Web Dev, AI Automation (n8n), Manajemen Keuangan Pribadi, Teknik Renang/Lari/Sepeda, Tajwid (tanpa fatwa), Kepemimpinan. | M |
| FR-SKP-02 | Skill Pack kustom dari bahasa natural; AI menyusun manifest (subskill, rubrik, KPI, sumber) untuk disetujui. | M |
| FR-SKP-03 | Manifest Skill Pack berbasis data (JSON) sehingga pack baru dapat ditambahkan tanpa deploy ulang. | M |
| FR-SKP-04 | Setiap pack wajib punya KPI tiga lapis: input (jam, kepatuhan), proses (skor kuis, retensi kartu), hasil (skor ujian/simulasi, mastery inti, output nyata). | M |
| FR-SKP-05 | Pack terhubung ke pilar berbobot (default Mental 1,0; dapat diubah, mis. Public Speaking: Mental 0,6 + Sosial 0,4). | M |
| FR-SKP-06 | Batas kapasitas: sistem memperingatkan bila total jam semua pack melebihi kapasitas mingguan atau menekan pilar lain (mis. tidur &lt; 7 jam). | M |
| FR-SKP-07 | Uninstall/pause pack menyimpan riwayat dan evidence. | S |
| FR-SKP-08 | Marketplace pack buatan mentor/komunitas dengan moderasi. | C |

#### Integrasi data pihak ketiga

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-INT-07 | Data bersumber Strava diberi tanda source=strava dan ai_allowed=false di tingkat baris. | M |
| FR-INT-08 | Context Builder AI menolak memuat baris ai_allowed=false; coach memakai data setara dari Health Connect/HealthKit/Garmin/FIT bila tersedia. | M |
| FR-INT-09 | Data Strava hanya ditampilkan kepada pemilik akun; fitur berbagi ke mentor/keluarga mengecualikan data Strava. | M |
| FR-INT-10 | Disamarkan: rincian internal perusahaan | M |
| FR-INT-11 | Disamarkan: rincian internal perusahaan | M |
| FR-INT-12 | Disamarkan: rincian internal perusahaan | S |

### Kebutuhan nonfungsional

| ID | Kategori | Kebutuhan |
| --- | --- | --- |
| NFR-24 | Explainability dampak | 100% Impact Score menampilkan n hari per kondisi, rentang ketidakpastian, metode (asosiasi/eksperimen), dan kovariat. |
| NFR-25 | Keandalan statistik | Impact Score tidak ditampilkan bila &lt; 14 hari data atau &lt; 4 hari per kondisi; label "data belum cukup". |
| NFR-26 | Reprodusibilitas | Mode, Pillar Score, Holistic Score, OKR Score, dan Impact Score dapat dihitung ulang dari data tersimpan dengan hasil identik (versi model statistik dicatat). |
| NFR-27 | Beban pengguna | Check-in harian ≤ 30 detik; refleksi malam ≤ 3 menit; Holistic Check ≤ 5 menit; maks. 6 notifikasi non-wajib per hari (2 di mode SURVIVAL). |
| NFR-28 | Kepatuhan data pihak ketiga | 0 baris ai_allowed=false masuk prompt LLM (diuji otomatis di CI dan dipantau di produksi). |
| NFR-29 | Kesejahteraan pengguna | Tidak ada mekanisme yang menghukum (hapus streak, pesan menyalahkan); gamifikasi berfokus pada konsistensi dan pemulihan. |
| NFR-30 | Keamanan konten | Coach tidak memberi diagnosis, fatwa, atau target tubuh tidak aman; skor skrining tinggi memicu pesan suportif + info bantuan profesional. |
| NFR-31 | Privasi | Kepatuhan UU PDP: consent granular per kategori (kesehatan, emosi, spiritual, lokasi), hak akses/koreksi/hapus/portabilitas, enkripsi AES-256 at rest dan TLS 1.3 in transit. |
| NFR-32 | Aksesibilitas | WCAG 2.1 AA; status ditampilkan dengan warna + ikon + teks. |
| NFR-33 | Kinerja | Pillar Score harian siap ≤ 1 menit setelah refleksi malam; Impact Engine batch mingguan ≤ 5 menit per 10.000 pengguna. |

### Data inti

| Data | Isi |
| --- | --- |
| blueprint | visi, misi, nilai, versi |
| okr_objective dan key_result | kuartal, target, skor |
| habit dan habit_log | pemicu, versi minimum, catatan |
| impact_estimate | efek, rentang, jumlah hari |
| mode_state dan pillar_score | mode dan skor harian |
| agenda_item dan agenda_log | jam, pengulangan, status |
| data_policy_flag | sumber dan izin pemakaian AI |

### Uji terima

| ID | Skenario | Hasil yang diharapkan |
| --- | --- | --- |
| AT-55 | Pengguna menetapkan target tidur 5 jam | Ditolak 422 dengan alasan batas aman 6–10 jam |
| AT-56 | Pengguna belum mengisi data apa pun | Semua indikator "belum ada data", level semua pilar 1, tidak ada pilar fokus |
| AT-57 | Tidur rata-rata 6 jam, target 7 | Progres 0,86, gap pilar fisik dihitung dari indikator ber-data saja |
| AT-58 | Kebiasaan fisik di tahap Momentum | Level fisik minimal 2 dengan alasan tertulis |
| AT-59 | Menit aktif hanya dari Strava | Muncul di halaman gap pemilik, tetapi tidak ada di konteks coach |
| AT-39 | Pengguna baru menyelesaikan onboarding | Holistic Check ≤ 5 menit, radar 6 pilar tampil, pilar pengungkit disarankan |
| AT-40 | Pengguna menulis "saya ingin lulus TKBI untuk S2 dalam 3 bulan" | Draf Objective + 3 KR + KPI + Skill Pack Bahasa Inggris diusulkan dan menunggu persetujuan |
| AT-41 | OKR meminta 15 jam belajar/minggu, kapasitas data 9 jam | Saran objektif menampilkan konflik, angka dasar, dan 3 alternatif |
| AT-42 | Habit dibuat tanpa Impact Hypothesis | Penyimpanan ditolak dengan permintaan memilih indikator |
| AT-43 | Habit dibolos 2 hari berturut-turut di tahap Momentum | Tawaran versi minimum 3 hari + pertanyaan hambatan; hari tidak direset |
| AT-44 | Hari ke-66, SRBAI 4,2 | Habit naik ke tahap Integrasi; notifikasi selamat tanpa reset |
| AT-45 | Mood ≤ 2 dan tidur &lt; 6 jam selama 3 hari | Mode berubah ke SURVIVAL; habit ke versi minimum; tantangan baru dibekukan; streak tetap |
| AT-46 | 20 hari data jalan pagi (11 dengan, 9 tanpa) | Kartu dampak menampilkan efek, rentang, n per kondisi, label asosiasi |
| AT-47 | Hanya 10 hari data | Impact Score tidak tampil; label "data belum cukup" |
| AT-48 | Personal Experiment ABAB 28 hari selesai | Laporan probabilitas efek positif + rekomendasi |
| AT-49 | Aktivitas Strava tersinkron lalu pengguna bertanya ke coach | Agenda otomatis Done; prompt LLM tidak memuat data Strava; coach memakai data Health Connect bila ada |
| AT-50 | Pengguna berbagi Scorecard ke mentor | Data Strava tidak ikut terlihat oleh mentor |
| AT-51 | Pengguna memasang Skill Pack Produktivitas | Habit, KPI tiga lapis, OKR template, dan agenda terbentuk; pilar Mental 0,8 + Lingkungan 0,2 |
| AT-52 | Total jam Skill Pack membuat rata-rata tidur &lt; 7 jam | Peringatan kapasitas + usulan penyesuaian |
| AT-53 | Akhir kuartal | Skor OKR 0,0–1,0, Holistic Score, flourishing, pelajaran, dan usulan OKR baru tersedia |
| AT-54 | Pagi hari | Alur ibadah/hening → mental rehearsal 5 menit → niat → check-in selesai ≤ 15 menit |

### Hubungan masalah, kebutuhan, dan uji

| Masalah | Kebutuhan | Diuji oleh |
| --- | --- | --- |
| Aplikasi hanya mencatat | FR-HAB-01, FR-IMP-01, FR-IMP-02 | AT-42, AT-46, AT-47 |
| Target tidak realistis | FR-BLP-03, FR-OKR-03 | AT-41 |
| Kelelahan pengguna | FR-EVL-16, FR-HAB-05 | AT-43, AT-45 |
| Izin data pihak ketiga | FR-INT-07, FR-INT-08 | AT-49, AT-50 |

## Bagian C. Rencana (manajer project)

### Fase

| Fase | Hasil kerja |
| --- | --- |
| 1. Pakai sendiri | Prototipe web, maksimal 4 jam kerja per minggu |
| 2. Beta web | 20 peserta selama 4 minggu |
| 3. Ponsel | Android lalu iOS |
| 4. Desktop | Windows lalu macOS |

### Risiko

| Risiko | Dampak | Penanganan |
| --- | --- | --- |
| Saran dianggap nasihat medis | Bahaya bagi pengguna | Batas jawaban, rujukan profesional, tanpa diagnosis |
| Retensi rendah | Produk tidak dipakai | Beta kecil dan gerbang keputusan |
| Data pribadi sensitif | Risiko hukum | Persetujuan per kategori, enkripsi, hak hapus |
| Lingkup terlalu besar | Tidak pernah rilis | Hanya fitur yang sudah ada di kode untuk versi pertama |

### Keputusan

| Keputusan | Alasan |
| --- | --- |
| Skor dihitung tanpa model bahasa | Harus bisa diulang dan diperiksa |
| Web lebih dulu | Tidak menunggu persetujuan toko aplikasi |

## Yang tidak dimuat

Harga, modal, nama mitra, izin, rincian keamanan, dan kode sumber tidak dimuat. Sebanyak 7 kebutuhan disamarkan.

Draf dibantu AI. Lingkup, prioritas, dan keputusan ditetapkan dan ditinjau oleh saya.
