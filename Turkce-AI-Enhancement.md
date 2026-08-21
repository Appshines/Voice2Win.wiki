# Yapay Zeka Geliştirme

Yapay zeka (YZ) geliştirme, transkripte edilmiş metni revize etmek için yerel bir dil modeli kullanır. İfadelere akıcılık katabilir, dikkat dağıtan tekrarları kaldırabilir, okunabilirliği artırabilir ve özel talimatları izleyebilir. Dahili modeller bilgisayarınızda çalışır; metin bulut servisine gönderilmez.

## Bir modeli etkinleştirin ve seçin

**Yapay Zeka Geliştirme** sekmesini açın ve yapay zekayı etkinleştirin. Mevcut sistem belleğine ve grafik belleğine uygun bir modeli seçin, ardından indirin. Voice2Win modelin yerel olarak mevcut olup olmadığını, yüklenip yüklenmediğini, aktif mi yoksa hata durumunda mı olduğunu gösterir.

Daha küçük ve daha fazla kuantize edilmiş modeller daha hızlı yüklenir ve daha az bellek kullanır. Daha büyük modeller ve yüksek hassasiyetli varyantlar daha iyi sonuçlar üretebilir, ancak daha fazla bellek gerektirir ve daha uzun sürer. Voice2Win, seçilen konuşma ve AI modellerinin grafik belleği kapasitesine yakın veya kapasitenin ötesinde olduğunu uyarırsa, daha küçük bir model seçin veya bir iş yükünü ana işlemciye atayın.

## Varsayılan geliştirme

**Standart Talimat (Varsayılan Komut)**, etkinleştirildiğinde normal konuşma tanımanın ardından otomatik olarak çalışır. Varsayılan davranışı, transkripti anlamını değiştirmeden gözden geçirmek ve yalnızca nihai metni çıkarmaktır.

Standart talimat devre dışı bırakılırsa, normal dikte AI geliştirmesi olmadan eklenir.

## Özel AI talimatları

Özel iş akışları için ek komutlar oluşturun. Her komut şunlara sahip olabilir:

- Bir başlık. 
- Etkin veya devre dışı bir durum. 
- Kendi küresel klavye kısayolu. 
- Transkripsiyonla gönderilen talimat metni. 
- Mevcut seçili metni talimata kopyalama seçeneği. 
- Seçilen içeriğin öncesi ve sonrasında ayrı talimat metni.

Özel bir kısayol tuşuna basmak, normal dikte gibi konuşmayı kaydeder, ardından varsayılan yerine o özel talimatı uygular. Örnekler arasında özetleme, tonu değiştirme, çeviri yapma veya dikte edilen notu biçimlendirme bulunur.

## AI İşleme ve Değiştirme

Bu iş akışı, metni başka bir uygulamada doğrudan düzenler:

1. Hedef uygulamada düzenlenebilir metni seçin.
2. Yapılandırılmış **AI İşleme ve Değiştirme** kısayoluna basın.
3. “İngilizceye çevir” veya “Yazım hatasını düzelt” gibi bir talimatı sesli olarak söyleyin.
4. Voice2Win, seçimi kopyalar, seçilen metni ve söylenen talimatı yapılandırılmış AI çalışma zamanına gönderir ve seçimi sonuçla değiştirir.

Hedef uygulama normal kopyala ve yapıştır işlemlerini desteklemelidir. İşlem çalışırken seçimi veya imleci hareket ettirmeyin. Eğer seçilen bir metin kopyalanamazsa, talimat çok kısaysa veya model çıktı vermezse, Voice2Win orijinal metni değiştirmeden bırakır ve bir gösterge mesajı gösterir.

## AI Geliştirme parametreleri

Varsayılan ayarlar çoğu kullanıcı için uygundur:

| Ayar | Varsayılan | Etki |
| --- | ---: | --- |
| Bağlam Boyutu | 4096 | Modelin aynı anda değerlendirebileceği metin miktarı. Daha yüksek değerler daha fazla bellek gerektirir. |
| Maksimum Token | 512 | Maksimum çıktı uzunluğu. Daha yüksek değerler daha uzun sonuçlara izin verir. |
| Sıcaklık | 0.2 | Daha düşük değerler daha tutarlı ve kontrollüdür; daha yüksek değerler daha yaratıcıdır. |
| Minimum transkripsiyon uzunluğu | 20 karakter | Daha kısa kayıtlar yapay zekâ geliştirmesini atlar. |
| Sistem Komutu | Yerleşik rol ve kurallar | Normal geliştirme komutlarından önce gönderilir. Boş değer sistem komutu göndermez. |

Sistem komutu, AI İşleme ve Değiştir şablonlarına uygulanmaz çünkü onlar zaten kendi tam talimatlarını içerir.

## Depolama ve çalıştırma süreleri

Yapay zeka modelleri genellikle model depolama alanını kullanır. Tercihen başka bir sürücüde olmak üzere alternatif bir yapay zeka modeli klasörü tanımlayabilir ve mevcut indirilenleri oraya kopyalayabilirsiniz.

Yapay Zeka Geliştirmesi, ana işlemci, uyumlu bir grafik kartı, Ollama, LM Studio veya paylaşılan bir Voice2Win örneğinde çalıştırılabilir. Bkz. [Yapay Zeka Modelleri ve Donanım](https://github.com/Appshines/Voice2Win/wiki/Turkce-AI-Models-and-Hardware).


