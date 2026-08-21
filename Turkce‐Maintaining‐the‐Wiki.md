# Wiki'yi Sürdürme

GitHub wikileri ayrı Git depolarıdır. GitHub Komut Satırı Arayüzü (`gh`), Git'i doğrulamak, bir wikiyi etkinleştirmek veya açmak ve depo bağlamı sağlamak için kullanılabilir, ancak şu anda wiki sayfaları oluşturma veya düzenleme için yerel bir komut içermemektedir.

## Tek Seferlik Kurulum

GitHub, wikiyi klonlamak için depo erişimi sağlamadan önce ilk sayfanın mevcut olması gerekir. Bu Wiki zaten başlatılmıştır, bu yüzden bakımcılar yerel iş akışını doğrudan kullanabilir.

Git kimlik doğrulaması yapın ve Git kimlik bilgisi yönetimini yapılandırın:

```powershell
gh auth login
gh auth setup-git
```

Wiki deposunu klonlayın:

```powershell
git clone https://github.com/Appshines/Voice2Win.wiki.git
Set-Location Voice2Win.wiki
```

## Düzenle ve yayımla

Her Markdown dosyası bir sayfadır. Dosya adı sayfa adresi olur; örneğin, `Getting-Started.md` `Getting-Started` olarak yayımlanır. `_Sidebar.md` navigasyon yan menüsünü kontrol eder.

Düzenlemeden sonra:

```powershell
git add --all
git commit -m "Update Voice2Win user guide"
git push
```

Sadece wiki deposunun varsayılan dalına (branch) gönderilen değişiklikler okuyucular tarafından görülebilir.

## Yararlı GitHub CLI komutları

Wikiyi açın:

```powershell
gh browse --wiki --repo Appshines/Voice2Win
```

Özelliğin etkin olduğunu doğrulayın:

```powershell
gh repo view Appshines/Voice2Win --json hasWikiEnabled
```

Gerekirse etkinleştirin:

```powershell
gh repo edit Appshines/Voice2Win --enable-wiki
```

## İçerik kuralları

- Sayfaları dile göre gruplandırın ve her dilde tutarlı etiketler kullanın.
- **Ana Sayfa**yı kısa tutun ve ayrıntılı bilgileri özel sayfalara yönlendirin. 
- Bir sayfa eklenip, silindiğinde veya yeniden adlandırıldığında `_Sidebar.md`'i güncelleyin. 
- Sürüm spesifik ekran görüntüleri veya tam indirme dosya adları yerine stabil açıklamaları tercih edin. 
- Platform farklarını açıkça belgeleyin. 
- Bir kısaltma sayfada ilk geçtiğinde açıklayın. 
- Eşleştirme tokenları, parolalar, özel günlükler veya kişisel kayıtları asla yayınlamayın. 
- Bir sayfayı yeniden adlandırdıktan sonra tüm dahili bağlantıları test edin.

GitHub'un resmi rehberi: [Wiki sayfaları ekleme veya düzenleme](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).

