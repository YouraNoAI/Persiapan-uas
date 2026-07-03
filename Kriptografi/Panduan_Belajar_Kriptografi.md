# Panduan Belajar: Kriptografi
## STT Texmaco Subang — Aang Samsudin, S.Kom., M.Kom.

---

## 1. Ringkasan Eksekutif

Mata kuliah Kriptografi mencakup 10 pertemuan yang membahas dari cipher klasik hingga standar enkripsi modern. Materi meliputi: Playfair Cipher, Polyalphabet Cipher (Vigenere, Beaufort, Autokey), Hill Cipher, Transposition Cipher (Rail Fence, Kolom, Ganda, Myszkowski), Super Encryption, Stream Cipher, DES (Data Encryption Standard), dan AES (Advanced Encryption Standard). Seluruh perhitungan dilakukan secara manual dengan operasi modulo 26.

---

## 2. Penjelasan Detail per Topik

### Pertemuan 1: Pengantar Kriptografi

- **Definisi Kriptografi**: Ilmu dan seni menjaga keamanan pesan dengan menyandikannya.
- **Tujuan**: Kerahasiaan (_confidentiality_), integritas data, autentikasi, non-repudiation.
- **Istilah Dasar**:
  - _Plainteks (P)_: Pesan asli yang dapat dibaca.
  - _Cipherteks (C)_: Pesan yang sudah disandikan.
  - _Kunci (K)_: Parameter rahasia untuk enkripsi/dekripsi.
  - _Enkripsi_: Proses $P \to C$.
  - _Dekripsi_: Proses $C \to P$.
- **Klasifikasi**: Kriptografi simetris (satu kunci) dan asimetris (dua kunci: publik + privat).

### Pertemuan 2: Playfair Cipher

- **Diciptakan** oleh Charles Wheatstone (1854), dipopulerkan Lord Playfair.
- **Kunci**: Matriks 5×5 (25 huruf, I dan J digabung).
- **Aturan**:
  1. Pasangkan plainteks berpasangan 2 huruf.
  2. Jika ada huruf sama dalam satu pasangan, sisipkan 'X' di antaranya.
  3. Jika jumlah huruf ganjil, tambahkan 'Z' di akhir.
- **Enkripsi** (berdasarkan posisi di matriks 5×5):
  - Jika satu baris: geser ke kanan.
  - Jika satu kolom: geser ke bawah.
  - Jika berbeda baris & kolom: ambil sudut persegi panjang (_rectangle rule_).
- **Contoh**: Kunci "TEKNIK" → matriks 5×5 (I=J):
  ```
  T E K N I/J
  A B C D F
  G H L M O
  P Q R S U
  V W X Y Z
  ```
  - Satu baris: "EK" (baris-0, kolom 1–2) → geser kanan → "KN".
  - Satu kolom: "KL" (kolom-2, baris 0 & 2) → geser bawah → "CR".
  - Beda baris & kolom: "ST" → S baris-3 kolom-3, T baris-0 kolom-0 → persegi: S → (3,0)=P, T → (0,3)=N → "PN".
- **Kelebihan**: Lebih aman dari Caesar cipher (mengenkripsi digraf, bukan huruf tunggal).
- **Kelemahan**: Rentan terhadap known-plaintext attack, analisis frekuensi digraf.

### Pertemuan 3: Polyalphabet Cipher

- **Konsep**: Menggunakan lebih dari satu alfabet substitusi secara bergantian.
- **Diciptakan** Leon Battista Alberti (1467) — disk cipher $\to$ tabula recta.
- **1. Vigenere Cipher**:
  - Ditemukan Giovan Battista Bellaso (1553), dikembangkan Blaise de Vigenere.
  - **Enkripsi**: $C_i = (P_i + K_i) \mod 26$
  - **Dekripsi**: $P_i = (C_i - K_i) \mod 26$
  - **Kunci**: Direplikasi sepanjang plainteks.
  - **Contoh**: Plainteks "STT TEXMACO SUBANG", Kunci "THEBEST"
    - S(18) + T(19) = 37 mod 26 = 11 $\to$ L
    - T(19) + H(7) = 26 mod 26 = 0 $\to$ A
    - Dan seterusnya.
  - **Tabula Recta**: Bujur sangkar Vigenere untuk enkripsi manual.
  - **Kelemahan**: Rentan terhadap Kasiski examination dan Friedman test.
