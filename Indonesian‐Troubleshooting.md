# Pemecahan Masalah

## Model tidak dapat diunduh

- Periksa akses internet dan ruang disk yang tersedia.
- Biarkan Voice2Win terbuka hingga unduhan selesai.
- Pilih folder penyimpanan model yang berbeda atau folder model AI alternatif jika drive saat ini penuh.
- Hapus model yang tidak lengkap di **Kelola Model** dan coba lagi.

## Model tidak dapat dimuat atau komputer menjadi lambat

- Pilih model yang lebih kecil atau yang lebih kuat dikwantisasi.
- Periksa kebutuhan memori gabungan untuk pengenalan suara dan Peningkatan AI.
- Tetapkan satu beban kerja ke prosesor utama dan yang lain ke kartu grafis.
- Perbarui driver grafis agar Vulkan atau DirectML tersedia.
- Jika server jarak jauh dipilih, periksa alamat, port, nama model, dan status koneksi.

## Mikrofon hilang atau tidak ada suara

- Konfirmasikan izin mikrofon pada sistem operasi untuk Voice2Win.
- Pilih Perangkat Rekaman yang dimaksud sekali lagi dan bicara sambil melihat indikator level.
- Pastikan mikrofon tidak dibisukan di sistem operasi atau pada perangkat.
- Sambungkan kembali mikrofon Universal Serial Bus (USB) yang dilepas dan tunggu inisialisasi otomatis.
- Jika tidak ada mikrofon lokal, gunakan [Kontrol Jarak Jauh Perangkat Mobile](https://github.com/Appshines/Voice2Win/wiki/Indonesian-Mobile-Device-Remote-Control) atau [Client Pendamping](https://github.com/Appshines/Voice2Win/wiki/Indonesian-Companion-Client).

## Teks tidak disisipkan

- Tempatkan kursor di bidang yang dapat diedit sebelum memulai perekaman.
- Di Windows, jika aplikasi target dijalankan dengan hak istimewa tinggi, jalankan juga Voice2Win dengan hak istimewa tinggi. Opsi autostart Task Scheduler dapat melakukannya secara otomatis.
- Cobalah penyisipan Clipboard terlebih dahulu, kemudian Unicode atau Scan Code.
- Tingkatkan **Keyboard simulation delay** ketika karakter hilang atau tidak berurutan.
- Untuk remote desktop dan alat terminal, cobalah pintasan paste lain atau mode Scan Code.
- Jangan mengubah jendela aktif atau posisi kursor saat transkripsi atau penggantian AI sedang berjalan.

## Penyisipan Clipboard mengubah atau kehilangan isi clipboard

- Biarkan **Pulihkan clipboard sebelumnya** tetap diaktifkan.  
- Tingkatkan **Waktu tunggu sebelum penyisipan** jika target menempelkan konten lama.  
- Tingkatkan **Waktu tunggu sebelum pemulihan** jika target tidak menempelkan apa pun atau teks tidak lengkap.  
- Aplikasi pemantau clipboard lain dapat melihat konten sementara selama penyisipan; gunakan Unicode atau Kode Pindai jika ini tidak dapat diterima.

## Pengenalan mengatakan “Tidak ada suara terdeteksi”

- Berbicaralah lebih dekat ke mikrofon dan kurangi kebisingan latar belakang.  
- Turunkan **Sensitivitas deteksi suara** agar suara lebih pelan dapat diterima.  
- Kurangi **Membersihkan awal rekaman** jika rekaman sangat pendek kehilangan kata pertama.  
- Pilih bahasa transkripsi tetap yang benar.  
- Tambahkan nama penting dan istilah domain di bawah **Istilah dan nama spesialis khusus**.

## Pintasan global tidak berfungsi

- Pastikan pintasan telah ditentukan dan tidak ditetapkan untuk tindakan Voice2Win lainnya.
- Periksa apakah Perekaman Percakapan aktif; ini sementara menonaktifkan pintasan lain.
- Beberapa kombinasi yang dipesan sistem tidak dapat ditangkap dengan andal; pilih kombinasi lain.
- Di Linux, gunakan sesi X11. Sesi Wayland murni dapat memblokir status tombol global dan penyisipan teks.
- Dalam build macOS yang dibatasi sandbox, pembatasan sistem operasi dapat menyembunyikan fitur yang memerlukan automasi global.

## Transkripsi waktu nyata tidak tersedia

- Transkripsi Blok memerlukan beban kerja audio utama untuk menggunakan akselerasi kartu grafis yang sesuai dan memori grafis yang cukup.
- Transkripsi Stream memerlukan bahasa yang didukung dan unduhan model terpisah untuk bahasa tersebut.
- Di Windows, DirectML harus tersedia untuk transkripsi stream menggunakan kartu grafis; pilih prosesor utama ketika tidak tersedia.
- Gunakan **Kembalikan ke Default** setelah penyesuaian parameter blok yang agresif.

## Pemrosesan Kecerdasan Buatan (AI) dan Penggantian tidak berfungsi

- Aktifkan Peningkatan AI dan unduh atau pilih model yang berfungsi.
- Pilih teks yang dapat diedit sebelum menekan pintasan penggantian.
- Pastikan bahwa target mendukung pintasan salin dan tempel normal.
- Pertahankan pilihan dan kursor tetap tidak berubah hingga penggantian selesai.
- Buat instruksi lisan lebih panjang dari panjang transkripsi minimum yang dikonfigurasi.

## Perangkat mobile tidak dapat terhubung

- Pindai kode QR saat ini lagi; tautan keamanan yang berputar berubah setelah restart.
- Dalam mode lokal, letakkan kedua perangkat pada Wi-Fi yang sama dan nonaktifkan sementara data seluler.
- Pilih adaptor jaringan yang tepat dan buka port firewall saat diminta.
- Untuk penggunaan mikrofon ponsel, instal dan percayai sertifikat CA yang dibuat, buka kembali alamat aman, dan izinkan akses mikrofon di browser.
- Dalam mode Tailscale Funnel, verifikasi instalasi Tailscale, masuk, persetujuan Funnel, dan akses internet pada kedua perangkat.
- Gunakan **Bangun Ulang Koneksi** dari panel bantuan koneksi.

## Klien pendamping tidak dapat terhubung

- Pastikan Koneksi Klien diaktifkan pada host.
- Salin alamat koneksi yang dilindungi token yang baru.
- Verifikasi bahwa adaptor host dan klien yang dipilih berada di jaringan yang sama.
- Izinkan port yang dikonfigurasi melalui firewall host.
- Aktifkan setidaknya mikrofon atau transfer pintasan di klien.

## Masih mengalami kesulitan?

Kumpulkan status atau teks kesalahan yang tepat, versi Voice2Win, sistem operasi, model yang dipilih, dan penugasan perangkat keras yang relevan, lalu buka [isu GitHub](https://github.com/Appshines/Voice2Win/issues). Jangan lampirkan rekaman pribadi, token akses, kata sandi, atau file log lengkap tanpa meninjaunya terlebih dahulu.


