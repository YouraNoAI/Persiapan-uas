# Panduan Belajar: Proyek Perangkat Lunak — IT Project Management
## STT Texmaco Subang

---

## 1. Ringkasan Eksekutif

Manajemen Proyek Perangkat Lunak (IT Project Management) adalah penerapan pengetahuan, keterampilan, alat, dan teknik untuk merencanakan, mengelola, dan menyelesaikan proyek pengembangan perangkat lunak. Materi mencakup: struktur organisasi IT, divisi dan pembagian tugas, perencanaan proyek, Work Breakdown Structure (WBS), Organization Breakdown Structure (OBS), penjadwalan, manajemen risiko, dan pembuatan laporan aplikasi.

---

## 2. Penjelasan Detail per Topik

### 2.1 Struktur Organisasi IT

- **Definisi**: Hierarki yang mendefinisikan peran, tanggung jawab, dan hubungan pelaporan dalam departemen IT.
- **Model Organisasi IT Umum**:
  - _Fungsional_: Berdasarkan fungsi (development, infrastruktur, support) — cocok untuk perusahaan kecil-menengah.
  - _Matrix_: Tim lintas fungsi dengan dua jalur pelaporan (ke manajer proyek dan manajer fungsional) — cocok untuk proyek besar.
  - _Project-Based_: Tim dibentuk per proyek — cocok untuk perusahaan konsultan IT.
  - _Hybrid_: Kombinasi pendekatan di atas.

### 2.2 Divisi-divisi IT

- **Software Development**: Mengembangkan aplikasi (frontend, backend, mobile, desktop).
  - Peran: Software Engineer, Frontend Dev, Backend Dev, Mobile Dev, Fullstack Dev.
- **Quality Assurance (QA)**: Menguji kualitas perangkat lunak.
  - Peran: QA Engineer, Automation Tester, Manual Tester.
- **Infrastructure & DevOps**: Mengelola server, jaringan, deployment, CI/CD.
  - Peran: System Administrator, DevOps Engineer, Network Engineer.
- **Database Administration (DBA)**: Mengelola database.
  - Peran: Database Administrator, Data Engineer.
- **IT Support / Helpdesk**: Memberikan dukungan teknis ke pengguna.
  - Peran: IT Support, Helpdesk Analyst.
- **Network & Security**: Mengelola keamanan jaringan dan sistem.
  - Peran: Network Engineer, Security Analyst, SOC Analyst.
- **Product Management**: Mendefinisikan visi dan roadmap produk.
  - Peran: Product Manager, Product Owner, Business Analyst.
- **Project Management**: Mengelola proyek IT dari awal hingga selesai.
  - Peran: Project Manager, Scrum Master, Program Manager.
- **UI/UX Design**: Mendesain antarmuka dan pengalaman pengguna.
  - Peran: UI Designer, UX Designer, UX Researcher.

### 2.3 Pembagian Tugas dalam Tim Proyek IT

- **Project Manager (PM)**: Bertanggung jawab atas perencanaan, eksekusi, monitoring, dan penutupan proyek. Membuat jadwal, mengelola budget, komunikasi stakeholder.
- **Business Analyst (BA)**: Menjembatani kebutuhan bisnis dan teknis. Menulis spesifikasi kebutuhan (BRD/FRD).
- **System Analyst**: Menganalisis dan merancang sistem secara teknis.
- **Developer**: Menulis kode sesuai spesifikasi.
- **QA Tester**: Menguji fungsionalitas, performa, dan keamanan.
- **UI/UX Designer**: Mendesain wireframe, mockup, prototype.
- **DevOps Engineer**: Mengelola CI/CD pipeline, infrastruktur cloud.
- **Scrum Master**: Memfasilitasi proses Agile (Scrum), menghilangkan hambatan tim.

### 2.4 Siklus Hidup Proyek (Project Life Cycle)

- **Tahapan Umum PMBOK (Project Management Body of Knowledge)**:
  1. _Initiating_: Mendefinisikan proyek, project charter, identifikasi stakeholder.
  2. _Planning_: Membuat rencana detail (WBS, jadwal, budget, risiko, komunikasi).
  3. _Executing_: Melaksanakan pekerjaan sesuai rencana.
  4. _Monitoring & Controlling_: Melacak kemajuan, mengelola perubahan, quality control.
  5. _Closing_: Menyelesaikan proyek, handover, dokumentasi, lessons learned.
  _Catatan: Materi ini mengacu pada PMBOK 6th Edition (2017). PMBOK 7th Edition (2021) menggunakan pendekatan berbasis 12 prinsip dan 8 domain performa, bukan 5 process groups._
