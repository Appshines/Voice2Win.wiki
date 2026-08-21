# Ucapan ke Teks

Ucapan ke Teks adalah alur kerja dikte normal. Voice2Win merekam saat pintasan globalnya aktif, mentranskripsikan audio secara lokal, secara opsional meningkatkan hasil dengan AI lokal, dan memasukkan teks akhir ke aplikasi yang aktif saat perekaman dimulai.

## Mode Perekaman

Mode ini dibagikan oleh pintasan Ucapan ke Teks dan Perintah Suara.

| Mode | Cara kerjanya |
| --- | --- |
| Tahan | Tahan pintasan saat berbicara. Melepaskannya akan mengakhiri perekaman dan memulai transkripsi. |
| Kunci | Tekan dan lepaskan sekali untuk memulai, berbicara, lalu tekan dan lepaskan lagi untuk berhenti. |
| Hibrida ketukan ganda | Tahan seperti biasa, atau tekan pintasan dua kali sebentar untuk masuk ke mode kunci. Tekan sekali lagi untuk menghentikan perekaman yang terkunci. |

Mode dipilih di bawah **Pengaturan → Kombinasi Tombol**.

## Alur kerja normal

1. Beralih ke aplikasi target dan letakkan kursor.
2. Mulai merekam dengan pintasan yang telah dikonfigurasi.
3. Berbicara secara alami. Indikator perekaman di layar mengonfirmasi bahwa Voice2Win sedang mendengarkan.
4. Akhiri perekaman. Tergantung pada pengaturan Anda, teks awal mungkin sudah terlihat.
5. Voice2Win menyalin, memformat, secara opsional meningkatkan, dan menyisipkan hasilnya.

Tekan `Escape` ketika transkripsi atau operasi AI memakan waktu terlalu lama dan petunjuk pembatalan terlihat.

## Pemilihan bahasa dan istilah spesialis

Pilih bahasa yang terutama Anda gunakan dan dalam bahasa itu teks harus ditulis. Ini tetap menjadi pilihan yang benar meskipun dikte mengandung kata-kata asing umum. Deteksi otomatis bisa berguna untuk bahasa yang sering berubah, tetapi bahasa tetap biasanya lebih dapat diandalkan.

Gunakan **Istilah khusus dan nama kustom** di **Pengaturan → Transkripsi Audio** untuk menambahkan nama, singkatan, istilah produk, atau ejaan yang tidak biasa. Entri ini memandu pengenalan Whisper; ini bukan penggantian teks otomatis.

## Format Dikte

Pengaturan Transkripsi Audio dapat menerapkan format berikut sebelum disisipkan:

- **Konversi tanda baca yang diucapkan** mengubah kata-kata seperti "titik," "koma," dan "baris baru" menjadi tanda baca. Perintah dalam bahasa Jerman dan Inggris dikenali secara bersamaan.
- **Hapus titik di akhir teks** berguna untuk kotak pencarian dan bidang bentuk pendek.
- **Huruf pertama kecil** membantu melanjutkan kalimat di kursor.
- **Gabungkan dikte berturut-turut** menyesuaikan spasi awal dan kapitalisasi berdasarkan sisipan sebelumnya di aplikasi yang sama.

## Riwayat Transkripsi

Voice2Win menyimpan riwayat harian di perangkat. Anda dapat:

- Menjelajahi hari lain dan mencari entri hari itu.
- Menyalin entri atau menampilkan teks gabungan lengkap.
- Memutar rekaman saat file Waveform Audio File Format (WAV) yang sesuai disimpan.
- Menulis ulang transkripsi dengan model saat ini dan mengganti entri atau membuat yang baru.
- Menghapus entri individu.

Rekaman di sekitar dapat ditampilkan sebagai kelompok gabungan. Menyimpan rekaman WAV memungkinkan pemutaran dan penulisan ulang transkripsi tetapi menggunakan lebih banyak ruang disk. Menghapus file WAV mempertahankan teks sambil secara permanen menghapus kemampuan pemutaran dan penulisan ulang transkripsi untuk rekaman tersebut.

## Mode penyisipan teks

Voice2Win mendukung tiga metode penyisipan:

- **Clipboard** — cepat dan andal untuk teks panjang dan karakter khusus. Voice2Win sementara menggantikan clipboard dan biasanya mengembalikan kontennya sebelumnya.  
- **Unicode** — independen dari tata letak keyboard dan menjadi default di macOS dan Linux, tetapi beberapa aplikasi Windows tidak memproses Unicode yang disimulasikan dengan andal.  
- **Kode Pindai** — menyerupai input keyboard fisik dan dapat membantu aplikasi Windows yang sulit, tetapi tergantung pada tata letak keyboard yang aktif.

Jika karakter hilang, tingkatkan **Delay simulasi keyboard**. Aplikasi desktop jarak jauh mungkin memerlukan kode pindai, Unicode, atau pintasan tempel clipboard alternatif. Lihat [Pemecahan Masalah](https://github.com/Appshines/Voice2Win/wiki/Indonesian-Troubleshooting).

## Indikator perekaman dan umpan balik suara

Indikator perekaman tetap terlihat di atas aplikasi lain dan dapat menggunakan berbagai gaya visualisasi, warna, posisi, dan ukuran. Suara mulai dan berhenti dapat diaktifkan secara terpisah untuk Ucapan ke Teks dan Perintah Suara, dengan pengaturan suara, durasi, dan volume masing-masing. Preset suara sintetis khusus juga didukung.

Untuk teks yang harus muncul saat Anda berbicara, lanjutkan dengan [Transkripsi Waktu Nyata](https://github.com/Appshines/Voice2Win/wiki/Indonesian-Real-Time-Transcription).


