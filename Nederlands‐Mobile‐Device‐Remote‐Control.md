# Afstandsbediening voor mobiel apparaat

Het tabblad **Mobiel apparaat verbinden** creëert een browsergebaseerde afstandsbediening. Scan de Quick Response (QR)-code met een telefoon of tablet. Er is geen mobiele Voice2Win-app vereist.

De externe pagina kan:

- Activeer spraak naar tekst in de wacht- of grendelmodus.
- Activeer spraakopdrachten en geef de geconfigureerde opdrachtenlijst weer.
- Gebruik de geselecteerde microfoon van de computer.
- Optioneel audio van het mobiele apparaat vastleggen en aanbieden als de actieve Voice2Win-opnamebron.

## Verbindingstypen

### Lokaal netwerk

De telefoon en computer moeten zich op hetzelfde lokale netwerk bevinden. Deze modus biedt een lage latentie en houdt de verbinding binnen uw netwerk.

1. Schakel **Externe verbinding toestaan** in.
2. Selecteer een netwerkadapter of laat Voice2Win automatisch kiezen.
3. Als u hierom wordt gevraagd in Windows, gebruikt u **Open Firewall-poorten** eenmalig met verhoogde rechten.
4. Scan de QR-code of open het weergegeven adres op het mobiele apparaat.

Als de computer meerdere netwerkadapters heeft, kies dan degene die hetzelfde lokale netwerk heeft als de telefoon. **Gebruik deze netwerkadapter permanent** behoudt die keuze.

### Internet met Tailscale Funnel

Deze modus publiceert een gecodeerd Hypertext Transfer Protocol Secure (HTTPS)-adres via Tailscale Funnel, zodat de externe pagina vanaf een ander netwerk kan worden bereikt.

Vereisten:

- Installeer Tailscale op de Voice2Win-computer.
- Log in op een gratis Tailscale-account en koppel deze.
- Keur de trechter goed op de Tailscale-beheerpagina wanneer daarom wordt gevraagd.
- Wacht tot het openbare adres beschikbaar komt; de eerste publicatie kan enkele minuten duren.

De toegang wordt beschermd door de beveiligingslink die is ingebed in de QR-code. Verkeer maakt gebruik van de infrastructuur van Tailscale, dus deze modus is niet alleen lokaal en vereist vertrouwen in Tailscale.

## Linkbeveiliging

- **Regenereer de QR-code en link bij elke start** geeft elke run een nieuw toegangstoken. Opgeslagen links werken niet meer na opnieuw opstarten.
- Met **statische QR-code en link** kunt u een bladwijzer maken voor de externe pagina, maar iedereen die de link verkrijgt, kan deze opnieuw gebruiken totdat de beveiligingsinstelling verandert.

Behandel het volledige adres als een wachtwoord. Plaats of deel het niet openbaar.

## Gebruik de mobiele microfoon op het lokale netwerk

Webbrowsers staan microfoonopname alleen toe in een veilige context. Voor een cloudvrije lokale verbinding creëert Voice2Win zijn eigen lokale Certificate Authority (CA)-certificaat en HTTPS-certificaat.

1. Schakel de gecodeerde lokale verbinding in.
2. Open of scan het afzonderlijke certificaatinstallatieadres.
3. Installeer het gegenereerde CA-certificaat op de telefoon en markeer dit expliciet als vertrouwd.
4. Scan de QR-code van de hoofdverbinding opnieuw.
5. Sta microfoontoegang toe wanneer de browser daarom vraagt.
6. Schakel **Audio vastleggen via het mobiele apparaat** in en selecteer het mobiele apparaat in de lijst met opnameapparaten van Voice2Win.

Er kan slechts één mobiel apparaat tegelijk audio leveren. De externe pagina meldt wanneer een ander apparaat al eigenaar is van de audioverbinding.

Door een CA-certificaat te installeren, krijgt de certificeringsinstantie vertrouwen op het apparaat. Installeer alleen het certificaat dat is gegenereerd door uw eigen Voice2Win-computer en verwijder deze wanneer u de functie niet langer gebruikt.

## Problemen met de verbinding oplossen

1. Sluit de externe pagina en scan de huidige QR-code opnieuw.
2. Gebruik **Rebuild Connection** in het helppaneel.
3. Controleer in de lokale modus of beide apparaten dezelfde Wi-Fi gebruiken en schakel mobiele data tijdelijk uit voor de test.
4. Vernieuw de netwerkadapterlijst en probeer de adapter met het actieve lokale adres van de computer.
5. Controleer in de trechtermodus de internettoegang op beide apparaten, de Tailscale-aanmelding, de trechtergoedkeuring en de openbare [Tailscale-statuspagina] (https://status.tailscale.com/).

Meer algemene oplossingen: [Problemen oplossen](https://github.com/Appshines/Voice2Win/wiki/Nederlands-Troubleshooting).


