# Panduan Belajar — Kecerdasan Tiruan (AI)
**STT Texmaco Subang — Sidiq Amroni, S.T., M.Kom.**

> Berdasarkan analisis seluruh file PDF (termasuk OCR pada slide gambar) dan materi pengayaan NLP & Sistem Pakar.

---

## 1. Ringkasan Eksekutif

Dokumen ini mencakup 13 pertemuan perkuliahan Kecerdasan Tiruan (AI) plus materi pengayaan NLP dan Sistem Pakar. Materi dimulai dari konsep dasar AI, metode pencarian (blind & heuristic), jaringan saraf tiruan, deep learning, sistem pakar, logika fuzzy, clustering/unsupervised learning, etika AI, dan diakhiri dengan pemrosesan bahasa alami (NLP) serta arsitektur Transformer.

---

## 2. Penjelasan Detail per Topik

### Pert 1: Konsep Dasar AI

- **Definisi AI:** Sistem komputer meniru intelijen manusia dengan kemampuan belajar, bernalar, dan mengambil keputusan secara otonom.
- **Sejarah Singkat:**
  - **1956:** Konferensi Dartmouth — kelahiran AI sebagai disiplin ilmu akademik.
  - **2010–2020:** Deep Learning berkembang dengan neural networks dalam dan komputasi GPU.
- **Pilar-Pilar Utama AI:**
  1. **Basis Fondasi:** Data berkualitas tinggi dan infrastruktur komputasi yang kuat.
  2. **Machine Learning:** Pemrosesan data untuk pembelajaran pola dan prediksi.
  3. **Puncak Inovasi:** Neural networks berlapis untuk data kompleks.
- **Machine Learning vs Deep Learning:**

  | Aspek | Machine Learning | Deep Learning |
  |-------|-----------------|---------------|
  | Feature engineering | Manual | Otomatis |
  | Algoritma | Berbasis statistik | Neural networks berlapis |
  | Data | Cocok untuk data terstruktur | Cocok untuk data kompleks (gambar, teks, suara) |
  | Interpretabilitas | Sangat interpretable dan transparan | Kurang transparan (black box) |

- **Teknik & Algoritma Kunci:**
  - **Supervised Learning:** Klasifikasi dan regresi menggunakan data berlabel. Contoh: DT (C4.5), KNN, ANN, SVM, Logistic Regression, Naive Bayes.
  - **Unsupervised Learning:** Clustering dan reduksi dimensi tanpa label. Contoh: K-Means, DBSCAN, Apriori, PCA.
  - **Reinforcement Learning:** Pembelajaran melalui reward/penalty. Contoh: Genetic Algorithm, Monte Carlo, Dynamic Programming.
- **Aplikasi AI di Industri:**
  - **Healthcare:** Diagnosis penyakit, prediksi risiko pasien, penemuan obat.
  - **Retail:** Personalisasi rekomendasi, optimasi inventory.
  - **Transportation:** Kendaraan otonom, optimasi rute.
- **Keuntungan AI:** Efisiensi (otomatisasi), keunggulan kompetitif, akurasi (pengurangan error).
- **Tantangan & Etika:** Bias algoritma, privasi data, kurangnya transparansi, displacement tenaga kerja, accountability.
- **Masa Depan:** AI spesialistik (narrow AI), peningkatan interpretability dan explainability AI.

---

### Pert 2: Searching — Ruang Keadaan

- **Konsep Dasar:** Pencarian adalah proses menemukan solusi dari serangkaian kemungkinan keadaan.
- **Komponen Search Problem:**
  - **Initial State:** Keadaan awal.
  - **Goal State:** Keadaan tujuan.
  - **Actions (Operators):** Tindakan yang dapat dilakukan.
  - **Transition Model:** Hasil dari tindakan.
  - **Path Cost:** Biaya jalur.
  - **State Space:** Seluruh kemungkinan keadaan.
- **Studi Kasus Klasik:**
  - **Petani, Sayur, Serigala, Kambing (Farmer-Wolf-Goat-Cabbage):** Petani harus menyeberangkan ketiga barang dengan batasan: serigala & kambing tidak bisa ditinggal bersama, kambing & sayur tidak bisa ditinggal bersama.
  - **Water Jug Problem, 8-Puzzle, Traveling Salesman Problem.**
- **Klasifikasi:** Blind Search (tanpa informasi tambahan) vs Heuristic Search (menggunakan informasi heuristik).

---

### Pert 3: Blind Search

- **Definisi:** Teknik pencarian deterministik tanpa informasi yang mengarahkan pada tujuan.
- **Jenis-Jenis:**

  | Metode | Karakteristik | Kelebihan | Kekurangan |
  |--------|--------------|-----------|------------|
  | **BFS** (Breadth-First Search) | Ekspansi level per level, queue (FIFO) | Optimal (biaya seragam), complete | Memori besar O(b^d) |
  | **DFS** (Depth-First Search) | Ekspansi sedalam mungkin, stack (LIFO) | Memori kecil O(bm) | Tidak optimal, tidak complete |
  | **UCS** (Uniform Cost Search) | Ekspansi biaya terkecil, priority queue | Optimal (biaya positif), complete | Bisa lambat |

  - b = branching factor, d = depth solusi, m = depth maksimal.

- **BFS:** Menjamin solusi optimal untuk biaya seragam. Gunakan jika solusi berada di dekat akar (shallow).
- **DFS:** Gunakan jika memori terbatas, solusi banyak, tidak selalu butuh optimal.
- **UCS (Uniform Cost Search):** Cost = biaya berpindah state (jarak, waktu, ongkos, konsumsi BBM). Ekspansi node dengan biaya terkecil.

| Kondisi | Pilih |
|---------|-------|
| Tidak memiliki issue dengan kapasitas memori, butuh solusi optimal | **BFS** |
| Tidak selalu butuh solusi optimal, keterbatasan memori | **DFS** |

---

### Pert 4: Informed Search (Heuristic Search)

- **Definisi:** Pencarian menggunakan informasi tambahan berupa fungsi heuristik h(n) yang memperkirakan biaya dari node n ke goal state.
- **Klasifikasi:**
  - **Blind Search:** Menghasilkan solusi tetapi melalui banyak nodes.
  - **Heuristic Search:** Menggunakan heuristic untuk memandu pencarian.
- **Best First Search:** Teknik yang memilih node terbaik berdasarkan fungsi f(n).
  - **Greedy Best First Search:** Mengekspansi node yang paling dekat dengan goal. Evaluasi node hanya dengan fungsi heuristik h(n).
  - **A\* Search:** f(n) = g(n) + h(n); g(n) = biaya sebenarnya, h(n) = biaya perkiraan terbaik ke goal.
    - f(n) = h(n) + g(n)
    - h(n) = biaya perkiraan terbaik dari state n ke goal state
    - g(n) = biaya sebenarnya dari state awal ke state n

- **A\* (A-Star) Search:** Bentuk best-first search yang paling dikenal. Menggabungkan biaya mencapai node (g(n)) dan biaya mencapai tujuan (h(n)).
- **Contoh Heuristic:** Jarak Manhattan, jarak Euclidean, jumlah ubin salah posisi.
- **Tugas:** Cari metode lain dalam informed search / heuristic search.

---

### Pert 5: Neural Networks (Jaringan Saraf Tiruan)

