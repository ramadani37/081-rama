
Soal 1 — Perbandingan Bootstrap dan Tailwind
Bootstrap menggunakan class .card, .card-body, .card-title, .btn, dan .btn-primary untuk membuat kartu dan tombol. Sementara itu, Tailwind menggunakan utility class seperti bg-white, p-6, rounded-xl, shadow-lg, dan bg-blue-600 untuk menyusun tampilan.
Menurut saya, Bootstrap lebih mudah digunakan oleh pemula karena menyediakan komponen siap pakai sehingga tidak perlu menggabungkan banyak class untuk membuat tampilan.

Soal 2 — Rancangan Kartu Biodata
Sketsa kartu biodata:
Ach. Ramadani
NIM: 2024520081
Lihat Biodata
Contoh rancangan kartu biodata
A. Versi Component (Bootstrap)
<div class="card">
  <img src="foto.jpg" class="card-img-top">
  <div class="card-body">
    <h5 class="card-title">Ach. Ramadani</h5>
    <p class="card-text">NIM: 2024520081</p>
    <button class="btn btn-primary">Lihat Biodata</button>
  </div>
</div>
CSS yang diperlukan sekitar 4 aturan utama jika menggunakan class komponen buatan sendiri: .card, .card-img-top, .card-body, dan .btn.
B. Versi Utility (Tailwind)
<div class="max-w-sm rounded-xl bg-white p-6 shadow-lg">
  <img src="foto.jpg" class="w-24 h-24 rounded-full mx-auto">
  <h2 class="text-xl font-bold text-center">
    Ach. Ramadani
  </h2>
  <p class="text-center text-gray-500">
    NIM: 2024520081
  </p>
  <button class="bg-blue-600 text-white p-2 rounded-lg w-full">
    Lihat Biodata
  </button>
</div>
Jumlah class utility yang digunakan adalah sekitar 14 class.
Kesimpulan: Versi Tailwind lebih mudah diubah warnanya karena warna dapat diatur langsung melalui utility class seperti bg-blue-600 atau bg-red-600.

Soal 3 — Mengamati Isi Token JWT
Token JWT yang diberikan terdiri dari 3 bagian, yaitu:
1. Header: berisi algoritma HS256 dan tipe JWT.
2. Payload: berisi data sub, name, dan iat.
3. Signature: berfungsi untuk memastikan token tidak diubah oleh pihak lain.
Nama data yang terlihat pada payload adalah:
- sub = identitas pengguna.
- name = nama pengguna.
- iat = waktu token dibuat.
Password tidak boleh disimpan dalam payload JWT karena payload hanya dikodekan menggunakan Base64URL sehingga dapat dibaca oleh siapa saja yang memiliki token.

Soal 4 — Analogi Gerbang Kampus
Authentication adalah pemeriksaan identitas di gerbang UNIRA dengan menunjukkan KTM untuk memastikan bahwa seseorang merupakan mahasiswa atau anggota kampus.
Authorization adalah pemeriksaan izin di depan ruang server laboratorium untuk memastikan apakah orang tersebut memiliki hak masuk ke ruangan tersebut.
Contohnya, mahasiswa berhasil menunjukkan KTM dan melewati gerbang kampus, tetapi tetap tidak diizinkan masuk ruang server karena hanya petugas laboratorium yang memiliki akses.

Soal 5 — Peran di Aplikasi Nyata
Saya memilih aplikasi GitHub sebagai contoh aplikasi yang memiliki beberapa peran pengguna.
Tiga peran dalam GitHub:
1. Owner: memiliki akses penuh untuk mengelola repository.
2. Maintainer: dapat mengelola dan memelihara repository.
3. Read: hanya dapat melihat dan membaca isi repository.
Contoh fitur khusus adalah menghapus repository yang hanya dapat dilakukan oleh pengguna dengan izin tertentu, seperti Owner.
Respons sistem:
- 401 Unauthorized: diberikan ketika pengguna belum login atau token login tidak valid.
- 403 Forbidden: diberikan ketika pengguna sudah login tetapi tidak memiliki izin untuk mengakses fitur tertentu.
Alasannya, 401 berkaitan dengan identitas pengguna yang belum terverifikasi, sedangkan 403 berkaitan dengan hak akses pengguna yang tidak mencukupi.
