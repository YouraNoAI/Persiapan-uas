# Panduan Belajar: Pemrograman Visual
## STT Texmaco Subang — Hilman Muhammad, S.Kom., M.Kom., Gr.

---

## 1. Ringkasan Eksekutif

Mata kuliah Pemrograman Visual membahas pengembangan aplikasi desktop menggunakan C# .NET Framework (Windows Forms). Materi meliputi: pengenalan pemrograman visual dan event-driven, dasar form dan kontrol, komponen seleksi (RadioButton, CheckBox, ComboBox, ListBox), sistem menu dan dialog, OOP dalam UI, database connectivity (SQLite/MySQL/SQL Server), data binding, GDI+ document generation, dan CRUD. Fokus pada praktik membangun aplikasi desktop berbasis GUI.

---

## 2. Penjelasan Detail per Topik

### Pertemuan 1: Pengenalan Pemrograman Visual

- **Definisi**: Pemrograman yang menggunakan elemen grafis (tombol, ikon, form) untuk membangun antarmuka pengguna.
- **Perbandingan Prosedural vs Visual**:
  - _Prosedural_: Fokus urutan langkah (C, Pascal, Python prosedural) — fleksibel untuk proyek besar.
  - _Visual_: Drag-and-drop elemen grafis (Scratch, MIT App Inventor, Blockly) — mudah dipelajari.
- **Event-Driven Programming**:
  - Alur program ditentukan oleh **aksi pengguna** (klik, ketik, gerak mouse).
  - Program menunggu event, lalu mengeksekusi handler.
- **Event Populer**:
  - _OnClick_: Klik tombol.
  - _OnHover_: Kursor di atas elemen.
  - _OnKeyPress_: Menekan keyboard.
  - _OnLoad_: Jendela pertama dibuka.
- **Event Handler**: Fungsi yang dieksekusi saat event tertentu terjadi.
- **Komponen Utama GUI**:
  - _Form_: Jendela utama aplikasi (kontainer).
  - _Properties_: Karakteristik elemen (warna, ukuran, teks).
  - _Methods_: Fungsi/aksi elemen (Click, Focus).
  - _Events_: Pemicu aksi (onClick, onKeyPress).
- **Keunggulan**: UX lebih baik, produktivitas tinggi (drag-and-drop), standar industri.

### Pertemuan 2: Dasar Form dan Kontrol

- **Form**: Kontainer utama, memiliki Title Bar, Minimize/Maximize/Close, dapat diatur Resizable/Fixed.
- **Kontrol Dasar**:
  - _Label (lbl)_: Teks statis — untuk menampilkan informasi.
  - _TextBox (txt)_: Input teks/angka.
    - Properti: Text, PasswordChar (bintang untuk password), MaxLength, PlaceholderText.
  - _Button (btn)_: Pemicu aksi.
    - Properti: Text, Enabled (aktif/nonaktif), Name.
- **Naming Convention (Prefix)**:
  - `btn` — Button (btnSimpan)
  - `lbl` — Label (lblNama)
  - `txt` — TextBox (txtUsername)
  - `frm` — Form (frmUtama)
  - `rad` — RadioButton (radJenisKelamin)
  - `chk` — CheckBox (chkHobi)
  - `cbo` — ComboBox (cboJurusan)
  - `lst` — ListBox (lstMahasiswa)
  - `mnu` — MenuStrip (mnuFile)
- **Properties vs Methods vs Events**:
  - Property = Atribut (warna, ukuran).
  - Method = Aksi (Click(), Focus(), Clear()).
  - Event = Pemicu (onClick, onChange).
- **Praktik**: Membuat Kalkulator Sederhana — dua TextBox input, Button untuk operasi, Label untuk hasil.

### Pertemuan 3: Komponen Seleksi & Navigasi

- **RadioButton**: Pilihan **tunggal eksklusif** dalam satu grup.
  - Prefix: `rad` — radJenisKelamin, radMetodePembayaran.
  - Karakteristik: Hanya satu aktif dalam satu grup.
  - Cek status: `radioButton.Checked` (bool).
