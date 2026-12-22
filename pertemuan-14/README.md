# Pertemuan 14

## CRUD — UPDATE II: Validasi dan Menyimpan Perubahan Data

### Alur

Buka formulir edit → data lama tampil → ubah data → kirim formulir dengan `POST` → periksa ID dan data di server → cek apakah data ada → jalankan perintah `UPDATE` → tampilkan pesan → kembali ke halaman utama.

### Perubahan pada `index.php`

- ID data dikirim melalui input `hidden`, lalu diperiksa lagi di server karena nilainya bisa diubah.
- ID harus berupa angka bulat positif. Jika ID tidak valid, tampilkan pesan **“ID data tidak valid.”**
- Data diperiksa dan dirapikan di server dengan aturan yang sama seperti proses `CREATE` pada Pertemuan 12.
- Formulir edit menggunakan token CSRF. Server memeriksa token sebelum menyimpan perubahan.
- Jika data tidak valid, tampilkan pesan kesalahan dan kembalikan nilai yang sudah dimasukkan ke formulir.
- Sebelum data diubah, server memeriksa apakah data dengan ID tersebut ada.
- Perubahan disimpan menggunakan prepared statement dengan perintah `UPDATE ... WHERE id = ?`.
- Jika data dengan ID tersebut tidak ditemukan, tampilkan pesan **“Data tidak ditemukan.”**
- Jika penyimpanan berhasil, tampilkan pesan **“Data berhasil diperbarui.”** Walaupun datanya tidak berubah, pesan berhasil tetap ditampilkan.
- Setelah berhasil, kembali ke `index.php#contact`.
- Jika penyimpanan gagal, kembali ke `index.php?id={id}#contact` dan tampilkan pesan kesalahan serta nilai masukan sebelumnya.
- Jika ID tidak valid, kembali ke `index.php#contact`.
- Redirect setelah formulir dikirim menggunakan status `303 See Other`, supaya halaman tidak mengirim ulang data saat dimuat ulang.
- Nilai masukan yang ditampilkan kembali harus dibuat aman agar kode HTML atau JavaScript tidak dijalankan.
- Validasi pada `script.js` juga berlaku untuk formulir edit. Pemeriksaan di server tetap diperlukan karena JavaScript bisa dimatikan.

### Pengujian di localhost

| No. | Skenario                                                              | Hasil yang diharapkan                                                     | Hasil aktual |
| --: | --------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------ |
|   1 | Mengubah data dengan masukan yang benar                               | Muncul pesan “Data berhasil diperbarui.” dan daftar menampilkan perubahan | Belum diuji  |
|   2 | Menyimpan tanpa mengubah data                                         | Muncul pesan “Data berhasil diperbarui.” dan data tetap sama              | Belum diuji  |
|   3 | Mengisi nama kurang dari 3 karakter lalu mematikan JavaScript         | Server menolak data, pesan kesalahan tampil, dan nilai masukan tetap ada  | Belum diuji  |
|   4 | Mengubah nilai `id` pada input hidden menjadi `abc`                   | Muncul pesan “ID data tidak valid.” dan data tidak berubah                | Belum diuji  |
|   5 | Mengubah nilai `id` pada input hidden menjadi `999999` yang tidak ada | Muncul pesan “Data tidak ditemukan.” dan data lain tidak berubah          | Belum diuji  |
|   6 | Mengirim formulir tanpa token CSRF yang benar                         | Permintaan ditolak dan data tidak berubah                                 | Belum diuji  |
|   7 | Memuat ulang halaman setelah berhasil menyimpan                       | Formulir tidak dikirim ulang                                              | Belum diuji  |
|   8 | Menambahkan data baru melalui proses `CREATE`                         | Proses `CREATE` tetap berfungsi seperti Pertemuan 12                      | Belum diuji  |
|   9 | Memasukkan teks yang berisi tag HTML                                  | Tag tidak dijalankan saat data ditampilkan                                | Belum diuji  |
