## B.1 Pemeriksaan Artefak Baseline P12

- Direktori sumber: `pertemuan - 12/`
- Status aplikasi: Dapat dijalankan
- Tampilan profil dan navigasi: Berfungsi
- Formulir Kontak: Dapat ditampilkan
- Fitur READ: Data kontak berhasil ditampilkan
- Fitur CREATE: Data kontak baru berhasil disimpan
  Catatan hasil pemeriksaan:
  Aplikasi P12 dapat dijalankan melalui localhost. Data kontak dari tabel `tbl_kontak_nim` berhasil
  ditampilkan. Formulir tambah juga dapat digunakan untuk menyimpan data kontak baru.
  Status pemeriksaan: Berhasil
  Catatan kendala:
  ["Tidak ada".]

## pertemuan - 13 \ README.md.

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan

**Lokasi direktori proyek:**
`C: \ laragon \ www\ pwd\ 0344300002 - PWD- TI1A - 2627O \ pertemuan - 13 \ `
**Hasil pemeriksaan struktur direktori:**

- `index.php`: Sesuai
- `fungsi.php`: Tersedia
- `koneksi.php`: Tersedia
- `script.js`: Tersedia
- `style.css`: Tersedia
- `README.md`: Tersedia
- `db_pwd_nim.sql`: Tersedia
- Direktori `img/` dan berkas `foto - profil.jpg`: Tersedia
  **Hasil pemeriksaan layanan:**
- Apache: Berjalan
- MySQL: Berjalan
  **Alamat aplikasi P13:**
  http://localhost/pwd/2611500030-PWD-TI1J-2627G/pertemuan-13/
  **Hasil pengujian aplikasi:**
- Halaman utama: Dapat diakses
- Tampilan profil dan navigasi: Sesuai
- Formulir Kontak: Dapat ditampilkan
- Penyajian data kontak: Data berhasil ditampilkan
  **Catatan hasil pemeriksaan:**
  Berdasarkan pemeriksaan website saya sudah memiliki beberapa fitur, yaitu halaman profil mahasiswa, formulir kontak, validasi data, dan koneksi database. Setiap fitur dibuat menggunakan PHP, HTML, CSS, dan MySQL sesuai materi yang dipelajari dan bisa dibuka pada localhost.
  **Status pemeriksaan:** Berhasil
  **Catatan kendala:**
  "Tidak ada"

## B.3 Pemeriksaan Basis Data dan Tabel Kontak

- Nama basis data: db_pwd_2611500030
- Nama tabel: tbl_kontak_2611500030
- Atribut primary key: id
- Tipe data id: INT
- AUTO_INCREMENT: Ya
- Jumlah record saat pemeriksaan: 2
- Record yang tersedia untuk pengujian: 2
  Hasil pemeriksaan:
- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Primary key dan AUTO_INCREMENT sesuai: Ya
- Record kontak tersedia: Ya
  Catatan: Tidak ada

## D.3 Pengujian Tautan Edit dan Pengiriman Primary Key

**Hasil pemeriksaan tautan Edit:**
| ID Record | Tautan Edit | Parameter ID pada URL | Hasil |
| --- | --- | --- | --- |
| 9 | Dipilih | `id=9` | Sesuai |
| 10 | Dipilih | `id=10` | Sesuai |
**Contoh URL yang dihasilkan:**

- Record ID 9: `index.php?id=9#contact`
- Record ID 10: `index.php?id=10#contact`
  **Catatan hasil pengujian:**
  Berdasarkan hasil pemeriksaan file database melalui phpMyAdmin, database db_pwd_2611500030 berhasil dibuat dengan tabel tbl_kontak_2611500030. Tabel tersebut memiliki beberapa kolom, yaitu ID, nama, email, semester, tanggal, jenis pesan, minat, prodi, dan pesan.
  Hasil pemeriksaan menunjukkan bahwa terdapat 2 data kontak yang sudah tersimpan di dalam database. Kolom ID juga sudah menggunakan Primary Key dan Auto Increment sehingga setiap data memiliki nomor ID yang berbeda secara otomatis.
  Secara keseluruhan, struktur tabel dan data sudah tersedia dan sesuai dengan kebutuhan penyimpanan formulir kontak pada program PHP. Database siap digunakan untuk pengujian fitur menampilkan dan menambahkan data melalui localhost
  **Status pengujian:** Berhasil
  **Catatan kendala:**
  "Tidak ada"

## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement

### 1. Kueri SELECT

Kueri yang digunakan untuk mengambil satu record berdasarkan primary key:

```sql
SELECT * FROM tbl_kontak_nim WHERE id = ?
```

### 2. Penggunaan MySQLi Prepared Statement

- `mysqli_prepare()`: menyiapkan statement SELECT.
- `mysqli_stmt_bind_param()`: mengikat parameter ID menggunakan tipe `i` (integer).
- `mysqli_stmt_execute()`: menjalankan statement.
- `mysqli_stmt_get_result()`: mengambil hasil kueri.
- `mysqli_fetch_assoc()`: mengambil satu record dalam bentuk larik asosiatif.
- `mysqli_free_result()`: melepaskan hasil kueri.
- `mysqli_stmt_close()`: menutup statement.

### 3. Penanganan Kondisi

| Kondisi                   | Pesan aplikasi                           |
| ------------------------- | ---------------------------------------- |
| Persiapan statement gagal | Kueri pengambilan data gagal disiapkan.  |
| Eksekusi kueri gagal      | Kueri pengambilan data gagal dijalankan. |
| Hasil kueri gagal dibaca  | Hasil pengambilan data gagal dibaca.     |
| Record tidak ditemukan    | Data dengan ID tersebut tidak ditemukan. |
| Record ditemukan          | Data berhasil ditemukan.                 |

### 4. Hasil Pengujian

| ID yang Diuji | Kondisi Record        | Pesan Aktual                            | Hasil  |
| ------------- | --------------------- | --------------------------------------- | ------ |
| 9             | Record tersedia       | Data berhasil ditemukan                 | Sesuai |
| 122           | Record tidak tersedia | data dengan ID tersebut tidak ditemukan | Sesuai |

### 5. Catatan Hasil Pengujian

Berdasarkan hasil pengujian pada localhost, fitur pengambilan satu record menggunakan MySQLi Prepared Statement berjalan dengan baik. Pada pengujian ID 9, sistem berhasil menemukan dan menampilkan data dari database. Sedangkan pada pengujian ID 122, sistem menampilkan pesan bahwa data tidak ditemukan.
**Status pengujian:** Berhasil
**Catatan kendala:**
Tidak ada

## G.1 Penentuan Sumber Nilai Formulir

**Variabel yang digunakan:**
| Variabel | Fungsi |
| ------------------ | ---------------------------------------------------------- |
| `$modeEdit` | Menentukan apakah URL memuat parameter `id` |
| `$recordDitemukan` | Menentukan apakah record berhasil diperoleh melalui SELECT |
| `$nilaiForm` | Menentukan sumber nilai awal formulir |
| `$oldInput` | Mempertahankan masukan sebelumnya pada formulir tambah |
**Hasil pemeriksaan kode:**

- Kode pengambilan `$oldInput` dari session: Tetap tersedia
- Deklarasi `$modeEdit`: Sesuai
- Deklarasi `$recordDitemukan`: Sesuai
- Penentuan `$nilaiForm`: Sesuai
  **Catatan hasil pemeriksaan:**
  Berdasarkan pemeriksaan kode, penentuan sumber nilai formulir sudah berjalan dengan baik. Sistem dapat membedakan formulir tambah dan edit berdasarkan parameter ID pada URL. Selain itu, sistem dapat mengambil data dari database saat proses edit dan mempertahankan input sebelumnya melalui session apabila terjadi kesalahan saat pengisian formulir. Dengan demikian, nilai formulir dapat ditampilkan sesuai dengan kondisi yang sedang dijalankan.
  **Status pemeriksaan:** Sesuai
  **Catatan kendala:**
  Tidak ada

## G. 2 Pengolahan Data Minat untuk Checkbox

**Kode pengolahan:**

```php
$minatForm = $recordDitemukan
? array_map("trim", explode(",", $dataEdit["minat"]))
: ($oldInput["minat"] ?? []);
```

**Hasil pemeriksaan kode:**

- Sumber data mode edit: `$dataEdit["minat"]`
- Pemisah data: koma (`,`)
- Fungsi pemisah teks: `explode()`
- Fungsi penghapus spasi: `array_map("trim", ...)`
- Sumber data mode tambah: `$oldInput["minat"]`
  **Contoh perubahan data:**
  Data teks: `HTML, CSS`
  Hasil larik: `["HTML", "CSS"]`
  **Catatan hasil pemeriksaan:**
  Berdasarkan pemeriksaan kode, pengolahan data minat untuk checkbox sudah berjalan dengan baik. Pada mode edit, data minat yang tersimpan dalam database dipisahkan menggunakan fungsi explode() berdasarkan tanda koma. Selanjutnya, fungsi array_map("trim", ...) digunakan untuk menghilangkan spasi sehingga data menjadi larik ["HTML", "CSS"]. Pada mode tambah, data minat diambil dari session agar pilihan sebelumnya tetap ditampilkan.
  **Status pemeriksaan:** Sesuai
  **Catatan kendala:**
  Tidak ada