- **CheckBox**: Pilihan **ganda independen**.
  - Prefix: `chk` — chkHobi, chkFiturTambahan.
  - Karakteristik: Setiap item independen.
  - Cek status: `checkBox.Checked` (bool).
- **ComboBox**: Dropdown list — hemat ruang.
  - Prefix: `cbo` — cboKota, cboJurusan.
  - Karakteristik: Satu pilihan aktif, dropdown saat diklik.
  - Properti: Items (koleksi item), SelectedIndex, SelectedItem.
  - Mode: DropDown (bisa mengetik), DropDownList (hanya pilih).
- **ListBox**: Daftar scrollable.
  - Prefix: `lst` — lstMahasiswa, lstFile.
  - Karakteristik: Menampilkan beberapa item, mendukung single/multiple selection.
  - Properti: Items, SelectedIndex, SelectionMode.
- **Perbandingan**:
  - RadioButton vs CheckBox: Eksklusif vs Independen.
  - ComboBox vs ListBox: Dropdown (hemat ruang) vs Daftar terbuka (lihat semua).

### Pertemuan 4: Sistem Menu dan Dialog

- **MenuStrip**: Menu utama di atas form.
  - Dropdown Items, Shortcut Keys (Ctrl+S), Separator.
  - Naming: `mnuFile`, `mnuExit`, `mnuOpen`.
- **ContextMenuStrip**: Menu klik kanan.
  - Aksi cepat relevan dengan objek yang diklik.
  - Hubungkan ke kontrol via properti `ContextMenuStrip`.
- **OpenFileDialog**: Dialog standar membuka file.
  - Properti: Filter ("Text Files (*.txt)|*.txt"), Title, FileName.
  - `openFileDialog.ShowDialog()` — return DialogResult.
- **MessageBox**: Menampilkan pesan/konfirmasi.
  - `MessageBox.Show("Pesan", "Judul", Tombol, Ikon)`.
  - Ikon: Information, Warning, Error, Question.
  - Tombol: OK, OKCancel, YesNo.
- **Praktik**: Aplikasi "Text Viewer Sederhana":
  - MenuStrip (File → Open/Exit, Help → About).
  - ContextMenuStrip (Open File, Clear Text).
  - TextBox Multiline = True.
  - OpenFileDialog filter *.txt.
  - MessageBox untuk konfirmasi exit.

### Pertemuan 5: Advanced UI Layout

- **Panel**: Kontainer untuk mengelompokkan kontrol secara logis.
- **GroupBox**: Seperti Panel, tetapi dengan border dan caption.
- **TabControl**: Tab untuk mengorganisir halaman berbeda.
- **Anchor**: Mengikat kontrol ke tepi form — kontrol mengikuti saat resize.
- **Dock**: Menempelkan kontrol ke tepi form (Top, Bottom, Left, Right, Fill).
- **TableLayoutPanel**: Tata letak berbasis grid (baris + kolom) — UI rapi dan responsif.

### Pertemuan 6: Validasi & Penanganan Error

- **Validasi Input**:
  - `string.IsNullOrEmpty(textBox.Text)` — cek input kosong.
  - Validasi angka: `int.TryParse()`.
- **Try-Catch-Finally**:
  ```csharp
  try {
      // Kode yang mungkin error
      int angka = Convert.ToInt32(textBox.Text);
  } catch (Exception ex) {
      MessageBox.Show("Error: " + ex.Message);
  } finally {
      // Selalu dijalankan
  }
  ```
- **UX yang baik**: Fokus kembali ke input yang salah, pesan error yang jelas.

### Pertemuan 7: OOP dalam Pemrograman Visual

- **Konsep Dasar OOP**:
  - _Kelas (Class)_: Cetak biru/template — contoh: class Mobil.
  - _Objek (Object)_: Instance dari kelas — contoh: mobilA = new Mobil().
  - _Encapsulation_: Menyembunyikan detail internal (private fields, public properties).
  - _Inheritance_: Kelas mewarisi properti dari kelas lain (MobilBalap : Mobil).
  - _Polymorphism_: Satu fungsi banyak bentuk (override method).
