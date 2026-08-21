# Ayarlar Referansı

Ayarları dişli simgesi ile açın. **Tamam** değişiklikleri doğrular ve kaydeder; **İptal** iletişim kutusunda yapılan değişiklikleri iptal eder. Bazı değişiklikler modelleri yeniden yükler veya arka planda ağ hizmetlerini yeniden başlatır.

## Ses Transkripsiyonu

### Dil ve ekleme

- **Transkripsiyon Dili** — ana konuşulan ve çıktı dili. Genellikle Sabit bir seçim, Otomatikten daha güvenilirdir.  
- **Klavye simülasyon gecikmesi** — simüle edilen tuş olayları arasında 0–50 milisaniye; hedef uygulama karakterleri kaybeder veya sıralamayı değiştirirse artırın.  
- **Klavye simülasyonu** — Pano, Unicode veya Tarama Kodu. Pano Windows varsayılanıdır; Unicode macOS ve Linux varsayılandır.  
- **Eklemeye kadar bekleme süresi** — pano stabilizasyon gecikmesi, 0–2000 milisaniye; varsayılan 40.  
- **Yapıştırma tuş kombinasyonu** — yapıştırma kısayolunu seçer. Alternatifler uzak masaüstü veya terminal uygulamalarında yardımcı olabilir.  
- **AI çıktısını toplayıp tek adımda ekle** — AI metni hâlâ geliyorken kısmi eklemeyi önler; varsayılan olarak devre dışıdır.

- **Önceki panoyu geri yükle** — yapıştırmadan sonra panoyu geri yükler; varsayılan olarak etkin.
- **Geri yüklemeden önce bekleme süresi** — varsayılan 120 milisaniye.
- **Sorunlu hedef uygulamalar için panoyu kullan** — bilinen zor hedefler için otomatik olarak güvenilir pano yolunu tercih eder; varsayılan olarak etkin.

### Dikte biçimlendirmesi

- Konuşulan noktalama işaretlerini dönüştür.
- Bir son noktayı kaldır.
- İlk harfi küçük yap.
- Aynı uygulamadaki ardışık dikte girişlerini bağla.

### Kayıt

- **Konuşma algılama hassasiyeti** — %0–100; daha düşük değerler daha sessiz konuşmayı algılar. Varsayılan %35.
- **Kayıt başlangıcını temizle** — tuş ve taşıma gürültüsünü kaldırmak için ilk 0–500 milisaniyeyi yoksayar. Varsayılan 250 milisaniye.
- **Ses kaydını otomatik normalleştir** — varsayılan olarak etkin, hedef seviye %85.
- **Kayıtları Waveform Audio File Format (WAV) dosyası olarak kaydet** — varsayılan olarak etkin; oynatma ve yeniden transkripsiyon için gerekli.
- **Mevcut WAV Dosyalarını Sil** — kaydedilen sesleri siler ama transkripsiyon metnini korur.
- **Özel uzman terimleri ve isimler** — Whisper’ı alışılmadık yazımlar, isimler ve alan terimleri yönlendirmek için kullanır.

## Tuş Kombinasyonu

- Çift dokunma kayıt davranışı olarak Beklet, Mandallı veya Hibrit seçin.  
- Bir kısayol tuşuna basılı tutulduğunda global ses çıkışını susturun; varsayılan olarak etkin.  
- Ayrı Konuşmayı Metne ve Sesli Komut kısayollarını tanımlayın.  
- Her kısayol için başlat ve durdur sinyallerini bağımsız olarak etkinleştirin.  
- Yerleşik veya özel bir sinyal seçin ve süresini ve ses seviyesini ayarlayın.  
- Çoğaltılmış global kısayollar reddedilir, böylece iki eylem birbirine rakip olamaz.

## Genel

### Ekran

- **Dil** kullanıcı arayüzü dilini değiştirir.  
- **Koyu Tema Kullan** açık ve koyu görünüm arasında geçiş yapar.  
- **Kayıt Göstergesi stili** — Basit Seviye, Dalga, Dalga Çubukları, Dalga Seviyesi veya Spektrum.  
- **Renk Düzeni** — Mercan, Okyanus, Menekşe, Zümrüt, Gün Batımı, Gökyüzü, Gül, Nane, Amber veya Arduvaz.  
- **Pozisyon & Boyut** — üst, orta veya alt ile küçük, orta veya büyük kombinasyonu.

### Uygulama davranışı

