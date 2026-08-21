# Aan de slag

## Installatie

### Ramen

Installeer Voice2Win vanuit de [Microsoft Store] (https://apps.microsoft.com/). De Store-versie ontvangt updates via het normale Microsoft Store-updatemechanisme.

### macOS

Download de nieuwste Apple Silicon-schijfkopie van [GitHub Releases] (https://github.com/Appshines/Voice2Win/releases). De bestandsnaam volgt het patroon `Voice2Win_macOS_x.y.z_arm64.dmg`.

###Linux

Download het pakket dat overeenkomt met uw distributie van [GitHub Releases] (https://github.com/Appshines/Voice2Win/releases):

| Pakket | Gebruik het voor |
| --- | --- |
| AppAfbeelding | De meeste distributies; geen installatie vereist |
| `.deb` | Debian, Ubuntu en Linux Mint |
| `.rpm` | Fedora en openSUSE |
| `.tar.gz` | Generiek archief voor andere distributies |

Maak voor de AppImage het bestand uitvoerbaar voordat u het start:

```bash
chmod +x Voice2Win_Linux_*.AppImage
./Voice2Win_Linux_*.AppImage
```

Linux werkt het beste in een X11-desktopsessie. In een pure Wayland-sessie zijn algemene sneltoetsen en automatische tekstinvoeging mogelijk niet beschikbaar. PulseAudio of PipeWire met `pipewire-pulse` is vereist voor microfooningang.

## Eerste installatiewizard

De installatiewizard bereidt de toepassing voor in een paar begeleide stappen:

1. **Selecteer Microfoon** — spreek normaal en kijk naar de niveaumeters. Voice2Win stelt de microfoon voor met het sterkste gedetecteerde signaal, maar u kunt een ander apparaat kiezen.
2. **Selecteer transcriptietaal** — kies de taal die u voornamelijk spreekt en die u als uitvoer wilt gebruiken. Veelvoorkomende buitenlandse woorden worden meestal automatisch verwerkt. Automatische taaldetectie is beschikbaar, maar een vaste taal geeft normaal gesproken meer voorspelbare resultaten.
3. **Kies wanneer tekst verschijnt** — selecteer realtime transcriptie voor eerdere voorlopige tekst, of transcriptie na opname voor de meest eenvoudige en nauwkeurige workflow.
4. **Selecteer audiofeedback** — bepaal of andere audio moet worden gedempt terwijl een snelkoppeling wordt vastgehouden en of start- en stopsignalen moeten worden afgespeeld.
5. **Hardware beoordelen**: de wizard toont de hoofdprocessor, het geheugen, de grafische kaarten en het grafische geheugen die zijn gedetecteerd.
6. **Automatische modelselectie** — Voice2Win kiest geschikte modellen voor de hardware en geselecteerde opties, downloadt ze en activeert ze.

Modellen kunnen groot zijn. Houd de aanvraag open totdat bij elke voorbereidingsstap wordt gemeld dat deze is voltooid. Voor het downloaden van modellen is internettoegang vereist; latere spraakherkenning en lokale AI-verwerking niet.

## Je eerste dictaat

1. Open de doeltoepassing en plaats de tekstcursor op de plek waar het dictaat moet verschijnen.
2. Houd de geconfigureerde spraak-naar-tekst-sneltoets ingedrukt.
3. Spreek duidelijk op een normaal volume.
4. Laat de snelkoppeling los. Voice2Win transcribeert de opname en voegt het resultaat in op de opgeslagen cursorpositie.

Als u de vergrendelingsmodus hebt geselecteerd, drukt u kort op de snelkoppeling om de opname te starten en drukt u er nogmaals op om te stoppen. Zie [Spraak naar tekst](https://github.com/Appshines/Voice2Win/wiki/Nederlands-Speech-to-Text) voor alle opnamemodi.

## Hoofdvenster in één oogopslag

- **Opnameapparaat** selecteert een lokale microfoon, een verbonden mobiel apparaat of een verbonden begeleidende client.
- **Huidig ​​model** selecteert het gedownloade model voor de actieve transcriptie-engine.
- **Transcriptietaal** bepaalt de belangrijkste gesproken en uitgevoerde taal.
- De tabbladen openen Spraak naar tekst, Gesprek opnemen, Spraakopdracht, AI-verbetering en Mobiel apparaat verbinden.
- Met de toverstafknop wordt de installatiewizard opnieuw gestart.
- Met de versnellingsknop wordt Instellingen geopend.

## Aanbevolen initiële keuzes

- Behoud de standaard automatische modelselectie, tenzij u de geheugen- en snelheidsafwegingen al kent.
- Kies een vaste transcriptietaal.
- Begin met de standaard snelkoppelingsmodus voor vasthouden om op te nemen.
- Houd audionormalisatie en opschoning van startgeluiden ingeschakeld.
- Behoud het invoegen van het klembord in Windows, tenzij een doeltoepassing er een specifiek probleem mee heeft.

Volgende: [Spraak naar tekst](https://github.com/Appshines/Voice2Win/wiki/Nederlands-Speech-to-Text).


