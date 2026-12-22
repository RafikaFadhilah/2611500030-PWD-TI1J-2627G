# pertemuan-14

CRUD - UPDATE II: Validasi dan Penyimpanan Perubahan Data.

## Alur

Formulir edit → POST → validasi ID dan data → prepared UPDATE → PRG + flash message → READ

## Yang ditambahkan pada `index.php`

- ID record dikirim lewat input `hidden` dan divalidasi ulang di sisi peladen.
- Validasi dan normalisasi data memakai aturan yang sama dengan CREATE (P12).
- Keberadaan record diperiksa sebelum `UPDATE ... WHERE id = ?` (prepared statement).
- Berhasil: kembali ke `index.php#contact` dengan pesan sukses.
- Gagal: kembali ke `index.php?id=..#contact` dengan pesan galat dan nilai masukan sebelumnya.
- Validasi JavaScript (`script.js`) kini juga berlaku pada formulir edit.

## Pengujian (isi setelah diuji di localhost)

| No | Skenario | Hasil yang diharapkan | Hasil aktual |
| -- | -------- | --------------------- | ------------ |
| 1 | Ubah data dengan masukan valid | "Data berhasil diperbarui." dan daftar berubah | |
| 2 | Simpan tanpa mengubah apa pun | "Data berhasil diperbarui." | |
| 3 | Nama kurang dari 3 karakter (matikan JavaScript) | Pesan galat, nilai masukan tetap tampil | |
| 4 | Ubah nilai input hidden `id` menjadi `abc` | "ID data tidak valid." | |
| 5 | Ubah nilai input hidden `id` menjadi `999999` | Pesan "tidak ditemukan", data lain tidak berubah | |
| 6 | Muat ulang halaman setelah menyimpan | POST tidak terkirim ulang | |
| 7 | Tambah data baru (CREATE) | Tetap berfungsi seperti P12 | |
