# Peningkatan AI

Peningkatan kecerdasan buatan (AI) menggunakan model bahasa lokal untuk merevisi teks yang ditranskripsikan. Ini dapat memperhalus ungkapan, menghapus pengulangan yang mengganggu, meningkatkan keterbacaan, dan mengikuti instruksi khusus. Model bawaan berjalan di komputer Anda; teks tidak dikirim ke layanan cloud.

## Aktifkan dan pilih model

Buka tab **Peningkatan AI** dan aktifkan peningkatan AI. Pilih model yang sesuai dengan memori sistem dan memori grafis yang tersedia, lalu unduh. Voice2Win menunjukkan apakah model tersedia secara lokal, sedang memuat, aktif, atau dalam keadaan error.

Model yang lebih kecil dan lebih banyak dikwantisasi memuat lebih cepat dan menggunakan lebih sedikit memori. Model yang lebih besar dan varian dengan presisi lebih tinggi dapat menghasilkan hasil yang lebih baik tetapi memerlukan lebih banyak memori dan membutuhkan waktu lebih lama. Jika Voice2Win memperingatkan bahwa model ucapan dan AI yang dipilih mendekati atau melebihi kapasitas memori grafis, pilih model yang lebih kecil atau tetapkan satu beban kerja ke prosesor utama.

## Peningkatan default

**Instruksi Standar (Prompt Default)** berjalan secara otomatis setelah pengenalan ucapan normal ketika diaktifkan. Perilaku defaultnya adalah merevisi transkripsi tanpa mengubah maknanya dan hanya mengeluarkan teks akhir.

Jika instruksi standar dinonaktifkan, diktasi normal akan dimasukkan tanpa peningkatan AI.

## Instruksi AI khusus

Buat prompt tambahan untuk alur kerja khusus. Setiap prompt dapat memiliki:

- Sebuah judul. 
- Status aktif atau nonaktif. 
- Pintasan keyboard global khusus. 
- Teks instruksi yang dikirim dengan transkripsi. 
- Opsi untuk menyalin teks yang dipilih saat ini ke dalam instruksi. 
- Teks instruksi terpisah sebelum dan sesudah konten yang dipilih.

Menekan pintasan prompt kustom merekam suara seperti dikte normal, lalu menerapkan prompt tertentu itu alih-alih yang default. Contohnya termasuk merangkum, mengubah nada, menerjemahkan, atau memformat catatan yang didikte.

## Pemrosesan AI dan Ganti

Alur kerja ini mengedit teks langsung di aplikasi lain:

1. Pilih teks yang dapat diedit di aplikasi target.
2. Tekan pintasan **Pemrosesan AI dan Ganti** yang telah dikonfigurasi.
3. Ucapkan instruksi seperti “Terjemahkan ke dalam bahasa Inggris” atau “Perbaiki ejaan.”
4. Voice2Win menyalin pilihan, mengirim teks yang dipilih dan instruksi yang diucapkan ke runtime AI yang dikonfigurasi, dan mengganti pilihan dengan hasilnya.

Aplikasi target harus mendukung operasi salin dan tempel normal. Jangan memindahkan pilihan atau kursor saat operasi sedang berjalan. Jika tidak ada pilihan yang dapat disalin, instruksi terlalu singkat, atau model tidak mengembalikan output, Voice2Win membiarkan teks asli tetap tidak berubah dan menampilkan pesan indikator.

## Parameter Peningkatan AI

Default cocok untuk sebagian besar pengguna:

| Pengaturan | Default | Efek |
| --- | ---: | --- |
| Ukuran Konteks | 4096 | Jumlah teks yang dapat dipertimbangkan model sekaligus. Nilai lebih tinggi membutuhkan lebih banyak memori. |
| Token Maksimum | 512 | Panjang keluaran maksimum. Nilai lebih tinggi memungkinkan hasil yang lebih panjang. |
| Temperatur | 0,2 | Nilai lebih rendah lebih terkendali dan konsisten; nilai lebih tinggi lebih kreatif. |
| Panjang transkripsi minimum | 20 karakter | Rekaman yang lebih pendek melewati peningkatan AI. |
| Prompt Sistem | Peran dan aturan bawaan | Dikirim sebelum prompt peningkatan biasa. Nilai kosong tidak mengirim prompt sistem. |

Prompt sistem tidak berlaku untuk template Pemrosesan AI dan Penggantian karena template tersebut sudah berisi instruksi lengkap mereka.

## Penyimpanan dan waktu jalan

Model AI biasanya menggunakan area penyimpanan model. Anda dapat menentukan folder model AI alternatif, sebaiknya di drive lain, dan menyalin unduhan yang ada ke sana.

Peningkatan AI dapat dijalankan di prosesor utama, kartu grafis yang kompatibel, Ollama, LM Studio, atau instance Voice2Win bersama. Lihat [Model AI dan Perangkat Keras](https://github.com/Appshines/Voice2Win/wiki/Indonesian-AI-Models-and-Hardware).