- **Definisi:** Model komputasi yang terinspirasi struktur dan fungsi otak manusia (jaringan saraf biologis).
- **Hubungan AI-ML-NN:**
  - Artificial Intelligence → Machine Learning → Neural Networks
- **Kemampuan Neural Networks:** Classification (SPAM, Covid-19, face recognition), Prediction (stock market, age, gold price, temperature), Clustering.
- **Biologis vs Tiruan:**
  - **Neuron biologis:** Dendrit (input), nucleus (pemroses), axon (output), sinaps (koneksi).
  - **Neuron tiruan:** Input (x), bobot (w), bias, fungsi aktivasi → output.
- **Arsitektur Jaringan Saraf Tiruan:**
  - **Input Layer:** Menerima data masukan.
  - **Hidden Layer:** Memproses informasi (bisa lebih dari satu).
  - **Output Layer:** Menghasilkan hasil akhir.
- **Studi Kasus:**
  - **Rekrutmen Pegawai:** Input: wawancara, psikotes, pengalaman → Output: diterima/ditolak.
  - **Klasifikasi SPAM:** Input: kata "selamat", "donasi", "hadiah", "dokumen" → Output: SPAM/bukan.
  - **Klasifikasi Penyakit:** Input: gejala 1..m → Output: penyakit K.
  - **Digit Recognition:** Input: pixel 1..130 → Output: digit 0-9.
  - **Speech Recognition:** Input: sinyal suara per frame → Output: kata.
  - **Prediksi Harga Rumah:** Input: luas tanah, luas rumah, jumlah kamar, jumlah kamar mandi, jumlah lantai → Output: harga (denormalisasi).
- **Elemen Neural Networks:**
  - **Neuron:** Unit pemroses.
  - **Koneksi:** Hubungan antar neuron.
  - **Bobot:** Kekuatan koneksi.
- **Fungsi Aktivasi Sigmoid:** f(x) = 1 / (1 + e^(-x))
  - Contoh perhitungan: x1*w1 + x2*w2 + ... + bias → Σ → sigmoid → output.
- **Pelatihan (Learning):**
  - Output dibandingkan dengan target.
  - Jika ada error (output ≠ target), bobot disesuaikan.
  - Proses diulang hingga output ≈ target.

---

### Pert 6: Deep Learning

- **Definisi:** Bagian dari machine learning yang menggunakan layer bertingkat (multiple layer) untuk mengekstraksi fitur-fitur skala tinggi dari data masukan (Deng & Yu, 2014). Sederhananya: ANN dengan lebih banyak neuron, layer, dan interkoneksi.
- **Algoritma Machine Learning (Overview):**
  - **Supervised:** DT, KNN, ANN, SVM, Logistic Regression, CART.
  - **Unsupervised:** Apriori, FP-Growth, K-Means, K-Medoids, DBSCAN, C-Means, SOM.
  - **Reinforcement Learning:** Genetic Algorithm, Dynamic Programming, Monte Carlo.
  - **Deep Learning:** CNN, DBN, RBM, Stacked Autoencoders.
- **Learning Evolution:** Machine Learning (feature engineering manual) → Deep Learning (automatic feature extraction).
- **Performa Deep Learning:** Meningkat drastis sejak 2012 (GPU + big data).
- **Neuron Network Timeline:**
  - **1943 — McCulloch & Pitts:** Threshold Logic Unit (TLU).
  - **1957 — Rosenblatt:** Perceptron (dengan fungsi aktivasi).
  - **1969 — Minsky & Papert:** "Perceptrons" — membuktikan keterbatasan perceptron.
  - **1986 — Rumelhart, Hinton & Williams:** Backpropagation.
  - **1992 — Blum & Rivest:** Training 3-node NN adalah NP-complete.
- **Fungsi Aktivasi:**
  - **Unit Step (Heaviside):** Perceptron variant.
  - **Signum (Sign):** Perceptron variant.
  - **Piece-wise Linear:** Adaline.
  - **Logistic (Sigmoid):** Logistic regression, Multi-layer NN.
  - **Hyperbolic Tangent (Tanh):** Multi-layer NN.
  - **ReLU (Rectified Linear Unit):** Multi-layer NN.
  - **Softplus:** Multi-layer NN.
- **Cara Kerja ANN:**
  1. Input → Hidden layers (ekstraksi fitur & pola tersembunyi) → Output.
  2. Output diprediksi dibandingkan dengan output aktual.
- **Backpropagation:**
  - Cost function diminimalkan dengan mengubah bobot dan bias.
  - Forward pass: hitung output.
  - Backward pass: hitung gradien error, update bobot.
- **SLP → MLP → DL:**
  - **SLP:** Hanya input + output, linear separable.
  - **MLP:** Dengan hidden layer, non-linear.
  - **DL:** Banyak hidden layer, representasi hierarkis.
- **Model Deep Learning:**

  | Model | Aplikasi |
  |-------|----------|
  | **Recurrent Neural Network (RNN)** | Speech recognition, handwriting recognition |
  | **LSTM / GRU Network** | NLP, text compression, handwriting/speech/gesture recognition, image captioning |
  | **Convolutional Neural Network (CNN)** | Image recognition, video analysis, NLP |
  | **Deep Belief Networks (DBN)** | Image recognition, information retrieval, NLU, failure prediction |
  | **Deep Stacking Networks (DSN)** | Information retrieval, continuous speech recognition |

- **Karakteristik Deep Learning:**
  - Supervised, Semi-Supervised, atau Unsupervised.
  - Memerlukan sumber daya besar (CPU + GPU).
  - Model terdiri dari banyak layer (bisa ribuan).
  - Optimasi hyper-parameters (epoch, layer, learning rate).
  - Memiliki cost function (MAE, MSE, Hinge loss).
- **Programming Libraries:** Python, R, MATLAB, Caffe, Torch/PyTorch, TensorFlow, Keras, Theano, CNTK, Mahout.

---

### Pert 10–P10: Sistem Pakar (Expert Systems)

- **Definisi:** Sistem yang mengadopsi pengetahuan manusia ke dalam komputer agar dapat menyelesaikan masalah seperti dan sebaik yang dilakukan seorang pakar.
- **Konsep Dasar:**
  - Sistem pakar = *knowledge-based expert systems*.
  - Dua konsep umum: (1) Pakar memecahkan masalah lebih baik dari awam; (2) Kepakaran bersifat relatif.
- **Arsitektur Inti:**
  - **Basis Pengetahuan (Knowledge Base):** Berisi fakta dan aturan (rule-based).
  - **Mesin Inferensi (Inference Engine):** Mekanisme penalaran.
  - Keduanya terpisah secara jelas — inovasi arsitektural.
- **Karakteristik:**
  - Bekerja terbatas pada domain spesifik.
  - Dapat memberikan penalaran untuk data yang tidak pasti.
  - Mampu menjelaskan alasan pengambilan keputusan.
  - Berdasarkan kaidah/aturan (rule based).
  - Basis pengetahuan & mekanisme penalaran terpisah.
  - Output bersifat saran/nasihat.
- **Karakteristik yang Membedakan:**
  - **Banyak kemungkinan:** Problem space besar.
  - **Data kabur:** Informasi tidak pasti.
  - **Heuristik:** Menggunakan rule-of-thumb.
  - **Fasilitas informasi:** Memberikan kemudahan jawaban.
- **Ciri-ciri Ideal:**
  1. Terbuka untuk diuji (mempermudah penambahan aturan).
  2. Mudah dimodifikasi.
  3. Memiliki fasilitas penjelasan/penalaran.
