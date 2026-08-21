# Klien Pendamping

> **Pratinjau pengembang:** Koneksi Klien hanya ditampilkan dalam mode pengembang Voice2Win. Implementasi pendamping saat ini adalah klien Windows.

Klien pendamping memungkinkan komputer lain dalam jaringan lokal yang sama untuk menyediakan mikrofon dan pintasan keyboardnya ke host desktop Voice2Win. Ini berbeda dari remote browser ponsel: ini adalah aplikasi desktop mandiri yang ditujukan untuk komputer kedua.

Tidak ada relay cloud. Kedua komputer harus berada di jaringan lokal yang sama.

## Konfigurasikan host Voice2Win

1. Aktifkan mode pengembang sehingga **Setelan → Koneksi Klien** terlihat.
2. Aktifkan **Izinkan koneksi klien**.
3. Pilih adaptor jaringan yang mencapai komputer klien.
4. Pilih port yang digunakan untuk mendengarkan.
5. Salin URL Koneksi yang dilindungi token yang dihasilkan.

Host menjalankan layanan ini pada port khusus yang terpisah dari server kontrol jarak jauh ponsel. Klien yang terhubung muncul dalam daftar status dengan kemampuan yang tersedia.

## Konfigurasikan komputer klien

1. Jalankan Voice2Win Client.
2. Tempel URL Koneksi `v2wclient://...` dari host.
3. Aktifkan setidaknya **Transfer mikrofon** atau **Kirim pintasan keyboard ke komputer host**.
4. Untuk transfer mikrofon, pilih mikrofon lokal dan konfirmasi aktivitas pada meter tingkat mikrofon.
5. Pilih **Hubungkan**.

Saat terhubung, klien dapat menunggu host untuk memilih mikrofon mereka. Pada host, pilih entri yang dinamai sesuai dengan komputer dan mikrofon jarak jauh dalam daftar **Perangkat Rekaman**.

## Pengaturan klien

- **Sambungkan secara otomatis** menyambung kembali dengan alamat yang tersimpan saat startup.
- **Mulai dalam mode minimalkan** menjaga klien tetap tidak mengganggu setelah diluncurkan.
- **Transfer mikrofon** menyalurkan mikrofon yang dipilih ke host.
- **Kirim pintasan keyboard ke komputer host** mengaktifkan penerusan pintasan lokal.
- **Segarkan perangkat** memuat ulang daftar mikrofon lokal.

Alamat terakhir, mikrofon, opsi startup, kemampuan, pintasan, tindakan host yang diiklankan, dan posisi jendela disimpan secara lokal di klien.

## Teruskan pintasan keyboard lokal

Host mengiklankan tindakan yang tersedia setelah terhubung. Mereka dapat mencakup Ucapan ke Teks, Perintah Suara, dan prompt AI kustom yang diaktifkan.

1. Aktifkan penerusan pintasan.
2. Pilih aksi host.
3. Pilih **Rekam pintasan keyboard** dan tekan kombinasi lokal yang diinginkan.
4. Ulangi untuk aksi tambahan. Hapus entri dengan tombol hapusnya.

Pintasan klien tidak harus sama dengan pintasan yang dikonfigurasi di host. Menekannya memicu aksi host yang dipilih dalam mode perekaman yang dikonfigurasi di host.

## Keamanan dan batasan

- Alamat pasangan mengandung token akses; bagikan hanya dengan komputer klien yang dituju.  
- Audio dan tindakan dikirim melalui jaringan lokal. Gunakan jaringan yang terpercaya.  
- Host hanya menyiarkan audio dari klien yang saat ini dipilih sebagai Perangkat Perekaman.  
- Jika alamat host berubah, buat atau salin alamat koneksi saat ini dan sambungkan kembali.  
- Saat ini hanya penangkapan mikrofon khusus Windows dan enumerasi perangkat yang diimplementasikan untuk klien pendamping.