- **2. Beaufort Cipher**:
  - $C_i = (K_i - P_i) \mod 26$
  - Enkripsi dan dekripsi menggunakan operasi yang sama.
- **3. Autokey Cipher**:
  - Kunci terdiri dari kunci awal + plainteks itu sendiri.
  - Lebih aman dari Vigenere standar karena periode kunci tidak tetap.

### Pertemuan 4: Hill Cipher

- **Diusulkan** Lester S. Hill (1929) — kriptografi kunci simetris berbasis matriks.
- **Tujuan**: Menciptakan cipher yang tahan terhadap analisis frekuensi.
- **Konsep**: Menggunakan matriks $m \times m$ untuk enkripsi dan dekripsi.
- **Persamaan**:
  - Enkripsi: $C = K \cdot P \mod 26$
  - Dekripsi: $P = K^{-1} \cdot C \mod 26$
- **Syarat Matriks Kunci**:
  1. **Invertible**: $K \cdot K^{-1} = I$ (matriks identitas).
  2. **Determinan coprime** terhadap 26: $\gcd(\det(K), 26) = 1$.
- **Langkah Enkripsi**:
  1. Susun plainteks menjadi vektor kolom $m \times 1$.
  2. Jika tidak genap $m$, sisipkan huruf 'x'.
  3. Kalikan matriks kunci dengan vektor plainteks.
  4. Operasikan modulo 26 pada hasil.
  5. Konversikan ke huruf menggunakan tabel alfabet.
- **Langkah Dekripsi**:
  1. Hitung invers matriks kunci modulo 26.
  2. Kalikan dengan cipherteks.
  3. Operasikan modulo 26.
- **Contoh**: Plainteks "NURUL SITI R" dengan matriks kunci $2 \times 2$ menghasilkan cipherteks "IVYHUJLDFX".
- **Keamanan**: Kuat karena operasi matriks, tetapi rentan terhadap known-plaintext attack — jika $m$ pasangan plainteks-cipherteks diketahui, matriks kunci dapat dihitung.

### Pertemuan 5: Transposition Cipher

- **Definisi**: Mengubah **posisi** huruf dalam pesan tanpa mengubah huruf itu sendiri.
- **Nama lain**: Metode Penyandian Permutasi.
- **1. Rail Fence Cipher**:
  - Menulis huruf secara "turun naik" dalam pagar imajiner.
  - Cipherteks: dibaca baris per baris.
  - Contoh: "STTSUBANG" dengan 3 rail:
    ```
    S . . U . . G
    . T . S . B . N
    . . T . . A . .
    ```
    Cipherteks: `SUG TSBN TA` (tanpa spasi: `SUGTSBNTA`).
- **2. Transposisi Kolom**:
  - Tulis plainteks dalam baris dengan panjang tetap (kunci).
  - Baca cipherteks secara kolom dengan urutan permutasi kunci.
  - Kunci didefinisikan dengan angka sesuai urutan abjad.
  - Contoh: Kunci "SUBANG" $\to$ urutan abjad S=5, U=6, B=2, A=1, N=4, G=3.
  - Baca kolom sesuai urutan angka: kolom 1 (A), kolom 2 (B), dst.
- **3. Transposisi Ganda (Double Transposition)**:
  - Melakukan transposisi kolom dua kali dengan kunci yang sama atau berbeda.
  - Contoh: Plainteks "SEKOLAH TINGGI TEXMACO", kunci #1 "SUBANG", kunci #2 "JABAR".
  - Cipherteks akhir: "NAMEKAHTXGSTOEGCILIO".
  - Tujuan: Mempersulit pemecahan.
- **4. Transposisi Myszkowski**:
  - Variasi transposisi kolom oleh Emile Victor Theodore Myszkowski (1902).
  - Pendefinisian kunci berbeda: huruf yang sama mendapat nomor yang sama.
  - Contoh: Kunci "JABAR" $\to$ 3 1 2 1 4 (bukan 4 1 3 2 5).
  - Huruf A (posisi 2 dan 4) sama-sama nomor 1.
  - Contoh: Kunci "MARIMAS" $\to$ 3 1 4 2 3 1 5.
  - Pembacaan kolom: urut berdasarkan nomor, untuk nomor yang sama baca dari kiri ke kanan.

### Pertemuan 6: Super Encryption & One Time Pad

- **Super Encryption**: Menggabungkan dua atau lebih teknik kriptografi secara berurutan.
- **Langkah**:
  1. Enkripsi dengan teknik substitusi (misal: Caesar cipher).
  2. Hasilnya dienkripsi lagi dengan transposisi (misal: kolom).
