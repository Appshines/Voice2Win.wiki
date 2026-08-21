# Spraak naar tekst

Spraak naar tekst is de normale dicteerworkflow. Voice2Win neemt op terwijl de globale snelkoppeling actief is, transcribeert de audio lokaal, verbetert optioneel het resultaat met lokale AI en voegt de uiteindelijke tekst in de applicatie in die actief was toen de opname begon.

## Opnamemodi

De modus wordt gedeeld door de snelkoppelingen Spraak naar Tekst en Spraakopdrachten.

| Modus | Hoe het werkt |
| --- | --- |
| Houd | Houd de snelkoppeling ingedrukt terwijl u spreekt. Als u het vrijgeeft, wordt de opname beëindigd en wordt de transcriptie gestart. |
| Vergrendeling | Druk één keer in en laat los om te beginnen en spreken, en druk vervolgens nogmaals op en laat los om te stoppen. |
| Hybride dubbeltikken | Houd normaal ingedrukt of druk twee keer kort op de sneltoets om naar de vergrendelingsmodus te gaan. Druk nogmaals om een ​​vergrendelde opname te stoppen. |

De modus wordt geselecteerd onder **Instellingen → Toetsencombinatie**.

## Normale werkstroom

1. Schakel over naar de doeltoepassing en plaats de cursor.
2. Start de opname met de geconfigureerde snelkoppeling.
3. Spreek op natuurlijke wijze. De opname-indicator op het scherm bevestigt dat Voice2Win luistert.
4. Beëindig de opname. Afhankelijk van uw instellingen is het mogelijk dat er al voorlopige tekst zichtbaar is.
5. Voice2Win transcribeert, formatteert, verbetert optioneel en voegt het resultaat in.

Druk op `Escape` wanneer een transcriptie of AI-bewerking ongewoon lang duurt en de annuleringshint zichtbaar is.

## Taalkeuze en specialistische termen

Selecteer de taal die u voornamelijk spreekt en waarin de tekst geschreven moet worden. Dit blijft de juiste keuze, zelfs als het dictaat veel voorkomende vreemde woorden bevat. Automatische detectie kan handig zijn voor vaak veranderende talen, maar een vaste taal is meestal betrouwbaarder.

Gebruik **Aangepaste specialistische termen en namen** in **Instellingen → Audiotranscriptie** om namen, afkortingen, producttermen of ongebruikelijke spellingen toe te voegen. Deze gegevens begeleiden Whisper-herkenning; het zijn geen automatische tekstvervangingen.

## Dictaatopmaak

De instellingen voor audiotranscriptie kunnen de volgende opmaak toepassen vóór het invoegen:

- **Gesproken interpunctie omzetten** converteert woorden zoals “punt”, “komma” en “nieuwe regel” naar interpunctie. Duitse en Engelse commando's worden tegelijkertijd herkend.
- **Verwijder punt aan einde van tekst** is handig voor zoekvakken en korte formuliervelden.
- **Kleine eerste letter** helpt bij het voortzetten van een zin bij de cursor.
- **Verbind opeenvolgende dictaten** past voorloopspaties en hoofdlettergebruik aan op basis van de vorige invoeging in dezelfde toepassing.

## Transcriptiegeschiedenis

Voice2Win slaat een dagelijkse geschiedenis op het apparaat op. U kunt:

- Blader door een andere dag en zoek naar de vermeldingen van die dag.
- Kopieer een item of toon de volledige samengevoegde tekst.
- Speel de opname af wanneer het overeenkomstige WAV-bestand (Waveform Audio File Format) is opgeslagen.
- Transcribeer opnieuw met het huidige model en vervang het item of maak een nieuw item.
- Verwijder individuele vermeldingen.

Opnames in de buurt kunnen worden weergegeven als een samengevoegde groep. Het opslaan van WAV-opnamen maakt afspelen en opnieuw transcriberen mogelijk, maar gebruikt meer schijfruimte. Als u de WAV-bestanden verwijdert, blijft de tekst behouden, terwijl het afspelen en opnieuw transcriberen van die opnames permanent wordt verwijderd.

## Tekstinvoegmodi

Voice2Win ondersteunt drie invoegmethoden:

- **Klembord** — snel en betrouwbaar voor lange tekst en speciale tekens. Voice2Win vervangt tijdelijk het klembord en herstelt normaal gesproken de vorige inhoud.
- **Unicode** — onafhankelijk van de toetsenbordindeling en de standaard op macOS en Linux, maar sommige Windows-applicaties verwerken gesimuleerde Unicode niet betrouwbaar.
- **Scancode** — lijkt op fysieke toetsenbordinvoer en kan helpen bij moeilijke Windows-toepassingen, maar is afhankelijk van de actieve toetsenbordindeling.

Als er tekens ontbreken, verhoogt u de **Toetsenbordsimulatievertraging**. Externe bureaubladtoepassingen hebben mogelijk scancodes, Unicode of een alternatieve snelkoppeling voor plakken op het klembord nodig. Zie [Problemen oplossen](https://github.com/Appshines/Voice2Win/wiki/Nederlands-Troubleshooting).

## Opname-indicator en geluidsfeedback

De opname-indicator blijft zichtbaar boven andere applicaties en kan verschillende visualisatiestijlen, kleuren, posities en formaten gebruiken. Start- en stopgeluiden kunnen afzonderlijk worden ingeschakeld voor Spraak-naar-Tekst en Spraakopdracht, met individuele geluids-, duur- en volume-instellingen. Aangepaste synthetische geluidsvoorinstellingen worden ook ondersteund.

Voor tekst die moet verschijnen terwijl u spreekt, gaat u verder met [Realtime transcriptie](https://github.com/Appshines/Voice2Win/wiki/Nederlands-Real-Time-Transcription).