- **Model SDLC (Software Development Life Cycle)**:
  - _Waterfall_: Linear — Requirements $\to$ Design $\to$ Implementation $\to$ Testing $\to$ Deployment $\to$ Maintenance.
  - _Agile (Scrum)_: Iteratif, sprint 1-4 minggu, adaptif terhadap perubahan.
  - _Kanban_: Alur kerja visual berkelanjutan (continuous delivery), batasan WIP (Work In Progress), tanpa sprint — cocok untuk tim support/DevOps.
  - _DevOps_: Integrasi development + operations, CI/CD, automasi.
- **Standar lain**: _PRINCE2_ (Projects IN Controlled Environments) — populer di pemerintah/Eropa, berbasis proses dengan 7 prinsip, 7 tema, dan 7 proses.

### 2.5 Work Breakdown Structure (WBS)

- **Definisi**: Dekomposisi hierarkis dari total lingkup pekerjaan proyek menjadi komponen yang lebih kecil dan terkelola.
- **Tujuan WBS**:
  - Memecah proyek besar menjadi tugas-tugas kecil.
  - Memudahkan estimasi waktu, biaya, dan sumber daya.
  - Memastikan tidak ada pekerjaan yang terlewat.
  - Dasar untuk penjadwalan dan monitoring.
- **Struktur WBS** (Level 1 = Proyek, Level 2 = Fase, Level 3 = Aktivitas, Level 4 = Tugas):
  ```
  1.0 Proyek Aplikasi Penjualan
    1.1 Perencanaan
      1.1.1 Analisis Kebutuhan
      1.1.2 Pembuatan Spesifikasi
    1.2 Desain
      1.2.1 Desain Database
      1.2.2 Desain UI/UX
    1.3 Pengembangan
      1.3.1 Modul Login
      1.3.2 Modul Transaksi
      1.3.3 Modul Laporan
    1.4 Pengujian
      1.4.1 Unit Testing
      1.4.2 Integration Testing
      1.4.3 UAT (User Acceptance Test)
    1.5 Deployment & Maintenance
  ```
- **Jenis WBS**:
  - _Deliverable-oriented_: Dikelompokkan berdasarkan produk/hasil kerja (contoh: Modul Login, Database, Laporan).
  - _Phase-oriented_: Dikelompokkan berdasarkan fase proyek (contoh: Perencanaan, Desain, Pengembangan, Pengujian). Contoh di atas adalah phase-oriented.
  - PMBOK merekomendasikan deliverable-oriented WBS sebagai praktik terbaik karena lebih stabil terhadap perubahan metode pengerjaan.
- **Work Package**: Elemen paling bawah dalam WBS — dapat diestimasi, dijadwalkan, dan ditugaskan.
- **Kaidah 100%**: Level parent WBS harus mencakup 100% pekerjaan dari child-nya. Tidak boleh ada tumpang tindih (mutually exclusive) antar elemen WBS.

### 2.6 Organization Breakdown Structure (OBS)

- **Definisi**: Dekomposisi hierarkis organisasi proyek yang menunjukkan hubungan tanggung jawab.
- **Tujuan OBS**:
  - Memetakan tim proyek dan perannya.
  - Menghubungkan sumber daya manusia ke work package di WBS.
  - Memperjelas rantai komando dan komunikasi.
- **Struktur OBS**:
  ```
  Sponsor Proyek
    └── Project Manager
         ├── Tim Developer
         │    ├── Frontend Developer
         │    └── Backend Developer
         ├── Tim QA
         │    └── QA Tester
         ├── Tim Desain
         │    └── UI/UX Designer
         └── Tim Support
              └── DevOps Engineer
  ```
- **RAM (Responsibility Assignment Matrix)** / RACI Chart:
  - _R (Responsible)_: Yang mengerjakan.
  - _A (Accountable)_: Yang bertanggung jawab akhir (approver).
  - _C (Consulted)_: Yang dimintai masukan.
  - _I (Informed)_: Yang perlu diberi tahu.

### 2.7 Penjadwalan Proyek

