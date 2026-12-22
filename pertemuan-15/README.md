# Pertemuan 15

## CRUD — DELETE melalui POST dan Integrasi CRUD

### Alur

Daftar data (READ) → tombol Hapus → konfirmasi `confirm()` → kirim ID melalui `POST` → validasi ID di sisi peladen → prepared `DELETE` → simpan flash message → redirect (303) → tampilkan pesan dan data terbaru.

### Perubahan

- `index.php`: setiap data memiliki formulir Hapus dengan input `hidden` bernama `hapus_id`.
- `index.php`: `DELETE ... WHERE id = ?` dijalankan dengan prepared statement setelah ID divalidasi.
- `index.php`: pesan hasil: “Data berhasil dihapus.”, “ID data tidak valid.”, atau “Data dengan ID tersebut tidak ditemukan.”
- `index.php`: semua redirect setelah `POST` memakai status `303 See Other`.
- `script.js`: konfirmasi sebelum formulir Hapus dikirim.
- `style.css`: warna tombol Hapus.

### Pengujian di localhost

| No. | Skenario | Hasil yang diharapkan | Hasil aktual |
| --: | -------- | --------------------- | ------------ |
| 1 | Klik Hapus, lalu pilih Batal | Data tidak terhapus | Belum diuji |
| 2 | Klik Hapus, lalu pilih OK | “Data berhasil dihapus.” dan data hilang dari daftar | Belum diuji |
| 3 | Ubah nilai `hapus_id` menjadi `abc` | “ID data tidak valid.” | Belum diuji |
| 4 | Ubah nilai `hapus_id` menjadi `999999` | “Data dengan ID tersebut tidak ditemukan.” | Belum diuji |
| 5 | Muat ulang halaman setelah menghapus | `POST` tidak terkirim ulang | Belum diuji |
| 6 | Buka `index.php?hapus_id=1` | Tidak ada data yang terhapus | Belum diuji |
| 7 | Tambah data baru (CREATE) | Data tersimpan | Belum diuji |
| 8 | Lihat daftar data (READ) | Data baru tampil | Belum diuji |
| 9 | Ubah data tersebut (UPDATE) | Perubahan tampil di daftar | Belum diuji |
| 10 | Hapus data tersebut (DELETE) | Data hilang dari daftar | Belum diuji |

> Kolom “Hasil aktual” diisi setelah setiap skenario benar-benar diuji di localhost.