- **Elemen UI sebagai Objek**:
  - Button: Atribut (Text, BackColor, Size), Method (Click(), Focus()), Event (onClick).
  - TextBox: Atribut (Text, MaxLength, ReadOnly), Method (Clear(), SelectAll()), Event (onChange).
  - Label: Atribut (Text, Font, ForeColor), Method (Refresh(), Hide()), Event (onClick).
  - ComboBox: Atribut (Items, SelectedIndex), Method (Add(), Remove()), Event (onSelectedIndexChanged).
- **UserControl**: Kumpulan elemen UI yang dikemas menjadi satu objek reusable.
- **Keuntungan OOP**: Modularitas, Reusability, Maintainability.

### Pertemuan 8: Database Connectivity

- **Konsep Jembatan Aplikasi-Database**:
  - Aplikasi Desktop = pengelola.
  - Database = rumah penyimpanan (tabel, kolom, row).
  - Jembatan = koneksi database + driver .NET.
- **Opsi Database**:
  - _SQLite_:
    - Database file tunggal (.db), tanpa server, ringan.
    - Cocok: aplikasi 1 komputer, POS, inventaris, tugas kuliah.
    - Library: System.Data.SQLite atau Microsoft.Data.Sqlite.
    - Tipe data: INTEGER, TEXT, REAL, BLOB, NULL.
    - Primary Key: `INTEGER PRIMARY KEY` = auto increment.
    - Kelebihan: Mudah backup, tanpa instalasi server.
  - _MySQL/MariaDB_:
    - Client-server, multi-user.
    - Cocok: aplikasi skala UMKM.
    - Library NuGet: MySql.Data.
  - _SQL Server_:
    - Ekosistem Microsoft, integrasi Visual Studio terbaik.
    - Cocok: aplikasi perusahaan, ERP.
    - Versi gratis: SQL Server Express.
- **Connection String**:
  - Data Source (server/path), Initial Catalog (nama database), User ID & Password, Integrated Security.
- **Cara Install SQLite di VS**:
  - Tools → NuGet Package Manager → Install System.Data.SQLite.
- **Perbandingan Database**:
  | Kebutuhan | Database |
  |-----------|----------|
  | Desktop sederhana | SQLite |
  | Multi komputer | MySQL |
  | Integrasi VS terbaik | SQL Server |
  | Deployment mudah | SQLite |
  | Project profesional | SQL Server |

### Pertemuan 9: CRUD (Create, Read, Update, Delete)

- **Data Persistence**: Data tetap utuh di penyimpanan permanen meskipun aplikasi dimatikan.
- **Prinsip ACID**:
  - _Atomicity_: All-or-nothing — seluruh transaksi harus sukses 100% atau gagal total (rollback).
  - _Consistency_: Data harus konsisten sebelum dan sesudah transaksi.
  - _Isolation_: Transaksi tidak saling mengganggu.
  - _Durability_: Data tersimpan permanen setelah commit.
- **Strategi Penghapusan**:
  - _Physical Delete_: `DELETE FROM tabel` — permanen, tidak bisa dikembalikan.
  - _Logical Delete (Soft Delete)_: `UPDATE SET is_deleted = true` — data tetap ada, hanya ditandai.
- **Operasi CRUD Dasar (SQL)**:
  - CREATE: `INSERT INTO tabel (kolom) VALUES (nilai)`.
  - READ: `SELECT * FROM tabel WHERE kondisi`.
  - UPDATE: `UPDATE tabel SET kolom=nilai WHERE kondisi`.
  - DELETE: `DELETE FROM tabel WHERE kondisi`.

### Pertemuan 10: Data Binding & DataGridView

- **Data Binding**: Mekanisme otomatisasi penyelarasan data antara komponen UI (View) dengan sumber data (Model).
- **Arsitektur 3-Lapisan**:
  1. _Model (Data Source)_: DataTable di RAM sebagai replika data.
  2. _Mediator (BindingSource)_: Jembatan pengatur posisi aktif (CurrencyManager).
  3. _View (UI Control)_: TextBox, DataGridView.