- **Gantt Chart**: Diagram batang horizontal yang menampilkan jadwal tugas, durasi, dan dependensi.
  - Sumbu X: Waktu (hari/minggu/bulan).
  - Sumbu Y: Daftar tugas (Work Package).
  - Panjang batang = durasi.
  - Panah = dependensi antar tugas.
- **Critical Path Method (CPM)**:
  - Jalur terpanjang dalam jaringan aktivitas.
  - Menentukan durasi minimum proyek.
  - Tugas di critical path: Tidak boleh terlambat.
  - Float/Slack: Waktu tunda yang diizinkan untuk tugas non-critical.
- **PERT (Program Evaluation Review Technique)**:
  - Tiga estimasi waktu: Optimis (O), Most Likely (M), Pesimis (P).
  - Expected Time = (O + 4M + P) / 6.
- **Milestone**: Tonggak penting dalam proyek (titik check-in).

### 2.8 Manajemen Risiko

- **Definisi**: Proses mengidentifikasi, menganalisis, merespons, dan memonitor risiko proyek.
- **Langkah-langkah**:
  1. _Identifikasi Risiko_: Brainstorming, checklist, analisis asumsi.
  2. _Analisis Risiko_:
     - Probability (1-5) × Impact (1-5) = Risk Score.
     - Prioritaskan risiko dengan score tertinggi.
  3. _Respons Risiko_:
     - _Avoid_: Hindari risiko dengan mengubah pendekatan.
     - _Mitigate_: Kurangi probabilitas/impact.
     - _Transfer_: Alihkan ke pihak lain (asuransi, vendor).
     - _Accept_: Terima dan siapkan contingency plan.
  4. _Monitor Risiko_: Review berkala, update risk register.
- **Contoh Risiko IT**:
  - Perubahan requirement (scope creep).
  - Karyawan kunci resign.
  - Teknologi yang dipilih ternyata tidak sesuai.
  - Keterlambatan dari vendor.
  - Bug kritis di tahap akhir.

### 2.9 Manajemen Biaya dan Anggaran

- **Jenis Biaya**:
  - _Direct Cost_: Gaji tim, lisensi software, server.
  - _Indirect Cost_: Listrik, internet, sewa kantor.
  - _Fixed Cost_: Tidak berubah (lisensi tahunan).
  - _Variable Cost_: Berubah sesuai pemakaian (cloud).
- **Metode Estimasi**:
  - _Analogous_: Berdasarkan proyek sebelumnya.
  - _Parametric_: Berdasarkan parameter (misal: Rp/kg, Rp/baris kode).
  - _Bottom-Up_: Menjumlahkan estimasi setiap work package.
  - _Three-Point (PERT)_: (O + 4M + P) / 6.
- **Earned Value Management (EVM)**:
  - _Planned Value (PV)_: Anggaran yang direncanakan.
  - _Earned Value (EV)_: Nilai pekerjaan yang selesai.
  - _Actual Cost (AC)_: Biaya aktual.
  - _CPI (Cost Performance Index)_: EV / AC — < 1 = over budget.
  - _SPI (Schedule Performance Index)_: EV / PV — < 1 = terlambat.

### 2.10 Laporan Proyek

- **Tujuan**: Komunikasi status proyek ke stakeholder.
- **Jenis Laporan**:
  - _Daily Standup Report_: Apa yang dikerjakan, hambatan, rencana (Agile).
  - _Weekly/Monthly Status Report_: Kemajuan %, milestone, risiko, budget.
  - _Project Dashboard_: Visual KPIs — Gantt chart, burn-down chart, CPI/SPI.
  - _Project Closure Report_: Ringkasan, lessons learned, rekomendasi.
  - _Technical Documentation_: Spesifikasi sistem, arsitektur, API docs, user manual.
- **Komponen Laporan Status**:
  - Periode laporan.
  - Ringkasan eksekutif.
  - Kemajuan terhadap jadwal (% complete vs planned).
  - Milestone yang dicapai dan akan datang.
  - Risiko dan isu.
  - Anggaran (actual vs planned).
  - Rencana tindak lanjut.

### 2.11 Alat Bantu Manajemen Proyek

- **Trello / Jira**: Manajemen tugas Agile (kanban/scrum board).
- **Microsoft Project**: Penjadwalan, Gantt chart, resource management.
- **Asana / Monday.com**: Manajemen proyek kolaboratif.
- **GitHub Projects**: Integrasi issue tracking dengan repository.
- **Slack / Microsoft Teams**: Komunikasi tim.
- **Confluence / Notion**: Dokumentasi proyek.
- **Google Docs / Spreadsheet**: Dokumentasi ringan dan tracking.

