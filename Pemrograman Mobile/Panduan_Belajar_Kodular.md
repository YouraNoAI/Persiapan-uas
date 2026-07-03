# Panduan Belajar: Pemrograman Mobile — Kodular
## STT Texmaco Subang

---

## 1. Ringkasan Eksekutif

Kodular adalah platform _no-code_ berbasis web untuk membuat aplikasi Android tanpa menulis kode pemrograman. Menggunakan antarmuka _drag-and-drop_ dengan blok visual (mirip Scratch/MIT App Inventor). Materi mencakup: pengenalan Kodular, antarmuka Designer dan Blocks, komponen dasar, event handling, penyimpanan data, monetisasi, dan publikasi ke Google Play Store.

---

## 2. Penjelasan Detail per Topik

### 2.1 Pengenalan Kodular

- **Akses**: https://www.kodular.io — platform berbasis web (tidak perlu install).
- **Kelebihan Kodular**:
  - _No-code_: Tanpa menulis kode, menggunakan blok visual.
  - _Drag-and-drop_: Desain UI dengan menarik komponen.
  - _Export APK_: Langsung menghasilkan file .apk untuk instalasi Android.
  - _Monetisasi_: Dukungan iklan (AdMob) dan pembelian dalam aplikasi.
  - _Komunitas_: Forum aktif dan banyak tutorial.
- **Keterbatasan** (penting diketahui):
  - **Android only**: Kodular dirancang khusus untuk Android — tidak dapat menghasilkan aplikasi iOS.
  - Performa lebih rendah dibanding aplikasi native Java/Kotlin.
  - Fitur yang sangat kompleks atau membutuhkan hardware spesifik mungkin sulit atau tidak dapat diimplementasikan.
  - Ketergantungan pada platform Kodular: jika Kodular tutup, proyek hanya bisa dibuka di MIT App Inventor (terbatas).

### 2.2 Antarmuka Kodular

- **Designer**: Area untuk merancang tampilan aplikasi.
  - _Palette_: Komponen yang tersedia (User Interface, Layout, Sensors, dll).
  - _Viewer_: Pratinjau tampilan aplikasi di layar ponsel.
  - _Components Tree_: Daftar hierarki komponen.
  - _Properties Panel_: Mengatur properti komponen (teks, warna, ukuran).
- **Blocks**: Area untuk memprogram logika aplikasi.
  - _Built-in Blocks_: Control, Logic, Math, Text, Lists, Colors, Variables.
  - _Component-Specific Blocks_: Blok khusus untuk setiap komponen.
  - _Screen Blocks_: Event pada level screen.

### 2.3 Komponen Dasar

- **User Interface**:
  - _Button_: Tombol — properti: Text, BackgroundColor, Enabled.
  - _Label_: Teks statis — properti: Text, FontSize, TextColor.
  - _TextBox_: Input teks — properti: Hint, NumbersOnly, Password.
  - _Image_: Menampilkan gambar — properti: Picture.
  - _WebViewer_: Menampilkan halaman web.
  - _CheckBox_: Pilihan ganda.
  - _ListPicker_: Memilih item dari daftar.
  - _Slider_: Input nilai dengan geser.
  - _Switch_: Tombol on/off.
  - _DatePicker / TimePicker_: Memilih tanggal/waktu.

- **Layout** (tata letak):
  - _HorizontalArrangement_: Menyusun komponen secara horizontal.
  - _VerticalArrangement_: Menyusun komponen secara vertikal.
  - _TableArrangement_: Menyusun dalam grid.
  - _Scrollable_: Halaman dapat digulir.

- **Sensors**:
  - _AccelerometerSensor_: Mendeteksi gerakan (goyang).
  - _LocationSensor_: Mendapatkan lokasi GPS.
  - _ProximitySensor_: Mendeteksi jarak objek.
  - _Clock (Timer)_: Menjalankan kode periodik.

- **Storage**:
  - _TinyDB_: Penyimpanan data key-value persisten lokal.
  - _FileManager_: Membaca/menulis file.
  - _TinyWebDB_: Database key-value berbasis web.
  - _CloudDB_: Sinkronisasi data antar perangkat via Firebase.