- **Perbandingan Sistem Pakar vs Pakar Manusia:**

  | Faktor | Sistem Pakar | Pakar Manusia |
  |--------|-------------|---------------|
  | Ketersediaan waktu | Kapan saja | Terbatas jam kerja |
  | Lingkungan | Di mana saja (replikasi mudah) | Terbatas secara lokal |
  | Keamanan | Bisa dilindungi password | Tidak bisa digantikan |
  | Jangka hayat | Tidak habis (permanen) | Habis (pensiun/meninggal) |
  | Kinerja | Tetap (konsisten, bebas lelah/emosi) | Berubah-ubah |
  | Kecepatan proses | Tetap | Berubah-ubah |
  | Biaya | Terjangkau (sekali bayar) | Tinggi (per konsultasi) |

- **Perbandingan Sistem Pakar vs Sistem Konvensional:**

  | Aspek | Sistem Pakar | Sistem Konvensional |
  |-------|-------------|---------------------|
  | Kondisi operasi | Bekerja dengan aturan tidak lengkap | Hanya jika program 100% lengkap |
  | Perubahan aturan | Mudah | Sulit dan merepotkan |
  | Kesalahan | Bisa melakukan kesalahan | Tidak pernah (kecuali programming error) |
  | Fasilitas penjelasan | Ada | Umumnya tidak ada |
  | Eksekusi | Heuristik dan logis | Algoritmik sekuensial |
  | Basis pengetahuan | Terpisah dari inferensi | Informasi & pemrosesan tergabung |
  | Representasi data | Kualitatif, simbolik | Kuantitatif, numerik |
  | Tujuan | Efektivitas | Efisiensi |

- **Kelebihan Sistem Pakar (14 poin):**
  1. Meningkatkan kualitas & konsistensi.
  2. Menghemat waktu pengambilan keputusan.
  3. Melestarikan kepakaran langka.
  4. Fleksibel.
  5. Memudahkan pengoperasian peralatan.
  6. Mengurangi kebutuhan peralatan mahal.
  7. Bisa dioperasikan di lingkungan berbahaya.
  8. Akses pada pengetahuan & help desk.
  9. Keandalan tinggi (tidak lelah/sakit).
  10. Mendorong peningkatan sistem komputerisasi lainnya.
  11. Mengintegrasikan pendapat beberapa pakar.
  12. Bekerja dengan informasi tidak lengkap.
  13. Media pelengkap pelatihan.
  14. Transfer pengetahuan ke lokasi terpencil.
- **Keterbatasan Sistem Pakar:**
  1. Pengetahuan lengkap tidak selalu tersedia.
  2. Sulit mengekstrak kepakaran dari manusia.
  3. Pendekatan antar pakar bisa berbeda.
  4. Sulit membuat penilaian baik di bawah tekanan waktu.
  5. Pemakai memiliki batas kognitif.
  6. Hanya bekerja pada domain sempit.
  7. Pakar tidak punya sarana independen memeriksa kesimpulan.
  8. Kosakata pakar bisa ambigu.
  9. Knowledge engineer langka dan mahal.
  10. Kurang kepercayaan dari pemakai akhir.
  11. Transfer pengetahuan dipengaruhi persepsi bias.
- **10 Domain Pemanfaatan Sistem Pakar:**
  1. **Interpretasi:** Menganalisis citra, sinyal, pengawasan.
  2. **Prediksi:** Meramalkan akibat, demografis, ekonomi.
  3. **Diagnosa:** Menemukan sebab kegagalan medis/mekanis/elektronis.
  4. **Desain:** Konfigurasi komponen sesuai tujuan & kendala.
  5. **Perencanaan:** Serangkaian tindakan mencapai tujuan.
  6. **Monitoring:** Membandingkan tingkah laku aktual vs yang diharapkan.
  7. **Debugging:** Pencarian & perbaikan kesalahan program.
  8. **Perbaikan (Repair):** Mengelola langkah perbaikan.
  9. **Instruksi:** Menggabungkan diagnosa & debugging.
  10. **Kontrol:** Sistem kontrol adaptif.

---

### Pert 11: Beyond Binary Logic (Logika Fuzzy)

- **Konsep:** Dunia nyata tidak hitam-putih — logika klasik (0/1) terlalu kaku.
- **Logika Fuzzy (Lotfi A. Zadeh, 1965):** Derajat kebenaran antara 0 dan 1.
- **Perbandingan:**

  | Aspek | Logika Klasik | Logika Fuzzy |
  |-------|--------------|--------------|
  | Pemrosesan | Kaku, kategori absolut (Ya/Tidak) | Bertahap (gradual), derajat [0,1] |
  | Keanggotaan | Anggota penuh (1) atau bukan (0) | Derajat keanggotaan parsial |
  | Masalah | Terlalu presisi untuk dunia nyata | Mengakomodasi kompleksitas realitas |

- **Sejarah:**
  - **1965:** Zadeh (UC Berkeley) menerbitkan makalah *Fuzzy Sets*.
  - **1970-an:** Mamdani (London) mengaplikasikan fuzzy logic ke kontrol industri.
  - **1980-an:** Ledakan komersial di Jepang (kereta api, mesin cuci, AC).
- **Himpunan Fuzzy:** Didasarkan pada **keanggotaan parsial**. Elemen memiliki derajat keanggotaan µ (0 ≤ µ ≤ 1).
- **Fungsi Keanggotaan:**
  - **Linear (Potong-Bijaksana):** Cocok untuk variabel monoton.
  - **Segitiga (Triangle):** Mendefinisikan nilai optimal di puncak.
  - **Trapesium (Trapezoid):** Digunakan saat "keanggotaan penuh" memiliki rentang.
  - **Gaussian:** Transisi halus.
- **Operator Logika Fuzzy:**
  - **AND (Irisan):** µA∩B = MIN(µA, µB)
  - **OR (Gabungan):** µA∪B = MAX(µA, µB)
  - **NOT (Komplemen):** µA' = 1 - µA
- **Fuzzy Inference System (FIS) — Mamdani:**
  1. **Fuzzifikasi:** Mengubah input crisp menjadi derajat fuzzy.
  2. **Aktivasi Aturan:** Mengevaluasi aturan IF-THEN (predikat).
  3. **Implikasi:** Memotong (clipping) kurva output sesuai derajat.
  4. **Agregasi:** Menggabungkan output dari semua aturan dengan MAX.
  5. **Defuzzifikasi:** Mengubah output fuzzy kembali ke crisp (misal: Center of Gravity).
- **Aplikasi:**
  - **Kontrol:** Mesin cuci, AC, kereta api (Sendai Subway), ABS rem.
  - **Kalkulator Intuisi Tip Restoran:** Input: kualitas makanan (0-10), pelayanan (0-10) → Output: persentase tip.
  - **Riset Sosial:** Mengukur kecanduan game PUBG Mobile (Inferensi Tsukamoto).
- **Kesimpulan:** Fuzzy logic **mengekspansi** (bukan menggantikan) matematika klasik — menjembatani bahasa manusia subjektif dengan komputasi presisi.

---

### Pert 12: Mapping Data Constellations (Unsupervised Learning)

- **Definisi:** Teknik mengeksplorasi data tanpa label untuk menemukan pola & struktur tersembunyi.
- **Supervised vs Unsupervised:**
  - **Supervised:** Data memiliki label (ground truth) → prediksi.
  - **Unsupervised:** Data tanpa label → menemukan pola & struktur.