### 2.12 Area Pengetahuan PMBOK Lainnya

PMBOK mendefinisikan 10 area pengetahuan. Beberapa sudah dibahas di atas (Scope/WBS, Time/CPM-PERT, Cost/EVM, Risk, HR/OBS-RACI). Berikut area yang belum tercakup:

- **Manajemen Kualitas (Quality Management)**:
  - Memastikan deliverable sesuai standar kualitas.
  - _Quality Assurance (QA)_: Proses proaktif — mencegah cacat (berfokus pada proses).
  - _Quality Control (QC)_: Proses reaktif — mendeteksi cacat (berfokus pada produk).
  - Metrik: defect density, MTBF (Mean Time Between Failures), kepuasan pengguna.
  - Biaya Kualitas (Cost of Quality): biaya pencegahan + biaya inspeksi + biaya kegagalan.

- **Manajemen Pengadaan (Procurement Management)**:
  - Membeli barang/jasa dari vendor eksternal.
  - Proses: rencana pengadaan → pilih vendor → kontrak/SLA → administrasi pengadaan → penutupan.
  - Jenis kontrak: Fixed Price (FP), Time & Material (T&M), Cost Reimbursable.

- **Manajemen Stakeholder (Stakeholder Management)**:
  - Mengidentifikasi pihak yang berkepentingan dan mengelola ekspektasi mereka.
  - Alat: Power/Interest Grid — petakan stakeholder ke kuadran (high power + high interest = kelola ketat).
  - Komunikasi rutin, engagement plan, issue escalation.

- **Manajemen Integrasi (Integration Management)**:
  - Menyatukan seluruh aspek proyek — mengoordinasi trade-off antar area.
  - Dokumen kunci: _Project Charter_ (otorisasi proyek), _Project Management Plan_ (master plan), _Change Request_ (pengendalian perubahan).
  - Change Control Board (CCB): Tim yang menyetujui/menolak perubahan lingkup, biaya, jadwal.

- **Contoh Risk Register**:
  | ID | Risiko | Prob (1-5) | Impact (1-5) | Skor | Strategi |
  |----|--------|------------|--------------|------|----------|
  | R01 | Karyawan kunci resign | 3 | 4 | 12 | Mitigasi: cross-training, dokumentasi |
  | R02 | Vendor terlambat | 2 | 5 | 10 | Transfer: penalty clause di kontrak |
  | R03 | Perubahan requirement | 4 | 3 | 12 | Mitigasi: change control process |

### 2.13 Template Laporan Aplikasi

Sesuai permintaan README, berikut kerangka umum laporan aplikasi (tugas akhir / proyek perangkat lunak):

```
HALAMAN JUDUL
KATA PENGANTAR
DAFTAR ISI
DAFTAR GAMBAR
DAFTAR TABEL

BAB I  PENDAHULUAN
  1.1 Latar Belakang
  1.2 Rumusan Masalah
  1.3 Batasan Masalah
  1.4 Tujuan Penelitian
  1.5 Manfaat Penelitian
  1.6 Metodologi Penelitian

BAB II LANDASAN TEORI
  2.1 Konsep Dasar (Sistem Informasi, Database, dll.)
  2.2 Tools dan Teknologi yang Digunakan
  2.3 Tinjauan Pustaka

BAB III ANALISIS DAN PERANCANGAN
  3.1 Analisis Sistem Berjalan
  3.2 Analisis Kebutuhan (Fungsional & Non-Fungsional)
  3.3 Perancangan Sistem
    3.3.1 Use Case Diagram
    3.3.2 Activity Diagram
    3.3.3 Class Diagram
    3.3.4 Entity Relationship Diagram (ERD)
  3.4 Perancangan Antarmuka (UI/UX)
  3.5 Perancangan Basis Data
  3.6 WBS dan Jadwal Proyek

BAB IV IMPLEMENTASI DAN PENGUJIAN
  4.1 Lingkungan Implementasi
  4.2 Tampilan Aplikasi
  4.3 Pengujian (Unit Testing / Black Box / UAT)
  4.4 Evaluasi

BAB V PENUTUP
  5.1 Kesimpulan
  5.2 Saran

DAFTAR PUSTAKA
LAMPIRAN
```