- **Connectivity**:
  - _Web_: HTTP request (GET/POST) ke API.
  - _FirebaseDB_: Firebase Realtime Database.
  - _FirestoreDB_: Firebase Firestore.
  - _ActivityStarter_: Membuka aplikasi lain atau intent Android.

- **Media & Drawing**:
  - _Camera_: Mengambil foto.
  - _Camcorder_: Merekam video.
  - _Player_: Memutar audio/video.
  - _SoundRecorder_: Merekam suara.
  - _Canvas_: Menggambar bentuk dan grafik.

### 2.4 Event Handling (Blok Logika)

- **Kategori Blok** (di tab Blocks):
  - _Control_: If/else, For each, While, Do it, Jika-maka, Tunggu.
  - _Logic_: True/false, And, Or, Not, Equal, Compare.
  - _Math_: +, -, ×, ÷, min, max, sqrt, random integer, round.
  - _Text_: Join, Length, Split, Replace, Substring, Uppercase/Lowercase.
  - _Lists_: Create, Add, Remove, Get, Set, Length, Contains.
  - _Colors_: Basic colors, Make color.
  - _Variables_: Global, local (initialize, set, get).
  - _Procedures_: Fungsi/prosedur buatan sendiri.

- **Event Blok per Komponen**:
  - _Button.Click_: Saat tombol diklik.
  - _TextBox.TextChanged_: Saat teks berubah.
  - _Screen.Initialize_: Saat screen pertama dibuka.
  - _Clock.Timer_: Berulang setiap interval.
  - _LocationSensor.LocationChanged_: Posisi GPS berubah.
  - _Web.GotText_: Respon dari HTTP request diterima.

- **Contoh Logika Sederhana** (susunan blok visual):
  - Blok pemicu: `Button1.Click`
  - Di dalamnya: blok `set Label1.Text to`
  - Nilai yang di-set: blok `join` dengan dua parameter — teks `"Halo, "` dan `TextBox1.Text`

### 2.5 Variabel dan Tipe Data

- **Variabel Global**: Dapat diakses dari seluruh screen dalam project.
- **Variabel Lokal**: Hanya dalam prosedur/blok tertentu.
- **Tipe Data**: Number, Text, Boolean, List, Color, Component.
- **Konversi Tipe**: Text $\to$ Number (math block), Number $\to$ Text (join).

### 2.6 Intent dan Aktivitas

- **ActivityStarter**: Membuka screen lain dalam aplikasi atau aplikasi eksternal.
  - Action: Intent action (android.intent.action.VIEW).
  - ActivityClass: Kelas spesifik untuk komponen dalam aplikasi.
  - ActivityPackage: Paket aplikasi target.
  - DataUri: URI data yang dikirim.
  - ExtraKey, ExtraValue: Data tambahan.

- **OpenScreen**: Berpindah antar screen dalam project yang sama.
  - Gunakan blok `open another screen` (dari kategori Control), isi parameter dengan nama screen tujuan (misal "Screen2").
  - Gunakan blok `open another screen with start value` untuk membuka screen sambil mengirim data.

### 2.7 Penyimpanan Data Lokal

- **TinyDB**: Database key-value lokal.
  - **Menyimpan**: Gunakan blok `call TinyDB1.StoreValue` — isi parameter `tag` (nama data) dan `valueToStore` (nilai).
  - **Membaca**: Gunakan blok `call TinyDB1.GetValue` — isi parameter `tag` dan `valueIfTagNotThere` (nilai default jika data belum ada).
  - **Hapus semua**: blok `call TinyDB1.ClearAll`.
  - **Hapus satu**: blok `call TinyDB1.ClearTag` dengan parameter `tag`.
  - Contoh penggunaan: menyimpan skor tertinggi game, pengaturan aplikasi, data sesi login.

- **FileManager**: Membaca/menulis file teks.
  - **Menulis**: blok `call FileManager1.Write` — isi parameter `fileName` (nama file) dan `text` (isi teks).
  - **Membaca**: blok `call FileManager1.Read` — isi parameter `fileName`. Hasil dibaca melalui event `FileManager1.GotText`.

