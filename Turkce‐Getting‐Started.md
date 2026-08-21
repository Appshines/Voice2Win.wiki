# Başlarken

## Kurulum

### Windows

[Microsoft Store](https://apps.microsoft.com/) üzerinden Voice2Win'i kurun. Mağaza sürümü, normal Microsoft Store güncelleme mekanizması aracılığıyla güncellemeler alır.

### macOS

En son Apple Silicon disk imajını [GitHub Releases](https://github.com/Appshines/Voice2Win/releases) üzerinden indirin. Dosya adı `Voice2Win_macOS_x.y.z_arm64.dmg` desenini takip eder.

### Linux

[GitHub Releases](https://github.com/Appshines/Voice2Win/releases) üzerinden dağıtımınızla eşleşen paketi indirin:

| Paket | Kullanım Alanı |
| --- | --- |
| AppImage | Çoğu dağıtım; kurulum gerektirmez |
| `.deb` | Debian, Ubuntu ve Linux Mint |
| `.rpm` | Fedora ve openSUSE |
| `.tar.gz` | Diğer dağıtımlar için genel arşiv |

AppImage için, başlamadan önce dosyayı çalıştırılabilir yapın:

```bash
chmod +x Voice2Win_Linux_*.AppImage
./Voice2Win_Linux_*.AppImage
```

Linux, X11 masaüstü oturumunda en iyi şekilde çalışır. Saf bir Wayland oturumunda, global klavye kısayolları ve otomatik metin ekleme kullanılamayabilir. Mikrofon girişi için PulseAudio veya PipeWire ile `pipewire-pulse` gereklidir.

## İlk çalıştırma kurulum sihirbazı

Kurulum sihirbazı, uygulamayı birkaç yönlendirilmiş adımda hazırlar:

1. **Mikrofon Seçin** — normal şekilde konuşun ve seviye ölçerleri izleyin. Voice2Win, tespit edilen en güçlü sinyale sahip mikrofonu önerir, ancak başka bir cihaz da seçebilirsiniz.
2. **Transkripsiyon Dilini Seçin** — ağırlıklı olarak konuştuğunuz ve çıktı olarak almak istediğiniz dili seçin. Yaygın yabancı kelimeler genellikle otomatik olarak işlenir. Otomatik dil algılama mevcuttur, ancak sabit bir dil genellikle daha öngörülebilir sonuçlar verir.
3. **Metnin Ne Zaman Görüneceğini Seçin** — öncül metin için gerçek zamanlı transkripsiyonu veya en basit ve doğru iş akışı için kayıttan sonraki transkripsiyonu seçin.
4. **Ses Geri Bildirimini Seçin** — bir kısa yol tuşu basılıyken diğer seslerin susturulup susturulmayacağını ve başlatma ve durdurma sinyallerinin çalınıp çalınmayacağını belirleyin.

5. **Donanımı gözden geçirme** — sihirbaz, tespit ettiği ana işlemciyi, belleği, grafik kartlarını ve grafik belleğini gösterir.
6. **Otomatik model seçimi** — Voice2Win, donanım ve seçilen seçenekler için uygun modelleri seçer, indirir ve etkinleştirir.

Modeller büyük olabilir. Her hazırlık adımı tamamlandı raporu verene kadar uygulamayı açık tutun. Model indirmeleri internet erişimi gerektirir; ilerideki konuşma tanıma ve yerel AI işlemleri ise gerektirmez.

## İlk dikte denemeniz

1. Hedef uygulamayı açın ve metin imlecini dikte metninin görünmesini istediğiniz yere yerleştirin.
2. Yapılandırılmış Konuşmadan Metne klavye kısayolunu basılı tutun.
3. Normal ses seviyesinde ve net bir şekilde konuşun.
4. Kısayolu bırakın. Voice2Win kaydı metne dönüştürür ve sonucu kaydedilen imleç konumuna ekler.

Eğer kilitli modu seçtiyseniz, kaydı başlatmak için kısaca kısayola basıp bırakın, ardından durdurmak için tekrar basın. Tüm kayıt modları için [Konuşmayı Metne](https://github.com/Appshines/Voice2Win/wiki/Turkce-Speech-to-Text) bakın.

## Ana pencereye genel bakış

- **Kayıt Cihazı**, yerel bir mikrofonu, bağlı bir mobil cihazı veya bağlı bir yardımcı istemciyi seçer.
- **Mevcut Model**, etkin yazıya dökme motoru için indirilen modeli seçer.
- **Yazıya Dökme Dili**, ana konuşma ve çıktı dilini kontrol eder.
- Sekmeler, Konuşmayı Metne, Konuşma Kaydı, Sesli Komut, AI Geliştirme ve Mobil Cihazı Bağla’yı açar.
- Sihirli değnek düğmesi tekrar kurulum sihirbazını başlatır.
- Dişli düğmesi Ayarlar’ı açar.

## Önerilen ilk seçimler

- Bellek ve hız takaslarını zaten bilmiyorsanız varsayılan otomatik model seçimini koruyun.
- Sabit bir yazıya dökme dili seçin.
- Varsayılan basarak kaydetme kısayol modu ile başlayın.
- Ses normalleştirmeyi ve başlangıç gürültüsü temizlemeyi etkin tutun.
- Hedef bir uygulamanın bununla özel bir sorunu yoksa Windows'ta pano eklemeyi etkin tutun.

Sonraki: [Konuşmadan Metne](https://github.com/Appshines/Voice2Win/wiki/Turkce-Speech-to-Text).