## G.3 Penerapan Nilai Awal pada Input dan Textarea

**Elemen formulir yang diperbarui:**
| Elemen | Sumber nilai | Pengamanan keluaran |
| -------- | ------------------------ | ------------------- |
| Nama | `$nilaiForm["nama"]` | `bersihkan()` |
| Email | `$nilaiForm["email"]` | `bersihkan()` |
| Semester | `$nilaiForm["semester"]` | `bersihkan()` |
| Tanggal | `$ nilaiForm["tanggal"]` | `bersihkan()` |
| Pesan | `$nilaiForm["pesan"]` | `bersihkan()` |
**Hasil pemeriksaan kode:**

- Input nama: Sesuai
- Input email: Sesuai
- Input semester: Sesuai
- Input tanggal: Sesuai
- Textarea pesan: Sesuai
  **Catatan hasil pemeriksaan:**
  Berdasarkan pemeriksaan kode, seluruh elemen formulir sudah menggunakan $nilaiForm sebagai sumber nilai awal. Fungsi bersihkan() juga diterapkan untuk mengamankan keluaran data pada input nama, email, semester, tanggal, dan textarea pesan. Dengan demikian, data yang sudah diisi sebelumnya dapat ditampilkan kembali dengan benar dan lebih aman.
  **Status pemeriksaan:** Sesuai
  **Catatan kendala:**
  "Tidak ada"

## G.4 Pengujian Prefill Radio, Checkbox, dan Select

**Data pilihan pada record yang diuji:**

- ID record: [Isi ID record]
- Jenis pesan: [Pertanyaan/Saran]
- Minat: [Isi pilihan minat]
- Program studi: [Sistem Informasi/Teknik Informatika]
  **Hasil pemeriksaan formulir edit:**
  | Elemen | Data pada record | Hasil tampilan |
  | -------------------- | ----------------------- | --------------------- |
  | Radio jenis pesan | [pertanyaan] | [ Sesuai] |
  | Checkbox HTML | [Dipilih] | [Sesuai] |
  | Checkbox CSS | [Dipilih] | [Sesuai] |
  | Select program studi | [Teknik Informatika] | [Sesuai] |
  **Pemeriksaan formulir tambah:**
- Radio jenis pesan: [Sesuai]
- Checkbox minat: [Sesuai]
- Select program studi: [Sesuai]
  **Catatan hasil pengujian:**
  Berdasarkan hasil pengujian, pilihan radio, checkbox, dan select pada formulir edit berhasil ditampilkan sesuai dengan data yang tersimpan di database. Pada formulir tambah, mekanisme old input juga berfungsi untuk mempertahankan pilihan yang sudah diisi sebelumnya ketika terjadi kesalahan pengisian.
  **Status pengujian:** [Berhasil]
  **Catatan kendala:**
  "Tidak ada"

## G.5 Pengujian Mode Formulir Tambah dan Edit

### 1. Mode Tambah

- Tombol Kirim: [Ditampilkan]
- Tombol Batal: [Ditampilkan]
- Validasi JavaScript: [Berfungsi]

### 2. Mode Edit

- Data awal formulir: [Sesuai]
- Tombol Kirim: [Ditampilkan]
- Tombol Batal: [Ditampilkan]
- Keterangan penyimpanan perubahan P14: [Ditampilkan]
- Pengiriman formulir edit: [Dicegah]
  **Catatan hasil pengujian:**
  Berdasarkan hasil pemeriksaan menggunakan localhost, formulir tambah dapat digunakan untuk mengisi dan mengirim data baru. Validasi JavaScript juga berjalan dengan baik. Pada mode edit, data awal berhasil ditampilkan sesuai dengan record yang dipilih. Tombol Batal tersedia untuk kembali, sedangkan pengiriman formulir edit belum dapat dilakukan karena fitur penyimpanan perubahan menggunakan UPDATE akan dikembangkan pada P14.
  **Batas implementasi P13:**
  Formulir edit hanya digunakan untuk menampilkan data awal dan belum memiliki fitur penyimpanan perubahan.
  **Status pengujian:** [Berhasil]
  **Catatan kendala:**
  "Tidak ada"