- **TinyWebDB**: Database key-value berbasis web.
  - Membutuhkan server service (Kodular menyediakan default).
  - Sinkronisasi data antar perangkat.

### 2.8 Firebase Integration

- **FirebaseDB (Realtime)**:
  - Sinkronisasi data real-time antar perangkat.
  - Struktur JSON.
  - Operasi: StoreValue, GetValue, ChildChanged, TagList.
  - Konfigurasi: Firebase URL + secret.
  - **Peringatan keamanan**: Jangan pernah membagikan Firebase secret Anda di forum publik, kode contoh, atau screenshot. Secret ini memberikan akses penuh ke database Anda.

- **FirestoreDB**:
  - Database NoSQL modern dari Firebase.
  - Koleksi, Dokumen, Field.
  - Lebih terstruktur dibanding Realtime.
  - Operasi: AddDocument, GetDocument, UpdateDocument, DeleteDocument, Query.

### 2.9 OneSignal Push Notification

- **OneSignal** adalah layanan push notification pihak ketiga yang terintegrasi di Kodular.
- Komponen: **OneSignal Notifications** (dari kategori Social).
- Cara penggunaan:
  1. Daftar di [onesignal.com](https://onesignal.com), buat aplikasi baru, dapatkan **App ID**.
  2. Tambahkan komponen OneSignal Notifications ke proyek.
  3. Isi properti `AppID` dengan ID dari dashboard OneSignal.
  4. Inisialisasi saat Screen.Initialize: gunakan blok `call OneSignal1.Initialize`.
  5. Event `OneSignal1.NotificationReceived` untuk menangani notifikasi masuk.
  6. Kirim notifikasi dari dashboard OneSignal atau via REST API OneSignal.
- Fitur: push ke semua pengguna, segmentasi, scheduled notifications, deep linking.

### 2.10 Backpack (Copy-Paste Blok)

- **Backpack** adalah fitur untuk menyalin blok antar screen maupun antar proyek yang berbeda.
- Ikon Backpack terletak di pojok kanan atas halaman Blocks.
- **Cara pakai**:
  - Drag blok dari workspace ke ikon Backpack → blok tersalin (tersimpan di cloud, persisten antar sesi login).
  - Klik ikon Backpack → flyout terbuka → klik blok di flyout → blok ditempelkan di workspace.
- Berguna untuk: memindahkan logika kompleks antar screen, berbagi kode antar proyek.

### 2.11 Ekstensi (.aix)

- **Extensions** adalah file `.aix` yang menambahkan fungsionalitas di luar komponen bawaan Kodular.
- Dapat dibuat sendiri menggunakan **Java** (panduan: [Create Extensions](https://docs.kodular.io/guides/extensions/create-extensions/)).
- **Cara mengimpor**:
  1. Di halaman Designer, gulir ke bagian paling bawah Palette.
  2. Klik "Import Extension".
  3. Pilih file `.aix` dari komputer.
  4. Ekstensi muncul sebagai komponen baru di Palette.
- **Kodular Methods**: API internal yang disediakan Kodular untuk pengembang ekstensi, memungkinkan akses ke fungsi-fungsi inti Kodular.
- **Sumber ekstensi**: Kodular Community, GitHub, atau buat sendiri.

### 2.12 Monetisasi dan Iklan

- **AdMob Banner**: Iklan banner di bagian layar.
  - Komponen: AdMobBanner.
  - Properti: AdUnitID, Visible.
  - Event: AdLoaded, AdFailedToLoad, AdClicked.

- **AdMob Interstitial**: Iklan layar penuh.
  - Komponen: AdMobInterstitial.
  - LoadAd() → ShowAd().
  - Muncul di sela-sela aktivitas.

- **AdMob Rewarded Video**: Iklan dengan imbalan.
  - Pengguna menonton video iklan → mendapat reward.
  - Event: AdRewarded.

### 2.13 Publikasi ke Google Play Store

- **Langkah**:
  1. Siapkan aset: ikon aplikasi (512×512 + 1024×512 feature graphic), screenshot.
  2. Export APK via Kodular: Build → Android App (APK).
     - Atur: Package Name (com.nama.app), Version Code, Version Name, Min SDK.
  3. Sign APK: Kodular menangani signing.
  4. Buat akun Google Play Developer ($25 sekali bayar).
  5. Google Play Console: Create app → isi deskripsi, kategori, rating.
  6. Upload APK → Isi Store Listing → Submit for review.
- **Kebutuhan Store Listing**: Judul, deskripsi singkat, deskripsi lengkap, screenshot, ikon, feature graphic.
- **Kebijakan**: Kepatuhan terhadap kebijakan Google Play (data pengguna, iklan, konten).

### 2.14 Debugging

- **Kodular Debugger**: Mode debug yang menampilkan error.
- **Notifier**: Menampilkan pesan debug.
  - blok `call Notifier1.ShowAlert` — menampilkan popup sementara (toast).
  - blok `call Notifier1.ShowMessageDialog` — menampilkan dialog dengan judul, pesan, dan tombol OK.
- **Logcat**: Cek log error melalui ADB atau Android Studio.

---

## 3. Glosarium Istilah Kunci

| Istilah | Definisi |
|---------|----------|
| **ActivityStarter** | Komponen untuk membuka intent/screen lain |
| **AdMob** | Platform iklan Google untuk monetisasi aplikasi |
| **APK** | Android Package Kit — format distribusi aplikasi Android |
| **Blok** | Unit logika visual di Kodular (drag-and-drop programming) |
| **CloudDB** | Database real-time Kodular berbasis Firebase |
| **Component Tree** | Struktur hierarki komponen di Designer |
| **Designer** | Area desain UI di Kodular |
| **Event Handler** | Blok yang merespons event (klik, perubahan teks, timer) |
| **FirebaseDB** | Firebase Realtime Database — sinkronisasi real-time |
| **FirestoreDB** | Firebase Firestore — database NoSQL modern |
| **Intent** | Mekanisme Android untuk berpindah antar aktivitas |
| **Kodular** | Platform no-code untuk membuat aplikasi Android |
| **No-Code** | Pengembangan aplikasi tanpa menulis kode pemrograman |
| **Notifier** | Komponen untuk menampilkan pesan/dialog |
| **OneSignal** | Layanan push notification pihak ketiga |
| **Package Name** | Identitas unik aplikasi (com.nama.app) |
| **Backpack** | Fitur copy-paste blok antar screen/proyek (cloud) |
| **Extension (.aix)** | File tambahan untuk menambah fungsionalitas di luar komponen bawaan |
| **TinyDB** | Database key-value lokal persisten |
| **TinyWebDB** | Database key-value berbasis web |

---

## 4. Latihan Soal (Essay)

**Soal 1:** Jelaskan apa itu Kodular dan apa kelebihan utamanya dibanding pemrograman Android native.

<details>
<summary>Kunci Jawaban</summary>
Kodular adalah platform no-code berbasis web untuk membuat aplikasi Android tanpa menulis kode. Kelebihan: 1) Tidak perlu menguasai Java/Kotlin. 2) Drag-and-drop UI dan blok logika — cepat untuk prototipe. 3) Export APK langsung. 4) Dukungan AdMob untuk monetisasi. 5) Komunitas besar. Kekurangan: 1) Hanya Android. 2) Performa lebih rendah. 3) Fitur kompleks terbatas. 4) Ketergantungan pada platform.
</details>

