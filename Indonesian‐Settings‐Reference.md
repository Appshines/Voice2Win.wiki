# Referensi Pengaturan

Buka Pengaturan dengan tombol roda gigi. **OK** memvalidasi dan menyimpan perubahan; **Batal** membatalkan perubahan yang dibuat di dialog. Beberapa perubahan memuat ulang model atau me-restart layanan jaringan di latar belakang.

## Transkripsi Audio

### Bahasa dan penyisipan

- **Bahasa Transkripsi** — bahasa utama yang digunakan untuk berbicara dan output. Pilihan tetap biasanya lebih andal daripada Otomatis.
- **Penundaan simulasi keyboard** — 0–50 milidetik antara peristiwa tombol simulasi; tingkatkan jika aplikasi target kehilangan atau mengubah urutan karakter.
- **Simulasi keyboard** — Clipboard, Unicode, atau Scan Code. Clipboard adalah default Windows; Unicode adalah default macOS dan Linux.
- **Waktu tunggu sebelum penyisipan** — penundaan stabilisasi clipboard, 0–2000 milidetik; default 40.
- **Kombinasi tombol tempel** — memilih pintasan tempel. Alternatif dapat membantu aplikasi desktop jarak jauh atau terminal.
- **Kumpulkan output AI dan sisipkan dalam satu langkah** — mencegah penyisipan sebagian saat teks AI masih datang; dinonaktifkan secara default.

- **Pulihkan clipboard sebelumnya** — memulihkan clipboard setelah tempel; diaktifkan secara default.
- **Waktu tunggu sebelum pemulihan** — default 120 milidetik.
- **Gunakan clipboard untuk aplikasi target yang bermasalah** — secara otomatis memilih jalur clipboard yang kuat untuk target yang diketahui sulit; diaktifkan secara default.

### Format dikte

- Ubah tanda baca yang diucapkan.
- Hapus satu titik di akhir.
- Huruf pertama menjadi huruf kecil.
- Sambungkan dikte berturut-turut dalam aplikasi yang sama.

### Perekaman

- **Sensitivitas deteksi bicara** — 0–100 persen; nilai lebih rendah mendeteksi ucapan yang lebih pelan. Default 35 persen.
- **Bersihkan awal rekaman** — mengabaikan 0–500 milidetik pertama untuk menghilangkan suara tombol dan pegangan. Default 250 milidetik.
- **Normalisasi rekaman audio secara otomatis** — diaktifkan secara default, tingkat target 85 persen.
- **Simpan rekaman sebagai file Waveform Audio File Format (WAV)** — diaktifkan secara default; diperlukan untuk pemutaran ulang dan penyalinan ulang.
- **Hapus file WAV yang ada** — menghapus audio yang tersimpan tetapi mempertahankan teks transkripsi.
- **Istilah khusus dan nama kustom** — mengarahkan Whisper menuju ejaan, nama, dan istilah domain yang tidak umum.

## Kombinasi Tombol

- Pilih perilaku perekaman double-tap Hold, Latch, atau Hybrid.
- Bisukan keluaran audio global saat pintasan ditekan; diaktifkan secara default.
- Tentukan pintasan terpisah untuk Speech to Text dan Voice Command.
- Aktifkan sinyal mulai dan berhenti secara independen untuk setiap pintasan.
- Pilih sinyal bawaan atau kustom serta sesuaikan durasi dan volumenya.
- Pintasan global yang duplikat ditolak sehingga dua tindakan tidak bisa bersaing.

## Umum

### Tampilan

- **Bahasa** mengubah bahasa antarmuka pengguna.
- **Gunakan Tema Gelap** beralih antara tampilan terang dan gelap.
- **Gaya Indikator Perekaman** — Level Sederhana, Gelombang, Batang Gelombang, Level Gelombang, atau Spektrum.
- **Skema Warna** — Coral, Ocean, Violet, Emerald, Sunset, Sky, Rose, Mint, Amber, atau Slate.
- **Posisi & Ukuran** — atas, tengah, atau bawah dikombinasikan dengan kecil, sedang, atau besar.

### Perilaku Aplikasi

