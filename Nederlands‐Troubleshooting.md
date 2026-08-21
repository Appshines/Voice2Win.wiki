# Problemen oplossen

## Een model kan niet worden gedownload

- Controleer internettoegang en beschikbare schijfruimte.
- Houd Voice2Win open totdat de download is voltooid.
- Kies een andere modelopslagmap of de alternatieve AI-modelmap wanneer de huidige schijf vol is.
- Verwijder een onvolledig model in **Modellen beheren** en probeer het opnieuw.

## Een model wordt niet geladen of de computer wordt traag

- Kies een kleiner of sterker gekwantiseerd model.
- Controleer de gecombineerde geheugenvereiste van spraakherkenning en AI Enhancement.
- Wijs één werklast toe aan de hoofdprocessor en de andere aan de grafische kaart.
- Update het grafische stuurprogramma zodat Vulkan of DirectML beschikbaar is.
- Als een externe server is geselecteerd, controleer dan het adres, de poort, de modelnaam en de verbindingsstatus.

## De microfoon ontbreekt of is stil

- Bevestig de microfoontoestemming van het besturingssysteem voor Voice2Win.
- Selecteer opnieuw het beoogde opnameapparaat en spreek terwijl u naar de niveau-indicator kijkt.
- Zorg ervoor dat de microfoon niet is gedempt in het besturingssysteem of op het apparaat.
- Sluit een verwijderde Universal Serial Bus (USB)-microfoon opnieuw aan en wacht op automatische herinitialisatie.
- Als er geen lokale microfoon aanwezig is, gebruik dan de [Afstandsbediening voor mobiel apparaat](https://github.com/Appshines/Voice2Win/wiki/Nederlands-Mobile-Device-Remote-Control) of een [Companion Client](https://github.com/Appshines/Voice2Win/wiki/Nederlands-Companion-Client).

## Tekst is niet ingevoegd

- Plaats de cursor in een bewerkbaar veld voordat u de opname start.
- Als de doeltoepassing op Windows met verhoogde rechten draait, voer dan ook Voice2Win verhoogd uit. De autostartoptie Taakplanner kan dit automatisch doen.
- Probeer eerst het Klembord in te voegen en daarna Unicode of Scancode.
- Verhoog **Toetsenbordsimulatievertraging** wanneer tekens ontbreken of niet in de juiste volgorde staan.
- Probeer voor externe desktop- en terminaltools een andere plaksnelkoppeling of scancodemodus.
- Wijzig het actieve venster of de cursorpositie niet terwijl de transcriptie of AI-vervanging actief is.

## Het invoegen van het klembord verandert of verliest de inhoud van het klembord

- Houd **Herstel vorig klembord** ingeschakeld.
- Verhoog **Wachttijd vóór invoeging** als het doel oude inhoud plakt.
- Verhoog de **Wachttijd voordat u herstelt** als het doel niets of onvolledige tekst plakt.
- Andere toepassingen voor klembordbewaking kunnen de tijdelijke inhoud zien tijdens het invoegen; gebruik Unicode of Scan Code als dit onaanvaardbaar is.

## Herkenning zegt: "Geen spraak gedetecteerd"

- Spreek dichter bij de microfoon en verminder achtergrondgeluiden.
- Lagere **Spraakdetectiegevoeligheid**, zodat zachtere spraak wordt geaccepteerd.
- Reduceer **Opruimstart opname** als zeer korte opnames hun eerste woord verliezen.
- Selecteer de juiste vaste transcriptietaal.
- Voeg belangrijke namen en domeintermen toe onder **Aangepaste specialistische termen en namen**.

## Algemene snelkoppelingen werken niet

- Zorg ervoor dat de snelkoppeling is gedefinieerd en niet is toegewezen aan een andere Voice2Win-actie.
- Controleer of gespreksopname actief is; het schakelt tijdelijk andere snelkoppelingen uit.
- Sommige door het systeem gereserveerde combinaties kunnen niet betrouwbaar worden vastgelegd; kies een andere combinatie.
- Gebruik op Linux een X11-sessie. Pure Wayland-sessies kunnen de mondiale sleutelstatus en tekstinjectie blokkeren.
- In een macOS-build in een sandbox kunnen beperkingen van het besturingssysteem functies verbergen die wereldwijde automatisering vereisen.

## Realtime transcriptie is niet beschikbaar

- Bloktranscriptie vereist dat de belangrijkste audiowerklast gebruikmaakt van geschikte grafische kaartversnelling en voldoende grafisch geheugen.
- Streamtranscriptie vereist een ondersteunde taal en een afzonderlijke modeldownload.
- Op Windows moet DirectML beschikbaar zijn voor transcriptie van grafische kaartstreams; selecteer de hoofdprocessor als dit niet het geval is.
- Gebruik **Restore Defaults** na agressieve afstemming van blokparameters.

## Kunstmatige intelligentie (AI) verwerken en vervangen werkt niet

- Schakel AI-verbetering in en download of selecteer een werkend model.
- Selecteer bewerkbare tekst voordat u op de vervangende snelkoppeling drukt.
- Controleer of het doel normale snelkoppelingen voor kopiëren en plakken ondersteunt.
- Houd de selectie en de cursor ongewijzigd totdat de vervanging is voltooid.
- Maak de gesproken instructie langer dan de geconfigureerde minimale transcriptielengte.

## Mobiel apparaat kan geen verbinding maken

- Scan de huidige QR-code opnieuw; een roterende beveiligingslink verandert na opnieuw opstarten.
- Zet in de lokale modus beide apparaten op dezelfde wifi en schakel tijdelijk mobiele data uit.
- Kies de juiste netwerkadapter en open de firewallpoort wanneer daarom wordt gevraagd.
- Voor gebruik van de telefoonmicrofoon installeert en vertrouwt u het gegenereerde CA-certificaat, opent u het beveiligde adres opnieuw en staat u toegang tot de browsermicrofoon toe.
- Controleer in de Tailscale Funnel-modus de Tailscale-installatie, aanmelding, Funnel-goedkeuring en internettoegang op beide apparaten.
- Gebruik **Verbinding opnieuw opbouwen** in het verbindingshulppaneel.

## Companion-client kan geen verbinding maken

- Bevestig dat clientverbindingen zijn ingeschakeld op de host.
- Kopieer een nieuw, met token beveiligd verbindingsadres.
- Controleer of de geselecteerde hostadapter en client zich op hetzelfde netwerk bevinden.
- Laat de geconfigureerde poort door de hostfirewall.
- Schakel minimaal microfoon- of snelkoppelingsoverdracht in de client in.

## Zit je nog steeds vast?

Verzamel de exacte status of fouttekst, Voice2Win-versie, besturingssysteem, geselecteerd model en relevante hardwaretoewijzing en open vervolgens een [GitHub-probleem] (https://github.com/Appshines/Voice2Win/issues). Voeg geen privé-opnamen, toegangstokens, wachtwoorden of volledige logbestanden toe zonder deze eerst te bekijken.