**Soal 2:** Sebutkan 3 jenis komponen Layout di Kodular dan jelaskan fungsinya.

<details>
<summary>Kunci Jawaban</summary>
1. HorizontalArrangement: Menyusun komponen secara horizontal (berdampingan). 2. VerticalArrangement: Menyusun komponen secara vertikal (ke bawah). 3. TableArrangement: Menyusun komponen dalam grid baris × kolom. Layout digunakan untuk mengatur posisi komponen agar UI rapi dan responsif.
</details>

**Soal 3:** Jelaskan perbedaan antara TinyDB, TinyWebDB, dan FirebaseDB.

<details>
<summary>Kunci Jawaban</summary>
TinyDB: Penyimpanan key-value lokal di perangkat — data hanya tersimpan di satu perangkat, hilang jika app dihapus. Cocok untuk pengaturan lokal, skor game. TinyWebDB: Database key-value berbasis web — data tersimpan di server, dapat diakses antar perangkat, tetapi struktur sederhana (key-value saja). FirebaseDB: Firebase Realtime Database — sinkronisasi real-time, struktur JSON kompleks, autentikasi, cocok untuk aplikasi chat, kolaborasi.
</details>

**Soal 4:** Bagaimana cara menyimpan dan membaca data menggunakan TinyDB di Kodular?