- **Mulai otomatis** — spesifik platform. Windows menawarkan opsi nonaktif, start Explorer/registry tertunda, Task Scheduler, atau pengaturan login aplikasi yang dikemas. Linux menggunakan standar freedesktop.org XDG autostart; macOS menggunakan item login.
- **Selalu mulai dengan hak istimewa tinggi** — opsi Windows Task Scheduler untuk memasukkan teks ke aplikasi yang juga berjalan dengan hak istimewa tinggi.
- **Tampilkan dialog pemberitahuan untuk memungkinkan input teks saat mulai otomatis** — membantu dengan perilaku keamanan Windows.
- **Tampilkan layar pembuka saat memuat model** — menunjukkan kemajuan startup saat auto-start.
- **Mainkan suara saat model telah dimuat** — diaktifkan secara default; pilih suara, durasi, dan volume.
- **Minimalkan program saat menutup** — diaktifkan secara default.
- **Periksa pembaruan secara otomatis** — diaktifkan secara default.

Di Linux, status **Global keyboard shortcuts & text insertion** melaporkan apakah sesi X11 atau Wayland saat ini mendukung otomatisasi input.

### Lokasi penyimpanan

- **Simpan transkripsi di** — teks harian dan riwayat WAV opsional.
- **Hapus transkripsi lama / Umur maksimal dalam hari** — secara otomatis menghapus riwayat yang lebih lama dari umur yang dikonfigurasi; dinonaktifkan secara default.
- **Simpan model di** — penyimpanan transkripsi utama dan model aliran.
- **Buat atau pindahkan semua data aplikasi ke dalam folder pengguna saya** — memindahkan pengaturan, log, model, dan riwayat ke bawah root yang dimiliki pengguna yang dipilih. Pemindahan terjadi saat restart.

## Transkripsi Real-Time

- Aktifkan atau nonaktifkan teks awal saat merekam.
- Pilih Transkripsi Blok atau Transkripsi Aliran.
- Batasi tinggi tampilan teks menjadi 10–90 persen dari tinggi layar; default 50 persen.
- Konfigurasikan jendela blok, lompatan, tumpang tindih, stabilitas, keheningan, dan nilai perbaikan kalimat.
- Konfigurasikan runtime aliran, model Cepat atau Akurat, jendela penyempurnaan kalimat, dan model aliran yang disimpan dalam cache.

Lihat [Transkripsi Waktu Nyata](https://github.com/Appshines/Voice2Win/wiki/Indonesian-Real-Time-Transcription) untuk efek dan default yang lebih rinci.

## Model AI

- Pilih Whisper atau Parakeet dan model yang telah diunduh.
- Kelola unduhan untuk setiap mesin transkripsi.
- Tetapkan Transkripsi Audio dan Peningkatan AI ke prosesor utama, kartu grafis, server AI, atau komputer Voice2Win lain.
- Tambahkan profil Ollama dan LM Studio serta temukan server di jaringan IPv4 lokal.
- Bagikan runtime lokal dengan instance Voice2Win lainnya menggunakan port dan kata sandi opsional.
- Konfigurasikan ukuran konteks AI, token maksimum, temperatur, panjang minimum transkripsi, prompt sistem, dan penyimpanan model alternatif.

Lihat [Model AI dan Perangkat Keras](https://github.com/Appshines/Voice2Win/wiki/Indonesian-AI-Models-and-Hardware) dan [Peningkatan AI](https://github.com/Appshines/Voice2Win/wiki/Indonesian-AI-Enhancement).

## Perekaman Percakapan

- Pilih dan kelola model pengenalan pembicara.
- Atur sensitivitas pemisahan pembicara dari Rendah hingga Sangat Tinggi.
- Atur sensitivitas deteksi bicara dari 0–100 persen.

## Koneksi Klien

Tab ini hanya terlihat dalam mode pengembang. Ini mengontrol server terpisah di jaringan yang sama yang digunakan oleh klien pendamping Windows:

- Izinkan koneksi klien.
- Pilih port dan adaptor jaringan.
- Salin alamat koneksi yang dilindungi token.
- Tinjau klien yang terhubung dan apakah masing-masing menawarkan mikrofon, pintasan keyboard, atau keduanya.

Lihat [Klien Pendamping](https://github.com/Appshines/Voice2Win/wiki/Indonesian-Companion-Client).