- **Otomatik başlatma** — platforma özgüdür. Windows, devre dışı, gecikmeli Explorer/kayıt defteri başlatma, Görev Zamanlayıcı veya paketlenmiş uygulama giriş ayarını sunar. Linux, freedesktop.org XDG otomatik başlatma standardını kullanır; macOS, bir giriş öğesi kullanır.
- **Her zaman yükseltilmiş haklarla başlat** — Windows Görev Zamanlayıcı seçeneği, aynı zamanda yükseltilmiş olarak çalışan uygulamalara metin eklemek için.
- **Otomatik başlatmada metin girişi için bildirim iletişim kutusunu göster** — Windows güvenlik davranışına yardımcı olur.
- **Model yüklenirken açılış ekranını göster** — otomatik başlatmada başlangıç ilerlemesini gösterir.
- **Model yüklendiğinde ses çal** — varsayılan olarak etkin; ses, süre ve hacmi seçin.
- **Kapatırken programı simge durumuna küçült** — varsayılan olarak etkin.
- **Güncellemeleri otomatik olarak kontrol et** — varsayılan olarak etkin.

Linux'ta, **Küresel klavye kısayolları ve metin ekleme** durumu, mevcut X11 veya Wayland oturumunun giriş otomasyonunu destekleyip desteklemediğini bildirir.

### Depolama konumları

- **Transkripsiyonları kaydet** — günlük metin ve isteğe bağlı WAV geçmişi.
- **Eski transkripsiyonları sil / Maksimum yaş (gün)** — yapılandırılmış yaştan daha eski geçmişi otomatik olarak kaldırır; varsayılan olarak devre dışıdır.
- **Modelleri kaydet** — ana transkripsiyon ve akış modeli depolaması.
- **Tüm uygulama verilerini kullanıcı klasörüm altına oluştur veya taşı** — ayarları, günlükleri, modelleri ve geçmişi seçilen kullanıcıya ait bir kök dizine taşır. Taşıma yeniden başlatma sırasında gerçekleşir.

## Gerçek Zamanlı Transkripsiyon

- Kaydı yaparken ön metni etkinleştirin veya devre dışı bırakın.
- Blok Transkripsiyonu veya Akış Transkripsiyonu seçin.
- Metin görüntüleme yüksekliğini ekran yüksekliğinin %10–90’ı ile sınırlayın; varsayılan %50.
- Blok penceresi, adım, örtüşme, stabilite, sessizlik ve cümle düzeltme değerlerini yapılandırın.
- Akış çalışma süresi, Hızlı veya Doğru model, cümle iyileştirme penceresi ve önbelleğe alınmış akış modellerini yapılandırın.

Detaylı etkiler ve varsayılan değerler için [Gerçek Zamanlı Transkripsiyon](https://github.com/Appshines/Voice2Win/wiki/Turkce-Real-Time-Transcription) bölümüne bakın.

## Yapay Zeka Modelleri

- Whisper veya Parakeet ve indirilen bir modeli seçin.
- Her transkripsiyon motoru için indirmeleri yönetin.
- Ses Transkripsiyonu ve AI Geliştirmeyi ana işlemciye, bir grafik kartına, bir AI sunucusuna veya başka bir Voice2Win bilgisayarına atayın.
- Ollama ve LM Studio profillerini ekleyin ve yerel IPv4 ağında sunucuları keşfedin.
- Yerel çalışma ortamını diğer Voice2Win örnekleriyle bir port ve isteğe bağlı şifre kullanarak paylaşın.
- AI bağlam boyutunu, maksimum token sayısını, sıcaklığı, minimum transkripsiyon uzunluğunu, sistem istemini ve alternatif model depolamasını yapılandırın.

Bkz. [AI Modelleri ve Donanım](https://github.com/Appshines/Voice2Win/wiki/Turkce-AI-Models-and-Hardware) ve [AI Geliştirme](https://github.com/Appshines/Voice2Win/wiki/Turkce-AI-Enhancement).

## Konuşma Kaydı

- Konuşmacı tanıma modelini seçin ve yönetin.
- Konuşmacı ayırma hassasiyetini Düşük'ten Çok Yüksek'e ayarlayın.
- Konuşma algılama hassasiyetini %0–100 arasında ayarlayın.

## İstemci Bağlantıları

Bu sekme yalnızca geliştirici modunda görünür. Windows eşlikçi istemci tarafından kullanılan ayrı aynı ağ sunucusunu kontrol eder:

- İstemci bağlantılarına izin verin.
- Port ve ağ adaptörünü seçin.
- Token korumalı bağlantı adresini kopyalayın.
- Bağlı istemcileri ve her birinin mikrofon, klavye kısayolları veya her ikisini sunup sunmadığını inceleyin.

Bkz. [Eşlikçi İstemci](https://github.com/Appshines/Voice2Win/wiki/Turkce-Companion-Client).