- **Reduksi Dimensi (Kartografer Data):** Data berdimensi tinggi (gambar 1024×1024 = 1+ juta dimensi) dipetakan ke dimensi lebih rendah.
  - **PCA (Principal Component Analysis):** Transformasi linear, mencari sumbu dengan varians terbesar. Cepat.
  - **t-SNE (t-distributed Stochastic Neighbor Embedding):** Non-linear, berbasis probabilitas. Baik untuk visualisasi, lebih lambat.
  - **UMAP (Uniform Manifold Approximation):** Non-linear, sangat cepat, menjaga struktur global & lokal.
- **Clustering (Pengelompokan):**
  - **Jarak (Distance-based):** Mengukur kedekatan antar titik.
  - **Kepadatan (Density-based):** Cluster berdasarkan kepadatan titik.
  - **Distribusi (Distribution-based):** Model probabilistik.

  | Metode | Karakteristik | Kelebihan | Batasan |
  |--------|--------------|-----------|---------|
  | **K-Means** | Jarak rigid, spherical | Cepat, mudah diinterpretasi | Asumsi cluster spherical, perlu k |
  | **GMM** | Distribusi Gaussian fleksibel | Soft clustering, tumpang tindih | Lebih kompleks |
  | **DBSCAN** | Density-based, menyebar seperti "virus" | Cluster organik, deteksi noise | Parameter ε dan MinPts sensitif |

- **Silhouette Score:** Metrik validasi cluster (-1 s/d 1). Mengukur kohesi (kedekatan dalam cluster) vs separasi (jarak antar cluster). Mendekati 1 = cluster sempurna.
- **Deep Learning untuk Unsupervised:**
  - **Autoencoders:** Kompresi ekstrim melalui bottleneck (latent space).
  - **GANs (Generative Adversarial Networks):** Generator vs Discriminator — menghasilkan data baru.
- **Ekosistem UMAP → DBSCAN → Silhouette:** Pipeline unsupervised learning.
- **Aplikasi:** Segmentasi pelanggan, analisis citra, deteksi anomali.

---

### Pert 13: Etika AI

- **Definisi:** Disiplin esensial tentang penggunaan AI yang bertanggung jawab — bukan penghambat inovasi, melainkan pemandu.
- **Paradoks AI:** Efisiensi tanpa batas (otomatisasi, inovasi medis, big data) namun juga risiko tanpa pengawasan (bias, privasi, black-box).
- **Standar Global — 10 Prinsip Etika AI UNESCO:**
  1. Proporsionalitas & Do No Harm
  2. Keamanan & Ketahanan (Safety & Security)
  3. Privasi & Perlindungan Data
  4. Transparansi & Keterbukaan
  5. Tanggung Jawab & Akuntabilitas
  6. Kesadaran & Literasi Publik
  7. Tata Kelola & Kolaborasi Multi-stakeholder
  8. Keadilan & Non-diskriminasi
  9. Kemanusiaan & Pengawasan Manusia
  10. Keberlanjutan Lingkungan
- **Lokalisasi Etika di Indonesia — RELA ka (Pancasila):**
  - **Kemanusiaan yang Beradab:** Mencegah bias rasial, gender, diskriminasi.
  - **Ketahanan Nasional:** Melindungi kedaulatan data.
  - Nilai-nilai Pancasila sebagai fondasi etika AI Indonesia.
- **Regulasi di Indonesia:**
  - **UU PDP (UU No. 27/2022):** Perlindungan Data Pribadi — mengikat, sanksi pidana. Mewajibkan consent, keamanan data.
  - **SE Menkominfo No. 9/2023:** Panduan Etika untuk Penyelenggara Sistem Elektronik (PSE). AI tidak boleh menjadi penentu mutlak/pengambil keputusan final yang menyangkut kemanusiaan. Informasi & keputusan algoritma harus dapat dipertanggungjawabkan.
  - **OJK (Fintech):** Mewajibkan prinsip Responsible & Trustworthy AI untuk credit scoring.
- **Jenis Bias dalam AI:**
  1. **Bias Data:** Dataset tidak mewakili populasi (misal: mayoritas pelamar pria).
  2. **Bias Algoritmik:** Parameter matematis dalam kode yang tidak netral.
  3. **Bias Evaluasi:** Tolok ukur pengujian yang cacat sejak awal.
- **Explainable AI (XAI) — Dari Black Box ke Glass Box:**
  - **Black Box AI:** Input → Output tanpa penjelasan.
  - **Glass Box AI (XAI):** Input → Proses transparan → Output + Penjelasan. Meningkatkan kepercayaan, audit kesalahan, kepatuhan regulasi.
- **Human-in-the-Loop:**
  1. AI memproses data (dataset inklusif).
  2. Algoritma menghasilkan rekomendasi.
  3. Manusia menganalisis & mengawasi (validasi, penolakan, veto).
  4. Keputusan final dieksekusi oleh manusia.
  - **Prinsip SE Menkominfo:** AI tidak boleh menjadi pengambil keputusan final dalam urusan kemanusiaan/nyawa.
- **Dilema yang Belum Selesai:**
  - **Kendaraan Otonom:** Siapa yang diprogram untuk diselamatkan dalam kecelakaan fatal?
  - **Ketenagakerjaan:** Efisiensi korporat vs kesejahteraan sosial.
- **Cetak Biru Masa Depan AI Indonesia:**
  - Human-Centric & Trustworthy AI.
  - Komisi Etika AI + regulasi data sharing.
  - SDM unggul yang memahami coding dan moral.
  - Kolaborasi Quadruple-Helix (Pemerintah, Industri, Akademisi, Komunitas).
  - Satu Data Indonesia & komputasi awan.

---

### Materi NLP: Natural Language Processing

**Sumber:** Modul 5 Pelatnas IOAI + NLP Blueprint

#### Bab 1: Pengenalan NLP

- **Definisi:** Cabang AI untuk interaksi komputer dengan bahasa manusia.
- **Paradoks Bahasa:** Teks tidak terstruktur, penuh ambiguitas. Mesin hanya memahami angka absolut.
  - **Ambiguitas Leksikal:** Satu kata multi-makna (contoh: "bisa" = racun ular / mampu).
  - **Ambiguitas Sintaktik:** Susunan kata rumit membingungkan parser.
- **Tantangan:** Ambiguitas, konteks, sarkasme/ironi, variasi bahasa, struktur tidak teratur.
- **Aplikasi:** Analisis sentimen, machine translation, information extraction, question answering, summarization, chatbot, NER.
- **LLM (Large Language Model):** Model bahasa berskala besar (GPT-4, Claude, Llama, Gemini) dilatih pada triliunan token.

#### Bab 2: Representasi Teks & Pra-pemrosesan

- **NLP Pipeline:**
  1. Teks Mentah → 2. Pra-pemrosesan → 3. Representasi → 4. Pemodelan
- **Regex (Regular Expressions):** Untuk pembersihan teks (hapus HTML, URL, tanda baca), ekstraksi pola (email, angka), validasi.
- **Tokenisasi:** Memecah teks menjadi token.
  - **Word Tokenization:** Per kata.
  - **Character Tokenization:** Per karakter.
  - **Subword Tokenization:** BPE, WordPiece (BERT, GPT).
  - **Sentence Tokenization:** Per kalimat.