- **Contoh**: Plainteks "STT SUBANG" $\to$ Caesar kunci 3 $\to$ "VWWVXEDQJ" (spasi dihapus) $\to$ transposisi kolom kunci SUBANG:
    ```
    Tulis "VWWVXEDQJ" dalam baris (6 kolom):
    V W W V X E
    D Q J _ _ _   (_ = padding opsional)

    Urutan kolom: A=1, B=2, G=3, N=4, S=5, U=6.
    Kolom 1: V,D | Kolom 2: W,Q | Kolom 3: W,J | Kolom 4: V | Kolom 5: X | Kolom 6: E
    Baca sesuai urutan: A→kol4(V), B→kol3(WJ), G→kol6(E), N→kol5(X), S→kol1(VD), U→kol2(WQ)
    Cipherteks akhir: V WJ E X VD WQ → `VWJEXVDWQ`.
    ```
- **One Time Pad (OTP)** — Joseph Mauborgne:
  - Kunci acak sepanjang plainteks, digunakan **sekali saja** lalu dibuang.
  - Enkripsi: $C_i = (P_i + K_i) \mod 26$
  - Dekripsi: $P_i = (C_i - K_i) \mod 26$
  - **Perfect Secrecy**: Tidak dapat dipecahkan karena cipherteks tidak memiliki hubungan statistik dengan plainteks.
  - Syarat: Kunci benar-benar acak, sepanjang plainteks, hanya dipakai sekali.
  - **Kelemahan**: Distribusi kunci yang sangat panjang dan harus aman.

### Pertemuan 7: Stream Cipher

- **Definisi**: Enkripsi per bit/byte menggunakan key stream.
- **Komponen**: Plainteks + Key Stream (XOR) $\to$ Cipherteks.
- **Random Number Generator**:
  - _TRNG (True Random Number Generator)_: Menggunakan entropy dari lingkungan fisik (waktu keyboard, gerakan mouse, clock).
  - _PRNG (Pseudorandom Number Generator)_: Menggunakan seed + algoritma deterministik.
- **Kriteria Randomness**:
  - _Uniform Distribution_: Jumlah bit 0 dan 1 kurang lebih sama.
  - _Independence_: Tidak ada bagian yang dapat diterka dari bagian lain.
- **Linear Congruential Generator (LCG)** — Lehmer:
  - $X_{n+1} = (a \cdot X_n + c) \mod m$
  - Parameter: a (multiplier), c (increment), m (modulus), $X_0$ (seed).
  - Contoh buruk: periode hanya 4 dari 32 kemungkinan.
  - Contoh baik memerlukan pemilihan a, c, m yang tepat.
- **Blum Blum Shub Generator (BBSG)**:
  - Langkah:
    1. Pilih 2 bilangan prima besar p, q, dimana $p \equiv 3 \mod 4$ dan $q \equiv 3 \mod 4$.
    2. $n = p \times q$.
    3. Pilih $s$ yang relatif prima terhadap $n$.
  - $X_{i+1} = X_i^2 \mod n$
  - Bit ke-i: $B_i = X_i \mod 2$
  - Kekuatan kriptografik yang kuat, sulit diprediksi.
- **Stream Cipher Operation**: $C_i = P_i \oplus K_i$ (XOR per bit).

### Pertemuan 8-9: DES (Data Encryption Standard)

- **Sejarah**: Dikembangkan IBM (1972) berdasarkan Lucifier (Horst Feistel). Ditinjau NBS dan NSA.
- **Karakteristik**:
  - Blok cipher kunci simetri.
  - Ukuran blok: **64 bit**.
  - Ukuran kunci: 64 bit (56 bit dipakai, 8 bit paritas).
  - **16 putaran** enciphering.
- **Langkah-langkah Enkripsi DES** (contoh: plainteks "STSUBANG", kunci "THEBESTT"):
  1. **Konversi** plainteks ke biner ASCII (masing-masing karakter 8 bit) $\to$ 64 bit.
  2. **Permutasi IP** (Initial Permutation): Mengatur ulang posisi bit sesuai tabel IP.
  3. **Bagi** menjadi $L_0$ (32 bit kiri) dan $R_0$ (32 bit kanan).
  4. **Jaringan Feistel** (16 putaran): $L_i = R_{i-1}$, $R_i = L_{i-1} \oplus f(R_{i-1}, K_i)$.
  5. **Fungsi f**:
     - Ekspansi $R_{i-1}$ dari 32 ke 48 bit (tabel E).
     - XOR dengan kunci putaran $K_i$ (48 bit).
     - Substitusi S-Box (8 tabel, masing-masing 6 bit $\to$ 4 bit).
     - Permutasi fungsi P (32 bit).
  6. Setelah 16 putaran, gabungkan $R_{16}L_{16}$.
  7. **Permutasi IP-1** (Inverse IP) $\to$ cipherteks 64 bit.
