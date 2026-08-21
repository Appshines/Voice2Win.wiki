# AI-förbättring

Artificiell intelligens (AI) Enhancement använder en lokal språkmodell för att revidera transkriberad text. Det kan jämna ut frasering, ta bort distraherande upprepningar, förbättra läsbarheten och följa anpassade instruktioner. De inbyggda modellerna körs på din dator; text skickas inte till en molntjänst.

## Aktivera och välj en modell

Öppna fliken **AI Enhancement** och aktivera AI-förbättring. Välj en modell som passar det tillgängliga systemminnet och grafikminnet och ladda ner det. Voice2Win visar om modellen är tillgänglig lokalt, laddar, aktiv eller i feltillstånd.

Mindre och mer kraftigt kvantiserade modeller laddas snabbare och använder mindre minne. Större modeller och varianter med högre precision kan ge bättre resultat men behöver mer minne och tar längre tid. Om Voice2Win varnar för att de valda tal- och AI-modellerna är nära eller över grafikminneskapacitet, välj en mindre modell eller tilldela en arbetsbelastning till huvudprocessorn.

## Standardförbättring

**Standardinstruktionen (standardprompt)** körs automatiskt efter normal taligenkänning när den är aktiverad. Dess standardbeteende är att revidera transkriptionen utan att ändra dess innebörd och bara mata ut den slutliga texten.

Om standardinstruktionen är inaktiverad, infogas normal diktering utan AI-förbättring.

## Anpassade AI-instruktioner

Skapa ytterligare uppmaningar för specialiserade arbetsflöden. Varje prompt kan ha:

- En titel.
- Ett aktiverat eller inaktiverat tillstånd.
- En egen global kortkommando.
- Instruktionstext skickas med transkriptionen.
- Ett alternativ för att kopiera för närvarande vald text till instruktionen.
- Separat instruktionstext före och efter det valda innehållet.

Genom att trycka på en anpassad promptgenväg spelas in tal som vanlig diktering, och tillämpar sedan den specifika prompten istället för standardprompten. Exempel är att sammanfatta, ändra ton, översätta eller formatera en dikterad not.

## AI-bearbetning och ersätt

Detta arbetsflöde redigerar text direkt i ett annat program:

1. Välj redigerbar text i målapplikationen.
2. Tryck på den konfigurerade genvägen **AI Processing and Replace**.
3. Tala en instruktion som "Översätt till engelska" eller "Rätta stavningen."
4. Voice2Win kopierar valet, skickar den valda texten och den talade instruktionen till den konfigurerade AI-körtiden och ersätter valet med resultatet.

Målprogrammet måste stödja normala kopierings- och klistraoperationer. Flytta inte markeringen eller markören medan operationen pågår. Om inget val kan kopieras, instruktionen är för kort, eller om modellen inte returnerar någon utdata, lämnar Voice2Win originaltexten oförändrad och visar ett indikatormeddelande.

## AI Enhancement parametrar

Standardinställningarna passar de flesta användare:

| Inställning | Standard | Effekt |
| --- | ---: | --- |
| Kontextstorlek | 4096 | Mängd text som modellen kan överväga på en gång. Högre värden kräver mer minne. |
| Max Tokens | 512 | Maximal utmatningslängd. Högre värden tillåter längre resultat. |
| Temperatur | 0,2 | Lägre värden är mer återhållsamma och konsekventa; högre värden är mer kreativa. |
| Minsta transkriptionslängd | 20 tecken | Kortare inspelningar hoppar över AI-förbättring. |
| Systemprompt | Inbyggd roll och regler | Skickas före vanliga förbättringsuppmaningar. Ett tomt värde skickar ingen systemuppmaning. |

Systemprompten gäller inte för AI-bearbetning och ersätt-mallar eftersom de redan innehåller sin fullständiga instruktion.

## Lagring och körtider

AI-modeller använder normalt modelllagringsområdet. Du kan definiera en alternativ AI-modellmapp, helst på en annan enhet, och kopiera befintliga nedladdningar där.

AI Enhancement kan köras på huvudprocessorn, ett kompatibelt grafikkort, Ollama, LM Studio eller en delad Voice2Win-instans. Se [AI-modeller och hårdvara](https://github.com/Appshines/Voice2Win/wiki/Svenska-AI-Models-and-Hardware).