---

| Istilah | Definisi |
|---------|----------|
| **Agile** | Metodologi pengembangan iteratif dengan sprint pendek |
| **Bottom-Up Estimation** | Estimasi biaya dengan menjumlahkan estimasi setiap komponen |
| **Business Analyst** | Penjembatan kebutuhan bisnis dan teknis |
| **CPM (Critical Path Method)** | Metode menentukan jalur kritis proyek |
| **Critical Path** | Jalur tugas terpanjang yang menentukan durasi proyek |
| **DevOps** | Integrasi development dan operations dengan CI/CD |
| **Kanban** | Metode alur kerja visual dengan batasan WIP (Work In Progress) |
| **EVM (Earned Value Management)** | Metode mengukur performa proyek (biaya + jadwal) |
| **Gantt Chart** | Diagram batang jadwal proyek |
| **Milestone** | Tonggak penting dalam proyek |
| **OBS (Organization Breakdown Structure)** | Struktur hierarki tim proyek |
| **Power/Interest Grid** | Matriks pemetaan stakeholder berdasarkan kekuasaan dan ketertarikan |
| **PRINCE2** | Standar manajemen proyek berbasis proses — 7 prinsip, 7 tema, 7 proses |
| **PERT** | Teknik estimasi waktu dengan 3 skenario |
| **PMBOK** | Project Management Body of Knowledge — standar PMI |
| **RACI Chart** | Matriks tanggung jawab (Responsible, Accountable, Consulted, Informed) |
| **RAM (Responsibility Assignment Matrix)** | Matriks pemetaan tugas ke sumber daya |
| **Risk Register** | Daftar risiko proyek (probabilitas, impact, respons) |
| **Scope Creep** | Perubahan requirement yang tidak terkendali |
| **Scrum** | Framework Agile dengan sprint, daily standup, sprint review |
| **SDLC** | Software Development Life Cycle |
| **Stakeholder** | Pihak yang berkepentingan dalam proyek |
| **Waterfall** | SDLC linear sequential |
| **WBS (Work Breakdown Structure)** | Dekomposisi hierarki lingkup pekerjaan |
| **Work Package** | Unit pekerjaan terkecil dalam WBS |

---

## 4. Latihan Soal (Essay)

**Soal 1:** Jelaskan perbedaan model organisasi fungsional dan matrix dalam struktur organisasi IT.

<details>
<summary>Kunci Jawaban</summary>
Fungsional: Berdasarkan fungsi (development, QA, infrastructure), setiap orang punya satu atasan (manajer fungsional). Cocok untuk perusahaan kecil-menengah, jalur karier jelas. Matrix: Tim lintas fungsi dengan dua jalur pelaporan — ke manajer proyek (untuk proyek) dan manajer fungsional (untuk pengembangan karier). Cocok untuk proyek besar, fleksibel, tetapi bisa terjadi konflik prioritas.
</details>

**Soal 2:** Sebutkan 8 divisi dalam departemen IT dan jelaskan fungsi masing-masing.

<details>
<summary>Kunci Jawaban</summary>
1. Software Development: Mengembangkan aplikasi. 2. Quality Assurance: Menguji kualitas. 3. Infrastructure & DevOps: Mengelola server, deployment. 4. Database Administration: Mengelola database. 5. IT Support: Dukungan teknis pengguna. 6. Network & Security: Keamanan jaringan. 7. Product Management: Visi dan roadmap produk. 8. UI/UX Design: Desain antarmuka dan pengalaman pengguna.
</details>

**Soal 3:** Jelaskan peran dan tanggung jawab Project Manager dalam proyek pengembangan perangkat lunak.

<details>
<summary>Kunci Jawaban</summary>
Project Manager bertanggung jawab atas: 1) Perencanaan — membuat jadwal, anggaran, WBS, rencana risiko. 2) Pelaksanaan — mengoordinasi tim, memastikan tugas selesai. 3) Monitoring — melacak kemajuan, mengelola perubahan, quality control. 4) Komunikasi — melapor ke stakeholder, mengelola ekspektasi. 5) Penutupan — handover, dokumentasi, lessons learned. PM tidak harus menulis kode, tetapi harus memahami teknis.
</details>

**Soal 4:** Apa itu Work Breakdown Structure (WBS)? Jelaskan tujuannya dan berikan contoh struktur 3 level.

