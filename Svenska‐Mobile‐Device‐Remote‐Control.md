# Fjärrkontroll för mobil enhet

Fliken **Anslut mobil enhet** skapar en webbläsarbaserad fjärrkontroll. Skanna dess Quick Response-kod (QR) med en telefon eller surfplatta. Ingen Voice2Win-mobilapp krävs.

Fjärrsidan kan:

- Utlösa tal till text i håll- eller låsläge.
- Utlösa röstkommando och visa den konfigurerade kommandolistan.
- Använd datorns valda mikrofon.
- Valfritt fånga ljud från den mobila enheten och erbjuda den som den aktiva Voice2Win-inspelningskällan.

## Anslutningstyper

### Lokalt nätverk

Telefonen och datorn måste vara i samma lokala nätverk. Detta läge erbjuder låg latens och håller anslutningen inom ditt nätverk.

1. Aktivera **Tillåt fjärranslutning**.
2. Välj en nätverksadapter eller låt Voice2Win välja automatiskt.
3. Om du uppmanas till det i Windows, använd **Öppna brandväggsportar** en gång med förhöjda rättigheter.
4. Skanna QR-koden eller öppna adressen som visas på den mobila enheten.

Om datorn har flera nätverkskort, välj den som har samma lokala nätverk som telefonen. **Använd denna nätverksadapter permanent** behåller det valet.

### Internet med Tailscale Funnel

Det här läget publicerar en krypterad HTTPS-adress (Hypertext Transfer Protocol Secure) via Tailscale Funnel så att fjärrsidan kan nås från ett annat nätverk.

Krav:

- Installera Tailscale på Voice2Win-datorn.
- Logga in på ett gratis Tailscale-konto och anslut det.
- Godkänn Funnel på sidan för Tailscale-administration när så begärs.
- Vänta tills den allmänna adressen blir tillgänglig; den första publiceringen kan ta flera minuter.

Åtkomsten skyddas av säkerhetslänken inbäddad i QR-koden. Trafik använder Tailscale-infrastruktur, så det här läget är inte endast lokalt och kräver pålitlig Tailscale.

## Länksäkerhet

- **Regenerera QR-kod och länk vid varje start** ger varje körning en ny åtkomsttoken. Sparade länkar slutar fungera efter omstart.
- **Statisk QR-kod och länk** låter dig bokmärka fjärrsidan men alla som får länken kan återanvända den tills säkerhetsinställningarna ändras.

Behandla hela adressen som ett lösenord. Lägg inte upp eller dela det offentligt.

## Använd mobilmikrofonen på det lokala nätverket

Webbläsare tillåter mikrofonfångning endast i ett säkert sammanhang. För en molnfri lokal anslutning skapar Voice2Win sitt eget lokala Certificate Authority (CA)-certifikat och HTTPS-certifikat.

1. Aktivera den krypterade lokala anslutningen.
2. Öppna eller skanna den separata certifikatinstallationsadressen.
3. Installera det genererade CA-certifikatet på telefonen och markera det uttryckligen som tillförlitligt.
4. Skanna QR-koden för huvudanslutningen igen.
5. Tillåt mikrofonåtkomst när webbläsaren frågar.
6. Aktivera **Fånga ljud via den mobila enheten** och välj den mobila enheten i Voice2Wins inspelningsenhetslista.

Endast en mobil enhet kan tillhandahålla ljud åt gången. Fjärrsidan rapporterar när en annan enhet redan äger ljudanslutningen.

Att installera ett CA-certifikat ger den certifikatutfärdaren förtroende för enheten. Installera endast certifikatet som genererats av din egen Voice2Win-dator och ta bort det när du inte längre använder funktionen.

## Felsökning av anslutningen

1. Stäng fjärrsidan och skanna den aktuella QR-koden igen.
2. Använd **Rebuild Connection** i hjälppanelen.
3. I lokalt läge kontrollerar du att båda enheterna använder samma Wi-Fi och inaktiverar tillfälligt mobildata för testet.
4. Uppdatera nätverksadapterlistan och prova adaptern med datorns aktiva lokala adress.
5. I trattläge, verifiera internetåtkomst på båda enheterna, Tailscale-inloggning, trattgodkännande och den offentliga [Tailscale status page](https://status.tailscale.com/).

Mer allmänna korrigeringar: [Felsökning](https://github.com/Appshines/Voice2Win/wiki/Svenska-Troubleshooting).


