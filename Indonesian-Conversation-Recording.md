# Perekaman Percakapan

Perekaman Percakapan menangkap diskusi dengan beberapa orang, menyalin ucapan, dan menetapkan kontribusi kepada pembicara yang terdeteksi. Fitur ini menggunakan model pengenalan pembicara terpisah selain model transkripsi normal.

## Persiapkan fitur

1. Buka **Pengaturan → Perekaman Percakapan**.
2. Pilih model pengenalan pembicara.
3. Gunakan **Kelola Model** untuk mengunduh file yang diperlukan.
4. Kembali ke tab Perekaman Percakapan dan aktifkan perekaman.

Kelompok model yang tersedia memiliki karakteristik lisensi dan kualitas yang berbeda:

- **Standar** menggunakan Pyannote Segmentation 3.0 dengan embedding CAM++. Ini kompak dan menggunakan lisensi MIT/Apache 2.0 yang permisif, cocok untuk penggunaan komersial.  
- **Kualitas tinggi** menggunakan Reverb Diarization dengan embedding NVIDIA TitaNet-Large untuk pemisahan pembicara yang lebih kuat. Lisensi modelnya hanya mengizinkan penggunaan non-komersial.

Periksa lisensi model sebelum memilihnya untuk rekaman profesional atau komersial.

## Selama percakapan

- **Jeda dalam detik untuk bagian baru** mengatur kapan jeda memulai bagian percakapan baru.  
- **Pembicara yang diharapkan** dapat dibiarkan pada mode Otomatis atau diatur ke jumlah yang diketahui jika diperlukan.  
- Bagian yang sedang berlangsung dan yang telah final menunjukkan status saat ini.  
- Pembicara yang terdeteksi menerima nama generik seperti Pembicara 1 sampai Anda menggantinya.  
- Anda dapat mengganti nama bagian, mengganti nama pembicara, dan menyerahkan sebuah bagian ke pembicara lain.

Perintah global dikte dan suara dinonaktifkan saat perekaman percakapan aktif.

## Pengaturan sensitivitas

**Sensitivitas pemisahan pembicara** mengubah seberapa mudah suara yang mirip dipisahkan:

- Sensitivitas rendah cenderung menggabungkan suara yang mirip.
- Sensitivitas tinggi membedakan suara yang mirip lebih agresif tetapi mungkin menimbulkan pembicara tambahan.

**Sensitivitas deteksi bicara** mengontrol ambang volume untuk menganggap blok yang terdeteksi sebagai ucapan. Nilai yang lebih tinggi menolak klik dan kebisingan latar lebih kuat; nilai yang lebih rendah mendeteksi ucapan yang lebih pelan.

## Bekerja dengan hasil

- Salin kontribusi individu.
- Hapus bagian atau seluruh seksi.
- Buka semua percakapan dan opsional menyertakan cap waktu.
- Bersihkan seluruh riwayat percakapan saat Anda tidak membutuhkannya lagi.

## Pemeriksaan fakta opsional

Aktifkan pemeriksaan fakta untuk membiarkan model Peningkatan kecerdasan buatan (AI) lokal yang dikonfigurasi mengidentifikasi klaim yang dapat diperiksa dan membandingkannya dengan bukti dari Wikipedia. Putusan dapat berupa Akurat, Sebagian akurat, Tidak akurat, atau Tidak dapat diverifikasi dan menyertakan nilai keyakinan serta tautan sumber.

Batas privasi: teks percakapan diproses oleh runtime AI yang dikonfigurasi. Dengan model bawaan, ini tetap lokal. Hanya istilah pencarian ensiklopedia singkat—bukan percakapan itu sendiri—yang dikirim ke Wikipedia. Pemeriksaan fakta mengharuskan Peningkatan AI dikonfigurasi.

Pengenalan pembicara bersifat probabilistik. Perlakukan penetapan pembicara dan putusan pemeriksaan fakta sebagai bantuan, bukan sebagai catatan otoritatif.


