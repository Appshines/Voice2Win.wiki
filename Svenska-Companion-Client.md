# Companion Client

> **Utvecklare förhandsgranskning:** Klientanslutningar visas endast i Voice2Win utvecklarläge. Den nuvarande kompletterande implementeringen är en Windows-klient.

Den kompletterande klienten låter en annan dator i samma lokala nätverk tillhandahålla sina mikrofon- och tangentbordsgenvägar till en Voice2Win-skrivbordsvärd. Det skiljer sig från fjärrkontrollen till telefonens webbläsare: det är en fristående skrivbordsapplikation avsedd för en andra dator.

Det finns inget molnrelä. Båda datorerna måste vara i samma lokala nätverk.

## Konfigurera Voice2Win-värden

1. Aktivera utvecklarläget så att **Inställningar → Klientanslutningar** är synligt.
2. Aktivera **Tillåt klientanslutningar**.
3. Välj nätverkskortet som når klientdatorn.
4. Välj lyssningsport.
5. Kopiera den genererade token-skyddade anslutnings-URL.

Värden kör den här tjänsten på en dedikerad port separat från telefonens fjärrkontrollserver. Anslutna klienter visas i statuslistan med sina tillgängliga funktioner.

## Konfigurera klientdatorn

1. Starta Voice2Win Client.
2. Klistra in `v2wclient://...` Connection URL från värden.
3. Aktivera åtminstone **Överför mikrofon** eller **Skicka kortkommandon till värddatorn**.
4. För mikrofonöverföring, välj den lokala mikrofonen och bekräfta aktiviteten på mikrofonnivåmätaren.
5. Välj **Anslut**.

När den är ansluten kan klienten vänta på att värden ska välja sin mikrofon. På värden väljer du posten som är uppkallad efter fjärrdatorn och mikrofonen i listan **Inspelningsenhet**.

## Klientinställningar

- **Anslut automatiskt** återansluter till den sparade adressen vid start.
- **Start minimerad** håller klienten ur vägen efter lansering.
- **Överför mikrofon** streamar den valda mikrofonen till värden.
- **Skicka kortkommandon till värddator** möjliggör lokal vidarebefordran av genvägar.
- **Uppdatera enheter** laddar om den lokala mikrofonlistan.

Den senaste adressen, mikrofonen, startalternativ, möjligheter, genvägar, annonserade värdåtgärder och fönsterposition lagras lokalt på klienten.

## Vidarebefordra lokala kortkommandon

Värden annonserar tillgängliga åtgärder efter anslutning. De kan inkludera tal till text, röstkommando och aktiverade anpassade AI-prompter.

1. Aktivera vidarebefordran av genvägar.
2. Välj en värdåtgärd.
3. Välj **Spela in kortkommando** och tryck på önskad lokala kombination.
4. Upprepa för ytterligare åtgärder. Ta bort en post med dess raderingsknapp.

Klientens genväg behöver inte matcha genvägen som konfigurerats på värden. Om du trycker på den utlöses den valda värdåtgärden i inspelningsläget som är konfigurerat på värden.

## Säkerhet och begränsningar

- Kopplingsadressen innehåller en åtkomsttoken; dela den endast med den avsedda klientdatorn.
- Ljud och åtgärder skickas över det lokala nätverket. Använd ett pålitligt nätverk.
- Värden strömmar endast ljud från klienten som för närvarande är vald som inspelningsenhet.
- Om värdadressen ändras, generera eller kopiera en aktuell anslutningsadress och återanslut.
- Endast Windows-specifik mikrofoninfångning och enhetsuppräkning är för närvarande implementerade för den medföljande klienten.