<details>
<summary>Kunci Jawaban</summary>
WBS adalah dekomposisi hierarkis lingkup proyek menjadi komponen yang lebih kecil dan terkelola. Tujuan: memecah proyek besar menjadi tugas kecil, memudahkan estimasi, memastikan tidak ada pekerjaan terlewat. Contoh 3 level untuk aplikasi penjualan: Level 1 (Proyek Aplikasi Penjualan) → Level 2 (1.1 Perencanaan, 1.2 Desain, 1.3 Pengembangan, 1.4 Pengujian) → Level 3 (1.3.1 Modul Login, 1.3.2 Modul Transaksi, 1.3.3 Modul Laporan).
</details>

**Soal 5:** Jelaskan perbedaan WBS dan OBS. Bagaimana keduanya saling terkait?

<details>
<summary>Kunci Jawaban</summary>
WBS (Work Breakdown Structure): Membagi Pekerjaan (apa yang dikerjakan) secara hierarkis. OBS (Organization Breakdown Structure): Membagi Tim/Sumber Daya (siapa yang mengerjakan) secara hierarkis. Keduanya terkait melalui RAM (Responsibility Assignment Matrix) yang memetakan setiap work package di WBS ke individu/tim di OBS — sehingga jelas siapa bertanggung jawab untuk setiap tugas.
</details>

**Soal 6:** Jelaskan konsep RACI Chart dan arti setiap hurufnya.

<details>
<summary>Kunci Jawaban</summary>
RACI Chart adalah matriks yang mendefinisikan peran dalam proyek: R (Responsible) — yang mengerjakan tugas. A (Accountable) — yang bertanggung jawab akhir (approver). C (Consulted) — yang dimintai masukan sebelum keputusan. I (Informed) — yang perlu diberi tahu setelah keputusan. Praktik terbaik: setiap tugas sebaiknya memiliki tepat satu A untuk menghindari ambiguity, bisa lebih dari satu R, C, dan I.
</details>

**Soal 7:** Jelaskan metode Critical Path Method (CPM) dalam penjadwalan proyek.

<details>
<summary>Kunci Jawaban</summary>
CPM mengidentifikasi jalur terpanjang (critical path) dalam jaringan aktivitas proyek. Critical path menentukan durasi minimum proyek — jika satu tugas di critical path terlambat, seluruh proyek terlambat. Tugas di luar critical path memiliki float/slack (waktu tunda yang diizinkan). CPM membantu PM memprioritaskan tugas dan mengalokasikan sumber daya ke aktivitas kritis.
</details>

**Soal 8:** Sebuah tugas memiliki estimasi Optimis=5 hari, Most Likely=8 hari, Pesimis=17 hari. Hitung Expected Time menggunakan PERT.

<details>
<summary>Kunci Jawaban</summary>
PERT Expected Time = (O + 4M + P) / 6 = (5 + 4(8) + 17) / 6 = (5 + 32 + 17) / 6 = 54 / 6 = 9 hari. Jadi estimasi waktu yang diharapkan adalah 9 hari. PERT berguna untuk mengakomodasi ketidakpastian dengan memberikan bobot lebih besar pada estimasi most likely.
</details>

**Soal 9:** Jelaskan langkah-langkah manajemen risiko proyek.

<details>
<summary>Kunci Jawaban</summary>
1. Identifikasi Risiko: Brainstorming, checklist, analisis asumsi — buat daftar risiko. 2. Analisis Risiko: Tentukan probabilitas (1-5) dan impact (1-5), hitung risk score = P × I, prioritaskan. 3. Respons Risiko: Pilih strategi — Avoid, Mitigate, Transfer, atau Accept. 4. Monitor Risiko: Review berkala, update risk register, pantau trigger risiko.
</details>

**Soal 10:** Sebutkan 5 risiko umum dalam proyek IT beserta contoh mitigasinya.

<details>
<summary>Kunci Jawaban</summary>
1. Scope creep: Requirement berubah terus → Mitigasi: Change control process yang ketat. 2. Karyawan kunci resign → Mitigasi: Dokumentasi pengetahuan, cross-training. 3. Estimasi terlalu optimis → Mitigasi: Gunakan PERT, tambahkan contingency buffer. 4. Vendor tidak delivers → Mitigasi: SLA ketat, penalty clause. 5. Teknologi tidak sesuai → Mitigasi: Proof of concept sebelum adopsi.
</details>