- **S-Box**: Setiap S-Box adalah tabel 4×16. Baris ditentukan bit pertama + bit terakhir (2 bit), kolom ditentukan 4 bit tengah.
- **Kelemahan DES**: Kunci 56 bit rentan brute-force (dengan teknologi modern).
- **Triple DES (3DES)**: Enkripsi tiga kali dengan dua atau tiga kunci.

### Pertemuan 10: AES (Advanced Encryption Standard)

- **Latar Belakang**: DES dianggap tidak aman (brute-force). NIST mengumumkan kompetisi AES (1997).
- **Finalis**:
  1. **Rijndael** (Vincent Rijmen, Joan Daemen — Belgia) — **86 suara — MENANG**
  2. Serpent (59 suara)
  3. Twofish (31 suara)
  4. RC6 (23 suara)
  5. MARS — IBM (13 suara)
- **Ditetapkan** November 2001 (FIPS PUB 197).
- **Spesifikasi**:
  - Blok tetap **128-bit**.
  - State: Matriks 2D 4×4 byte.
  - **3 varian kunci**:

    | Varian | Panjang Kunci | Jumlah Putaran |
    |--------|---------------|----------------|
    | AES-128 | 128 bit (4 word) | 10 |
    | AES-192 | 192 bit (6 word) | 12 |
    | AES-256 | 256 bit (8 word) | 14 |

  - Jumlah kemungkinan kunci AES-128: $2^{128} \approx 3,4 \times 10^{38}$.
- **Proses Enkripsi**:
  1. **Initial Round**: AddRoundKey (XOR state dengan round key pertama).
  2. **Main Rounds (Nr-1 kali)**:
     a. **SubBytes**: Substitusi byte menggunakan S-box (non-linear).
     b. **ShiftRows**: Rotasi siklis baris-baris state (baris 0: 0, baris 1: 1, baris 2: 2, baris 3: 3).
     c. **MixColumns**: Perkalian matriks di GF($2^8$).
     d. **AddRoundKey**: XOR dengan round key.
  3. **Final Round**: SubBytes $\to$ ShiftRows $\to$ AddRoundKey (**tanpa MixColumns**).
- **Key Expansion**: Round keys dihasilkan dari cipher key menggunakan Rijndael key schedule.
- **Keunggulan AES**: Cepat (hardware dan software), aman, efisien, standar global.
- **Aplikasi**: Wi-Fi (WPA2/WPA3), HTTPS (TLS), BitLocker, FileVault, Signal.

---

## 3. Glosarium Istilah Kunci

| Istilah | Definisi |
|---------|----------|
| **AES** | Advanced Encryption Standard — standar enkripsi blok modern |
| **Autokey Cipher** | Polyalphabet cipher dengan kunci + plainteks sebagai key stream |
| **Beaufort Cipher** | Polyalphabet cipher dengan C_i = (K_i - P_i) mod 26 |
| **Blum Blum Shub** | PRNG kriptografik kuat berbasis quadratic residuosity |
| **Caesar Cipher** | Substitusi dengan pergeseran tetap (tiap huruf digeser n posisi) |
| **Cipherteks** | Pesan terenkripsi (tidak dapat dibaca tanpa kunci) |
| **DES** | Data Encryption Standard — blok cipher 64-bit standar era 1970-an |
| **Digraf** | Pasangan 2 huruf (unit enkripsi pada Playfair) |
| **Fungsi Feistel** | Struktur iteratif yang membagi blok menjadi L dan R |
| **Hill Cipher** | Enkripsi berbasis matriks dengan operasi modulo 26 |
| **Invertible Matrix** | Matriks yang memiliki invers (K * K^(-1) = I) |
| **LCG (Linear Congruential Generator)** | PRNG dengan rumus X_{n+1} = (aX_n + c) mod m |
| **Myszkowski** | Variasi transposisi dengan penomoran kunci yang sama untuk huruf sama |
| **One Time Pad** | Cipher dengan kunci acak sepanjang plainteks, perfect secrecy |
| **Plainteks** | Pesan asli yang belum dienkripsi |
| **Polyalphabet Cipher** | Cipher yang menggunakan lebih dari satu alfabet substitusi |
| **PRNG** | Pseudorandom Number Generator — pembangkit bilangan acak semu |
| **Rail Fence** | Transposisi dengan penulisan huruf secara turun-naik |
| **S-Box** | Substitution box — tabel lookup untuk substitusi non-linear |
| **Stream Cipher** | Enkripsi per bit/byte menggunakan key stream (XOR) |
| **Super Encryption** | Kombinasi dua+ teknik enkripsi berurutan |
| **Transposisi Ganda** | Dua kali transposisi kolom berurutan |
| **Transposisi Kolom** | Menulis baris, membaca kolom dengan permutasi kunci |
| **TRNG** | True Random Number Generator — acak dari sumber fisik |
| **Vigenere Cipher** | Polyalphabet cipher dengan C_i = (P_i + K_i) mod 26 |
| **XOR** | Exclusive-OR — operasi bitwise untuk stream cipher |

