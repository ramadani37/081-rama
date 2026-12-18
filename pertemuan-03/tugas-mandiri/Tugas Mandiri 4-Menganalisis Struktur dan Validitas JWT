Tujuan: Memahami isi token JWT dan mengetahui alasan token yang dimodifikasi ditolak oleh server.
A. Struktur JWT
JWT terdiri dari tiga bagian:
1. Header: berisi informasi algoritma dan jenis token.
2. Payload: berisi informasi atau klaim pengguna.
3. Signature: tanda tangan untuk memverifikasi keaslian token.
Contoh payload dari modul:
{
  "sub": "2",
  "nim": "2026002",
  "role": "MAHASISWA",
  "iat": 1791320400,
  "exp": 1791324000
}

B. Jawaban pertanyaan
1. Klaim apa yang mengidentifikasi pengguna?
Klaim sub digunakan sebagai identitas atau ID pengguna. Pada contoh tersebut, nilai sub adalah 2, sedangkan nim menunjukkan NIM pengguna.
2. Klaim apa yang digunakan untuk memeriksa peran pengguna?
Klaim role digunakan untuk mengetahui peran pengguna. Contohnya, MAHASISWA menunjukkan pengguna memiliki peran mahasiswa.
3. Apa fungsi iat dan exp?
iat merupakan waktu ketika token diterbitkan, sedangkan exp merupakan waktu ketika token kedaluwarsa. Pada contoh modul, selisih keduanya adalah 3.600 detik atau satu jam.
4. Mengapa perubahan payload membuat token tidak valid?
Karena payload merupakan bagian dari data yang digunakan untuk membuat signature. Ketika payload diubah tanpa membuat signature baru menggunakan kunci yang benar, server akan mendeteksi ketidaksesuaian tanda tangan dan menolak token.
C. Hasil pengujian JWT
Token yang diuji	Endpoint	Hasil yang diharapkan	Hasil aktual
Token asli	GET /auth/me	200	Isi setelah pengujian
Token yang diubah	GET /auth/me	401	Isi setelah pengujian
D. Bukti screenshot
Tambahkan tiga screenshot berikut ke laporan:
- Screenshot payload token pada situs jwt.io.
- Screenshot pengujian token asli yang menghasilkan status 200.
- Screenshot token yang diubah yang menghasilkan status 401.
Jangan tampilkan token JWT lengkap dalam screenshot atau laporan. Payload contoh di atas bukan pengganti payload dari token hasil login milikmu.

Kesimpulan:

JWT digunakan untuk membawa informasi identitas dan peran pengguna. Signature berfungsi memastikan token tidak mengalami perubahan yang tidak sah sehingga server dapat menolak token yang telah dimodifikasi.