<details>
<summary>Kunci Jawaban</summary>
Menyimpan: `TinyDB1.StoreValue("key", nilai)` — nilai bisa berupa teks, angka, boolean, atau list. Membaca: `TinyDB1.GetValue("key", nilaiDefault)` — mengembalikan nilai yang tersimpan, atau nilaiDefault jika key belum ada. Contoh: Simpan skor tertinggi → StoreValue("highscore", skor). Saat aplikasi dibuka → GetValue("highscore", 0) untuk menampilkan skor terakhir.
</details>

**Soal 5:** Tuliskan langkah-langkah untuk menambahkan fungsi navigasi ke screen lain menggunakan ActivityStarter.

<details>
<summary>Kunci Jawaban</summary>
Antarmuka screen: 1) Tambahkan komponen ActivityStarter dari Connectivity palette. 2) Atur properti: Action = `android.intent.action.VIEW`, ActivityPackage = `com.namaaplikasi.anda` (ganti dengan package name proyek Anda), ActivityClass = `com.namaaplikasi.anda.Screen2`. Alternatif lebih sederhana (untuk navigasi internal Kodular): Gunakan blok `open another screen` dari kategori Control — cukup isi nama screen tujuan.
</details>

**Soal 6:** Jelaskan langkah-langkah mendapatkan lokasi GPS pengguna menggunakan LocationSensor.

<details>
<summary>Kunci Jawaban</summary>
1. Tambahkan komponen LocationSensor dari Sensors palette. 2. Set properti Enabled = true. 3. Gunakan event LocationSensor.LocationChanged. 4. Di dalam event: Lokasi lintang = `LocationSensor1.Latitude`, Bujur = `LocationSensor1.Longitude`, Akurasi = `LocationSensor1.Accuracy`. 5. Tampilkan di Label atau kirim ke server. Catatan: Aplikasi harus meminta izin lokasi (di Android 6+).
</details>

**Soal 7:** Apa yang dimaksud dengan Intent di Android? Berikan contoh penggunaannya di Kodular.

<details>
<summary>Kunci Jawaban</summary>
Intent adalah mekanisme Android untuk berkomunikasi antar komponen (Activity, Service, BroadcastReceiver). Di Kodular, Intent diimplementasikan melalui komponen ActivityStarter. Contoh: Membuka URL di browser → Action = android.intent.action.VIEW, DataUri = "https://google.com". Contoh lain: Membuka dial telepon → Action = android.intent.action.DIAL, DataUri = "tel:08123456789".
</details>

**Soal 8:** Jelaskan cara menambahkan iklan AdMob Banner ke aplikasi Kodular.

<details>
<summary>Kunci Jawaban</summary>
1. Buat akun AdMob dan daftarkan aplikasi. 2. Dapatkan Ad Unit ID. 3. Di Kodular, tambahkan komponen AdMobBanner (dari Monetization palette). 4. Set properti AdUnitID dengan ID dari AdMob. 5. Atur posisi (Anchor = Top/Bottom). 6. Set Visible = True. 7. Gunakan event AdLoaded untuk memastikan iklan termuat. Catatan: Gunakan ID test `ca-app-pub-3940256099942544/6300978111` saat pengembangan. **Peringatan**: Ganti dengan Ad Unit ID asli dari dashboard AdMob sebelum mempublikasikan aplikasi — menggunakan ID test pada aplikasi rilis tidak akan menampilkan iklan sungguhan dan tidak menghasilkan pendapatan.
</details>

**Soal 9:** Sebutkan persyaratan publikasi aplikasi ke Google Play Store.