- **Normalisasi Teks:**
  1. **Lowercasing:** Menyeragamkan kapitalisasi.
  2. **Stopwords Removal:** Buang kata hubung minim makna (the, dan, yang, di).
  3. **Lemmatization:** Menyusutkan kata ke bentuk kamus (root). Lebih akurat dari stemming karena menjaga konteks gramatikal.
- **Representasi:**
  - **Bag-of-Words (BoW):** Vektor frekuensi kata unik. Tidak mempertahankan urutan.
  - **TF-IDF:** TF-IDF(t,d) = TF(t,d) × IDF(t). IDF memberi penalti pada kata yang sering muncul di seluruh korpus. Lebih baik dari BoW untuk analisis sentimen.

#### Bab 3: Klasifikasi Teks — Analisis Sentimen

- **Definisi:** Mengklasifikasikan opini sebagai positif/negatif/netral.
- **Algoritma:**
  - **Naive Bayes:** Probabilistik, cepat, cocok untuk data teks berdimensi tinggi.
  - **Logistic Regression:** Lebih fleksibel dalam korelasi antar fitur.
- **Langkah:** Load data → Preprocessing (lowercase, hapus tanda baca, stopwords) → TF-IDF → Split → Train → Evaluate (accuracy, confusion matrix).

#### Bab 4: Word Embedding

- **Masalah One-Hot Encoding:** Sparse (dimensi besar), kegagalan jarak semantik ("kucing" dan "anjing" berjarak sama).
- **Word Embedding:** Dense vector dimensi rendah (50-300). Makna = kedekatan spasial.
  - **Word2Vec (Google, 2013):** Prediktif.
    - **CBOW:** Memprediksi kata dari konteks. Cepat, smooth.
    - **Skip-Gram:** Memprediksi konteks dari kata. Baik untuk rare words.
  - **GloVe (Stanford):** Statistik global — faktorisasi matriks co-occurrence. Lebih stabil pada dataset besar.
- **Aljabar Semantik:** Vektor("King") - Vektor("Man") + Vektor("Woman") ≈ Vektor("Queen").
- **Visualisasi:** t-SNE/PCA ke 2D.
- **Cosine Similarity:** Mengukur kemiripan kata.
- **Integrasi PyTorch:** `nn.Embedding.from_pretrained()`.

#### Bab 5: RNN & LSTM dalam NLP

- **Masalah BoW/TF-IDF:** Buta terhadap urutan kata. "Saya tidak sedih" vs "Sedih tidak saya" — representasi identik.
- **RNN:** Membaca data berurutan. Hidden state dari langkah sebelumnya diteruskan.
  - Masalah: **Vanishing/Exploding Gradient** — sulit tangkap dependensi jangka panjang.
- **LSTM:** Solusi vanishing gradient. Memiliki **Gates** (Forget, Input, Output Gate) dan **Cell State** untuk merawat memori krusial lintas waktu.
- **Arsitektur:**
  - **Many-to-One:** Input sequence → 1 label (sentiment analysis).
  - **Many-to-Many:** Input → Output sequence (NER, POS tagging, machine translation).
- **Text Generation:** Model dilatih memprediksi elemen berikutnya (autoregresif). Character-level atau Word-level. **Temperature sampling** mengontrol kreativitas.
- **Fine-tuning:** Memanfaatkan model pre-trained pada dataset besar → sesuaikan dengan learning rate kecil.

#### Bab 6: Transformer & Arsitektur Modern

- **Keterbatasan RNN/LSTM:** Pemrosesan sekuensial (tidak paralel), sulit tangkap dependensi jarak jauh.
- **Transformer (Vaswani et al., 2017 — "Attention is All You Need"):**
  - Membaca seluruh kalimat sekaligus melalui **Self-Attention**.
  - Non-sekuensial, paralel, skalabilitas tinggi.
- **Arsitektur Encoder-Decoder:**
  - **Encoder:** Memproses input ke representasi kaya makna.
  - **Decoder:** Menghasilkan output dari representasi encoder.
- **Self-Attention:** Attention(Q,K,V) = softmax(QK^T / √dk) V
  - Q = Query, K = Key, V = Value — proyeksi linear dari input.
  - Setiap token memperhatikan semua token lain.
- **Multi-Head Attention:** Beberapa "kepala" paralel → belajar hubungan berbeda → digabung.
- **Positional Encoding:** Karena Transformer tidak punya urutan bawaan.
  - PE(pos,2i) = sin(pos/10000^(2i/dmodel))
  - PE(pos,2i+1) = cos(pos/10000^(2i/dmodel))
  - Alternatif: **Learnable positional embedding** (BERT, GPT).
- **Model Populer:**
  - **BERT (Encoder-only):** MLM + NSP — untuk understanding.
  - **GPT (Decoder-only):** CLM (autoregresif) — untuk generation.
  - **T5, BART (Encoder-Decoder):** Summarization, translation.
  - **RoBERTa, ALBERT, DistilBERT:** Varian optimasi BERT.
- **Transfer Learning:**
  1. **Pretraining:** Dataset besar tanpa label (MLM/CLM).
  2. **Fine-tuning:** Dataset spesifik dengan label (sentimen, NER, QA).
- **HuggingFace Transformers:** `BertTokenizer`, `BertForSequenceClassification`, `Trainer`.

#### NLP Blueprint — Aturan Emas

| Kategori | Data | Kecepatan | Pemahaman Konteks | Kasus Ideal |
|----------|------|-----------|-------------------|-------------|
| Metode Klasik (Regex, TF-IDF, Naive Bayes) | Kecil-Menengah | Sangat Cepat (CPU) | Nol / Rendah | Spam filter, analisis sentimen dasar, pembersihan data |
| Deep Learning Sekuensial (Word2Vec, GloVe, LSTM) | Besar | Sedang (GPU) | Tinggi | Translasi mesin, text generation, chatbot, NER |
| **Aturan:** Jangan gunakan meriam untuk membunuh nyamuk. Mulai dengan metode klasik sebagai baseline. |

- **Batas Selanjutnya — Era LLM:** Model berbasis Transformer (BERT, GPT) dengan miliaran parameter, pre-trained pada data raksasa. Bersambung ke modul lanjutan.

---

## 3. Glosarium Istilah Kunci

