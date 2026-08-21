# Mobil Cihaz Uzaktan Kontrol

**Mobil Cihaz Bağla** sekmesi tarayıcı tabanlı bir uzaktan kontrol oluşturur. Telefon veya tablet ile Hızlı Yanıt (QR) kodunu tarayın. Voice2Win mobil uygulamasına gerek yoktur.

Uzaktan kontrol sayfası şunları yapabilir:

- Konuşmayı metne çevirme özelliğini tutma veya kilitleme modunda tetikleyebilir.
- Sesli Komutu tetikleyebilir ve yapılandırılmış komut listesini gösterebilir.
- Bilgisayarın seçili mikrofonunu kullanabilir.
- İsteğe bağlı olarak mobil cihazdan ses yakalayabilir ve bunu aktif Voice2Win kayıt kaynağı olarak sunabilir.

## Bağlantı türleri

### Yerel ağ

Telefon ve bilgisayar aynı yerel ağda olmalıdır. Bu mod düşük gecikme sunar ve bağlantıyı ağınız içinde tutar.

1. **Uzak Bağlantıya İzin Ver** seçeneğini etkinleştirin.
2. Bir ağ adaptörü seçin veya Voice2Win'in otomatik olarak seçmesine izin verin.
3. Windows tarafından uyarılırsa, yükseltilmiş yetkilerle bir kez **Güvenlik Duvarı Portlarını Aç** kullanın.
4. QR kodunu tarayın veya mobil cihazda gösterilen adresi açın.

Bilgisayarda birden fazla ağ adaptörü varsa, telefonla aynı yerel ağı taşıyan adaptörü seçin. **Bu ağ adaptörünü kalıcı olarak kullan** seçeneği, bu seçimi korur.

### Tailscale Funnel ile İnternet

Bu mod, Tailscale Funnel üzerinden şifreli bir Güvenli Hiper Metin Transfer Protokolü (HTTPS) adresi yayınlar, böylece uzaktaki sayfaya başka bir ağdan erişilebilir.

Gereksinimler:

- Voice2Win bilgisayarına Tailscale'i yükleyin.  
- Ücretsiz bir Tailscale hesabına giriş yapın ve bağlanın.  
- İstendiğinde Tailscale yönetim sayfasında Funnel'ı onaylayın.  
- Genel adresin kullanılabilir hale gelmesini bekleyin; ilk yayım birkaç dakika sürebilir.

Erişim, QR koduna gömülü güvenlik bağlantısı ile korunmaktadır. Trafik Tailscale altyapısını kullanır, bu nedenle bu mod sadece yerel değildir ve Tailscale'e güvenmeyi gerektirir.

## Bağlantı güvenliği

- **Her başlatmada QR kodu ve bağlantıyı yenilemek** her çalıştırma için yeni bir erişim belirteci sağlar. Kaydedilmiş bağlantılar yeniden başlatmadan sonra çalışmaz.  
- **Statik QR kodu ve bağlantı** uzak sayfayı yer imine eklemenizi sağlar, ancak bağlantıya ulaşan herhangi biri, güvenlik ayarı değişene kadar onu tekrar kullanabilir.

Tam adresi bir şifre gibi davranın. Kamuya açık olarak paylaşmayın veya yayınlamayın.

## Yerel ağda mobil mikrofonu kullanın

Web tarayıcıları mikrofon yakalamayı yalnızca güvenli bir bağlamda izin verir. Bulutsuz bir yerel bağlantı için Voice2Win kendi yerel Sertifika Yetkilisi (CA) sertifikasını ve HTTPS sertifikasını oluşturur.

1. Şifreli yerel bağlantıyı etkinleştirin.
2. Ayrı sertifika kurulum adresini açın veya tarayın.
3. Oluşturulan CA sertifikasını telefona yükleyin ve açıkça güvenilir olarak işaretleyin.
4. Ana bağlantı QR kodunu tekrar tarayın.
5. Tarayıcı mikrofon erişimi istediğinde izin verin.
6. **Mobil cihaz üzerinden ses yakalamayı** etkinleştirin ve Voice2Win'in Kayıt Cihazı listesinde mobil cihazı seçin.

Aynı anda yalnızca bir mobil cihaz ses sağlayabilir. Uzaktan sayfa, başka bir cihazın zaten ses bağlantısına sahip olduğunu bildirir.

Bir CA sertifikasının yüklenmesi, o sertifika otoritesine cihaz üzerinde güven sağlar. Yalnızca kendi Voice2Win bilgisayarınız tarafından oluşturulan sertifikayı yükleyin ve bu özelliği kullanmayı bıraktığınızda kaldırıın.

## Bağlantı Sorunlarını Giderme

1. Uzaktan sayfayı kapatın ve mevcut QR kodunu tekrar tarayın.
2. Yardım panelinde **Bağlantıyı Yeniden Kur** seçeneğini kullanın.
3. Yerel modda, her iki cihazın da aynı Wi-Fi ağına bağlı olduğunu doğrulayın ve test için mobil veriyi geçici olarak devre dışı bırakın.
4. Ağ adaptörü listesini yenileyin ve bilgisayarın aktif yerel adresiyle adaptörü deneyin.
5. Funnel modunda, her iki cihazda internet erişimini, Tailscale oturum açmayı, Funnel onayını ve genel [Tailscale durum sayfasını](https://status.tailscale.com/) doğrulayın.

Daha genel çözümler: [Sorun Giderme](https://github.com/Appshines/Voice2Win/wiki/Turkce-Troubleshooting).