- **One-Way Binding**: Model $\to$ View (read-only).
- **Two-Way Binding**: Model $\leftrightarrow$ View (sinkron real-time).
- **DataSourceUpdateMode**:
  - `OnPropertyChanged`: Update instan saat karakter diketik.
  - `OnValidation`: Update saat validasi (default).
  - `Never`: Tidak pernah sinkron otomatis.
- **Disconnected Architecture**: Koneksi database dibuka hanya saat sinkronisasi, lalu ditutup — menghemat memori server.
- **Performansi DataGridView**:
  - 100 baris: Sangat cepat.
  - 1.000 baris: Cepat.
  - 10.000 baris: Mulai terasa.
  - 100.000+ baris: Lambat — gunakan paging (LIMIT/OFFSET) atau VirtualMode.

### Pertemuan 11: Document Generation & GDI+

- **Document Generation**: Membuat dokumen otomatis (laporan, faktur, sertifikat) dari data input.
- **Arsitektur Pipeline**:
  1. _Retrieval_: Ambil data (TextBox, database, API).
  2. _Layout Mapping_: Tentukan posisi elemen di halaman.
  3. _Rendering Engine_: Ubah instruksi layout ke visual (GDI+/PDF engine).
  4. _Output Generation_: Ekspor (cetak/PDF/HTML).
- **GDI+ (Graphics Device Interface)**:
  - API Windows untuk menggambar teks, garis, dan bentuk pada koordinat 2D.
  - Sistem koordinat: Origin (0,0) di kiri atas, X ke kanan, Y ke bawah.
  - DrawString, DrawLine, DrawRectangle.
- **Sistem Koordinat 2D**:
  - Setiap objek memiliki posisi absolut (X, Y).
  - Contoh: `e.Graphics.DrawString("Teks", font, Brushes.Black, x, y)`.
- **Komponen Penting**:
  - `PrintDocument`: Mengatur halaman yang akan dicetak.
  - `PrintPreviewDialog`: Pratinjau sebelum cetak.
  - Event `PrintPage`: Tempat menulis kode GDI+.
- **Audit Trail**: Catat setiap aktivitas (waktu, siapa, tindakan) di RichTextBox untuk keperluan audit.
- **Contoh Praktik** — "Generator Laporan Penjualan Harian":
  1. Input: Nama Pelanggan, Nama Barang, Jumlah, Harga.
  2. Hitung Total = Jumlah × Harga.
  3. Render laporan dengan GDI+ (Font, posisi koordinat).
  4. Tampilkan di PrintPreviewDialog.

### Pertemuan 12: Review & UAS

- **Rangkuman Materi Kunci**:
  - CRUD: INSERT, SELECT, UPDATE, DELETE.
  - Data Binding: Model $\to$ BindingSource $\to$ View.
  - Disconnected Architecture: DataAdapter mengisi DataTable, koneksi ditutup.
  - Reporting = Snapshot data pada waktu tertentu.
  - GDI+ DrawString pada koordinat absolut.
  - Audit Trail = immutable record untuk keperluan forensik.

---

## 3. Glosarium Istilah Kunci

