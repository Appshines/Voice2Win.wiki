# Konuşmayı Metne Çevirme

Konuşmayı Metne Çevirme normal dikte iş akışıdır. Voice2Win, küresel kısayolu aktifken kaydeder, sesi yerel olarak yazıya döker, isteğe bağlı olarak yerel yapay zekâ ile sonucu iyileştirir ve son metni kaydın başladığı anda aktif olan uygulamaya ekler.

## Kayıt modları

Mod, Konuşmayı Metne Çevirme ve Sesli Komut kısayolları tarafından paylaşılır.

| Mod | Nasıl çalışır |
| --- | --- |
| Basılı Tut | Konuşurken kısayolu basılı tutun. Bırakmak kaydı sonlandırır ve yazıya dökmeyi başlatır. |
| Kilit | Başlatmak için bir kez basıp bırakın, konuşun, ardından durdurmak için tekrar basıp bırakın. |
| Hibrit çift dokunuş | Normal şekilde basılı tutun veya kısayola iki kez kısa süreyle basarak kilit moduna geçin. Kilitli kaydı durdurmak için bir kez daha basın. |

Mod, **Ayarlar → Tuş Kombinasyonu** altında seçilir.

## Normal iş akışı

1. Hedef uygulamaya geçin ve imleci yerleştirin.
2. Yapılandırılmış kısayol ile kaydı başlatın.
3. Doğal bir şekilde konuşun. Ekrandaki kayıt göstergesi, Voice2Win'in dinlediğini onaylar.
4. Kaydı sonlandırın. Ayarlarınıza bağlı olarak, ön metin zaten görülebilir olabilir.
5. Voice2Win, sonucu yazıya döker, biçimlendirir, isteğe bağlı olarak geliştirir ve ekler.

Bir transkripsiyon veya yapay zeka işlemi olağandışı uzun sürüyorsa ve iptal ipucu görünüyorsa, `Escape` tuşuna basın.

## Dil seçimi ve uzman terimleri

Başlıca konuştuğunuz dili ve metnin yazılması gereken dili seçin. Bu seçim, dikte yaygın yabancı kelimeler içeriyorsa bile doğru seçim olarak kalır. Sıklıkla değişen diller için otomatik algılama faydalı olabilir, ancak sabit bir dil genellikle daha güvenilirdir.

Ayarlarda → Ses Transkripsiyonu bölümünde **Özel uzman terimleri ve isimleri** kullanarak isimler, kısaltmalar, ürün terimleri veya alışılmadık yazımları ekleyin. Bu girişler Whisper tanımayı yönlendirir; otomatik metin değiştirmeleri değildir.

## Dikte biçimlendirmesi

Ses Transkripsiyonu ayarları, ekleme işleminden önce aşağıdaki biçimlendirmeleri uygulayabilir:

- **Konuşulan noktalama işaretlerini dönüştür** “nokta,” “virgül” ve “yeni satır” gibi kelimeleri noktalama işaretine dönüştürür. Almanca ve İngilizce komutlar aynı anda tanınır.
- **Metin sonunda noktayı kaldır** arama kutuları ve kısa form alanları için kullanışlıdır.
- **İlk harfi küçült** imleçte cümlenin devam etmesine yardımcı olur.
- **Ardışık dikteleri bağla** aynı uygulamadaki önceki ekleme temel alınarak ön boşlukları ve büyük harfleri ayarlar.

## Transkripsiyon geçmişi

Voice2Win cihazda günlük bir geçmiş saklar. Şunları yapabilirsiniz:

- Başka bir günü göz atabilir ve o günün girişlerini arayabilirsiniz.
- Bir girişi kopyalayabilir veya tam birleşik metni gösterebilirsiniz.
- İlgili Waveform Audio File Format (WAV) dosyası kaydedildiğinde kaydı çalabilirsiniz.
- Mevcut model ile yeniden yazabilir ve ya girişi değiştirebilir ya da yeni bir tane oluşturabilirsiniz.
- Bireysel girişleri silebilirsiniz.

Yakındaki kayıtlar birleşik bir grup olarak görüntülenebilir. WAV kayıtlarının kaydedilmesi, çalma ve yeniden yazma imkanı sağlar fakat daha fazla disk alanı kullanır. WAV dosyalarını silmek, metni korurken bu kayıtların çalınmasını ve yeniden yazılmasını kalıcı olarak kaldırır.

## Metin ekleme modları

Voice2Win üç ekleme yöntemini destekler:

- **Pano** — uzun metinler ve özel karakterler için hızlı ve güvenilir. Voice2Win geçici olarak panoyu değiştirir ve genellikle önceki içeriğini geri yükler.
- **Unicode** — klavye düzeninden bağımsızdır ve macOS ve Linux'ta varsayılandır, ancak bazı Windows uygulamaları simüle edilmiş Unicode'u güvenilir şekilde işleyemez.
- **Tara Kodu (Scan Code)** — fiziksel klavye girişine benzer ve zor Windows uygulamalarına yardımcı olabilir, ancak etkin klavye düzenine bağlıdır.

Karakterler eksikse **Klavye simülasyon gecikmesini** artırın. Uzak masaüstü uygulamaları tarama kodlarına, Unicode'a veya alternatif bir pano yapıştırma kısayoluna ihtiyaç duyabilir. Bkz. [Sorun Giderme](https://github.com/Appshines/Voice2Win/wiki/Turkce-Troubleshooting).

## Kayıt göstergesi ve sesli geri bildirim

Kayıt göstergesi, diğer uygulamaların üzerinde görünür kalır ve farklı görselleştirme stilleri, renkler, konumlar ve boyutlar kullanabilir. Başlat ve durdur sesleri, Konuşmadan Metne ve Sesli Komut için ayrı ayrı etkinleştirilebilir ve ayrı ses, süre ve ses seviyesi ayarlarına sahip olabilir. Özel sentetik ses ön ayarları da desteklenir.

Konuşurken görünmesi gereken metin için [Gerçek Zamanlı Transkripsiyon](https://github.com/Appshines/Voice2Win/wiki/Turkce-Real-Time-Transcription) ile devam edin.


