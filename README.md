Laporan Praktikum: Setup WordPress dengan Docker Compose
Tugas ini mengimplementasikan multi-container orchestration menggunakan Docker Compose untuk menjalankan WordPress, database MySQL, dan Redis sebagai object cache.

Langkah-langkah Menjalankan
1. Pastikan Docker Desktop sudah aktif.
2. Buka terminal di direktori proyek wordpress-docker.
3. Jalankan perintah:

docker-compose up -d

4. Akses http://localhost:8000 di browser untuk menyelesaikan instalasi WordPress.
5. Masuk ke Dashboard > Plugins, install dan aktifkan plugin Redis Object Cache, lalu klik Enable Object Cache.

## Screenshot Hasil Praktikum

### 1. Docker Containers Running
![Docker PS](screenshots/docker-ps.png)
*Menunjukkan 3 container (WordPress, MySQL, Redis) berstatus Up.*

### 2. WordPress Dashboard & Installation
![WordPress Dashboard](screenshots/wp-dashboard.png)
*Tampilan dashboard WordPress setelah berhasil diinstal.*

### 3. Redis Object Cache Connected
![Redis Status](screenshots/redis-status.png)
*Bukti bahwa plugin Redis sudah terhubung dengan container Redis.*

Jawaban Pertanyaan
- Kenapa perlu volume untuk MySQL?
Karena container bersifat sementara (ephemeral). Tanpa volume, semua data database akan hilang saat container dihapus. Volume memastikan data tetap tersimpan di penyimpanan fisik.

- Apa fungsi depends_on?
Mengatur urutan startup. WordPress membutuhkan koneksi database untuk bekerja, sehingga depends_on memastikan MySQL dan Redis berjalan lebih dulu sebelum WordPress dimulai.

- Bagaimana cara WordPress container connect ke MySQL?
Melalui jaringan internal Docker. WordPress menggunakan nama layanan db (yang didefinisikan di docker-compose.yml) sebagai host database, bukan alamat IP manual.

- Apa keuntungan pakai Redis untuk WordPress?
Meningkatkan kecepatan loading situs dengan menyimpan hasil query database yang sering digunakan ke dalam memori (RAM), sehingga mengurangi beban kerja pada MySQL.