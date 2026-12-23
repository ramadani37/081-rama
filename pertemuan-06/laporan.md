
# LAPORAN PRAKTIKUM PERTEMUAN 6
## Relasi dan Transaksi Peserta

### 1. Tujuan Praktikum

Praktikum ini bertujuan memahami penerapan relasi antartabel dan transaksi database pada aplikasi API. Pengujian difokuskan pada proses pendaftaran peserta ke jadwal, validasi kapasitas, pencegahan pendaftaran ganda, serta penanganan transaksi bersamaan.

### 2. File dan Bagian Program

Beberapa file yang digunakan dalam pengerjaan:

| File | Fungsi |
|---|---|
| `src/jadwal-service.js` | Mengatur transaksi, pendaftaran peserta, dan perubahan jadwal. |
| `test/mysql.test.js` | Menguji transaksi bersamaan menggunakan database MySQL. |
| `test/api.test.js` | Menguji autentikasi, hak akses, validasi, dan CRUD melalui HTTP. |
| `prisma/schema.prisma` | Mendefinisikan model dan relasi database. |

### 3. Implementasi Transaksi

Pada file `src/jadwal-service.js`, fungsi `serializable()` digunakan untuk menjalankan transaksi dengan tingkat isolasi `Serializable`.

Pengaturan transaksi menggunakan:
- `isolationLevel: 'Serializable'`
- `maxWait: 10000`
- `timeout: 20000`

Transaksi diberi maksimal tiga percobaan. Jika terjadi konflik transaksi dengan kode `P2034`, sistem mencoba kembali. Jika konflik tetap terjadi setelah percobaan terakhir, sistem mengembalikan respons konflik.

### 4. Proses Pendaftaran Peserta

Fungsi `daftarPeserta()` menjalankan beberapa pemeriksaan:

1. Memastikan jadwal tersedia.
2. Memeriksa apakah mahasiswa sudah terdaftar.
3. Menghitung jumlah peserta.
4. Memeriksa kapasitas jadwal.
5. Menyimpan pendaftaran jika seluruh pemeriksaan berhasil.

Jika jadwal tidak ditemukan, sistem memberikan status 404. Jika mahasiswa sudah terdaftar atau kelas penuh, sistem memberikan status 409.

### 5. Pengujian Program

Pengujian dilakukan menggunakan perintah:

```powershell
node --check .\src\jadwal-service.js
$env:RUN_DB_TESTS="1"
npm test
```

Hasil pengujian terakhir yang diperoleh:

| Keterangan | Hasil |
|---|---:|
| Total pengujian | 5 |
| Berhasil | 5 |
| Gagal | 0 |
| Dilewati | 0 |

Seluruh pengujian berhasil.

### 6. Hasil Pengujian

| No. | Skenario pengujian | Hasil |
|---|---|---|
| 1 | Autentikasi, hak akses, validasi, dan CRUD HTTP | Berhasil |
| 2 | Penolakan kelas penuh, pendaftaran duplikat, dan penurunan kapasitas | Berhasil |
| 3 | Percobaan ulang transaksi P2034 maksimal tiga kali | Berhasil |
| 4 | Dua mahasiswa mendaftar secara bersamaan untuk satu kursi di MySQL | Berhasil |
| 5 | Seed dapat dijalankan ulang tanpa menggandakan data atau menimpa pekerjaan mahasiswa | Berhasil |

### 7. Bukti Pengujian

Masukkan screenshot hasil pengujian pada bagian ini.

**Gambar 1.** Hasil pengujian seluruh program (5 lulus, 0 gagal).

**Gambar 2.** Bukti pengujian pendaftaran bersamaan pada database MySQL.

**Gambar 3.** Bukti respons ketika kelas penuh atau mahasiswa sudah terdaftar.

### 8. Analisis dan Kesimpulan

Berdasarkan hasil praktikum, transaksi database dapat membantu menjaga konsistensi data ketika beberapa mahasiswa melakukan pendaftaran secara bersamaan.

Pemeriksaan kapasitas dan pendaftaran ganda mencegah data peserta tidak sesuai dengan ketentuan jadwal. Penggunaan tingkat isolasi Serializable membantu menangani kondisi ketika beberapa transaksi mengakses data yang sama.

Pengujian akhir menunjukkan lima pengujian berhasil dan tidak terdapat pengujian yang gagal. Dengan demikian, implementasi relasi dan transaksi peserta telah berjalan sesuai skenario pengujian yang dilakukan.



![alt text](<c:/Users/ramadan/OneDrive/图片/Screenshots/Cuplikan layar 2026-12-24 014539.png>)