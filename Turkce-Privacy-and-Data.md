# Gizlilik ve Veri

Voice2Win, yerel işlem üzerine tasarlanmıştır. Normal mikrofon kayıtları, konuşma tanıma, yazıya dökme geçmişi ve dahili yapay zeka (YZ) geliştirmeleri kendi bilgisayarınızda çalışır.

## Varsayılan olarak yerel kalanlar

- Mikrofon sesi.
- İndirilen Whisper, Parakeet ve stream modelleriyle konuşma tanıma.
- Dahili YZ geliştirme modelleri ve istemleri.
- Yazıya dökme metni, isteğe bağlı Waveform Audio File Format (WAV) kayıtları, ayarlar ve günlükler.
- Yerel ağ modu seçildiğinde yerel ağ üzerinden mobil uzaktan bağlantı.

Normal yerel kullanım için oturum açmaya gerek yoktur. Model indirmeleri ve uygulama güncellemeleri internet erişimi gerektirir.

## Bilgisayar dışına iletişim kurabilecek özellikler

| Özellik | Veri yolu |
| --- | --- |
| Model indirimi ve güncelleme kontrolü | İlgili indirme veya güncelleme kaynağına bağlanır. |
| Yerel ağ modunda mobil uzaktan kumanda | Ses ve komutlar seçilen yerel ağda kalır. |
| Tailscale Funnel ile mobil uzaktan kumanda | Trafik Tailscale tarafından sağlanan şifreli internet yolu üzerinden gider. |
| Konuşma doğrulama | Yerel yapay zeka konuşma metnini işler; kısa ansiklopedi arama terimleri Wikipedia’ya gönderilir, ancak tüm konuşma gönderilmez. |
| Ollama veya LM Studio | Geliştirme komutları, yapılandırdığınız sunucu adresine gönderilir. |
| Paylaşılan Voice2Win çalışma zamanı | Ses transkripti ve/veya geliştirme iş yükü verisi, yapılandırılan Voice2Win bilgisayarına gönderilir. |
| Yardımcı istemci | Mikrofon sesi ve kısayol eylemleri aynı yerel ağ üzerinden masaüstü ana bilgisayara iletilir. |

Eğer bir AI sunucusu veya paylaşılan çalışma zamanı başka bir bilgisayardaysa, “yerel AI”, o yapılandırılmış ağ ortamına yerel anlamına gelir, mutlaka sizin komut verdiğiniz bilgisayara değil.

## Varsayılan veri konumu

Windows’ta, varsayılan uygulama verisi kökü şudur:

```text
%LOCALAPPDATA%\Appshines\Voice2Win
```

Bu kök, ayarları ve destek dosyalarını içerir. Transkripsiyonlar varsayılan olarak `Transcriptions` klasörüne kaydedilir. Model depolaması, farklı bir konum seçilmediği sürece uygulama veri alanı altında varsayılan olarak bulunur.

Yardımcı istemci, bağımsız ayarlarını Windows altında şurada depolar:

```text
%LOCALAPPDATA%\Appshines\Voice2Win.Client\clientsettings.json
```

## Veriyi taşıma veya ayırma

**Ayarlar → Genel → Depolama Konumları** altında şunları yapabilirsiniz:

- Özel bir transkripsiyon klasörü seçin.
- Özel bir ana model klasörü seçin.
- AI Geliştirme modelleri için özel bir alternatif klasör seçin.
- Tüm uygulama verilerini kullanıcı profilinizin altındaki bir klasöre taşıyın, örneğin `.appshines\Voice2Win`.

Uygulama verileri kökünü taşımak bir yeniden başlatma gerektirir. Taşıma, model çalışanları ve günlük dosyaları veriyi açık tutmaması için başlatmanın erken aşamasında gerçekleştirilir. Bireysel öğeler taşınamazsa, Voice2Win bunları bildirir ve bir sonraki başlatmada tekrar dener.

## Geçmiş saklama

- WAV kayıtlarını kaydetmek, oynatma ve yeniden yazıya dökmeyi mümkün kılar ancak depolama kullanımını artırır.
- **Mevcut WAV Dosyalarını Sil** sesi kaldırır ve metni korur.
- **Eski transkriptleri sil** yapılandırılan gün sayısından daha eski girdileri otomatik olarak kaldırır.
- Bireysel geçmiş girişleri ve konuşma bölümleri ilgili görünümlerinden silinebilir.

Silme kalıcı olabilir. Geçmiş önemliyse, sesi kaldırmadan veya verileri taşımadan önce bir yedek alın.

## Ağ güvenliği rehberi

- Kullanılmadığında mobil cihaz ve eşlik eden istemci hizmetlerini devre dışı bırakın.
- Eşleştirme ve QR kodu adreslerini, erişim belirteçleri içerdiğinden gizli tutun.
- Güvenilir bir yerel ağı tercih edin; paylaşılan çalışma zamanı erişimi için isteğe bağlı bir şifre kullanın.
- Yalnızca kendi bilgisayarınız tarafından oluşturulan mobil CA sertifikasını yükleyin ve artık gerekmediğinde kaldırın.
- Paylaşılan çalışma zamanı bilgisayarlarında Voice2Win sürümlerini uyumlu tutun.