| Istilah | Definisi |
|---------|----------|
| **ACID** | Atomicity, Consistency, Isolation, Durability — prinsip transaksi database |
| **Anchor** | Properti yang mengikat kontrol ke tepi form saat resize |
| **BindingSource** | Mediator antara data source dan UI control |
| **CheckBox** | Komponen pilihan ganda independen |
| **ComboBox** | Dropdown list pilihan |
| **Connection String** | String berisi informasi koneksi database |
| **ContextMenuStrip** | Menu klik kanan |
| **CRUD** | Create, Read, Update, Delete — operasi dasar database |
| **CurrencyManager** | Pengelola posisi baris aktif dalam BindingSource |
| **Data Binding** | Mekanisme penyelarasan data antara model dan view |
| **DataGridView** | Kontrol grid untuk menampilkan data tabular |
| **Data Persistence** | Data tetap utuh meskipun aplikasi dimatikan |
| **Disconnected Architecture** | Koneksi dibuka hanya saat sinkronisasi data |
| **Dock** | Properti menempelkan kontrol ke tepi form |
| **Document Generation** | Pembuatan dokumen otomatis dari data |
| **Encapsulation** | Menyembunyikan detail internal objek |
| **Event-Driven** | Alur program ditentukan oleh aksi pengguna |
| **GDI+** | Graphics Device Interface — API menggambar 2D Windows |
| **Inheritance** | Pewarisan properti antar kelas |
| **ListBox** | Daftar scrollable pilihan |
| **Logical Delete** | Penghapusan dengan menandai status (soft delete) |
| **MenuStrip** | Menu utama aplikasi desktop |
| **MessageBox** | Dialog pesan/konfirmasi |
| **Naming Convention** | Standar penamaan objek (btn, txt, lbl, dll) |
| **Object-Oriented Programming** | Paradigma berbasis objek dan kelas |
| **OpenFileDialog** | Dialog standar membuka file |
| **Physical Delete** | Penghapusan data permanen dari database |
| **Polymorphism** | Satu fungsi dengan banyak bentuk |
| **PrintDocument** | Komponen untuk mengatur cetak dokumen |
| **PrintPreviewDialog** | Pratinjau cetak |
| **RadioButton** | Pilihan tunggal eksklusif |
| **SQLite** | Database ringan file tunggal tanpa server |
| **TableLayoutPanel** | Tata letak berbasis grid |
| **Try-Catch** | Blok penanganan error |
| **UserControl** | Komponen UI kustom reusable |

---

## 4. Latihan Soal (Essay)

**Soal 1:** Jelaskan perbedaan antara pemrograman prosedural dan pemrograman visual. Berikan contoh masing-masing.

<details>
<summary>Kunci Jawaban</summary>
Pemrograman prosedural: Fokus pada urutan langkah/prosedur dalam kode teks. Contoh: C, Pascal, Python (prosedural). Kelebihan: fleksibel untuk proyek besar, performa optimal. Kekurangan: kurang ramah pemula.
Pemrograman visual: Menggunakan elemen grafis drag-and-drop. Contoh: Scratch, MIT App Inventor. Kelebihan: mudah dipelajari, cocok untuk pendidikan. Kekurangan: kurang fleksibel untuk sistem kompleks.
</details>

**Soal 2:** Apa yang dimaksud dengan Event-Driven Programming? Sebutkan 4 contoh event.

<details>
<summary>Kunci Jawaban</summary>
Event-Driven Programming adalah paradigma di mana alur program ditentukan oleh aksi pengguna (event). Program menunggu event terjadi, lalu mengeksekusi handler yang sesuai. Contoh event: 1) OnClick — pengguna mengklik tombol. 2) OnHover — kursor di atas elemen. 3) OnKeyPress — menekan keyboard. 4) OnLoad — jendela pertama dibuka.
</details>

**Soal 3:** Jelaskan standar penamaan objek (Naming Convention) dalam Pemrograman Visual Windows Forms. Berikan 5 contoh prefix.

<details>
<summary>Kunci Jawaban</summary>
Naming Convention menggunakan prefix 3 huruf: btn untuk Button (btnSimpan), lbl untuk Label (lblNama), txt untuk TextBox (txtUsername), frm untuk Form (frmUtama), rad untuk RadioButton (radJenisKelamin), chk untuk CheckBox (chkHobi), cbo untuk ComboBox (cboJurusan), lst untuk ListBox (lstMahasiswa), mnu untuk MenuStrip (mnuFile).
</details>

**Soal 4:** Bandingkan RadioButton dan CheckBox. Kapan sebaiknya menggunakan masing-masing?

<details>
<summary>Kunci Jawaban</summary>
RadioButton: Pilihan tunggal eksklusif — hanya satu dapat dipilih dalam satu grup. Gunakan untuk opsi mutually exclusive: Jenis Kelamin (Pria/Wanita), Metode Pembayaran (Tunai/Kredit/QRIS). CheckBox: Pilihan ganda independen — setiap item dapat dicentang/tidak secara mandiri. Gunakan untuk opsi non-eksklusif: Hobi (Membaca, Olahraga, Musik), Fitur Tambahan.
</details>

