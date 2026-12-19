**Nama:** Ach. Ramadani
**Proyek kelompok:** Sistem Informasi E-Library (Perpustakaan Digital)

## 1. Peran Pengguna

| Peran | Keterangan |
|---|---|
| Anggota | Mahasiswa/pengguna umum yang meminjam dan mengembalikan buku. |
| Pustakawan | Petugas yang mengelola katalog buku dan memproses transaksi peminjaman. |
| Pimpinan | Pengambil keputusan yang memantau laporan dan mengelola akun pengguna. |

## 2. Matriks Hak Akses

Keterangan: ✅ = diizinkan. ❌ = ditolak dengan kode **403** (identitas sudah terverifikasi, tetapi peran tidak berhak).

| No | Fitur | Anggota | Pustakawan | Pimpinan | Endpoint |
|---|---|---|---|---|---|
| 1 | Melihat daftar katalog buku | ✅ | ✅ | ✅ | `GET /buku` |
| 2 | Pinjam buku | ✅ | ✅ | ✅ | `POST /peminjaman` |
| 3 | Melihat riwayat peminjaman sendiri | ✅ | ✅ | ✅ | `GET /peminjaman/saya` |
| 4 | Tambah katalog | ❌ | ✅ | ✅ | `POST /buku` |
| 5 | Ubah data buku | ❌ | ✅ | ✅ | `PUT /buku/:id` |
| 6 | Hapus buku | ❌ | ✅ | ✅ | `DELETE /buku/:id` |
| 7 | Memproses pengembalian buku | ❌ | ✅ | ❌ | `PATCH /peminjaman/:id/kembali` |
| 8 | Melihat rekap pengadaan dan peminjaman | ❌ | ❌ | ✅ | `GET /laporan/rekap` |
| 9 | Mengelola akun pengguna | ❌ | ❌ | ✅ | `PATCH /users/:id/role` |

Catatan: semua endpoint di atas (kecuali `POST /auth/login`) berada di balik `requireAuth`. Endpoint bertanda ❌ untuk suatu peran juga dipasang `requireRole(...)` dengan daftar peran yang diizinkan, misalnya `requireRole('pustakawan', 'pimpinan')` untuk `POST /buku`.

## 3. Skenario Pemeriksaan (Contoh: Endpoint `POST /buku`)

| Keadaan | Pemeriksaan | Hasil |
|---|---|---|
| Permintaan tanpa token | Identitas belum terverifikasi | **401** |
| Token tidak valid atau kedaluwarsa | Identitas gagal diverifikasi | **401** |
| Anggota menyertakan token valid, meminta `GET /buku` | Identitas valid, peran berhak | **200** (diizinkan) |
| Anggota menyertakan token valid, meminta `POST /buku` | Identitas valid, peran tidak berhak | **403** |
| Pustakawan menyertakan token valid, meminta `POST /buku` | Identitas valid, peran berhak | **201** (diizinkan) |

## 4. Alasan Penggunaan Kode 401 dan 403

**401 Unauthorized** dipakai ketika server belum bisa memastikan siapa pengirim permintaan. Pada `POST /buku`, jika permintaan datang tanpa header `Authorization: Bearer <token>`, atau token-nya rusak/kedaluwarsa, middleware `requireAuth` tidak dapat membangun identitas pengguna. Karena masalahnya ada pada **authentication** (identitas), respons yang tepat adalah 401. Klien juga mendapat petunjuk bahwa ia perlu login (lagi) untuk memperoleh token yang sah.

**403 Forbidden** dipakai ketika identitas sudah terverifikasi (token valid), tetapi pengguna tidak memiliki izin untuk sumber daya tersebut. Misalnya Citra, seorang anggota, mengirim `POST /buku` dengan token valid. `requireAuth` lolos, namun `requireRole('pustakawan', 'pimpinan')` menolaknya karena perannya `anggota`. Karena masalahnya ada pada **authorization** (hak akses), respons yang tepat adalah 403. Login ulang tidak akan menyelesaikan masalah ini, sebab penolakan terjadi akibat aturan peran, bukan karena identitas belum dikenali.

Ringkasnya: **401 berarti "kamu siapa?"**, sedangkan **403 berarti "aku tahu kamu siapa, tetapi kamu tidak boleh melakukan ini"**. Pembedaan ini juga memudahkan debugging di sisi frontend: 401 mengarahkan pengguna ke halaman login, sedangkan 403 menampilkan pesan bahwa akses tidak diizinkan.

## 5. Analisis: `requireAuth` Tanpa `requireRole`

Jika endpoint `POST /buku` hanya menggunakan `requireAuth`, sistem hanya memastikan bahwa pengirim adalah pengguna yang sudah login, bukan bahwa ia berhak menambah katalog. Akibatnya, anggota biasa yang memiliki token valid dapat menambah, dan jika endpoint serupa tidak dijaga, juga mengubah atau menghapus data buku, sehingga integritas katalog terancam. Kesalahan ini termasuk celah *broken access control*: pembatasan peran hanya terlihat di antarmuka (tombol disembunyikan), padahal siapa pun tetap bisa memanggil API secara langsung lewat Postman atau `curl`.
