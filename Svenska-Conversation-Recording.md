# Konversationsinspelning

Konversationsinspelning fångar en diskussion med flera personer, transkriberar tal och tilldelar bidrag till upptäckta talare. Funktionen använder separata modeller för högtalarigenkänning utöver den normala transkriptionsmodellen.

## Förbered funktionen

1. Öppna **Inställningar → Konversationsinspelning**.
2. Välj en modell för högtalarigenkänning.
3. Använd **Hantera modeller** för att ladda ner de nödvändiga filerna.
4. Gå tillbaka till fliken Konversationsinspelning och aktivera inspelning.

De tillgängliga modellfamiljerna har olika licens- och kvalitetsegenskaper:

- **Standard** använder Pyannote Segmentation 3.0 med CAM++-inbäddningar. Den är kompakt och använder tillåtande MIT/Apache 2.0-licenser lämpliga för kommersiellt bruk.
- **Hög kvalitet** använder Reverb Diarization med NVIDIA TitaNet-Large-inbäddningar för starkare högtalarseparation. Dess modelllicens tillåter endast icke-kommersiell användning.

Kontrollera modelllicensen innan du väljer den för professionella eller kommersiella inspelningar.

## Under en konversation

- **Paus på sekunder för ett nytt avsnitt** styr när en paus startar ett nytt konversationsavsnitt.
- **Förväntade högtalare** kan lämnas på Automatisk eller ställas in på ett känt nummer när så är lämpligt.
- Live och avslutade avsnitt visar deras nuvarande tillstånd.
- Upptäckta högtalare får generiska namn som högtalare 1 tills du byter namn på dem.
- Du kan byta namn på avsnitt, byta namn på högtalare och tilldela en passage till en annan talare.

Global diktering och röstkommandon genvägar är inaktiverade medan konversationsinspelning är aktiv.

## Känslighetsinställningar

**Högtalarseparationskänslighet** ändrar hur lätt liknande röster delas:

– Lägre känslighet tenderar att slå ihop liknande röster.
- Högre känslighet skiljer liknande röster mer aggressivt åt men kan skapa extra högtalare.

**Taldetekteringskänslighet** styr volymtröskeln för att behandla ett upptäckt block som tal. Högre värden avvisar klick och bakgrundsljud starkare; lägre värden upptäcker tystare tal.

## Arbetar med resultatet

- Kopiera ett individuellt bidrag.
- Radera ett avsnitt eller ett helt avsnitt.
- Öppna hela konversationen och inkludera eventuellt tidsstämplar.
- Rensa hela konversationshistoriken när du inte längre behöver den.

## Valfri faktakontroll

Aktivera faktakontroll för att låta den konfigurerade lokala artificiella intelligensen (AI) Enhancement-modellen identifiera kontrollerbara påståenden och jämföra dem med Wikipedia-bevis. Bedömningar kan vara korrekta, delvis korrekta, felaktiga eller ej verifierbara och inkluderar ett konfidensvärde och källlänkar.

Sekretessgräns: konversationstexten bearbetas av den konfigurerade AI-körtiden. Med en inbyggd modell förblir detta lokalt. Endast korta encyklopediska söktermer – inte själva konversationen – skickas till Wikipedia. Faktakontroll kräver att AI Enhancement konfigureras.

Talareigenkänning är sannolikhet. Behandla talaruppdrag och faktakontroller som hjälp, inte som auktoritativa dokument.