**Soal 5:** Sebutkan properti utama dari OpenFileDialog dan jelaskan fungsinya.

<details>
<summary>Kunci Jawaban</summary>
Filter: Membatasi jenis file yang ditampilkan, contoh "Text Files (*.txt)|*.txt|All Files (*.*)|*.*". Title: Judul jendela dialog. FileName: Path lengkap file yang dipilih user. Contoh penggunaan: OpenFileDialog openFile = new OpenFileDialog(); openFile.Filter = "Text Files (*.txt)|*.txt"; if (openFile.ShowDialog() == DialogResult.OK) { textBox1.Text = File.ReadAllText(openFile.FileName); }
</details>

**Soal 6:** Jelaskan perbedaan antara properti Anchor dan Dock pada Windows Forms.

<details>
<summary>Kunci Jawaban</summary>
Anchor: Mengikat kontrol ke tepi form. Saat form di-resize, kontrol menjaga jarak tetap terhadap tepi yang di-anchor. Contoh: Anchor = Top, Bottom membuat kontrol meregang vertikal. Dock: Menempelkan kontrol ke salah satu tepi form atau mengisi seluruh area. Contoh: Dock = Fill membuat kontrol memenuhi seluruh form. Dock = Top menempelkan kontrol ke atas.
</details>

**Soal 7:** Tuliskan kode C# untuk validasi input kosong menggunakan Try-Catch.

<details>
<summary>Kunci Jawaban</summary>
```csharp
try {
    if (string.IsNullOrEmpty(txtNama.Text)) {
        MessageBox.Show("Nama tidak boleh kosong!", "Validasi",
            MessageBoxButtons.OK, MessageBoxIcon.Warning);
        txtNama.Focus();
        return;
    }
    int umur = Convert.ToInt32(txtUmur.Text);
    // Proses data
} catch (FormatException) {
    MessageBox.Show("Input harus berupa angka!", "Error",
        MessageBoxButtons.OK, MessageBoxIcon.Error);
} catch (Exception ex) {
    MessageBox.Show("Error: " + ex.Message);
}
```
</details>

**Soal 8:** Jelaskan 5 pilar OOP dan berikan contoh penerapannya dalam komponen UI.

<details>
<summary>Kunci Jawaban</summary>
1. Kelas (Class): Blueprint — class Button, class TextBox. 2. Objek (Object): Instance — Button btnSimpan = new Button(). 3. Encapsulation: Setiap kontrol menyembunyikan detail internalnya (bagaimana menggambar tombol). 4. Inheritance: TextBox mewarisi dari Control (mendapat properti Size, Location secara otomatis). 5. Polymorphism: Method Override — setiap kontrol memiliki override OnPaint() sendiri.
</details>

**Soal 9:** Jelaskan perbedaan SQLite, MySQL, dan SQL Server dalam hal arsitektur dan penggunaan.

<details>
<summary>Kunci Jawaban</summary>
SQLite: Embedded database — 1 file (.db), tanpa server, ringan. Cocok untuk aplikasi desktop 1 komputer (POS, inventaris, tugas kuliah). MySQL: Client-server, multi-user, cocok untuk aplikasi skala UMKM. SQL Server: Ekosistem Microsoft, integrasi Visual Studio terbaik, cocok untuk aplikasi perusahaan/ERP dengan versi gratis SQL Server Express.
</details>

**Soal 10:** Tuliskan contoh connection string untuk SQLite dan MySQL.

<details>
<summary>Kunci Jawaban</summary>
SQLite: `Data Source=database_toko.db;Version=3;` — file database akan dibuat otomatis jika belum ada. MySQL: `Server=localhost;Database=nama_db;Uid=root;Pwd=password;` — memerlukan server MySQL berjalan. SQL Server: `Data Source=localhost;Initial Catalog=nama_db;Integrated Security=True;`
</details>