---

## 4. Latihan Soal (Essay)

**Soal 1:** Jelaskan perbedaan antara kriptografi simetris dan asimetris. Berikan contoh masing-masing.

<details>
<summary>Kunci Jawaban</summary>
Simetris: Satu kunci yang sama digunakan untuk enkripsi dan dekripsi. Cepat, cocok untuk data besar. Contoh: DES, AES, Playfair, Vigenere. Asimetris: Dua kunci berbeda — publik (enkripsi) dan privat (dekripsi). Lebih lambat, cocok untuk pertukaran kunci. Contoh: RSA, ECC. Sistem modern sering menggabungkan keduanya (hybrid): asimetris untuk pertukaran kunci, simetris untuk enkripsi data.
</details>

**Soal 2:** Plainteks "STT TEXMACO SUBANG" akan dienkripsi dengan Vigenere Cipher menggunakan kunci "THEBEST". Tentukan cipherteks untuk 4 huruf pertama.

<details>
<summary>Kunci Jawaban</summary>
Konversi huruf ke angka (A=0, B=1, ..., Z=25):
S(18) + T(19) = 37 mod 26 = 11 = L
T(19) + H(7) = 26 mod 26 = 0 = A
T(19) + E(4) = 23 mod 26 = 23 = X
spasi diabaikan (TEXMACO)
T(19) + B(1) = 20 mod 26 = 20 = U
Empat huruf pertama cipherteks: L A X U
</details>

**Soal 3:** Jelaskan mengapa matriks kunci pada Hill Cipher harus invertible dan memiliki determinan coprime terhadap 26.

<details>
<summary>Kunci Jawaban</summary>
Matriks kunci harus invertible ($K \cdot K^{-1} = I$) agar dekripsi dapat dilakukan — dekripsi Hill Cipher menggunakan $K^{-1}$ untuk mengembalikan cipherteks ke plainteks. Determinan harus coprime terhadap 26 agar invers matriks modulo 26 dapat dihitung. Jika $\gcd(\det(K), 26) \neq 1$, maka $K^{-1} \mod 26$ tidak ada (determinan tidak memiliki invers modulo 26).
</details>

**Soal 4:** Sebutkan dan jelaskan 4 algoritma transposisi yang dipelajari dalam kriptografi.

<details>
<summary>Kunci Jawaban</summary>
1. Rail Fence: Menulis huruf turun-naik dalam pagar imajiner, membaca baris per baris. 2. Transposisi Kolom: Menulis plainteks dalam baris, membaca kolom berdasarkan urutan abjad kunci. 3. Transposisi Ganda: Transposisi kolom dilakukan dua kali dengan kunci sama/beda. 4. Myszkowski: Variasi transposisi kolom di mana huruf yang sama dalam kunci mendapat nomor yang sama.
</details>

**Soal 5:** Jelaskan perbedaan antara transposisi kolom standar dan transposisi Myszkowski dalam pendefinisian kunci.

<details>
<summary>Kunci Jawaban</summary>
Transposisi kolom standar: Setiap huruf dalam kunci diberi nomor sesuai urutan abjad. Huruf yang sama tetap diberi nomor berbeda secara berurutan. Contoh: "JABAR" $\to$ 4 1 3 2 5. Myszkowski: Huruf yang sama dalam kunci mendapat nomor yang sama. "JABAR" $\to$ 3 1 2 1 4. Pembacaan kolom untuk nomor yang sama dilakukan dari kiri ke kanan.
</details>