**Soal 11:** Jelaskan perbedaan antara Waterfall dan Agile (Scrum) dalam SDLC.

<details>
<summary>Kunci Jawaban</summary>
Waterfall: Linear sequential — setiap fase selesai sebelum fase berikutnya. Cocok untuk proyek dengan requirement jelas dan stabil. Dokumentasi lengkap. Perubahan sulit. Agile (Scrum): Iteratif dengan sprint 1-4 minggu. Adaptif terhadap perubahan. Kolaborasi tinggi. Deliverables fungsional setiap sprint. Cocok untuk proyek dengan requirement yang mungkin berubah. Scrum memiliki peran (Product Owner, Scrum Master, Dev Team), event (Sprint Planning, Daily Standup, Sprint Review, Retrospective), dan artifacts (Product Backlog, Sprint Backlog).
</details>

**Soal 12:** Jelaskan konsep Earned Value Management (EVM). Apa arti CPI < 1 dan SPI > 1?

<details>
<summary>Kunci Jawaban</summary>
EVM mengukur performa proyek dari segi biaya dan jadwal. CPI (Cost Performance Index) = EV / AC. CPI < 1 berarti biaya aktual lebih besar dari nilai pekerjaan yang selesai (over budget). SPI (Schedule Performance Index) = EV / PV. SPI > 1 berarti nilai pekerjaan yang selesai lebih besar dari yang direncanakan (lebih cepat dari jadwal). Ideal: CPI = 1, SPI = 1.
</details>

**Soal 13:** Sebutkan komponen-komponen utama dalam laporan status proyek mingguan.

<details>
<summary>Kunci Jawaban</summary>
1. Periode laporan. 2. Ringkasan eksekutif (1-2 kalimat status keseluruhan). 3. Kemajuan terhadap jadwal (% complete vs planned, Gantt chart). 4. Milestone yang dicapai dan akan datang. 5. Risiko dan isu (risk register update). 6. Anggaran (actual cost vs planned). 7. Tim (perubahan, absensi). 8. Rencana tindak lanjut untuk minggu depan. 9. Lampiran (jika perlu).
</details>

**Soal 14:** Jelaskan konsep Work Package dalam WBS. Apa saja kriteria Work Package yang baik?

<details>
<summary>Kunci Jawaban</summary>
Work Package adalah elemen paling bawah dalam WBS yang dapat diestimasi, dijadwalkan, ditugaskan, dan dimonitor. Kriteria Work Package yang baik: 1) Ukuran terkelola (ideal 8-80 jam kerja). 2) Deliverable tunggal yang jelas. 3) Dapat diestimasi waktu dan biaya. 4) Dapat ditugaskan ke satu individu/tim. 5) Memiliki kriteria penyelesaian yang terukur.
</details>

**Soal 15:** Jelaskan perbedaan antara Project Manager, Product Manager, dan Scrum Master.

<details>
<summary>Kunci Jawaban</summary>
Project Manager: Fokus pada eksekusi proyek — jadwal, budget, risiko, sumber daya, komunikasi stakeholder. Product Manager: Fokus pada visi dan strategi produk — riset pasar, kebutuhan pengguna, roadmap, prioritas fitur. Scrum Master: Fokus pada proses Agile — memfasilitasi Scrum event, menghilangkan hambatan, melatih tim dalam prinsip Agile, tidak memegang otoritas hierarkis.
</details>

**Soal 16:** Sebuah proyek memiliki Planned Value (PV) = Rp 500 juta, Earned Value (EV) = Rp 400 juta, Actual Cost (AC) = Rp 550 juta. Hitung CPI dan SPI, lalu interpretasikan.

<details>
<summary>Kunci Jawaban</summary>
CPI = EV / AC = 400 / 550 = 0,73 — kurang dari 1, artinya proyek over budget (setiap Rp 1 hanya menghasilkan Rp 0,73 nilai pekerjaan). SPI = EV / PV = 400 / 500 = 0,80 — kurang dari 1, artinya proyek terlambat dari jadwal (hanya 80% pekerjaan yang seharusnya selesai). Kondisi: proyek terlambat dan over budget — perlu tindakan korektif.
</details>

**Soal 17:** Jelaskan metode estimasi Bottom-Up. Kapan metode ini paling tepat digunakan?