<details>
<summary>Kunci Jawaban</summary>
1. Akun Google Play Developer ($25/fee sekali). 2. APK siap pakai (package name, version code, version name, signed). 3. Ikon aplikasi (512×512). 4. Feature graphic (1024×500). 5. Screenshot aplikasi (minimal 2, format PNG/JPG, ukuran layar Android). 6. Deskripsi (singkat + lengkap) dalam bahasa yang sesuai. 7. Kategori aplikasi dan rating usia. 8. Kepatuhan kebijakan Google Play (privacy policy jika perlu).
</details>

**Soal 10:** Sebutkan 3 kategori blok di tab Blocks Kodular dan berikan contoh masing-masing.

<details>
<summary>Kunci Jawaban</summary>
1. Control: If/else, For each, While. Contoh: `if (nilai > 75) then (Label1.Text = "Lulus") else (Label1.Text = "Tidak Lulus")`. 2. Math: +, -, ×, ÷, random integer. Contoh: `set variabel angka to random integer from 1 to 100`. 3. Text: Join, Split, Replace, Length. Contoh: `set Label1.Text to join("Nama: ", TextBox1.Text)`.
</details>

**Soal 11:** Jelaskan perbedaan komponen DatePicker dan TimePicker.

<details>
<summary>Kunci Jawaban</summary>
DatePicker: Memilih tanggal (hari, bulan, tahun). Event: AfterDateSetting. Properti keluaran: Day, Month, Year (dalam angka, bulan 0=Januari). TimePicker: Memilih waktu (jam, menit). Event: AfterTimeSetting. Properti keluaran: Hour, Minute. Keduanya menampilkan dialog picker default Android.
</details>

**Soal 12:** Bagaimana cara membuat timer yang menjalankan kode setiap 5 detik?

<details>
<summary>Kunci Jawaban</summary>
1. Tambahkan komponen Clock (dari Sensors palette). 2. Set properti TimerInterval = 5000 (milidetik = 5 detik). 3. Set TimerEnabled = true. 4. Buat event Clock.Timer: blok kode di dalamnya akan dijalankan setiap 5 detik. Untuk menghentikan sementara: set TimerEnabled = false. Untuk mengubah interval: set TimerInterval ke nilai baru.
</details>

**Soal 13:** Bagaimana cara membuat HTTP Request ke REST API menggunakan Kodular?

<details>
<summary>Kunci Jawaban</summary>
1. Tambahkan komponen Web (dari Connectivity palette). 2. Atur properti: Url (endpoint API), RequestHeaders (jika perlu token). 3. Pilih method: Web.Get() untuk GET, Web.Post(text) untuk POST. 4. Gunakan event Web.GotText untuk menangani respons: parameter responseCode, responseType, responseContent. 5. Parsing JSON response menggunakan blok Text dan kontrol Logic. Contoh: Web1.Url = "https://api.example.com/data"; Web1.Get().
</details>

**Soal 14:** Sebutkan dan jelaskan 5 properti penting komponen Button.

<details>
<summary>Kunci Jawaban</summary>
1. Text: Label pada tombol. 2. BackgroundColor: Warna latar tombol. 3. Enabled: Tombol aktif atau tidak (boolean). 4. Visible: Tombol terlihat atau disembunyikan. 5. FontBold / FontItalic: Gaya teks. 6. Shape: Bentuk tombol (default, rounded, oval, rect).
</details>

**Soal 15:** Jelaskan cara menggunakan Canvas untuk menggambar lingkaran di Kodular.

<details>
<summary>Kunci Jawaban</summary>
1. Tambahkan komponen Canvas (dari Drawing and Animation palette). 2. Gunakan blok `Canvas1.DrawCircle(x, y, radius, fill)` — x, y: koordinat pusat lingkaran, radius: jari-jari, fill: boolean (true = diisi warna, false = garis saja). 3. Atur warna sebelum menggambar: `Canvas1.BackgroundColor` atau `Canvas1.PaintColor`. 4. Clear canvas: `Canvas1.Clear()`. Event: TouchDown (saat disentuh), TouchUp (saat lepas).
</details>

**Soal 16:** Sebutkan 3 event dari komponen TextBox di Kodular.

