# Perintah Suara

Perintah Suara memetakan satu atau lebih frasa yang diucapkan ke sebuah tindakan. Aktifkan pintasan Perintah Suara global, ucapkan frasa yang dikonfigurasi, dan lepaskan atau hentikan perekaman. Jika frasa dikenali, Voice2Win akan melakukan tindakan yang ditetapkan.

## Tindakan yang didukung

- Menjalankan program normal.
- Menjalankan program command-line dengan argumen dan direktori kerja opsional.
- Menjalankan perintah npm untuk proyek Node.js.
- Membuka folder.
- Membuka dokumen dengan aplikasi defaultnya.
- Membuka situs web di browser default. Jika tidak ada skema yang dimasukkan, Voice2Win menambahkan `https://`.
- Mengirim pintasan keyboard global.

## Membuat perintah

Gunakan **Tambah Perintah** di tab Perintah Suara. Panduan memiliki tiga langkah:

1. **Bicara atau masukkan teks perintah** — tambahkan frasa utama dan alternatifnya. Anda juga dapat merekam frasa dengan model transkripsi saat ini.
2. **Pilih jenis perintah** — pilih tindakan dan apakah itu harus dijalankan secara diam-diam tanpa jendela perintah kecil.
3. **Konfigurasikan target** — pilih program, folder, dokumen, situs web, atau pintasan keyboard. Tindakan program dapat mencakup parameter peluncuran dan direktori kerja.

Sebuah perintah dapat mencakup pilihan kata alternatif dan kesalahan pengenalan yang diketahui. Menambahkan variasi yang realistis meningkatkan pencocokan tanpa memaksa Anda mengingat satu frasa yang tepat.

## Tindakan pintasan keyboard

Anda dapat menangkap semua tombol sekaligus atau memasukkannya secara berurutan. Penangkapan berurutan berguna ketika menekan kombinasi lengkap segera memicu aplikasi lain atau mengambil fokus.

## Konfirmasi keamanan

Perintah yang memulai program atau mengotomatiskan input dapat memerlukan konfirmasi sebelum dijalankan. Pilih salah satu dari mode ini:

- Tampilkan dialog dengan tombol konfirmasi.
- Memerlukan frasa konfirmasi lisan kedua.

Beberapa konfirmasi lisan yang diizinkan dapat dipisahkan dengan koma. Konfirmasi yang tertunda akan kedaluwarsa jika tidak diselesaikan.

## Hasil pengenalan

- Perintah yang dikenali ditampilkan sebelum atau saat aksi dijalankan kecuali eksekusi senyap diaktifkan.
- Jika ucapan tidak dapat ditetapkan ke perintah, Anda dapat menambahkan frasa yang dikenali sebagai perintah baru atau menambahkan frasa ke daftar perintah yang sudah ada.
- Daftar perintah yang dikonfigurasi dapat dicari dan setiap perintah dapat diedit atau dihapus.

## Mode perekaman dan suara

Perintah Suara menggunakan perilaku ketuk ganda Tahan, Kunci, atau Hibrida yang sama yang dikonfigurasi di bawah **Pengaturan → Kombinasi Tombol**. Ini memiliki suara mulai dan berhenti sendiri, volume, durasi, dan pintasan.

Saat Perekaman Percakapan aktif, pintasan global Ucapan ke Teks dan Perintah Suara dinonaktifkan untuk mencegah sesi mikrofon yang saling bersaing.

> Catatan platform: Perintah Suara dan fitur akses jarak jauh tidak tersedia dalam build macOS yang dibatasi sandbox di mana sistem operasi tidak mengizinkan peluncuran proses yang diperlukan atau otomatisasi global.


