# Inställningsreferens

Öppna Inställningar med växelknappen. **OK** validerar och sparar ändringar; **Avbryt** ignorerar ändringar som gjorts i dialogrutan. Vissa ändringar laddar om modeller eller starta om nätverkstjänster i bakgrunden.

## Ljudtranskription

### Språk och infogning

- **Transkriptionsspråk** — huvudsakliga talade och utgående språk. Ett fast val är normalt mer tillförlitligt än Automatiskt.
- **Tangentbordssimuleringsfördröjning** — 0–50 millisekunder mellan simulerade nyckelhändelser; öka den när en målapplikation tappar eller ändrar ordning på tecken.
- **Tangentbordssimulering** — Urklipp, Unicode eller Scan Code. Urklipp är standard i Windows; Unicode är standard för macOS och Linux.
- **Väntetid före insättning** — urklippsstabiliseringsfördröjning, 0–2000 millisekunder; standard 40.
- **Klistra in tangentkombination** — väljer genvägen för klistra in. Alternativ kan hjälpa fjärrskrivbord eller terminalapplikationer.
- **Samla AI-utdata och infoga den i ett enda steg** — förhindrar partiell infogning medan AI-text fortfarande kommer in; inaktiverad som standard.
- **Återställ föregående urklipp** — återställer urklippet efter inklistring; aktiverad som standard.
- **Väntetid innan återställning** — standard 120 millisekunder.
- **Använd urklipp för problematiska målapplikationer** — föredrar automatiskt den robusta urklippsvägen för kända svåra mål; aktiverad som standard.

### Dikteringsformatering

- Konvertera talad interpunktion.
- Ta bort en efterföljande period.
- Små första bokstaven.
- Anslut på varandra följande diktat i samma applikation.

### Inspelning

- **Taldetekteringskänslighet** — 0–100 procent; lägre värden upptäcker tystare tal. Standard 35 procent.
- **Rensa upp inspelningsstart** — ignorerar de första 0–500 millisekunderna för att ta bort nyckel- och hanteringsljud. Standard 250 millisekunder.
- **Normalisera ljudinspelning automatiskt** — aktiverad som standard, målnivå 85 procent.
- **Spara inspelningar som Waveform Audio File Format-filer (WAV)** — aktiverat som standard; krävs för uppspelning och omskrivning.
- **Ta bort befintliga WAV-filer** — tar bort sparat ljud men bevarar transkriptionstext.
- **Anpassade specialisttermer och -namn** — guidar Whisper mot ovanliga stavningar, namn och domäntermer.

## Tangentkombination

- Välj Hold, Latch eller Hybrid dubbeltrycks inspelningsbeteende.
- Stäng av global ljudutgång medan en genväg är nedtryckt; aktiverad som standard.
- Definiera separata genvägar för tal till text och röstkommando.
- Aktivera start- och stoppsignaler oberoende för varje genväg.
- Välj en inbyggd eller anpassad signal och justera varaktighet och volym.
- Duplicerade globala genvägar avvisas så två åtgärder kan inte konkurrera.

## Allmänt

### Display

- **Språk** ändrar språket i användargränssnittet.
- **Använd mörkt tema** växlar mellan ljust och mörkt utseende.
- **Inspelningsindikatorstil** — Enkel nivå, våg, vågstaplar, vågnivå eller spektrum.
- **Färgschema** — Korall, hav, violett, smaragd, solnedgång, himmel, ros, mynta, bärnsten eller skiffer.
- **Position och storlek** — topp, mitt eller botten kombinerat med small, medium eller large.

### Applikationsbeteende

- **Automatisk start** — plattformsspecifik. Windows erbjuder inaktiverad, en fördröjd start av Explorer/register, Task Scheduler eller inloggningsinställningen för paketerad app. Linux använder freedesktop.org XDG autostart-standarden; macOS använder ett inloggningsobjekt.
- **Börja alltid med förhöjda rättigheter** — Windows Task Scheduler-alternativ för att infoga text i program som också körs förhöjt.
- **Visa meddelandedialog för att tillåta textinmatning vid automatisk start** — hjälper till med Windows säkerhetsbeteende.
- **Visa startskärm under modellladdning** — visar startförlopp vid automatisk start.
- **Spela upp ljud när modellen har laddats** — aktiverat som standard; välj ljud, varaktighet och volym.
- **Minimera programmet vid stängning** — aktiverat som standard.
- **Sök efter uppdateringar automatiskt** — aktiverat som standard.

På Linux rapporterar statusrapporterna **Globala kortkommandon och textinfogning** om den aktuella X11- eller Wayland-sessionen stöder inmatningsautomatisering.

### Lagringsplatser

- **Spara transkriptioner i** — daglig text och valfri WAV-historik.
- **Ta bort gamla transkriptioner / Maximal ålder i dagar** — tar automatiskt bort historik som är äldre än den konfigurerade åldern; inaktiverad som standard.
- **Spara modeller i** — huvudtranskription och lagring av strömmodeller.
- **Skapa eller flytta all applikationsdata under min användarmapp** — flyttar inställningar, loggar, modeller och historik till en vald användarägd rot. Flytten sker under omstart.

## Realtidstranskription

- Aktivera eller inaktivera preliminär text under inspelning.
- Välj Blockera transkription eller Strömtranskription.
- Begränsa textvisningshöjden till 10–90 procent av skärmens höjd; standard 50 procent.
- Konfigurera värden för blockfönster, hopp, överlappning, stabilitet, tystnad och meningsreparation.
- Konfigurera strömkörning, snabb eller exakt modell, meningsförfiningsfönster och cachade strömmodeller.

Se [Realtidstranskription](https://github.com/Appshines/Voice2Win/wiki/Svenska-Real-Time-Transcription) för detaljerade effekter och standardinställningar.

## AI-modeller

- Välj Whisper eller Parakeet och en nedladdad modell.
- Hantera nedladdningar för varje transkriptionsmotor.
- Tilldela ljudtranskription och AI-förbättring till huvudprocessorn, ett grafikkort, en AI-server eller en annan Voice2Win-dator.
- Lägg till Ollama- och LM Studio-profiler och upptäck servrar på det lokala IPv4-nätverket.
- Dela den lokala körtiden med andra Voice2Win-instanser med en port och ett valfritt lösenord.
- Konfigurera AI-kontextstorlek, maximala tokens, temperatur, minsta transkriptionslängd, systemprompt och alternativ modelllagring.

Se [AI-modeller och hårdvara](https://github.com/Appshines/Voice2Win/wiki/Svenska-AI-Models-and-Hardware) och [AI Enhancement](https://github.com/Appshines/Voice2Win/wiki/Svenska-AI-Enhancement).

## Konversationsinspelning

- Välj och hantera högtalarigenkänningsmodellen.
- Ställ in högtalarseparationskänsligheten från Låg till Mycket hög.
- Ställ in taldetekteringskänsligheten från 0–100 procent.

## Klientanslutningar

Den här fliken är endast synlig i utvecklarläge. Den styr den separata samma nätverksserver som används av Windows-kompanjonsklienten:

- Tillåt klientanslutningar.
- Välj port och nätverksadapter.
- Kopiera den token-skyddade anslutningsadressen.
- Granska anslutna klienter och om var och en erbjuder en mikrofon, kortkommandon eller båda.

Se [Companion Client](https://github.com/Appshines/Voice2Win/wiki/Svenska-Companion-Client).