**Soal 6:** Plainteks "STT SUBANG" dienkripsi dengan Caesar cipher kunci 3, lalu hasilnya dienkripsi dengan transposisi kolom kunci "SUBANG". Jelaskan proses super enkripsi ini.

<details>
<summary>Kunci Jawaban</summary>
Super enkripsi menggabungkan substitusi + transposisi. Langkah 1 (Caesar cipher kunci 3): S(+3)=V, T(+3)=W, T(+3)=W, spasi, S(+3)=V, U(+3)=X, B(+3)=E, A(+3)=D, N(+3)=Q, G(+3)=J. Hasil: "VWWVXEDQJ". Langkah 2 (Transposisi kolom kunci SUBANG): S=5, U=6, B=2, A=1, N=4, G=3. Susun cipherteks dalam baris, baca kolom sesuai urutan: A(1), B(2), G(3), N(4), S(5), U(6).
</details>

**Soal 7:** Jelaskan konsep One Time Pad (OTP). Mengapa OTP dianggap memiliki perfect secrecy?

<details>
<summary>Kunci Jawaban</summary>
OTP (Joseph Mauborgne) adalah pengembangan Vernam Cipher: kunci acak sepanjang plainteks, digunakan sekali, lalu dibuang. Enkripsi: $C_i = (P_i + K_i) \mod 26$. Perfect secrecy karena cipherteks tidak memiliki hubungan statistik dengan plainteks — semua plainteks dengan panjang yang sama memiliki kemungkinan yang sama menghasilkan cipherteks tertentu. Syarat: kunci benar-benar acak, sepanjang plainteks, hanya sekali pakai.
</details>

**Soal 8:** Jelaskan perbedaan TRNG dan PRNG beserta contoh masing-masing.

<details>
<summary>Kunci Jawaban</summary>
TRNG (True RNG): Mengambil entropy dari sumber fisik (waktu keyboard, gerakan mouse, clock, suhu). Hasil benar-benar acak. PRNG (Pseudorandom RNG): Menggunakan seed + algoritma deterministik untuk menghasilkan urutan yang tampak acak. Hasil dapat direproduksi dengan seed yang sama. Contoh TRNG: pengukuran radiasi latar. Contoh PRNG: LCG ($X_{n+1} = (aX_n + c) \mod m$), Blum Blum Shub.
</details>

**Soal 9:** Jelaskan cara kerja Linear Congruential Generator (LCG). Apa yang dimaksud dengan periode dalam LCG?

<details>
<summary>Kunci Jawaban</summary>
LCG (Lehmer) menggunakan rumus $X_{n+1} = (a \cdot X_n + c) \mod m$. Parameter: a (multiplier), c (increment), m (modulus), $X_0$ (seed). Periode adalah panjang siklus unik sebelum urutan berulang. LCG dengan a=5, c=1, m=32, $X_0$=7 menghasilkan urutan {7, 17, 23, 1, 7, 17, ...} — periode hanya 4 dari 32 kemungkinan. LCG yang baik memiliki periode sepanjang m.
</details>

**Soal 10:** Jelaskan prosedur Blum Blum Shub Generator (BBSG) dan mengapa dianggap kuat secara kriptografik.

<details>
<summary>Kunci Jawaban</summary>
BBSG: 1) Pilih prima p dan q dengan $p \equiv 3 \mod 4$, $q \equiv 3 \mod 4$. 2) $n = p \times q$. 3) Pilih s yang relatif prima terhadap n. 4) $X_0 = s^2 \mod n$. 5) $X_{i+1} = X_i^2 \mod n$. 6) Bit ke-i: $B_i = X_i \mod 2$. Kuat secara kriptografik karena keamanannya berbasis pada kesulitan faktorisasi n — memprediksi bit berikutnya tanpa mengetahui p dan q setara dengan memecahkan Quadratic Residuosity Problem.
</details>

**Soal 11:** Jelaskan arsitektur Jaringan Feistel yang digunakan dalam DES. Tuliskan persamaan untuk setiap putaran.

<details>
<summary>Kunci Jawaban</summary>
Jaringan Feistel membagi blok data menjadi dua bagian: L (kiri) dan R (kanan), masing-masing 32 bit untuk DES. Setiap putaran: $L_i = R_{i-1}$, $R_i = L_{i-1} \oplus f(R_{i-1}, K_i)$. Fungsi f terdiri dari: ekspansi R (32$\to$48 bit), XOR dengan kunci putaran, substitusi S-Box (48$\to$32 bit), dan permutasi P. Keuntungan: Enkripsi dan dekripsi menggunakan algoritma yang sama (hanya kunci putaran dibalik).
</details>

