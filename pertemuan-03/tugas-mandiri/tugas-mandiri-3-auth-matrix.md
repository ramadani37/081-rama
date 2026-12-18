Saya menggunakan contoh proyek kelompok TembakauSmart, yaitu aplikasi monitoring kelembapan tanah dan kontrol penyiraman tanaman tembakau berbasis IoT.
A. Peran pengguna
1. Admin: Mengelola seluruh data dan akun aplikasi.
2. Petani: Melihat kondisi tanah dan mengontrol penyiraman.
3. Teknisi: Memantau perangkat IoT dan melakukan pemeliharaan.
B. Matriks hak akses
| Fitur | Admin | Petani | Teknisi | Endpoint |
| Melihat dashboard | ✅ | ✅ | ✅ | `GET /dashboard` |
| Melihat kelembapan tanah | ✅ | ✅ | ✅ | `GET /sensor/moisture` |
| Mengontrol penyiraman | ✅ | ✅ | ❌ | `POST /watering` |
| Melihat riwayat penyiraman | ✅ | ✅ | ✅ | `GET /watering/history` |
| Mengelola akun pengguna | ✅ | ❌ | ❌ | `POST /users` |
| Mengubah pengaturan perangkat | ✅ | ❌ | ✅ | `PUT /device/settings` |
| Menghapus data sensor | ✅ | ❌ | ❌ | `DELETE /sensor/data/:id` |
| Melihat status perangkat | ✅ | ✅ | ✅ | `GET /device/status` |
C. Perbedaan 401 dan 403
401 Unauthorized adalah respons ketika pengguna belum login atau tidak memberikan token yang valid. Contohnya, pengguna mencoba membuka dashboard tanpa token autentikasi.
403 Forbidden adalah respons ketika pengguna sudah login dan memiliki token yang valid, tetapi tidak mempunyai hak akses untuk menggunakan fitur tertentu. Contohnya, petani mencoba mengelola akun pengguna yang hanya boleh dilakukan admin.
D. Analisis penggunaan requireAuth dan requireRole
CONTOH PENERAPAN
Jika endpoint untuk mengelola akun hanya menggunakan requireAuth, sistem hanya memastikan bahwa pengguna sudah login. Pengguna dengan peran petani atau teknisi berpotensi mengakses fitur admin apabila tidak ada pemeriksaan peran tambahan. Oleh karena itu, endpoint harus menggunakan requireRole untuk memastikan hanya admin yang dapat mengelola akun.
Authentication digunakan untuk memeriksa identitas pengguna, sedangkan authorization digunakan untuk menentukan hak akses pengguna. Keduanya diperlukan agar aplikasi TembakauSmart memiliki keamanan yang baik dan setiap pengguna hanya dapat menggunakan fitur sesuai perannya.
