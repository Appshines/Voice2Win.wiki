# Realtime transcriptie

Realtime transcriptie toont herkende tekst onder de opname-indicator terwijl een opname nog bezig is. Schakel het in onder **Instellingen → Realtime transcriptie** en kies vervolgens precies één modus.

## Transcriptie blokkeren

Bloktranscriptie hergebruikt het geselecteerde hoofdmodel Whisper of Parakeet. Tijdens de opname transcribeert het overlappende audiovensters, voegt het herkende woorden samen aan de hand van hun tijdstempels en behandelt tekst als stabiel nadat deze consistent is gebleven. Wanneer de opname eindigt, voegt Voice2Win de ontbrekende staart toe of voert een volledige fallback-transcriptie uit als er gaten worden gedetecteerd.

Voordelen:

- Gebruikt hetzelfde hoofdtranscriptiemodel en dezelfde taalselectie als de uiteindelijke transcriptie.
- Maakt lange dictaten eerder bruikbaar zonder een aparte streaming-herkenner te laden.
- Kan extra verschoven controles rond zinsgrenzen uitvoeren om eerdere blokresultaten te herstellen.

Vereisten en afwegingen:

- Bedoeld voor versnelling van de grafische kaart en mogelijk niet beschikbaar wanneer audiotranscriptie is toegewezen aan de hoofdprocessor.
- Vereist voldoende grafisch geheugen voor het geselecteerde model en overlappend werk.
- Frequentere of grotere vensters verhogen het computergebruik.

### Blokinstellingen

| Instelling | Standaard | Effect |
| --- | ---: | --- |
| Venstergrootte | 10 seconden | Maximale audioduur gezien door één hoofdmodelrun. Grotere vensters voegen context toe, maar duren langer. |
| Hop-interval | 3 seconden | Tijd tussen nieuwe momentopnamen. Kleinere waarden worden vaker vernieuwd en veroorzaken meer werk. |
| Overlapping / context | 20 seconden | Eerdere audio opnieuw opgenomen voor context en samenvoegen. |
| Stabiliteitsvertraging | 6 seconden | Hoe lang nieuwe tekst ongewijzigd moet blijven voordat deze stabiel wordt. |
| Tijdslimiet tijdens stilte | 1000 milliseconden | Accepteert in behandeling zijnde stabiele tekst na deze periode zonder gedetecteerde spraak. |
| Aanvullende strafgrenscontroles | 2 | Extra verschoven controles per zinsgrens; nul schakelt de extra runs uit. |
| Verschuivingsfactor | 20 procent | Bepaalt hoe ver de extra zinvensters worden verschoven. |

Gebruik **Standaardwaarden herstellen** als handmatig afstemmen de uitvoer langzamer of minder stabiel maakt.

## Streamtranscriptie

Streamtranscriptie voert parallel met de opname een afzonderlijke online Sherpa-ONNX-herkenner uit. Het produceert zeer vroege tussenzinnen, die het belangrijkste transcriptiemodel vervolgens verfijnt in overlappende groepen.

Voordelen:

- Vroegst zichtbare tussentijdse resultaten.
- Kan draaien op de hoofdprocessor of, op Windows, met DirectML grafische kaartversnelling.

Afwegingen:

- Ondersteunt alleen talen waarvoor een streammodel bestaat in de huidige catalogus.
- Ruwe tussentijdse herkenning kan ruwer zijn dan het uiteindelijke resultaat van het hoofdmodel.
- Downloadt en cachet een extra model voor elke geselecteerde taal of modelvariant.

### Streaminstellingen

- **Runtime-omgeving** — kies de hoofdprocessor voor compatibiliteit of een Windows grafische kaart voor snelheid.
- **Stream audiomodel** — **Sneller** minimaliseert latentie en laadtijd; ** Nauwkeuriger maar langzamer ** besteedt meer rekenkracht aan herkenningskwaliteit.
- **Aantal zinnen samen verfijnd** — regelt het overlappende verfijningsvenster van het hoofdmodel van 1 tot 8 zinnen; de standaardwaarde is 2.
- **Geladen stream-audiomodellen**: geeft een overzicht van in de cache opgeslagen modellen en staat verwijdering toe. Een verwijderd model wordt indien nodig opnieuw gedownload.

## Gedeelde weergave-instelling

**Maximale teksthoogte onder de opname-indicator** beperkt realtime tekst tot 10-90 procent van de schermhoogte; de standaardwaarde is 50 procent. Langere tekst blijft scrollbaar en volgt het nieuwste resultaat totdat u handmatig naar boven scrolt.

## Welke modus moet ik kiezen?

- Kies **Transcriptie blokkeren** als u het gedrag van het hoofdmodel wilt en voldoende grafische kaartprestaties en geheugen wilt hebben.
- Kies **Streamtranscriptie** wanneer de vroegst mogelijke tussentijdse tekst belangrijk is en uw taal wordt ondersteund.
- Schakel real-time transcriptie uit als u de voorkeur geeft aan de eenvoudigste pijplijn en alleen het eindresultaat nodig heeft na de opname.