**Soal 11:** Jelaskan arsitektur 3-lapisan pada Data Binding.

<details>
<summary>Kunci Jawaban</summary>
1. Model (Data Source): DataTable di RAM sebagai replika data dari database. 2. Mediator (BindingSource): Jembatan yang menghubungkan model dengan view, mengatur posisi aktif (CurrencyManager) dan menyalurkan event perubahan data. 3. View (UI Control): Komponen visual seperti TextBox dan DataGridView yang menampilkan data dan menerima input pengguna.
</details>

**Soal 12:** Apa perbedaan One-Way Data Binding dan Two-Way Data Binding?

<details>
<summary>Kunci Jawaban</summary>
One-Way Binding: Data mengalir satu arah dari Model ke View. Perubahan di model otomatis diperbarui di tampilan, tetapi perubahan di tampilan tidak memengaruhi model. Cocok untuk data read-only. Two-Way Binding: Data mengalir dua arah. Perubahan di model otomatis diperbarui di view, dan perubahan di view (input pengguna) langsung diperbarui ke model. Cocok untuk form input data.
</details>

**Soal 13:** Jelaskan konsep Disconnected Architecture dalam akses database.

<details>
<summary>Kunci Jawaban</summary>
Disconnected Architecture: Aplikasi membuka koneksi database hanya saat mengambil data atau menyimpan perubahan. Data diambil menggunakan DataAdapter yang mengisi DataTable di memori (RAM). Setelah data terisi, koneksi database ditutup. Aplikasi bekerja dengan data di memori. Saat perubahan perlu disimpan, koneksi dibuka kembali dan DataAdapter melakukan UPDATE/INSERT/DELETE. Keuntungan: Menghemat koneksi server database, cocok untuk aplikasi dengan banyak pengguna.
</details>

**Soal 14:** Bagaimana cara menangani performa DataGridView yang lambat saat menampilkan 100.000+ baris data?

<details>
<summary>Kunci Jawaban</summary>
Tiga pendekatan: 1) Paging (LIMIT/OFFSET) — hanya mengambil dan menampilkan sebagai kecil data per halaman. 2) Virtual Mode — DataGridView hanya merender baris yang terlihat, meng-handle event RetrieveVirtualItem untuk mengambil data sesuai kebutuhan. 3) Filter/Pencarian — membatasi data yang diambil dengan query WHERE. Kombinasi paling efektif: Paging + Filter.
</details>

**Soal 15:** Jelaskan arsitektur pipeline Document Generation.

<details>
<summary>Kunci Jawaban</summary>
1. Retrieval: Mengambil data dari sumber (TextBox input, database, API). 2. Layout Mapping: Memetakan data ke struktur tata letak dokumen — menentukan posisi elemen, hierarki konten. 3. Rendering Engine: Memproses instruksi layout dan menghasilkan representasi visual (menggunakan GDI+ atau PDF engine). 4. Output Generation: Mengekspor hasil akhir ke format cetak/PDF/HTML dengan metadata dan audit trail.
</details>

**Soal 16:** Jelaskan sistem koordinat 2D GDI+. Bagaimana cara menggambar teks pada posisi tertentu?

<details>
<summary>Kunci Jawaban</summary>
Sistem koordinat 2D GDI+: Origin (0,0) di pojok kiri atas halaman. Sumbu X ke kanan, sumbu Y ke bawah. Setiap objek digambar pada koordinat absolut (x, y). Contoh: Font judul = new Font("Arial", 18, FontStyle.Bold); e.Graphics.DrawString("LAPORAN PENJUALAN", judul, Brushes.Black, 250, 50); — teks digambar pada x=250, y=50.
</details>

**Soal 17:** Tuliskan kode C# untuk membuat event PrintPage pada PrintDocument yang mencetak laporan sederhana.

