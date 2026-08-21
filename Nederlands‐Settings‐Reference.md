# Instellingenreferentie

Open Instellingen met de tandwielknop. **OK** valideert en slaat wijzigingen op; **Annuleren** negeert de wijzigingen die in het dialoogvenster zijn aangebracht. Sommige wijzigingen herladen modellen of herstarten netwerkservices op de achtergrond.

## Audiotranscriptie

### Taal en invoeging

- **Transcriptietaal** — belangrijkste gesproken taal en uitvoertaal. Een vaste keuze is normaal gesproken betrouwbaarder dan Automatisch.
- **Toetsenbordsimulatievertraging** — 0-50 milliseconden tussen gesimuleerde toetsgebeurtenissen; verhoog het wanneer een doeltoepassing tekens verliest of opnieuw rangschikt.
- **Toetsenbordsimulatie** — Klembord, Unicode of Scancode. Klembord is de Windows-standaard; Unicode is de standaard voor macOS en Linux.
- **Wachttijd vóór invoegen** — vertraging van klembordstabilisatie, 0-2000 milliseconden; standaard 40.
- **Toetsencombinatie plakken** — selecteert de snelkoppeling voor plakken. Alternatieven kunnen externe desktop- of terminaltoepassingen helpen.
- **Verzamel AI-uitvoer en voeg deze in één stap in** — voorkomt gedeeltelijke invoeging terwijl AI-tekst nog binnenkomt; standaard uitgeschakeld.
- **Vorige klembord herstellen** — herstelt het klembord na het plakken; standaard ingeschakeld.
- **Wachttijd vóór herstel** — standaard 120 milliseconden.
- **Gebruik klembord voor problematische doeltoepassingen** — geeft automatisch de voorkeur aan het robuuste klembordpad voor bekende moeilijke doelen; standaard ingeschakeld.

### Dictaatopmaak

- Converteer gesproken interpunctie.
- Verwijder één volgpunt.
- Maak de eerste letter een kleine letter.
- Verbind opeenvolgende dictaten in dezelfde applicatie.

### Opname

- **Gevoeligheid van spraakdetectie** — 0–100 procent; lagere waarden detecteren zachtere spraak. Standaard 35 procent.
- **Start opname opschonen** — negeert de eerste 0-500 milliseconden om toets- en bedieningsgeluiden te verwijderen. Standaard 250 milliseconden.
- **Audio-opname automatisch normaliseren** — standaard ingeschakeld, doelniveau 85 procent.
- **Opnames opslaan als WAV-bestanden (Waveform Audio File Format)** — standaard ingeschakeld; vereist voor afspelen en hertranscriptie.
- **Bestaande WAV-bestanden verwijderen** — verwijdert opgeslagen audio maar behoudt transcriptietekst.
- **Aangepaste specialistische termen en namen**: begeleidt Whisper naar ongebruikelijke spellingen, namen en domeintermen.

## Toetscombinatie

- Selecteer Hold-, Latch- of Hybride dubbeltik-opnamegedrag.
- Demp de algemene audio-uitvoer terwijl een snelkoppeling wordt ingedrukt; standaard ingeschakeld.
- Definieer afzonderlijke snelkoppelingen voor Spraak naar Tekst en Spraakopdrachten.
- Schakel start- en stopsignalen onafhankelijk in voor elke snelkoppeling.
- Kies een ingebouwd of aangepast signaal en pas de duur en het volume aan.
- Dubbele globale snelkoppelingen worden afgewezen, zodat twee acties niet met elkaar kunnen concurreren.

## Algemeen

### Weergave

- **Taal** wijzigt de taal van de gebruikersinterface.
- **Gebruik donker thema** schakelt tussen lichte en donkere weergave.
- **Opname-indicatorstijl** — Eenvoudig niveau, golf, golfbalken, golfniveau of spectrum.
- **Kleurenschema** — Koraal, Oceaan, Paars, Smaragd, Zonsondergang, Lucht, Roos, Munt, Amber of Leisteen.
- **Positie en grootte** — boven, midden of onder, gecombineerd met klein, middel of groot.

### Toepassingsgedrag

