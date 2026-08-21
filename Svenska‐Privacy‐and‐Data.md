# Sekretess och data

Voice2Win är designat kring lokal bearbetning. Normala mikrofoninspelningar, taligenkänning, transkriptionshistorik och inbyggd artificiell intelligens (AI) Enhancement körs på din egen dator.

## Vad förblir lokalt som standard

- Mikrofonljud.
- Taligenkänning med nedladdade modeller av Whisper, Parakeet och stream.
- Inbyggda AI Enhancement-modeller och uppmaningar.
- Transkriptionstext, valfria Waveform Audio File Format (WAV)-inspelningar, inställningar och loggar.
- Den mobila fjärranslutningen till det lokala nätverket när lokalt nätverksläge är valt.

Ingen inloggning krävs för normal lokal användning. Modellnedladdningar och programuppdateringar kräver internetåtkomst.

## Funktioner som kan kommunicera utanför datorn

| Funktion | Datasökväg |
| --- | --- |
| Modellnedladdning och uppdateringskontroll | Ansluter till relevant nedladdnings- eller uppdateringskälla. |
| Mobil fjärrkontroll i lokalt nätverksläge | Ljud och kommandon finns kvar på det valda lokala nätverket. |
| Mobil fjärrkontroll med Tailscale Funnel | Traffic använder en krypterad internetväg som tillhandahålls av Tailscale. |
| Konversationsfaktakontroll | Den lokala AI:n bearbetar konversationstext; korta encyklopediska söktermer skickas till Wikipedia, men inte hela konversationen. |
| Ollama eller LM Studio | Förbättringsmeddelanden skickas till serveradressen som du har konfigurerat. |
| Delad Voice2Win runtime | Data för ljudtranskription och/eller förbättringsarbetsbelastning skickas till den konfigurerade Voice2Win-datorn. |
| Medföljande klient | Mikrofonljud och genvägsåtgärder går över samma lokala nätverk till skrivbordsvärden. |

Om en AI-server eller delad körtid finns på en annan dator betyder "lokal AI" lokal för den konfigurerade nätverksmiljön, inte nödvändigtvis den dator där du dikterar.

## Standarddataplats

På Windows är standardprogramdataroten:

```text
%LOCALAPPDATA%\Appshines\Voice2Win
```

Denna rot innehåller inställningar och stödfiler. Transkriptioner används som standard till mappen `Transcriptions`. Modelllagring är också standard under applikationsdataområdet om inte en annan plats har valts.

Den medföljande klienten lagrar sina oberoende inställningar på Windows under:

```text
%LOCALAPPDATA%\Appshines\Voice2Win.Client\clientsettings.json
```

## Flytta eller separera data

Under **Inställningar → Allmänt → Lagringsplatser** kan du:

- Välj en dedikerad transkriptionsmapp.
- Välj en dedikerad huvudmodellmapp.
- Välj en alternativ mapp specifikt för AI Enhancement-modeller.
- Flytta all applikationsdata till en mapp under din användarprofil, till exempel `.appshines\Voice2Win`.

Att flytta applikationsdataroten kräver omstart. Flytten utförs tidigt under uppstart så att modellarbetare och loggfiler inte håller data öppna. Om enskilda objekt inte kan flyttas, rapporterar Voice2Win dem och försöker igen vid en senare start.

## Historikbevarande

- Att spara WAV-inspelningar möjliggör uppspelning och omskrivning men ökar lagringsanvändningen.
- **Ta bort befintliga WAV-filer** tar bort ljud och bevarar text.
- **Ta bort gamla transkriptioner** tar automatiskt bort poster som är äldre än det konfigurerade antalet dagar.
- Individuella historikposter och konversationspassager kan raderas från sina respektive vyer.

Radering kan vara permanent. Håll en säkerhetskopia innan du tar bort ljud eller flyttar data om historiken är viktig.

## Vägledning för nätverkssäkerhet

- Håll mobila enheter och medföljande klienttjänster inaktiverade när de inte används.
- Behandla ihopparnings- och QR-kodadresser som hemligheter eftersom de innehåller åtkomsttokens.
- Föredrar ett pålitligt lokalt nätverk; använd ett valfritt lösenord för delad runtime-åtkomst.
- Installera endast det mobila CA-certifikatet som genererats av din egen dator och ta bort det när det inte längre behövs.
- Håll Voice2Win-versionerna anpassade över delade runtime-datorer.