<details>
<summary>Kunci Jawaban</summary>
1. TextChanged: Terjadi saat teks dalam TextBox berubah. 2. GotFocus: Terjadi saat TextBox mendapat fokus (pengguna tap). 3. LostFocus: Terjadi saat TextBox kehilangan fokus. Event ini berguna untuk validasi input real-time: TextChanged untuk counter karakter, LostFocus untuk validasi data setelah selesai mengetik.
</details>

**Soal 17:** Jelaskan konsep ListPicker dan bagaimana menggunakannya.

<details>
<summary>Kunci Jawaban</summary>
ListPicker adalah komponen yang menampilkan daftar item dan memungkinkan pengguna memilih satu. Cara: 1) Tambahkan ListPicker dari User Interface. 2) Set properti ElementsToPick (teks dipisah koma) atau ElementsFromString (variabel teks). 3) Event BeforePicking: Mengisi daftar sebelum ditampilkan. 4) Event AfterPicking: Mengambil item terpilih dari ListPicker.Selection. Alternatif: Isi secara dinamis dari database/list.
</details>

**Soal 18:** Bagaimana cara menggunakan komponen Notifier? Sebutkan 3 methodnya.

<details>
<summary>Kunci Jawaban</summary>
Notifier digunakan untuk menampilkan pesan/dialog kepada pengguna. Method: 1) ShowAlert("pesan") — popup sementara (toast). 2) ShowMessageDialog("judul", "pesan", "tombol") — dialog dengan tombol OK. 3) ShowChooseDialog("judul", "pesan", "Ya", "Tidak") — dialog pilihan. Event: AfterChoosing (menerima pilihan), AfterMessage (setelah dialog ditutup).
</details>

**Soal 19:** Jelaskan langkah membangun aplikasi Catatan (Note App) lengkap dengan penyimpanan data di Kodular.

<details>
<summary>Kunci Jawaban</summary>
**Perencanaan**: Aplikasi Catatan dengan fitur tambah, daftar, hapus, dan detail catatan.

**Designer:**
- Screen1: VerticalArrangement berisi TextBox (judul), TextBox (isi), Button "Simpan", ListView (daftar catatan), TinyDB (non-visible), Clock (non-visible untuk timestamp).
- Screen2: VerticalArrangement berisi Label (judul), Label (isi), Button "Kembali", Button "Hapus".

**Blocks (Screen1):**
1. Screen1.Initialize: muat semua catatan dari TinyDB ke ListView.
2. ButtonSimpan.Click: ambil teks judul + isi → simpan ke TinyDB dengan key berupa timestamp (`Clock1.Now`) → refresh ListView.
3. ListView.BeforePicking: simpan indeks item yang dipilih ke variabel global.
4. ListView.AfterPicking: buka Screen2 dengan start value berisi indeks catatan.

**Blocks (Screen2):**
1. Screen2.Initialize: ambil start value → baca data dari TinyDB → tampilkan di Label.
2. ButtonHapus.Click: hapus dari TinyDB → tutup screen dengan value "terhapus".
3. ButtonKembali.Click: tutup screen.

**Fitur yang digunakan**: Multi-screen, TinyDB, ListView, Clock (timestamp), passing data antar screen, variabel global.
</details>

**Soal 20:** Sebutkan 3 sumber daya pendukung (resources) yang tersedia untuk belajar Kodular.

<details>
<summary>Kunci Jawaban</summary>
1. Kodular Forum ([community.kodular.io](https://community.kodular.io)) — komunitas aktif tanya-jawab, tutorial, showcase aplikasi. 2. Dokumentasi Resmi ([docs.kodular.io](https://docs.kodular.io)) — referensi lengkap setiap komponen dan blok. 3. Blog Kodular ([blog.kodular.io](https://blog.kodular.io)) — pengumuman fitur baru dan panduan. 4. YouTube — banyak tutorial video dari pengguna Kodular.
</details>

---

> **Catatan**: Materi ini disusun berdasarkan dokumentasi Kodular dan sumber terpercaya. Kodular terus diperbarui — periksa dokumentasi resmi untuk fitur terbaru.
