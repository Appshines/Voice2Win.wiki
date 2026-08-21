# Felsökning

## En modell kommer inte att laddas ner

- Verifiera internetåtkomst och tillgängligt diskutrymme.
- Håll Voice2Win öppet tills nedladdningen är klar.
- Välj en annan modell-lagringsmapp eller den alternativa AI-modellmappen när den aktuella enheten är full.
- Ta bort en ofullständig modell i **Hantera modeller** och försök igen.

## En modell laddas inte eller så blir datorn långsam

- Välj en mindre eller mer kraftigt kvantifierad modell.
- Kontrollera det kombinerade minneskravet för taligenkänning och AI Enhancement.
- Tilldela en arbetsbelastning till huvudprocessorn och den andra till grafikkortet.
- Uppdatera grafikdrivrutinen så att Vulkan eller DirectML är tillgänglig.
- Om en fjärrserver är vald, kontrollera dess adress, port, modellnamn och anslutningsstatus.

## Mikrofonen saknas eller är tyst

- Bekräfta mikrofonbehörighet för operativsystemet för Voice2Win.
- Välj den avsedda inspelningsenheten igen och tala medan du tittar på nivåindikatorn.
- Se till att mikrofonen inte är avstängd i operativsystemet eller på enheten.
- Återanslut en borttagen USB-mikrofon (Universal Serial Bus) och vänta på automatisk återinitiering.
- Om det inte finns någon lokal mikrofon, använd [Mobile Device Remote Control](https://github.com/Appshines/Voice2Win/wiki/Svenska-Mobile-Device-Remote-Control) eller en [Companion Client](https://github.com/Appshines/Voice2Win/wiki/Svenska-Companion-Client).

## Text har inte infogats

- Placera markören i ett redigerbart fält innan du startar inspelningen.
- På Windows, om målapplikationen körs med förhöjda rättigheter, kör Voice2Win förhöjd också. Alternativet Task Scheduler autostart kan göra detta automatiskt.
- Försök att infoga Urklipp först, sedan Unicode eller Scan Code.
- Öka **tangentbordssimuleringsfördröjning** när tecken saknas eller inte fungerar.
- För fjärrskrivbord och terminalverktyg, prova en annan klistra genväg eller Scan Code-läge.
- Ändra inte det aktiva fönstret eller markörens position medan transkription eller AI-ersättning körs.

## Infogning av urklipp ändras eller förlorar innehållet i urklipp

- Håll **Återställ tidigare urklipp** aktiverat.
- Öka **Väntetiden före infogning** om målet klistrar in gammalt innehåll.
- Öka **Väntetiden innan du återställer** om målet inte klistrar in någonting eller ofullständig text.
- Andra program för övervakning av urklipp kan se det tillfälliga innehållet under införandet; använd Unicode eller Scan Code om detta är oacceptabelt.

## Igenkänning säger "Inget tal upptäckt"

- Tala närmare mikrofonen och minska bakgrundsljudet.
- Lägre **taldetektionskänslighet** så tystare tal accepteras.
- Minska **Rensa upp inspelningsstart** om mycket korta inspelningar tappar sitt första ord.
- Välj rätt fast transkriptionsspråk.
- Lägg till viktiga namn och domäntermer under **Anpassade specialisttermer och -namn**.

## Globala genvägar fungerar inte

- Se till att genvägen är definierad och inte tilldelad en annan Voice2Win-åtgärd.
- Kontrollera om konversationsinspelning är aktiv; den inaktiverar tillfälligt andra genvägar.
- Vissa systemreserverade kombinationer kan inte fångas tillförlitligt; välj en annan kombination.
- På Linux, använd en X11-session. Pure Wayland-sessioner kan blockera global nyckelstatus och textinjektion.
- I en sandlådebyggd macOS-version kan begränsningar i operativsystemet dölja funktioner som kräver global automatisering.

## Realtidstranskription är inte tillgänglig

- Blocktranskription kräver den huvudsakliga ljudbelastningen för att använda lämplig grafikkortsacceleration och tillräckligt med grafikminne.
- Stream Transcription kräver ett språk som stöds och en separat modellnedladdning.
- På Windows måste DirectML vara tillgängligt för grafikkortstranskription; välj huvudprocessorn när den inte är det.
- Använd **Restore Defaults** efter aggressiv inställning av blockparameter.

## Artificiell intelligens (AI) Processing and Replace fungerar inte

- Aktivera AI Enhancement och ladda ner eller välj en fungerande modell.
- Välj redigerbar text innan du trycker på ersättningsgenvägen.
- Verifiera att målet stöder normala genvägar för kopiera och klistra in.
- Behåll markeringen och markören oförändrade tills bytet är klart.
- Gör den talade instruktionen längre än den konfigurerade minsta transkriptionslängden.

## Mobilenheten kan inte ansluta

- Skanna den aktuella QR-koden igen; en roterande säkerhetslänk ändras efter omstart.
- I lokalt läge, sätt båda enheterna på samma Wi-Fi och inaktivera mobildata tillfälligt.
- Välj rätt nätverksadapter och öppna brandväggsporten när du uppmanas.
- För användning av telefonmikrofon, installera och lita på det genererade CA-certifikatet, öppna den säkra adressen igen och tillåt webbläsarmikrofonåtkomst.
- I Tailscale Funnel-läge, verifiera Tailscale-installation, inloggning, trattgodkännande och internetåtkomst på båda enheterna.
- Använd **Rebuild Connection** från anslutningshjälppanelen.

## Companion-klienten kan inte ansluta

- Bekräfta att klientanslutningar är aktiverade på värden.
- Kopiera en ny token-skyddad anslutningsadress.
- Kontrollera att den valda värdadaptern och klienten finns i samma nätverk.
- Tillåt den konfigurerade porten genom värdbrandväggen.
- Aktivera åtminstone mikrofon- eller genvägsöverföring i klienten.

## Fortfarande fast?

Samla in den exakta statusen eller feltexten, Voice2Win-version, operativsystem, vald modell och relevant hårdvarutilldelning, öppna sedan ett [GitHub-problem](https://github.com/Appshines/Voice2Win/issues). Bifoga inte privata inspelningar, åtkomsttokens, lösenord eller fullständiga loggfiler utan att granska dem först.