| Istilah | Definisi |
|---------|----------|
| **A\*** | Algoritma heuristic search dengan f(n) = g(n) + h(n); optimal & complete jika h admissible |
| **Akuntabilitas** | Prinsip bahwa ada pihak yang bertanggung jawab atas keputusan AI |
| **Autoencoder** | Arsitektur neural network untuk kompresi data tanpa label melalui bottleneck |
| **Backpropagation** | Algoritma menghitung gradien error dan update bobot pada neural network |
| **BERT** | Encoder-only Transformer (MLM + NSP) untuk understanding tasks |
| **BFS** | Breadth-First Search — pencarian melebar, queue FIFO, complete & optimal |
| **Bias AI** | Distorsi sistematis dalam output AI akibat data/algoritma/evaluasi yang tidak netral |
| **BoW** | Bag-of-Words — vektor frekuensi kata, tanpa urutan |
| **CBOW** | Continuous Bag of Words — Word2Vec: prediksi kata dari konteks |
| **CLM** | Causal Language Model — prediksi token berikutnya (GPT-style) |
| **CNN** | Convolutional Neural Network — untuk data grid (gambar, video) |
| **DBSCAN** | Density-based clustering — cluster organik + deteksi noise |
| **Deep Learning** | Subset ML dengan neural network bertingkat untuk ekstraksi fitur otomatis |
| **DFS** | Depth-First Search — pencarian mendalam, stack LIFO, memori kecil |
| **Encoder-Decoder** | Arsitektur Transformer: encoder proses input, decoder generate output |
| **Explainable AI (XAI)** | AI yang dapat menjelaskan proses pengambilan keputusan (glass box) |
| **Fine-tuning** | Penyempurnaan model pre-trained pada dataset spesifik |
| **Forward/Backward Chaining** | Forward: data→kesimpulan; Backward: hipotesis→fakta pendukung |
| **Fuzzy Logic** | Logika dengan derajat kebenaran [0,1] — mengakomodasi ketidakpastian |
| **FIS Mamdani** | Fuzzy Inference System: Fuzzifikasi → Aktivasi → Implikasi → Agregasi → Defuzzifikasi |
| **GAN** | Generative Adversarial Network — Generator vs Discriminator untuk generasi data |
| **GloVe** | Global Vectors — embedding kata berbasis statistik co-occurrence global |
| **GMM** | Gaussian Mixture Models — soft clustering probabilistik |
| **GPT** | Generative Pre-trained Transformer — decoder-only, autoregresif |
| **Heuristic Function h(n)** | Estimasi biaya dari node n ke goal |
| **Human-in-the-Loop** | Manusia sebagai pengawas & pengambil keputusan final dalam sistem AI |
| **K-Means** | Partitioning clustering — spherical, perlu parameter k |
| **LLM** | Large Language Model — model bahasa skala besar (GPT-4, Claude, Llama) |
| **LSTM** | Long Short-Term Memory — RNN dengan gates & cell state untuk long-term dependency |
| **Logika Fuzzy** | Lihat Fuzzy Logic |
| **MLM** | Masked Language Model — prediksi token tersembunyi (BERT-style) |
| **Multi-Head Attention** | Attention paralel dengan beberapa "kepala" pada Transformer |
| **NLP** | Natural Language Processing — pemrosesan bahasa alami |
| **PCA** | Principal Component Analysis — reduksi dimensi linear, maksimalkan varians |
| **Positional Encoding** | Informasi posisi token pada Transformer (sinusoidal atau learnable) |
| **ReLU** | Rectified Linear Unit — f(x) = max(0, x) |
| **RNN** | Recurrent Neural Network — untuk data sekuensial |
| **Self-Attention** | Mekanisme attention di mana setiap token memperhatikan semua token lain |
| **Silhouette Score** | Metrik validasi cluster (-1 s/d 1) — kohesi vs separasi |
| **Sistem Pakar** | Program komputer meniru pengetahuan & penalaran seorang pakar |
| **Skip-Gram** | Word2Vec: prediksi konteks dari kata target, baik untuk rare words |
| **t-SNE** | t-distributed Stochastic Neighbor Embedding — reduksi dimensi non-linear |
| **TF-IDF** | TF × IDF — pembobotan kata: frekuensi lokal × penalti global |
| **Tokenisasi** | Pemecahan teks menjadi token (kata/karakter/subword) |
| **Transfer Learning** | Pre-training → Fine-tuning untuk transfer pengetahuan model besar |
| **Transformer** | Arsitektur NLP berbasis self-attention (Vaswani et al., 2017) |
| **UCS** | Uniform Cost Search — pencarian biaya terkecil, priority queue |
| **UMAP** | Uniform Manifold Approximation — reduksi dimensi non-linear cepat |
| **UU PDP** | Undang-Undang Perlindungan Data Pribadi (UU No. 27/2022) |
| **Word Embedding** | Dense vector representasi kata (Word2Vec, GloVe) |
| **Word2Vec** | Algoritma embedding prediktif dari Google (CBOW & Skip-Gram) |

---

## 4. Latihan Soal (25 Soal Essay)

### Soal 1 (Konsep Dasar AI)
Jelaskan perbedaan utama antara **Machine Learning** dan **Deep Learning** dari segi feature engineering, jenis data, dan interpretabilitas.

<details>
<summary>Kunci Jawaban</summary>

- **Feature Engineering:** ML memerlukan feature engineering manual; DL melakukan automatic feature extraction melalui neural network berlapis.
- **Jenis Data:** ML cocok untuk data terstruktur; DL cocok untuk data kompleks seperti gambar, teks, dan suara.
- **Interpretabilitas:** ML sangat interpretable dan transparan; DL kurang transparan (black box) karena kompleksitas layer.
</details>

### Soal 2 (Searching — Ruang Keadaan)
Sebutkan 5 komponen utama dalam search problem dan jelaskan masing-masing secara singkat.

<details>
<summary>Kunci Jawaban</summary>

1. **Initial State:** Keadaan awal sebelum tindakan.
2. **Goal State:** Keadaan tujuan yang ingin dicapai.
3. **Actions (Operators):** Tindakan yang dapat dilakukan dari suatu state.
4. **Transition Model:** Fungsi yang menjelaskan hasil dari suatu tindakan.
5. **Path Cost:** Biaya yang harus dikeluarkan untuk menempuh suatu jalur solusi.
</details>

### Soal 3 (Blind Search — BFS vs DFS)
Bandingkan BFS dan DFS dalam hal: (a) struktur data yang digunakan, (b) completeness, (c) optimalitas, (d) kompleksitas ruang. Kapan sebaiknya menggunakan DFS?

<details>
<summary>Kunci Jawaban</summary>

| Aspek | BFS | DFS |
|-------|-----|-----|
| Struktur data | Queue (FIFO) | Stack (LIFO) |
| Complete | Ya | Tidak (bisa infinite loop) |
| Optimal | Ya (jika biaya seragam) | Tidak |
| Kompleksitas ruang | O(b^d) | O(bm) — lebih kecil |

Gunakan DFS jika: tidak selalu butuh solusi optimal, memiliki keterbatasan kapasitas memori, dan solusi diperkirakan banyak.
</details>

### Soal 4 (Uniform Cost Search)
Jelaskan perbedaan UCS dengan BFS. Berikan contoh biaya (cost) yang bisa digunakan dalam UCS.

<details>
<summary>Kunci Jawaban</summary>

UCS menggunakan priority queue berdasarkan biaya kumulatif g(n), sedangkan BFS menggunakan queue biasa dan mengasumsikan semua langkah sama. UCS menjamin solusi optimal untuk biaya non-negatif. Contoh cost: jarak tempuh, waktu tempuh, ongkos transportasi, konsumsi BBM, kenyamanan jalan.
</details>

### Soal 5 (Heuristic Search)
Apa itu fungsi heuristik h(n)? Jelaskan perbedaan Greedy Best-First Search dan A\* Search dalam penggunaan fungsi heuristik.

<details>
<summary>Kunci Jawaban</summary>

h(n) adalah estimasi biaya termurah dari node n ke goal state.

- **Greedy Best-First Search:** Hanya menggunakan h(n) untuk memilih node terbaik. Cepat tapi tidak optimal.
- **A\* Search:** Menggunakan f(n) = g(n) + h(n). g(n) = biaya sebenarnya ke node n, h(n) = estimasi ke goal. Optimal jika h(n) admissible.
</details>

### Soal 6 (A\* Search)
Tuliskan rumus A\* Search dan jelaskan masing-masing komponennya. Mengapa A\* dapat menjamin solusi optimal?

