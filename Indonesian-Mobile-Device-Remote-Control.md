# Kontrol Jarak Jauh Perangkat Mobile

Tab **Connect Mobile Device** membuat kontrol jarak jauh berbasis browser. Scan kode Respons Cepat (QR) dengan ponsel atau tablet. Tidak diperlukan aplikasi mobile Voice2Win.

Halaman jarak jauh dapat:

- Memicu Speech to Text dalam mode tahan atau kunci.
- Memicu Perintah Suara dan menampilkan daftar perintah yang dikonfigurasi.
- Menggunakan mikrofon yang dipilih di komputer.
- Secara opsional menangkap audio dari perangkat mobile dan menawarkan sebagai sumber rekaman Voice2Win aktif.

## Jenis koneksi

### Jaringan lokal

Ponsel dan komputer harus berada di jaringan lokal yang sama. Mode ini menawarkan latensi rendah dan menjaga koneksi tetap di dalam jaringan Anda.

1. Aktifkan **Izinkan Koneksi Jarak Jauh**.
2. Pilih adaptor jaringan atau biarkan Voice2Win memilih secara otomatis.
3. Jika diminta di Windows, gunakan **Buka Port Firewall** sekali dengan hak istimewa tinggi.
4. Pindai kode QR atau buka alamat yang ditampilkan di perangkat seluler.

Jika komputer memiliki beberapa adaptor jaringan, pilih yang menggunakan jaringan lokal yang sama dengan ponsel. **Gunakan adaptor jaringan ini secara permanen** menyimpan pilihan tersebut.

### Internet dengan Tailscale Funnel

Mode ini menerbitkan alamat Hypertext Transfer Protocol Secure (HTTPS) yang terenkripsi melalui Tailscale Funnel sehingga halaman jarak jauh dapat diakses dari jaringan lain.

Persyaratan:

- Instal Tailscale di komputer Voice2Win.  
- Masuk ke akun Tailscale gratis dan hubungkan.  
- Setujui Funnel di halaman administrasi Tailscale saat diminta.  
- Tunggu alamat publik tersedia; publikasi pertama dapat memakan waktu beberapa menit.

Akses dilindungi oleh tautan keamanan yang tertanam dalam kode QR. Lalu lintas menggunakan infrastruktur Tailscale, sehingga mode ini tidak hanya lokal dan memerlukan kepercayaan pada Tailscale.

## Keamanan Tautan

- **Hasilkan ulang kode QR dan tautan setiap kali memulai** memberi token akses baru setiap kali dijalankan. Tautan yang disimpan berhenti bekerja setelah restart.  
- **Kode QR dan tautan statis** memungkinkan Anda menandai halaman jarak jauh tetapi siapa pun yang memperoleh tautan dapat menggunakannya kembali hingga pengaturan keamanan diubah.

Perlakukan alamat lengkap seperti kata sandi. Jangan memposting atau membagikannya secara publik.

## Gunakan mikrofon ponsel di jaringan lokal

Peramban web hanya memperbolehkan pengambilan mikrofon dalam konteks yang aman. Untuk koneksi lokal tanpa cloud, Voice2Win membuat sendiri sertifikat Otoritas Sertifikat (CA) lokal dan sertifikat HTTPS.

1. Aktifkan koneksi lokal yang terenkripsi.
2. Buka atau pindai alamat instalasi sertifikat terpisah.
3. Pasang sertifikat CA yang dibuat di ponsel dan tandai secara eksplisit sebagai tepercaya.
4. Pindai kembali kode QR koneksi utama.
5. Beri izin akses mikrofon saat peramban memintanya.
6. Aktifkan **Tangkap audio melalui perangkat mobile** dan pilih perangkat mobile pada daftar Perangkat Perekaman Voice2Win.

Hanya satu perangkat mobile yang dapat menyediakan audio dalam satu waktu. Halaman jarak jauh akan melaporkan jika perangkat lain sudah memiliki koneksi audio.

Menginstal sertifikat CA memberikan otoritas sertifikat tersebut kepercayaan pada perangkat. Instal hanya sertifikat yang dihasilkan oleh komputer Voice2Win Anda sendiri dan hapus ketika Anda tidak lagi menggunakan fitur tersebut.

## Memecahkan Masalah Koneksi

1. Tutup halaman jarak jauh dan pindai kode QR saat ini lagi.
2. Gunakan **Bangun Ulang Koneksi** di panel bantuan.
3. Dalam mode lokal, verifikasi bahwa kedua perangkat menggunakan Wi-Fi yang sama dan nonaktifkan sementara data seluler untuk pengujian.
4. Segarkan daftar adapter jaringan dan coba adapter dengan alamat lokal aktif komputer.
5. Dalam mode Funnel, verifikasi akses internet di kedua perangkat, masuk Tailscale, persetujuan Funnel, dan halaman [status publik Tailscale](https://status.tailscale.com/).

Perbaikan yang lebih umum: [Memecahkan Masalah](https://github.com/Appshines/Voice2Win/wiki/Indonesian-Troubleshooting).