<details>
<summary>Kunci Jawaban</summary>
Bottom-Up estimation: Estimasi dilakukan dari level terendah (work package), lalu dijumlahkan ke level atas. Setiap work package diestimasi secara detail oleh orang yang akan mengerjakannya. Metode ini paling akurat karena berdasarkan detail pekerjaan nyata, tetapi paling mahal dan memakan waktu. Paling tepat digunakan pada tahap perencanaan detail setelah WBS selesai, atau untuk proyek dengan risiko tinggi yang membutuhkan akurasi tinggi.
</details>

**Soal 18:** Sebutkan 4 strategi respons risiko dan berikan contoh penerapan masing-masing dalam proyek IT.

<details>
<summary>Kunci Jawaban</summary>
1. Avoid: Mengubah pendekatan untuk menghilangkan risiko. Contoh: Pilih framework stabil daripada framework baru yang belum teruji. 2. Mitigate: Mengurangi probabilitas/impact. Contoh: Lakukan code review dan unit testing untuk mengurangi bug. 3. Transfer: Mengalihkan risiko ke pihak lain. Contoh: Gunakan cloud provider (AWS/Azure) untuk risiko infrastruktur. 4. Accept: Mengakui risiko dan menyiapkan contingency. Contoh: Siapkan server cadangan jika server utama down.
</details>

**Soal 19:** Jelaskan 3 jenis biaya proyek dan berikan contoh masing-masing dalam konteks IT.

<details>
<summary>Kunci Jawaban</summary>
1. Direct Cost: Biaya langsung terkait proyek — gaji tim developer, lisensi software (Visual Studio, Jira), server cloud. 2. Indirect Cost: Biaya tidak langsung yang didistribusikan — listrik kantor, internet, sewa gedung, gaji manajer umum. 3. Fixed Cost: Tidak berubah — lisensi tahunan, biaya konsultan. 4. Variable Cost: Berubah sesuai pemakaian — biaya cloud (AWS/GCP), biaya API pihak ketiga.
</details>

**Soal 20:** Jelaskan isi dari Project Closure Report dan mengapa dokumen ini penting.

<details>
<summary>Kunci Jawaban</summary>
Project Closure Report berisi: 1) Ringkasan proyek (tujuan, lingkup, deliverables). 2) Realisasi vs rencana (jadwal, biaya, kualitas). 3) Milestone yang dicapai. 4) Risiko dan isu yang muncul serta penanganannya. 5) Lessons learned (apa yang berjalan baik, apa yang perlu diperbaiki). 6) Rekomendasi untuk proyek mendatang. Penting sebagai dokumentasi historis, referensi untuk proyek berikutnya, evaluasi performa tim, dan formalisasi penyelesaian proyek.
</details>

**Soal 21:** Jelaskan konsep Milestone dalam penjadwalan proyek. Berikan 5 contoh milestone dalam proyek IT.

<details>
<summary>Kunci Jawaban</summary>
Milestone adalah titik check-in penting yang menandai pencapaian signifikan dalam proyek. Milestone tidak memiliki durasi (zero-duration task). Contoh milestone IT: 1) Project Charter Disetujui. 2) Spesifikasi Requirements Selesai. 3) Desain Database Disetujui. 4) Prototipe Fungsional (Alpha Release). 5) User Acceptance Test (UAT) Lolos. 6) Go Live / Deployment Produksi. Milestone digunakan untuk monitoring kemajuan tingkat tinggi.
</details>

**Soal 22:** Sebuah tim pengembangan menggunakan Scrum. Jelaskan 3 event (upacara) Scrum dan tujuan masing-masing.

<details>
<summary>Kunci Jawaban</summary>
1. Sprint Planning: Di awal sprint — tim memilih Product Backlog items yang akan dikerjakan, mendefinisikan Sprint Goal. 2. Daily Standup (Daily Scrum): Setiap hari (maks 15 menit) — tiap anggota menjawab: apa yang saya kerjakan kemarin, apa yang saya kerjakan hari ini, adakah hambatan? 3. Sprint Review: Di akhir sprint — tim mendemonstrasikan hasil kerja ke stakeholder, menerima feedback. 4. Sprint Retrospective: Refleksi internal tim — apa yang berjalan baik, apa yang perlu diperbaiki untuk sprint berikutnya.
</details>

---

> **Catatan**: Materi ini mengacu pada standar PMBOK (PMI), metodologi Agile/Scrum, dan praktik industri IT yang umum. Beberapa istilah dapat bervariasi antar organisasi.