<details>
<summary>Kunci Jawaban</summary>

Rumus: **f(n) = g(n) + h(n)**

- **g(n):** Biaya sebenarnya dari initial state ke node n.
- **h(n):** Biaya perkiraan terbaik dari node n ke goal state.
- **f(n):** Total estimasi biaya jalur melalui node n.

A\* menjamin solusi optimal jika h(n) bersifat **admissible** (tidak pernah melebih-lebihkan biaya sebenarnya ke goal).
</details>

### Soal 7 (Neural Networks)
Sebutkan 3 kemampuan utama Neural Networks dan berikan contoh kasus untuk masing-masing.

<details>
<summary>Kunci Jawaban</summary>

1. **Classification:** SPAM detection, face recognition, diagnosa penyakit.
2. **Prediction:** Stock market prediction, gold price forecasting, prediksi harga rumah.
3. **Clustering:** Pengelompokan data tanpa label.
</details>

### Soal 8 (Neural Networks — Perhitungan)
Jelaskan elemen-elemen penyusun Neural Networks dan bagaimana proses perhitungan dari input hingga output menggunakan fungsi aktivasi sigmoid.

<details>
<summary>Kunci Jawaban</summary>

Elemen: **Neuron** (unit pemroses), **Koneksi** (hubungan antar neuron), **Bobot** (kekuatan koneksi).

Proses:
1. Input (x1, x2, ..., xn) dikalikan dengan bobot masing-masing (w1, w2, ..., wn).
2. Hasil perkalian dijumlahkan: Σ = (x1·w1 + x2·w2 + ... + xn·wn) + bias.
3. Hasil penjumlahan dimasukkan ke fungsi aktivasi sigmoid: f(x) = 1 / (1 + e^(-Σ)).
4. Output didapat. Jika output ≠ target, bobot disesuaikan melalui pelatihan.
</details>

### Soal 9 (Deep Learning)
Jelaskan perbedaan antara SLP (Single Layer Perceptron), MLP (Multi-Layer Perceptron), dan Deep Learning.

<details>
<summary>Kunci Jawaban</summary>

- **SLP:** Hanya input + output layer. Hanya untuk linear separable problems.
- **MLP:** Memiliki satu atau lebih hidden layer. Mampu menangani non-linearitas.
- **Deep Learning:** MLP dengan banyak hidden layer (deep). Mampu mempelajari representasi hierarkis secara otomatis dari data. Membutuhkan GPU untuk pelatihan skala besar.
</details>

### Soal 10 (Deep Learning — Arsitektur)
Sebutkan 5 model arsitektur deep learning beserta aplikasi utamanya.

<details>
<summary>Kunci Jawaban</summary>

1. **RNN:** Speech recognition, handwriting recognition.
2. **LSTM/GRU:** NLP, text compression, image captioning, gesture recognition.
3. **CNN:** Image recognition, video analysis, NLP.
4. **DBN (Deep Belief Networks):** Image recognition, information retrieval, failure prediction.
5. **DSN (Deep Stacking Networks):** Information retrieval, continuous speech recognition.
</details>

### Soal 11 (Sistem Pakar)
Jelaskan arsitektur inti sistem pakar. Mengapa pemisahan antara basis pengetahuan dan mesin inferensi dianggap sebagai inovasi arsitektural?

<details>
<summary>Kunci Jawaban</summary>

Arsitektur inti:
1. **Basis Pengetahuan (Knowledge Base):** Menyimpan fakta dan aturan (rule-based).
2. **Mesin Inferensi (Inference Engine):** Mekanisme penalaran untuk menarik kesimpulan.

Pemisahan keduanya inovatif karena (a) perubahan aturan/pengetahuan tidak memerlukan modifikasi mesin inferensi, (b) basis pengetahuan bisa dikembangkan secara bertahap, (c) satu mesin inferensi bisa digunakan untuk berbagai domain dengan basis pengetahuan berbeda.
</details>

### Soal 12 (Sistem Pakar — Perbandingan)
Bandingkan sistem pakar dengan sistem konvensional dari segi: representasi data, tujuan pembuatan, dan kemampuan penjelasan.

<details>
<summary>Kunci Jawaban</summary>

- **Representasi data:** SP menggunakan pengetahuan kualitatif/simbolik; sistem konvensional menggunakan data kuantitatif/numerik.
- **Tujuan:** SP bertujuan efektivitas (pencapaian tujuan tepat); sistem konvensional bertujuan efisiensi (penggunaan sumber daya minimum).
- **Penjelasan:** SP memiliki fasilitas penjelasan (explanation facility); sistem konvensional umumnya tidak bisa menjelaskan bagaimana keluaran diperoleh.
</details>

### Soal 13 (Logika Fuzzy)
Jelaskan perbedaan antara himpunan klasik (crisp) dan himpunan fuzzy. Berikan contoh penerapan logika fuzzy dalam kehidupan sehari-hari.

<details>
<summary>Kunci Jawaban</summary>

- **Himpunan Klasik:** Elemen menjadi anggota penuh (1) atau bukan sama sekali (0). Contoh: suhu ≥ 30°C = "panas", < 30°C = "tidak panas".
- **Himpunan Fuzzy:** Elemen memiliki derajat keanggotaan parsial (0 ≤ µ ≤ 1). Contoh: suhu 28°C memiliki derajat keanggotaan pada himpunan "panas" sebesar 0.6 dan "normal" sebesar 0.4.

Aplikasi: Kontrol mesin cuci (menyesuaikan siklus berdasarkan kekotoran & volume), AC inverter, ABS rem mobil, kereta api Sendai.
</details>

### Soal 14 (Fuzzy Inference System)
Jelaskan 5 tahapan dalam Fuzzy Inference System (FIS) Mamdani.

<details>
<summary>Kunci Jawaban</summary>

1. **Fuzzifikasi:** Mengubah input crisp menjadi derajat keanggotaan fuzzy.
2. **Aktivasi Aturan:** Mengevaluasi aturan IF-THEN dengan operator fuzzy (AND/OR/NOT).
3. **Implikasi:** Memotong (clipping) kurva output sesuai derajat keanggotaan hasil aktivasi.
4. **Agregasi:** Menggabungkan output semua aturan dengan operator MAX.
5. **Defuzzifikasi:** Mengubah output fuzzy kembali ke nilai crisp (metode Center of Gravity).
</details>

### Soal 15 (Unsupervised Learning — Reduksi Dimensi)
Jelaskan perbedaan PCA, t-SNE, dan UMAP dalam reduksi dimensi.

<details>
<summary>Kunci Jawaban</summary>

- **PCA:** Transformasi linear, mencari sumbu dengan varians terbesar. Sangat cepat. Baik untuk preprocessing.
- **t-SNE:** Non-linear, berbasis probabilitas (Student-t). Sangat baik untuk visualisasi 2D/3D. Lebih lambat.
- **UMAP:** Non-linear, menjaga struktur global & lokal. Sangat cepat, cocok untuk dataset besar.
</details>

### Soal 16 (Clustering — K-Means vs DBSCAN)
Bandingkan K-Means dan DBSCAN dalam hal: asumsi bentuk cluster, kebutuhan parameter, dan penanganan noise.

<details>
<summary>Kunci Jawaban</summary>