- **Automatische start** — platformspecifiek. Windows biedt uitgeschakeld, een vertraagde start van Explorer/register, Taakplanner of de aanmeldingsinstelling voor de verpakte app. Linux gebruikt de freedesktop.org XDG autostart-standaard; macOS gebruikt een inlogitem.
- **Begin altijd met verhoogde rechten** — Windows Task Scheduler-optie voor het invoegen van tekst in toepassingen die ook verhoogde bevoegdheden hebben.
- **Meldingsvenster weergeven om tekstinvoer toe te staan ​​bij automatisch starten** — helpt bij het beveiligingsgedrag van Windows.
- **Toon opstartscherm tijdens het laden van modellen** — toont de opstartvoortgang bij automatisch starten.
- **Speel geluid af wanneer het model is geladen** — standaard ingeschakeld; kies geluid, duur en volume.
- **Programma minimaliseren bij afsluiten** — standaard ingeschakeld.
- **Automatisch controleren op updates** — standaard ingeschakeld.

Op Linux geeft de status **Algemene sneltoetsen en tekstinvoeging** aan of de huidige X11- of Wayland-sessie invoerautomatisering ondersteunt.

### Opslaglocaties

- **Bewaar transcripties in**: dagelijkse tekst en optionele WAV-geschiedenis.
- **Oude transcripties verwijderen / Maximale leeftijd in dagen** — verwijdert automatisch de geschiedenis die ouder is dan de geconfigureerde leeftijd; standaard uitgeschakeld.
- **Modellen opslaan in**: hoofdtranscriptie en opslag van streammodellen.
- **Maak of verplaats alle applicatiegegevens onder mijn gebruikersmap** — verplaatst instellingen, logs, modellen en geschiedenis naar een geselecteerde root die eigendom is van de gebruiker. De verplaatsing vindt plaats tijdens het opnieuw opstarten.

## Realtime transcriptie

- Schakel voorlopige tekst in of uit tijdens het opnemen.
- Kies Transcriptie blokkeren of Transcriptie streamen.
- Beperk de hoogte van de tekstweergave tot 10-90 procent van de schermhoogte; standaard 50 procent.
- Configureer waarden voor blokvenster, hop, overlap, stabiliteit, stilte en zinsherstel.
- Configureer de runtime van de stream, het snelle of nauwkeurige model, het venster voor zinsverfijning en in de cache opgeslagen streammodellen.

Zie [Real-time transcriptie](https://github.com/Appshines/Voice2Win/wiki/Nederlands-Real-Time-Transcription) voor gedetailleerde effecten en standaardinstellingen.

## AI-modellen

- Selecteer Whisper of Parkiet en een gedownload model.
- Beheer downloads voor elke transcriptie-engine.
- Wijs audiotranscriptie en AI-verbetering toe aan de hoofdprocessor, een grafische kaart, een AI-server of een andere Voice2Win-computer.
- Voeg Ollama- en LM Studio-profielen toe en ontdek servers op het lokale IPv4-netwerk.
- Deel de lokale runtime met andere Voice2Win-instanties met behulp van een poort en optioneel wachtwoord.
- Configureer de AI-contextgrootte, maximale tokens, temperatuur, minimale transcriptielengte, systeemprompt en alternatieve modelopslag.

Zie [AI-modellen en hardware](https://github.com/Appshines/Voice2Win/wiki/Nederlands-AI-Models-and-Hardware) en [AI-verbetering](https://github.com/Appshines/Voice2Win/wiki/Nederlands-AI-Enhancement).

## Gesprek opnemen

- Kies en beheer het sprekerherkenningsmodel.
- Stel de gevoeligheid van de luidsprekerscheiding in van Laag naar Zeer hoog.
- Stel de spraakdetectiegevoeligheid in van 0-100 procent.

## Clientverbindingen

Dit tabblad is alleen zichtbaar in de ontwikkelaarsmodus. Het bestuurt de afzonderlijke netwerkserver die wordt gebruikt door de Windows Companion-client:

- Clientverbindingen toestaan.
- Kies poort en netwerkadapter.
- Kopieer het met token beveiligde verbindingsadres.
- Bekijk verbonden clients en of elke client een microfoon, sneltoetsen of beide biedt.

Zie [Companion-client](https://github.com/Appshines/Voice2Win/wiki/Nederlands-Companion-Client).