**Soal 12:** Dalam contoh DES dengan plainteks "STSUBANG" dan kunci "THEBESTT", hitung nilai L1 pada putaran pertama.

<details>
<summary>Kunci Jawaban</summary>
Langkah 1: Konversi plainteks ke biner ASCII (64 bit).
Langkah 2: Permutasi IP $\to$ baris 64 bit baru.
Langkah 3: Bagi menjadi L0 (32 bit kiri) dan R0 (32 bit kanan).
L0 = 11111111000011111100101010101101
R0 = 00000000000000000100000011010101
L1 = R0 (berdasarkan persamaan Feistel $L_i = R_{i-1}$)
L1 = 00000000000000000100000011010101
</details>

**Soal 13:** Jelaskan peran S-Box dalam algoritma DES. Bagaimana cara menentukan baris dan kolom pada S-Box?

<details>
<summary>Kunci Jawaban</summary>
S-Box (Substitution Box) adalah inti keamanan DES — melakukan substitusi non-linear yang membuat DES tahan terhadap kriptanalisis linear dan diferensial. DES memiliki 8 S-Box berbeda, masing-masing memetakan 6 bit input menjadi 4 bit output. Cara: Input 6 bit dibagi: bit pertama + bit terakhir menentukan baris (2 bit $\to$ 0-3), 4 bit tengah menentukan kolom (0-15). Nilai pada koordinat tersebut adalah output 4 bit.
</details>

**Soal 14:** Ceritakan sejarah singkat AES — mulai dari alasan penggantian DES hingga penetapan Rijndael sebagai pemenang.

<details>
<summary>Kunci Jawaban</summary>
DES dianggap tidak aman karena kunci 56 bit dapat ditemukan brute-force. 1997: NIST mengumumkan kompetisi AES. 15 algoritma diajukan, 5 finalis Agustus 1999: Rijndael (86 suara), Serpent (59), Twofish (31), RC6 (23), MARS (13). November 2001: Rijndael ditetapkan sebagai AES (FIPS PUB 197). Kriteria: keamanan tinggi, efisien di software/hardware, fleksibel ukuran kunci (128/192/256), publik, implementasi mudah.
</details>

**Soal 15:** Jelaskan 4 operasi utama dalam setiap putaran AES (kecuali initial/final round).

<details>
<summary>Kunci Jawaban</summary>
1. SubBytes: Substitusi tiap byte state dengan S-box (non-linear, invertible). 2. ShiftRows: Rotasi siklis — baris 0 tidak dirotasi, baris 1 dirotasi 1 byte, baris 2 dirotasi 2 byte, baris 3 dirotasi 3 byte. 3. MixColumns: Perkalian matriks — tiap kolom state dikalikan dengan polinomial tetap di GF(2^8). 4. AddRoundKey: XOR state dengan round key yang diturunkan dari cipher key.
</details>

**Soal 16:** Mengapa AES menggunakan ukuran blok tetap 128-bit? Apa perbedaan AES-128, AES-192, dan AES-256?

<details>
<summary>Kunci Jawaban</summary>
Ukuran blok 128-bit adalah standar yang dipilih NIST untuk keseimbangan keamanan dan efisiensi. Perbedaan: AES-128 (kunci 128 bit, 10 putaran), AES-192 (kunci 192 bit, 12 putaran), AES-256 (kunci 256 bit, 14 putaran). Makin panjang kunci, makin banyak putaran, makin aman tapi lebih lambat. AES-128 cukup untuk keamanan umum, AES-256 untuk keamanan tinggi (militer/pemerintahan).
</details>

**Soal 17:** Sebutkan dan jelaskan 5 aplikasi nyata AES dalam kehidupan sehari-hari.

<details>
<summary>Kunci Jawaban</summary>
1. Wi-Fi (WPA2/WPA3): Mengenkripsi komunikasi nirkabel. 2. HTTPS/TLS: Mengamankan browsing web. 3. BitLocker/FileVault: Enkripsi hard disk penuh. 4. Signal/WhatsApp: Enkripsi pesan instan. 5. VPN: Mengenkripsi seluruh lalu lintas internet.
</details>

