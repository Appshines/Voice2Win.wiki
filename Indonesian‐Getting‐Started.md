# Memulai

## Instalasi

### Windows

Instal Voice2Win dari [Microsoft Store](https://apps.microsoft.com/). Versi Store menerima pembaruan melalui mekanisme pembaruan normal Microsoft Store.

### macOS

Unduh citra disk Apple Silicon terbaru dari [GitHub Releases](https://github.com/Appshines/Voice2Win/releases). Nama berkas mengikuti pola `Voice2Win_macOS_x.y.z_arm64.dmg`.

### Linux

Unduh paket yang sesuai dengan distribusi Anda dari [GitHub Releases](https://github.com/Appshines/Voice2Win/releases):

| Paket | Digunakan untuk |
| --- | --- |
| AppImage | Sebagian besar distribusi; tidak perlu instalasi |
| `.deb` | Debian, Ubuntu, dan Linux Mint |
| `.rpm` | Fedora dan openSUSE |
| `.tar.gz` | Arsip generik untuk distribusi lain |

Untuk AppImage, buat file tersebut dapat dieksekusi sebelum memulainya:

```bash
chmod +x Voice2Win_Linux_*.AppImage
./Voice2Win_Linux_*.AppImage
```

Linux bekerja paling baik dalam sesi desktop X11. Dalam sesi Wayland murni, pintasan keyboard global dan penyisipan teks otomatis mungkin tidak tersedia. PulseAudio atau PipeWire dengan `pipewire-pulse` diperlukan untuk input mikrofon.

## Panduan penyetelan pertama kali

Panduan penyetelan menyiapkan aplikasi dalam beberapa langkah yang dipandu:

1. **Pilih Mikrofon** — bicara seperti biasa dan perhatikan meter level. Voice2Win akan menyarankan mikrofon dengan sinyal terkuat yang terdeteksi, tetapi Anda dapat memilih perangkat lain.
2. **Pilih Bahasa Transkripsi** — pilih bahasa yang paling sering Anda gunakan dan ingin dijadikan output. Kata-kata asing yang umum biasanya ditangani secara otomatis. Deteksi bahasa otomatis tersedia, tetapi bahasa yang tetap biasanya memberikan hasil yang lebih dapat diprediksi.
3. **Pilih kapan teks muncul** — pilih transkripsi waktu nyata untuk teks awal yang lebih cepat, atau transkripsi setelah merekam untuk alur kerja yang paling langsung dan akurat.
4. **Pilih umpan balik audio** — tentukan apakah audio lain harus dibisukan saat pintasan ditekan dan apakah sinyal mulai dan berhenti harus diputar.

5. **Tinjau perangkat keras** — panduan menampilkan prosesor utama, memori, kartu grafis, dan memori grafis yang terdeteksi.
6. **Pemilihan model otomatis** — Voice2Win memilih model yang sesuai untuk perangkat keras dan opsi yang dipilih, mengunduhnya, dan mengaktifkannya.

Model bisa besar. Biarkan aplikasi tetap terbuka sampai setiap langkah persiapan melaporkan bahwa langkah tersebut selesai. Pengunduhan model memerlukan akses internet; pengenalan ucapan dan pemrosesan AI lokal selanjutnya tidak.

## Dikte pertama Anda

1. Buka aplikasi target dan tempatkan kursor teks di tempat diktasi harus muncul.
2. Tahan pintasan keyboard Speech to Text yang telah dikonfigurasi.
3. Bicaralah dengan jelas pada volume normal.
4. Lepaskan pintasan. Voice2Win menyalin rekaman dan memasukkan hasilnya di posisi kursor yang tersimpan.

Jika Anda memilih mode latch, tekan dan lepaskan pintasan sebentar untuk memulai perekaman, lalu tekan lagi untuk menghentikannya. Lihat [Ucapan ke Teks](https://github.com/Appshines/Voice2Win/wiki/Indonesian-Speech-to-Text) untuk semua mode perekaman.

## Jendela utama sekilas

- **Perangkat Perekaman** memilih mikrofon lokal, perangkat seluler yang terhubung, atau klien pendamping yang terhubung.
- **Model Saat Ini** memilih model yang diunduh untuk mesin transkripsi aktif.
- **Bahasa Transkripsi** mengontrol bahasa utama yang diucapkan dan keluaran.
- Tab-tab membuka Ucapan ke Teks, Perekaman Percakapan, Perintah Suara, Peningkatan AI, dan Sambungkan Perangkat Seluler.
- Tombol tongkat sihir memulai wizard setup lagi.
- Tombol roda gigi membuka Pengaturan.

## Pilihan awal yang disarankan

- Pertahankan pemilihan model otomatis default kecuali Anda sudah mengetahui kompromi antara memori dan kecepatan.
- Pilih bahasa transkripsi tetap.
- Mulai dengan mode pintasan tekan-untuk-merekam default.
- Pertahankan normalisasi audio dan pembersihan kebisingan awal diaktifkan.
- Pertahankan penyisipan clipboard di Windows kecuali aplikasi target memiliki masalah khusus dengan itu.

Selanjutnya: [Speech to Text](https://github.com/Appshines/Voice2Win/wiki/Indonesian-Speech-to-Text).


