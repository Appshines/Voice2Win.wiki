# Privasi dan Data

Voice2Win dirancang untuk pemrosesan lokal. Rekaman mikrofon normal, pengenalan suara, riwayat transkripsi, dan Peningkatan Kecerdasan Buatan (AI) bawaan berjalan di komputer Anda sendiri.

## Apa yang tetap lokal secara default

- Audio mikrofon.
- Pengenalan suara dengan model Whisper, Parakeet, dan stream yang diunduh.
- Model dan prompt Peningkatan AI bawaan.
- Teks transkripsi, rekaman Waveform Audio File Format (WAV) opsional, pengaturan, dan log.
- Koneksi jarak jauh mobile jaringan lokal saat mode jaringan lokal dipilih.

Tidak diperlukan masuk untuk penggunaan lokal normal. Pengunduhan model dan pembaruan aplikasi memerlukan akses internet.

## Fitur yang dapat berkomunikasi di luar komputer

| Fitur | Jalur data |
| --- | --- |
| Pemeriksaan unduhan dan pembaruan model | Terhubung ke sumber unduhan atau pembaruan yang relevan. |
| Remote seluler dalam mode jaringan lokal | Audio dan perintah tetap berada di jaringan lokal yang dipilih. |
| Remote seluler dengan Tailscale Funnel | Lalu lintas menggunakan rute internet terenkripsi yang disediakan oleh Tailscale. |
| Pemeriksaan fakta percakapan | AI lokal memproses teks percakapan; istilah pencarian ensiklopedia singkat dikirim ke Wikipedia, tetapi bukan seluruh percakapan. |
| Ollama atau LM Studio | Prompt peningkatan dikirim ke alamat server yang Anda konfigurasikan. |
| Runtime Voice2Win yang dibagikan | Data beban kerja transkripsi dan/atau peningkatan audio dikirim ke komputer Voice2Win yang dikonfigurasikan. |
| Klien pendamping | Audio mikrofon dan tindakan pintasan berjalan melalui jaringan lokal yang sama ke host desktop. |

Jika server AI atau runtime bersama ada di komputer lain, “AI lokal” berarti lokal untuk lingkungan jaringan yang dikonfigurasi tersebut, tidak selalu komputer tempat Anda memberikan perintah.

## Lokasi data default

Di Windows, root data aplikasi default adalah:

```text
%LOCALAPPDATA%\Appshines\Voice2Win
```

Root ini berisi pengaturan dan file pendukung. Transkripsi secara default disimpan di folder `Transcriptions`. Penyimpanan model juga secara default berada di area data aplikasi kecuali lokasi lain dipilih.

Klien pendamping menyimpan pengaturan independennya di Windows di:

```text
%LOCALAPPDATA%\Appshines\Voice2Win.Client\clientsettings.json
```

## Memindahkan atau memisahkan data

Di bawah **Pengaturan → Umum → Lokasi Penyimpanan** Anda dapat:

- Pilih folder transkripsi khusus.
- Pilih folder model utama khusus.
- Pilih folder alternatif khusus untuk model Peningkatan AI.
- Pindahkan semua data aplikasi ke folder di bawah profil pengguna Anda, misalnya `.appshines\Voice2Win`.

Memindahkan root data aplikasi memerlukan restart. Pemindahan dilakukan pada awal startup sehingga pekerja model dan file log tidak membuka data. Jika item tertentu tidak dapat dipindahkan, Voice2Win akan melaporkannya dan mencoba lagi pada startup berikutnya.

## Retensi riwayat

- Menyimpan rekaman WAV memungkinkan pemutaran dan penulisan ulang, tetapi meningkatkan penggunaan penyimpanan.
- **Hapus File WAV yang Ada** menghapus audio dan mempertahankan teks.
- **Hapus transkripsi lama** secara otomatis menghapus entri yang lebih lama dari jumlah hari yang telah dikonfigurasi.
- Entri riwayat individu dan bagian percakapan dapat dihapus dari tampilan masing-masing.

Penghapusan bisa bersifat permanen. Simpan cadangan sebelum menghapus audio atau memindahkan data jika riwayat penting.

## Panduan keamanan jaringan

- Jaga agar layanan perangkat seluler dan klien pendamping dinonaktifkan saat tidak digunakan.
- Perlakukan alamat pasangan dan kode QR sebagai rahasia karena mengandung token akses.
- Preferensikan jaringan lokal yang terpercaya; gunakan kata sandi opsional untuk akses runtime bersama.
- Instal hanya sertifikat CA seluler yang dibuat oleh komputer Anda sendiri dan hapus saat tidak lagi diperlukan.
- Jaga versi Voice2Win tetap konsisten di seluruh komputer dengan runtime bersama.


