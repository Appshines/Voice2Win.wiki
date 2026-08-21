# Sorun Giderme

## Bir model indirilemiyor

- İnternet bağlantısını ve kullanılabilir disk alanını doğrulayın.  
- İndirme bitene kadar Voice2Win açık tutun.  
- Mevcut sürücü doluysa farklı bir model-depolama klasörü veya alternatif AI-model klasörü seçin.  
- **Modelleri Yönet** içinde tamamlanmamış bir modeli silin ve tekrar deneyin.

## Bir model yüklenmiyor veya bilgisayar yavaşlıyor

- Daha küçük veya daha güçlü kuantize edilmiş bir model seçin.  
- Konuşma tanıma ve AI Geliştirme'nin birleşik bellek gereksinimini kontrol edin.  
- Bir işlemi ana işlemciye, diğerini grafik kartına atayın.  
- Vulkan veya DirectML kullanılabilir olacak şekilde grafik sürücüsünü güncelleyin.  
- Uzak bir sunucu seçildiyse, adresini, portunu, model adını ve bağlantı durumunu kontrol edin.

## Mikrofon kayboldu veya sessiz

- Voice2Win için işletim sistemi mikrofon izinlerini doğrulayın. 
- İstenen Kayıt Aygıtını tekrar seçin ve seviye göstergesini izlerken konuşun. 
- Mikrofonun işletim sisteminde veya cihazda sessize alınmadığından emin olun. 
- Çıkarılmış bir Evrensel Seri Bus (USB) mikrofonu yeniden bağlayın ve otomatik yeniden başlatmayı bekleyin. 
- Yerel bir mikrofon yoksa, [Mobil Cihaz Uzaktan Kontrolü](https://github.com/Appshines/Voice2Win/wiki/Turkce-Mobile-Device-Remote-Control) veya bir [Yardımcı İstemci](https://github.com/Appshines/Voice2Win/wiki/Turkce-Companion-Client) kullanın.

## Metin eklenmedi

- Kaydı başlatmadan önce imleci düzenlenebilir bir alana yerleştirin.
- Windows'ta, hedef uygulama yükseltilmiş haklarla çalışıyorsa, Voice2Win'i de yükseltilmiş olarak çalıştırın. Görev Zamanlayıcı otomatik başlatma seçeneği bunu otomatik yapabilir.
- Önce Panoya yapıştırmayı deneyin, ardından Unicode veya Tarama Kodu yöntemini deneyin.
- Karakterler eksik veya yanlış sıradaysa **Klavye simülasyonu gecikmesini** artırın.
- Uzak masaüstü ve terminal araçları için başka bir yapıştırma kısayolunu veya Tarama Kodu modunu deneyin.
- Transkripsiyon veya AI değişimi sırasında aktif pencereyi veya imleç konumunu değiştirmeyin.

## Panoya yapıştırma panodaki içerikleri değiştirir veya kaybeder

- **Önceki panoyu geri yükle** özelliğini etkin tutun.  
- Hedef eski içeriği yapıştırıyorsa **Ekleme öncesi bekleme süresini** artırın.  
- Hedef hiçbir şey veya eksik metin yapıştırıyorsa **Geri yükleme öncesi bekleme süresini** artırın.  
- Diğer pano izleme uygulamaları, ekleme sırasında geçici içeriği görebilir; bu kabul edilemezse Unicode veya Tarama Kodunu kullanın.

## Tanıma “Konuşma tespit edilmedi” diyor

- Mikrofona daha yakın konuşun ve arka plan gürültüsünü azaltın.  
- Daha sessiz konuşmaların kabul edilmesi için **Konuşma algılama hassasiyetini** düşürün.  
- Çok kısa kayıtlar ilk kelimelerini kaybediyorsa **Kayda başlama temizliğini** azaltın.  
- Doğru sabit transkripsiyon dilini seçin.  
- Önemli isimleri ve alan terimlerini **Özel uzman terimleri ve isimler** altında ekleyin.

## Küresel kısayollar çalışmıyor

- Kısayolun tanımlandığından ve başka bir Voice2Win eylemine atanmadığından emin olun.
- Konuşma Kaydının aktif olup olmadığını kontrol edin; bu, diğer kısayolları geçici olarak devre dışı bırakır.
- Bazı sistem tarafından ayrılmış kombinasyonlar güvenilir şekilde yakalanamayabilir; başka bir kombinasyon seçin.
- Linux'ta bir X11 oturumu kullanın. Saf Wayland oturumları, global tuş durumunu ve metin enjeksiyonunu engelleyebilir.
- Sandboxlanmış bir macOS yapısında, işletim sistemi kısıtlamaları global otomasyon gerektiren özellikleri gizleyebilir.

## Gerçek zamanlı transkripsiyon kullanılamıyor

- Blok Transkripsiyonu, ana ses iş yükünün uygun grafik kartı hızlandırmasını ve yeterli grafik belleğini kullanmasını gerektirir.
- Akış Transkripsiyonu, desteklenen bir dil ve ayrı model indirimi gerektirir.
- Windows'ta, grafik kartı akış transkripsiyonu için DirectML mevcut olmalıdır; mevcut değilse ana işlemciyi seçin.
- Agresif blok parametresi ayarlamasından sonra **Varsayılanlara Dön** kullanın.

## Yapay zeka (AI) İşleme ve Değiştir çalışmıyor

- AI Geliştirmeyi etkinleştirin ve çalışan bir modeli indirin veya seçin.
- Değiştirme kısayoluna basmadan önce düzenlenebilir metni seçin.
- Hedefin normal kopyala ve yapıştır kısayollarını desteklediğini doğrulayın.
- Değiştirme tamamlanana kadar seçimi ve imleci değiştirmeyin.
- Konuşulan talimatı, yapılandırılmış minimum transkripsiyon uzunluğundan daha uzun tutun.

## Mobil cihaz bağlanamıyor

- Mevcut QR kodunu tekrar tarayın; yeniden başlatmadan sonra dönen bir güvenlik bağlantısı değişir.
- Yerel modda, her iki cihazı aynı Wi-Fi ağına bağlayın ve geçici olarak mobil veriyi devre dışı bırakın.
- Doğru ağ adaptörünü seçin ve istendiğinde güvenlik duvarı portunu açın.
- Telefon mikrofonu kullanımı için oluşturulan CA sertifikasını yükleyin ve güvenin, güvenli adresi tekrar açın ve tarayıcı mikrofon erişimini izin verin.
- Tailscale Funnel modunda, her iki cihazda da Tailscale kurulumunu, oturum açmayı, Funnel onayını ve internet erişimini doğrulayın.
- Bağlantı-yardım panelinden **Bağlantıyı Yeniden Oluştur** seçeneğini kullanın.

## Eşlik eden istemci bağlanamıyor

- Ana bilgisayarda İstemci Bağlantılarının etkin olduğundan emin olun.
- Yeni bir token korumalı bağlantı adresi kopyalayın.
- Seçilen ana bilgisayar adaptörü ve istemcinin aynı ağda olduğundan emin olun.
- Yapılandırılmış bağlantı noktasına ana bilgisayar güvenlik duvarı üzerinden izin verin.
- İstemcide en az mikrofon veya kısayol aktarımını etkinleştirin.

Hala takıldınız mı?

Tam durum veya hata metnini, Voice2Win sürümünü, işletim sistemini, seçilen modeli ve ilgili donanım atamasını toplayın, ardından bir [GitHub sorunu](https://github.com/Appshines/Voice2Win/issues) açın. Özel kayıtlar, erişim tokenleri, parolalar veya tam günlük dosyalarını önceden incelemeden eklemeyin.


