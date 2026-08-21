# Sesli Komutlar

Sesli Komutlar, bir veya daha fazla söylenen ifadeyi bir eyleme bağlar. Küresel Sesli Komut kısayolunu etkinleştirin, yapılandırılmış ifadeyi söyleyin ve kaydı bırakın veya durdurun. Eğer ifade tanınırsa, Voice2Win atanmış eylemi gerçekleştirir.

## Desteklenen eylemler

- Normal bir program başlatın.
- İsteğe bağlı argümanlar ve çalışma dizini ile bir komut satırı programı çalıştırın.
- Bir Node.js projesi için npm komutu çalıştırın.
- Bir klasörü açın.
- Bir belgeyi varsayılan uygulamasıyla açın.
- Varsayılan tarayıcıda bir web sitesini açın. Eğer bir şema girilmemişse, Voice2Win `https://` ekler.
- Küresel bir klavye kısayolu gönderin.

## Komut oluştur

Sesli Komut sekmesinde **Komut Ekle**yi kullanın. Sihirbaz üç adımdan oluşur:

1. **Komut metinlerini konuşun veya girin** — ana ifadeyi ve varsa alternatiflerini ekleyin. Mevcut transkripsiyon modeli ile ifadeleri kaydedebilirsiniz.
2. **Komut türünü seçin** — işlemi ve küçük komut penceresi olmadan sessiz çalıştırılıp çalıştırılmayacağını seçin.
3. **Hedefi yapılandırın** — program, klasör, belge, web sitesi veya klavye kısayolunu seçin. Program işlemleri başlatma parametreleri ve çalışma dizinini içerebilir.

Bir komut, alternatif ifadeler ve bilinen yanlış tanımaları içerebilir. Gerçekçi çeşitler eklemek, tek bir ifadeyi hatırlamaya zorlamadan eşleştirmeyi iyileştirir.

## Klavye kısayolu işlemleri

Tüm tuşları bir kerede yakalayabilir veya sırayla girebilirsiniz. Sıralı yakalama, tam kombinasyonu hemen basmak başka bir uygulamayı tetiklediğinde veya odağı aldığında kullanışlıdır.

## Güvenlik onayı

Programları başlatan veya girdiyi otomatikleştiren komutlar, yürütmeden önce onay gerektirebilir. Bu modlardan birini seçin:

- Onay düğmeli bir iletişim kutusu göster.
- İkinci bir sözlü onay ifadesi gerektir.

Birden fazla izin verilen sözlü onay virgülle ayrılabilir. Tamamlanmazsa bekleyen bir onay süresi dolar.

## Tanıma sonuçları

- Tanınan bir komut, sessiz yürütme etkin değilse, işlem yürütülürken veya öncesinde gösterilir.
- Konuşma bir komuta atanamazsa, tanınan ifadeyi yeni bir komut olarak ekleyebilir veya mevcut bir komutun ifade listesine ekleyebilirsiniz.
- Yapılandırılmış komut listesinde arama yapılabilir ve her komut düzenlenebilir veya silinebilir.

## Kayıt modları ve sesler

Sesli Komut, **Ayarlar → Tuş Kombinasyonu** altında yapılandırılmış aynı Tutma, Kilitleme veya Hibrit çift dokunma davranışını kullanır. Kendi başlatma ve durdurma sesleri, sesi, süresi ve kısayolu vardır.

Konuşma Kaydı etkin durumdayken, rekabet eden mikrofon oturumlarını önlemek için global Konuşmayı Metne ve Sesli Komut kısayolları devre dışı bırakılır.

> Platform notu: Sesli Komutlar ve uzaktan erişim özellikleri, işletim sisteminin gerekli süreç başlatmayı veya global otomasyonu izin vermediği sandbox kullanıcı macOS sürümlerinde kullanılamaz.


