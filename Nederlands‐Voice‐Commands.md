# Spraakopdrachten

Spraakopdrachten koppelen een of meer gesproken zinnen aan een actie. Activeer de algemene sneltoets voor spraakopdrachten, spreek een geconfigureerde zin uit en laat de opname los of stop deze. Als de zin wordt herkend, voert Voice2Win de toegewezen actie uit.

## Ondersteunde acties

- Start een normaal programma.
- Voer een opdrachtregelprogramma uit met optionele argumenten en werkmap.
- Voer een npm-opdracht uit voor een Node.js-project.
- Open een map.
- Open een document met de standaardtoepassing.
- Open een website in de standaardbrowser. Als er geen schema wordt ingevoerd, voegt Voice2Win `https://` toe.
- Stuur een algemene sneltoets.

## Maak een opdracht

Gebruik **Commando toevoegen** op het tabblad Spraakopdracht. De wizard bestaat uit drie stappen:

1. **Spreek opdrachtteksten uit of voer deze in** — voeg de hoofdzin en eventuele alternatieven toe. U kunt ook frases opnemen met het huidige transcriptiemodel.
2. **Selecteer opdrachttype** — kies de actie en of deze stil moet worden uitgevoerd zonder het kleine opdrachtvenster.
3. **Configureer het doel**: selecteer het programma, de map, het document, de website of de sneltoets. Programmaacties kunnen startparameters en een werkmap omvatten.

Een commando kan alternatieve bewoordingen en bekende verkeerde herkenningen bevatten. Door realistische varianten toe te voegen, wordt het matchen verbeterd zonder dat u één exacte zin hoeft te onthouden.

## Sneltoetsen

U kunt alle sleutels in één keer vastleggen of ze opeenvolgend invoeren. Sequentieel vastleggen is handig wanneer het indrukken van de volledige combinatie onmiddellijk een andere toepassing activeert of de focus steelt.

## Beveiligingsbevestiging

Commando's die programma's starten of invoer automatiseren, kunnen een bevestiging vereisen voordat ze worden uitgevoerd. Kies een van deze modi:

- Toon een dialoogvenster met een bevestigingsknop.
- Een tweede gesproken bevestigingszin vereisen.

Meerdere toegestane gesproken bevestigingen kunnen worden gescheiden door komma's. Een hangende bevestiging vervalt als deze niet is voltooid.

## Herkenningsresultaten

- Een herkend commando wordt weergegeven vóór of terwijl de actie wordt uitgevoerd, tenzij stille uitvoering is ingeschakeld.
- Als spraak niet kan worden toegewezen aan een commando, kunt u de herkende zin toevoegen als een nieuw commando of de zinnenlijst van een bestaand commando uitbreiden.
- De lijst met geconfigureerde opdrachten kan worden doorzocht en elke opdracht kan worden bewerkt of verwijderd.

## Opnamemodi en geluiden

Spraakopdracht gebruikt hetzelfde gedrag bij vasthouden, vergrendelen of hybride dubbeltikken als geconfigureerd onder **Instellingen → Toetscombinatie**. Het heeft zijn eigen start- en stopgeluiden, volume, duur en snelkoppeling.

Terwijl gespreksopname actief is, zijn de algemene snelkoppelingen voor Spraak naar Tekst en Spraakopdrachten uitgeschakeld om concurrerende microfoonsessies te voorkomen.

> Platformopmerking: Spraakopdrachten en functies voor externe toegang zijn niet beschikbaar in macOS-builds in een sandbox waarbij het besturingssysteem de vereiste processtart of wereldwijde automatisering niet toestaat.