- **K-Means:** Asumsi cluster spherical (bulat) dan berukuran sama. Perlu parameter k (jumlah cluster). Tidak menangani noise dengan baik — semua titik dialokasikan ke cluster.
- **DBSCAN:** Cluster berdasarkan kepadatan (density-based). Parameter: ε (jari-jari) dan MinPts. Dapat mendeteksi noise (titik tidak masuk cluster manapun). Cluster bisa berbentuk organik/acak.
</details>

### Soal 17 (Silhouette Score)
Apa itu Silhouette Score dan bagaimana cara menginterpretasikannya?

<details>
<summary>Kunci Jawaban</summary>

Silhouette Score adalah metrik validasi cluster yang mengukur **kohesi** (kedekatan titik dalam satu cluster) vs **separasi** (jarak antar cluster). Rentang: -1 hingga 1.

- **Mendekati 1:** Cluster sangat padat dan terpisah baik (sempurna).
- **Mendekati 0:** Cluster tumpang tindih.
- **Negatif:** Titik mungkin salah cluster.
</details>

### Soal 18 (Etika AI)
Sebutkan 5 dari 10 prinsip etika AI UNESCO dan jelaskan masing-masing secara singkat.

<details>
<summary>Kunci Jawaban</summary>

1. **Proporsionalitas & Do No Harm:** AI tidak boleh digunakan untuk merugikan.
2. **Keamanan & Ketahanan:** Sistem AI harus aman dari serangan dan kegagalan.
3. **Privasi & Perlindungan Data:** Data pengguna harus dilindungi sesuai regulasi.
4. **Transparansi & Keterbukaan:** Keputusan AI harus dapat dijelaskan.
5. **Tanggung Jawab & Akuntabilitas:** Ada pihak yang bertanggung jawab atas dampak AI.
</details>

### Soal 19 (Etika AI — Regulasi Indonesia)
Jelaskan isi pokok SE Menkominfo No. 9 Tahun 2023 terkait etika AI di Indonesia.

<details>
<summary>Kunci Jawaban</summary>

SE Menkominfo No. 9/2023 mengatur etika Penyelenggara Sistem Elektronik (PSE):
1. Informasi dan keputusan algoritma harus dapat dipertanggungjawabkan ketika disebarkan ke publik.
2. AI **tidak boleh** menjadi penentu mutlak/pengambil keputusan final yang menyangkut kemanusiaan.
3. Prinsip inklusivitas & kemanusiaan harus dijunjung.
</details>

### Soal 20 (NLP — Representasi Teks)
Jelaskan perbedaan antara Bag-of-Words (BoW) dan TF-IDF dalam representasi teks. Mana yang lebih baik untuk analisis sentimen?

<details>
<summary>Kunci Jawaban</summary>

- **BoW:** Menghitung frekuensi absolut kemunculan kata. Kata umum ("the", "dan") mendapat bobot tinggi meski tidak informatif.
- **TF-IDF:** TF-IDF(t,d) = TF(t,d) × IDF(t). IDF memberi penalti pada kata yang sering muncul di seluruh korpus.

TF-IDF lebih baik untuk analisis sentimen karena secara otomatis memberi bobot rendah pada kata umum dan bobot tinggi pada kata yang indikatif terhadap sentimen (seperti "fantastic", "terrible").
</details>

### Soal 21 (NLP — Word Embedding)
Jelaskan perbedaan arsitektur CBOW dan Skip-Gram dalam Word2Vec. Kapan menggunakan masing-masing?

<details>
<summary>Kunci Jawaban</summary>

- **CBOW (Continuous Bag of Words):** Memprediksi kata target dari konteks sekitarnya. Lebih cepat, memberikan representasi halus untuk kata frekuen.
- **Skip-Gram:** Memprediksi kata konteks dari kata target. Lebih baik untuk rare words, menghasilkan representasi lebih baik pada dataset kecil.

Gunakan CBOW untuk dataset besar dengan kata frekuen; gunakan Skip-Gram untuk dataset kecil atau ketika rare words penting.
</details>

### Soal 22 (NLP — RNN/LSTM)
Jelaskan arsitektur **Many-to-One** dan **Many-to-Many** dalam RNN/LSTM. Berikan contoh aplikasi masing-masing.

<details>
<summary>Kunci Jawaban</summary>

- **Many-to-One:** Input berupa sequence, output satu label tunggal. Contoh: **Sentiment Analysis** — input rangkaian kata → output sentimen (positif/negatif).
- **Many-to-Many:** Input sequence → output sequence dengan panjang yang sama atau berbeda. Contoh: **Named Entity Recognition (NER)** — setiap token input diberi label, atau **Machine Translation** (encoder-decoder) — input bahasa sumber → output bahasa target.
</details>

### Soal 23 (NLP — Self-Attention)
Tuliskan rumus self-attention pada arsitektur Transformer. Jelaskan komponen Q, K, V dan mengapa dibagi dengan √dk.

<details>
<summary>Kunci Jawaban</summary>

Rumus: **Attention(Q,K,V) = softmax(QK^T / √dk) V**

- **Q (Query):** Representasi yang mencari informasi relevan.
- **K (Key):** Representasi yang dicocokkan dengan Query.
- **V (Value):** Representasi informasi yang akan diambil.
- **√dk:** Faktor skala untuk mencegah nilai QK^T terlalu besar sehingga gradien softmax sangat kecil (vanishing gradient).
</details>

### Soal 24 (NLP — Transfer Learning)
Jelaskan konsep transfer learning dalam NLP. Bagaimana BERT dan GPT menggunakan pendekatan pre-training dan fine-tuning?

<details>
<summary>Kunci Jawaban</summary>

Transfer learning terdiri dari:
1. **Pre-training:** Model dilatih pada dataset besar tanpa label. BERT menggunakan **Masked Language Model (MLM)** — menyembunyikan token dan memprediksinya. GPT menggunakan **Causal Language Model (CLM)** — memprediksi token berikutnya secara autoregresif.
2. **Fine-tuning:** Model disesuaikan pada dataset spesifik dengan label (analisis sentimen, NER, QA). Learning rate lebih kecil, head klasifikasi ditambahkan.

Keuntungan: Tidak perlu data berlabel besar, hasil lebih baik dari training from scratch, waktu training lebih singkat.
</details>

### Soal 25 (NLP — Aturan Emas)
Jelaskan "Aturan Emas" dalam memilih pendekatan NLP. Kapan sebaiknya menggunakan metode klasik vs deep learning?

<details>
<summary>Kunci Jawaban</summary>

Aturan Emas: **"Jangan gunakan meriam untuk membunuh nyamuk. Mulailah selalu dengan metode klasik sebagai baseline."**

- **Metode Klasik (Regex, TF-IDF, Naive Bayes):** Untuk data kecil-menengah, kecepatan kritis, pemahaman konteks rendah — seperti spam filter, analisis sentimen dasar, pembersihan data.
- **Deep Learning (Word2Vec, LSTM, Transformer):** Untuk data besar, pemahaman konteks tinggi diperlukan — seperti machine translation, text generation, NER.

Mulai dengan baseline klasik, jika performa tidak mencukupi, beralih ke deep learning.
</details>

---

> **Catatan:** Dokumen ini disusun berdasarkan materi perkuliahan Kecerdasan Tiruan (AI) — STT Texmaco Subang, hasil OCR dari seluruh file PDF (termasuk slide berbasis gambar), dilengkapi Modul Pelatnas IOAI NLP, buku Arsitektur Sistem Pakar, dan sumber referensi standar AI.
