# Pertemuan 14

## CRUD — UPDATE II: Validasi dan Penyimpanan Perubahan Data

### Alur

Buka formulir edit → isi formulir dengan data lama → kirim melalui `POST` → validasi ID dan data di sisi peladen → periksa keberadaan record → jalankan prepared `UPDATE` → simpan flash message → redirect ke halaman GET → tampilkan pesan dan data terbaru.

### Perubahan pada `index.php`

- Formulir edit mengirim ID record melalui input `hidden`. Nilai ID tetap divalidasi ulang di sisi peladen karena input tersembunyi dapat diubah oleh pengguna.
- ID harus berupa bilangan bulat positif. Jika ID tidak valid, proses dihentikan dan pesan galat ditampilkan.
- Data diperiksa dan dinormalisasi di sisi peladen dengan aturan yang sama seperti proses `CREATE` pada Pertemuan 12.
- Jika validasi gagal, data yang dikirim disimpan sementara sebagai _flash input_. Pengguna dikembalikan ke formulir edit dan nilai sebelumnya ditampilkan kembali.
- Sebelum mengubah data, keberadaan record diperiksa berdasarkan ID.
- Perubahan dilakukan menggunakan prepared statement dengan pola `UPDATE ... WHERE id = ?`. Nilai masukan tidak digabungkan langsung ke dalam SQL.
- Jika ID valid tetapi record tidak ditemukan, tampilkan pesan **“Data tidak ditemukan.”**
- Jika proses berhasil, simpan flash message **“Data berhasil diperbarui.”** lalu redirect ke `index.php#contact`.
- Jika proses gagal, simpan flash message dan nilai masukan sebelumnya, lalu redirect ke `index.php?id={id}#contact`.
- Jika ID tidak valid, redirect ke `index.php#contact` dengan pesan **“ID data tidak valid.”**
- Redirect setelah `POST` memakai status `303 See Other` agar muat ulang halaman tidak mengirim ulang formulir.
- Nilai lama yang ditampilkan kembali ke HTML harus di-_escape_ untuk mencegah masukan tampil sebagai kode HTML atau JavaScript.
- Validasi JavaScript pada `script.js` juga diterapkan pada formulir edit. Validasi di sisi peladen tetap wajib karena JavaScript dapat dimatikan atau dilewati.

### Pengujian di localhost

| No. | Skenario                                                      | Hasil yang diharapkan                                                                       | Hasil aktual |
| --: | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------ |
|   1 | Ubah data dengan masukan valid                                | Muncul pesan “Data berhasil diperbarui.” dan daftar menampilkan perubahan                   | Belum diuji  |
|   2 | Simpan tanpa mengubah data                                    | Muncul pesan “Data berhasil diperbarui.” dan data tetap sama                                | Belum diuji  |
|   3 | Masukkan nama kurang dari 3 karakter, lalu matikan JavaScript | Validasi sisi peladen menolak data; pesan validasi tampil dan nilai masukan tetap tersedia  | Belum diuji  |
|   4 | Ubah nilai input hidden `id` menjadi `abc`                    | Muncul pesan “ID data tidak valid.” dan tidak ada data yang berubah                         | Belum diuji  |
|   5 | Ubah nilai input hidden `id` menjadi `999999` yang tidak ada  | Muncul pesan “Data tidak ditemukan.” dan data lain tidak berubah                            | Belum diuji  |
|   6 | Muat ulang halaman setelah penyimpanan berhasil               | Halaman tidak mengirim ulang permintaan `POST` dan tidak membuat perubahan berulang         | Belum diuji  |
|   7 | Tambahkan data baru melalui proses `CREATE`                   | Proses `CREATE` tetap berfungsi sesuai Pertemuan 12                                         | Belum diuji  |
|   8 | Masukkan teks yang berisi tag HTML pada salah satu kolom      | Data ditolak sesuai validasi atau ditampilkan sebagai teks aman; kode HTML tidak dijalankan | Belum diuji  |

> Kolom “Hasil aktual” diisi setelah setiap skenario benar-benar diuji di localhost.