**Soal 18:** Bandingkan Hill Cipher dan DES dalam hal: jenis operasi, ukuran blok, dan keamanan terhadap analisis frekuensi.

<details>
<summary>Kunci Jawaban</summary>
Hill Cipher: Operasi matriks (perkalian vektor), blok variabel ($m \times m$), tahan terhadap analisis frekuensi huruf tunggal (karena mengenkripsi dalam blok). DES: Operasi Feistel (substitusi + permutasi + XOR), blok tetap 64 bit, sangat tahan terhadap analisis frekuensi karena S-Box non-linear dan 16 putaran. DES jauh lebih aman, namun Hill Cipher lebih sederhana secara konsep.
</details>

**Soal 19:** Seorang kriptanalis ingin memecahkan Vigenere Cipher. Metode apa yang dapat digunakan? Jelaskan.

<details>
<summary>Kunci Jawaban</summary>
Dua metode utama: 1) Kasiski Examination: Mencari kata yang berulang dalam cipherteks untuk memperkirakan panjang kunci (jarak antar pengulangan). 2) Friedman Test: Menggunakan Index of Coincidence untuk memperkirakan panjang kunci secara statistik. Setelah panjang kunci diketahui, cipherteks dibagi menjadi kelompok yang dienkripsi dengan huruf kunci yang sama, dan masing-masing dianalisis seperti Caesar cipher.
</details>

**Soal 20:** Sebutkan syarat-syarat yang harus dipenuhi oleh matriks kunci pada Hill Cipher agar dapat digunakan untuk enkripsi dan dekripsi.

<details>
<summary>Kunci Jawaban</summary>
1. Matriks harus invertible: $K \cdot K^{-1} = I$. 2. Determinan matriks harus coprime (relatif prima) terhadap 26: $\gcd(\det(K), 26) = 1$. Jika determinan genap (faktor 2) atau kelipatan 13, maka invers modulo 26 tidak ada. 3. Ukuran matriks $m \times m$ harus dipilih sehingga plainteks dapat dibagi menjadi blok $m$ huruf.
</details>

**Soal 21:** Bandingkan stream cipher dan block cipher. Berikan contoh masing-masing.

<details>
<summary>Kunci Jawaban</summary>
Stream Cipher: Enkripsi per bit/byte secara kontinu menggunakan key stream. Cepat, cocok untuk data real-time. Contoh: RC4, A5/1 (GSM). Block Cipher: Enkripsi per blok data (64/128 bit). Lebih aman, cocok untuk data tersimpan. Contoh: DES (64 bit), AES (128 bit). Stream cipher sederhana tetapi rentan jika key stream digunakan ulang. Block cipher lebih kompleks tetapi lebih tahan terhadap kriptanalisis.
</details>

**Soal 22:** Buatlah contoh enkripsi sederhana menggunakan Hill Cipher: Plainteks "HI" dengan matriks kunci $\begin{bmatrix} 3 & 3 \\ 2 & 5 \end{bmatrix}$. Tentukan cipherteks.

<details>
<summary>Kunci Jawaban</summary>
Konversi: H=7, I=8. Vektor plainteks: $\begin{bmatrix} 7 \\ 8 \end{bmatrix}$.
Enkripsi: $C = K \cdot P \mod 26$
$\begin{bmatrix} 3 & 3 \\ 2 & 5 \end{bmatrix} \cdot \begin{bmatrix} 7 \\ 8 \end{bmatrix} \mod 26$
= $\begin{bmatrix} 3(7) + 3(8) \\ 2(7) + 5(8) \end{bmatrix} \mod 26$
= $\begin{bmatrix} 21 + 24 \\ 14 + 40 \end{bmatrix} \mod 26$
= $\begin{bmatrix} 45 \\ 54 \end{bmatrix} \mod 26$
= $\begin{bmatrix} 19 \\ 2 \end{bmatrix}$
Cipherteks: 19 = T, 2 = C. Hasil: "TC"
</details>

---

> **Catatan 1**: Semua perhitungan kriptografi dalam materi ini menggunakan operasi **modulo 26** untuk korespondensi dengan alfabet A-Z (A=0, B=1, ..., Z=25).

> **Catatan 2**: Slide kuliah yang tersedia bernomor 3–14, tetapi pertemuan 2, 12, dan 13 tidak tercakup dalam file PDF yang dilampirkan. Konten pertemuan 1 (Pengantar) disusun berdasarkan pengetahuan umum kriptografi, bukan dari slide asli.
