# Realtidstranskription

Realtidstranskription visar igenkänd text under inspelningsindikatorn medan en inspelning fortfarande pågår. Aktivera det under **Inställningar → Realtidstranskription** och välj sedan exakt ett läge.

## Blocktranskription

Block Transcription återanvänder den valda huvudmodellen Whisper eller Parakeet. Under inspelning transkriberar den överlappande ljudfönster, slår ihop igenkända ord med deras tidsstämplar och behandlar text som stabil efter att den har förblivit konsekvent. När inspelningen avslutas lägger Voice2Win till den saknade svansen eller utför en fullständig reservtranskription om luckor upptäcks.

Fördelar:

- Använder samma huvudsakliga transkriptionsmodell och språkval som slutlig transkription.
- Gör långa diktat användbara tidigare utan att ladda en separat streamingigenkännare.
- Kan köra ytterligare förskjutna kontroller runt meningsgränser för att reparera tidigare blockresultat.

Krav och avvägningar:

- Avsedd för acceleration av grafikkort och kan vara otillgänglig när ljudtranskription tilldelas huvudprocessorn.
- Kräver tillräckligt med grafikminne för den valda modellen och överlappande arbete.
- Tätare eller större fönster ökar datoranvändningen.

### Blockinställningar

| Inställning | Standard | Effekt |
| --- | ---: | --- |
| Fönsterstorlek | 10 sekunder | Maximal ljudlängd sett av en huvudmodellkörning. Större fönster ger sammanhang men tar längre tid. |
| Hoppintervall | 3 sekunder | Tid mellan nya ögonblicksbilder. Mindre värden uppdateras oftare och startar mer arbete. |
| Överlappning / sammanhang | 20 sekunder | Tidigare ljud ingår igen för sammanhang och sammanslagning. |
| Stabilitetsfördröjning | 6 sekunder | Hur länge ny text måste vara oförändrad innan den blir stabil. |
| Tidsgräns under tystnad | 1000 millisekunder | Accepterar väntande stabil text efter denna period utan upptäckt av tal. |
| Ytterligare satsgränskontroller | 2 | Extra förskjutna kontroller per meningsgräns; noll inaktiverar de extra körningarna. |
| Skiftfaktor | 20 procent | Styr hur långt de extra meningsfönstren flyttas. |

Använd **Restore Defaults** om manuell inställning gör utmatningen långsammare eller mindre stabil.

## Strömtranskription

Stream Transcription kör en separat Sherpa-ONNX online-igenkännare parallellt med inspelning. Den producerar mycket tidiga mellansatser, som den huvudsakliga transkriptionsmodellen sedan förfinar i överlappande grupper.

Fördelar:

- Tidigast synliga delresultat.
- Kan köras på huvudprocessorn eller, på Windows, med DirectML-grafikkortsacceleration.

Avvägningar:

- Stöder endast språk för vilka en strömmodell finns i den aktuella katalogen.
– Rå interimsig igenkänning kan vara grövre än det slutliga huvudmodellresultatet.
- Laddar ner och cachar en extra modell för varje valt språk eller modellvariant.

### Ströminställningar

- **Runtime-miljö** — välj huvudprocessorn för kompatibilitet eller ett Windows-grafikkort för hastighet.
- **Ljudmodell för streaming** — **Snabbare** minimerar latens och laddningstid; **Mer exakt men långsammare** spenderar mer beräkning för igenkänningskvalitet.
- **Antal meningar förfinade tillsammans** — styr det överlappande förfiningsfönstret för huvudmodellen från 1 till 8 meningar; standard är 2.
- **Laddade strömljudmodeller** — listar cachade modeller och tillåter radering. En raderad modell laddas ner igen vid behov.

## Delad skärminställning

**Maximal texthöjd under inspelningsindikatorn** begränsar realtidstext till 10–90 procent av skärmens höjd; standard är 50 procent. Längre text förblir rullningsbar och följer det senaste resultatet tills du rullar uppåt manuellt.

## Vilket läge ska jag välja?

- Välj **Blockera transkription** när du vill ha huvudmodellens beteende och ha tillräckligt med grafikkortsprestanda och minne.
- Välj **Stream Transcription** när tidigast möjliga interimstext är viktig och ditt språk stöds.
- Inaktivera realtidstranskription när du föredrar den enklaste pipeline och bara behöver det slutliga resultatet efter inspelning.


