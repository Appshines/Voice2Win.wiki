# Yardımcı İstemci

> **Geliştirici önizlemesi:** İstemci Bağlantıları yalnızca Voice2Win geliştirici modunda gösterilir. Mevcut yardımcı uygulama uygulaması bir Windows istemcisidir.

Yardımcı istemci, aynı yerel ağdaki başka bir bilgisayarın mikrofonunu ve klavye kısayollarını bir Voice2Win masaüstü ana bilgisayarına sağlamasına olanak tanır. Telefon tarayıcısı uzaktan bağlantısından farklıdır: bu, ikinci bir bilgisayar için tasarlanmış bağımsız bir masaüstü uygulamasıdır.

Bulut arayüzü yoktur. Her iki bilgisayar da aynı yerel ağda olmalıdır.

## Voice2Win ana bilgisayarını yapılandırma

1. **Ayarlar → İstemci Bağlantıları** görünür hale gelsin diye geliştirici modunu etkinleştirin.
2. **İstemci bağlantılarına izin ver** seçeneğini etkinleştirin.
3. İstemci bilgisayara ulaşan ağ adaptörünü seçin.
4. Dinleme portunu seçin.
5. Oluşturulan token korumalı Bağlantı URL'sini kopyalayın.

Sunucu, bu hizmeti telefon uzaktan kumanda sunucusundan ayrı, özel bir portta çalıştırır. Bağlı istemciler, kullanılabilir özellikleri ile birlikte durum listesinde görünür.

## İstemci bilgisayarı yapılandırma

1. Voice2Win İstemcisini başlatın.
2. Sunucudan alınan `v2wclient://...` Bağlantı URL'sini yapıştırın.
3. En azından **Mikrofonu aktar** veya **Klavye kısayollarını sunucu bilgisayara gönder** seçeneklerinden birini etkinleştirin.
4. Mikrofon aktarımı için yerel mikrofonu seçin ve mikrofon seviye göstergesinde etkinliği onaylayın.
5. **Bağlan** seçeneğini seçin.

Bağlandığında, istemci sunucunun mikrofonunu seçmesini bekleyebilir. Sunucuda, **Kayıt Cihazı** listesinde uzaktan bilgisayar ve mikrofon adıyla seçilen giriş seçeneğini seçin.

## İstemci ayarları

- **Otomatik bağlan** başlatıldığında kaydedilen adrese yeniden bağlanır.
- **Simge durumunda başlat** program başlatıldıktan sonra istemciyi rahatsız etmeyecek şekilde tutar.
- **Mikrofonu aktar** seçilen mikrofonu ana bilgisayara aktarır.
- **Klavye kısayollarını ana bilgisayara gönder** yerel kısayol iletmeyi etkinleştirir.
- **Cihazları yenile** yerel mikrofon listesini yeniden yükler.

Son adres, mikrofon, başlatma seçenekleri, yetenekler, kısayollar, reklamı yapılan ana bilgisayar eylemleri ve pencere konumu istemcide yerel olarak depolanır.

## Yerel klavye kısayollarını ilet

Bağlantıdan sonra ana bilgisayar mevcut eylemleri reklam eder. Bunlar Konuştan Yazıya, Sesli Komut ve etkinleştirilmiş özel yapay zeka istemlerini içerebilir.

1. Kısayol yönlendirmeyi etkinleştirin.
2. Bir ana bilgisayar eylemi seçin.
3. **Klavye kısayolunu kaydet**i seçin ve istenen yerel kombinasyonu tuşlayın.
4. Diğer eylemler için tekrarlayın. Bir girişi silme butonuyla kaldırabilirsiniz.

İstemcinin kısayolu, ana bilgisayarda yapılandırılmış kısayolla eşleşmek zorunda değildir. Bunu tuşladığınızda, ana bilgisayarda yapılandırılmış kayıt modunda seçili ana bilgisayar eylemini tetikler.

## Güvenlik ve sınırlamalar

- Eşleştirme adresi bir erişim belirteci içerir; sadece amaçlanan istemci bilgisayarla paylaşın.
- Ses ve işlemler yerel ağ üzerinden gönderilir. Güvenilir bir ağ kullanın.
- Sunucu, yalnızca şu anda Kayıt Cihazı olarak seçili olan istemciden ses akışı sağlar.
- Sunucu adresi değişirse, geçerli bir bağlantı adresi oluşturun veya kopyalayın ve yeniden bağlanın.
- Şu anda eşlik eden istemci için yalnızca Windows’a özgü mikrofon yakalama ve aygıt listesileme uygulanmıştır.