<details>
<summary>Kunci Jawaban</summary>
```csharp
private void printDocument1_PrintPage(object sender, PrintPageEventArgs e) {
    Font judul = new Font("Arial", 18, FontStyle.Bold);
    Font isi = new Font("Arial", 12);
    e.Graphics.DrawString("LAPORAN PENJUALAN", judul, Brushes.Black, 250, 50);
    e.Graphics.DrawString("Nama Pelanggan: " + nama, isi, Brushes.Black, 80, 120);
    e.Graphics.DrawString("Nama Barang: " + barang, isi, Brushes.Black, 80, 150);
    e.Graphics.DrawString("Total: Rp " + total, isi, Brushes.Black, 80, 240);
}
```
</details>

**Soal 18:** Jelaskan perbedaan Physical Delete dan Logical Delete. Kapan sebaiknya menggunakan masing-masing?

<details>
<summary>Kunci Jawaban</summary>
Physical Delete: `DELETE FROM tabel WHERE id = x` — menghapus baris permanen dari disk. Data tidak bisa dikembalikan. Cocok untuk data sementara/tidak penting. Logical Delete (Soft Delete): `UPDATE tabel SET is_deleted = true WHERE id = x` — data tetap ada di database, hanya ditandai sebagai terhapus. Cocok untuk data penting yang memerlukan audit trail, data keuangan, data pelanggan. Query SELECT perlu filter `WHERE is_deleted = false`.
</details>

**Soal 19:** Jelaskan prinsip ACID. Apa yang terjadi jika Atomicity dilanggar?

<details>
<summary>Kunci Jawaban</summary>
ACID: Atomicity (all-or-nothing), Consistency (data konsisten), Isolation (transaksi tidak saling ganggu), Durability (tersimpan permanen). Jika Atomicity dilanggar, transaksi bisa tersimpan setengah — misal: transfer bank, uang terdebit dari pengirim tetapi tidak sampai ke penerima karena error di tengah transaksi. Database melakukan Rollback untuk mengembalikan ke keadaan awal.
</details>

**Soal 20:** Jelaskan peran CurrencyManager dalam arsitektur Data Binding.

<details>
<summary>Kunci Jawaban</summary>
CurrencyManager adalah komponen dalam BindingSource yang mengelola posisi baris aktif (_current position_). Fungsinya: 1) Melacak baris mana yang sedang aktif/diedit. 2) Menyinkronkan beberapa kontrol yang terikat ke data source yang sama — saat pengguna berpindah baris, semua kontrol diperbarui. 3) Menyediakan navigasi (MoveFirst, MovePrevious, MoveNext, MoveLast, Position, Count).
</details>

**Soal 21:** Sebutkan dan jelaskan properti-properti penting dari TextBox.

<details>
<summary>Kunci Jawaban</summary>
Text: Mengambil atau mengisi teks. PasswordChar: Mengubah karakter menjadi bintang (*) untuk input password. MaxLength: Membatasi jumlah karakter input. PlaceholderText: Teks bantuan yang hilang saat diketik (kursor di dalam). ReadOnly: Mencegah pengeditan (hanya baca). Multiline: Memungkinkan teks multi-baris.
</details>

**Soal 22:** Tuliskan langkah-langkah untuk membuat aplikasi "Generator Laporan Penjualan Harian" menggunakan GDI+.

<details>
<summary>Kunci Jawaban</summary>
1. Buat project Windows Forms App. 2. Desain form: 4 Label + 4 TextBox (nama, barang, jumlah, harga), 2 Button (Generate, Clear), RichTextBox (audit trail), PrintDocument, PrintPreviewDialog. 3. Variabel global: string nama, barang, jumlah, harga, total. 4. btnGenerate_Click: Ambil data dari TextBox, hitung total (jumlah * harga), catat audit trail di RichTextBox, tampilkan PrintPreviewDialog. 5. Event PrintPage: Render laporan dengan GDI+ — Font judul (Arial 18 Bold), Font isi (Arial 12), DrawString pada koordinat (x, y). 6. btnClear_Click: Kosongkan semua TextBox.
</details>

---

> **Catatan**: Semua kode contoh menggunakan C# .NET Framework Windows Forms. Library database menggunakan System.Data.SQLite, MySql.Data, atau System.Data.SqlClient.
