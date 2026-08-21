# AI-verbetering

Kunstmatige intelligentie (AI) Enhancement maakt gebruik van een lokaal taalmodel om getranscribeerde tekst te herzien. Het kan de frasering verzachten, afleidende herhalingen verwijderen, de leesbaarheid verbeteren en aangepaste instructies volgen. De ingebouwde modellen draaien op uw computer; tekst wordt niet naar een cloudservice verzonden.

## Schakel een model in en selecteer het

Open het tabblad **AI-verbetering** en schakel AI-verbetering in. Selecteer een model dat past bij het beschikbare systeemgeheugen en grafisch geheugen en download het vervolgens. Voice2Win laat zien of het model lokaal beschikbaar is, wordt geladen, actief is of zich in een foutstatus bevindt.

Kleinere en zwaarder gekwantiseerde modellen laden sneller en gebruiken minder geheugen. Grotere modellen en varianten met hogere precisie kunnen betere resultaten opleveren, maar hebben meer geheugen nodig en duren langer. Als Voice2Win waarschuwt dat de geselecteerde spraak- en AI-modellen de capaciteit van het grafische geheugen bijna of zelfs te boven gaan, kies dan een kleiner model of wijs één werklast toe aan de hoofdprocessor.

## Standaardverbetering

De **Standaardinstructie (standaardprompt)** wordt automatisch uitgevoerd na normale spraakherkenning wanneer deze is ingeschakeld. Het standaardgedrag is om de transcriptie te herzien zonder de betekenis ervan te veranderen en alleen de definitieve tekst uit te voeren.

Als de standaardinstructie is uitgeschakeld, wordt normaal dictaat ingevoegd zonder AI-verbetering.

## Aangepaste AI-instructies

Maak extra aanwijzingen voor gespecialiseerde workflows. Elke prompt kan het volgende bevatten:

- Een titel.
- Een ingeschakelde of uitgeschakelde status.
- Een eigen globale sneltoets.
- Instructietekst verzonden met de transcriptie.
- Een optie om de momenteel geselecteerde tekst naar de instructie te kopiëren.
- Aparte instructietekst voor en na de geselecteerde inhoud.

Als u op een aangepaste promptsnelkoppeling drukt, wordt spraak opgenomen zoals bij normaal dictaat, en wordt vervolgens die specifieke prompt toegepast in plaats van de standaardprompt. Voorbeelden hiervan zijn het samenvatten, het veranderen van de toon, het vertalen of opmaken van een gedicteerde notitie.

## AI-verwerking en vervanging

Met deze workflow wordt tekst rechtstreeks in een andere toepassing bewerkt:

1. Selecteer bewerkbare tekst in de doeltoepassing.
2. Druk op de geconfigureerde snelkoppeling **AI Processing and Replace**.
3. Spreek een instructie uit, zoals 'Vertaal naar het Engels' of 'Corrigeer de spelling'.
4. Voice2Win kopieert de selectie, stuurt de geselecteerde tekst en gesproken instructie naar de geconfigureerde AI-runtime en vervangt de selectie door het resultaat.

De doeltoepassing moet normale kopieer- en plakbewerkingen ondersteunen. Verplaats de selectie of de cursor niet terwijl de bewerking wordt uitgevoerd. Als er geen selectie kan worden gekopieerd, de instructie te kort is of het model geen uitvoer retourneert, laat Voice2Win de originele tekst ongewijzigd en toont een indicatorbericht.

## AI-verbeteringsparameters

De standaardinstellingen zijn geschikt voor de meeste gebruikers:

| Instelling | Standaard | Effect |
| --- | ---: | --- |
| Contextgrootte | 4096 | Hoeveelheid tekst die het model in één keer kan verwerken. Hogere waarden vereisen meer geheugen. |
| Max. tokens | 512 | Maximale uitvoerlengte. Hogere waarden maken langere resultaten mogelijk. |
| Temperatuur | 0,2 | Lagere waarden zijn terughoudender en consistenter; hogere waarden zijn creatiever. |
| Minimale transcriptielengte | 20 tekens | Bij kortere opnames wordt AI-verbetering overgeslagen. |
| Systeemprompt | Ingebouwde rol en regels | Verzonden vóór gewone verbeteringsprompts. Een lege waarde verzendt geen systeemprompt. |

De systeemprompt is niet van toepassing op AI Processing and Replace-sjablonen, omdat deze al de volledige instructie bevatten.

## Opslag en looptijden

AI-modellen gebruiken normaal gesproken het modelopslaggebied. U kunt een alternatieve AI-modelmap definiëren, bij voorkeur op een andere schijf, en bestaande downloads daarheen kopiëren.

AI Enhancement kan worden uitgevoerd op de hoofdprocessor, een compatibele grafische kaart, Ollama, LM Studio of een gedeelde Voice2Win-instantie. Zie [AI-modellen en hardware](https://github.com/Appshines/Voice2Win/wiki/Nederlands-AI-Models-and-Hardware).


