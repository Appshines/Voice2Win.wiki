# Tal till text

Tal till text är det normala arbetsflödet för diktering. Voice2Win spelar in medan dess globala genväg är aktiv, transkriberar ljudet lokalt, förbättrar eventuellt resultatet med lokal AI och infogar den slutliga texten i applikationen som var aktiv när inspelningen startade.

## Inspelningslägen

Läget delas av genvägar för tal till text och röstkommando.

| Läge | Hur det fungerar |
| --- | --- |
| Håll | Håll ned genvägen medan du talar. Att släppa den avslutar inspelningen och startar transkriptionen. |
| Spärr | Tryck och släpp en gång för att starta, tala, tryck sedan och släpp igen för att stoppa. |
| Hybrid dubbeltryck | Håll ned normalt eller tryck kort på genvägen två gånger för att gå in i låsläge. Tryck en gång till för att stoppa en låst inspelning. |

Läget väljs under **Inställningar → Tangentkombination**.

## Normalt arbetsflöde

1. Växla till målapplikationen och placera markören.
2. Börja spela in med den konfigurerade genvägen.
3. Tala naturligt. Inspelningsindikatorn på skärmen bekräftar att Voice2Win lyssnar.
4. Avsluta inspelningen. Beroende på dina inställningar kan preliminär text redan vara synlig.
5. Voice2Win transkriberar, formaterar, förbättrar eventuellt och infogar resultatet.

Tryck på `Escape` när en transkription eller AI-operation tar ovanligt lång tid och avbrytningstipset är synligt.

## Språkval och specialistvillkor

Välj det språk du huvudsakligen talar och som texten ska skrivas på. Detta förblir det rätta valet även om diktatet innehåller vanliga främmande ord. Automatisk detektering kan vara användbar för att ofta byta språk, men ett fast språk är vanligtvis mer tillförlitligt.

Använd **Anpassade specialisttermer och -namn** i **Inställningar → Ljudtranskribering** för att lägga till namn, förkortningar, produkttermer eller ovanliga stavningar. Dessa inlägg vägleder Viska igenkänning; de är inte automatiska textersättningar.

## Dikteringsformatering

Inställningarna för ljudtranskription kan tillämpa följande formatering före infogning:

- **Konvertera talad interpunktion** konverterar ord som "punkt", "komma" och "ny rad" till interpunktion. Tyska och engelska kommandon känns igen samtidigt.
- **Ta bort punkt i slutet av text** är användbart för sökrutor och korta formulärfält.
- **Gemen första bokstav** hjälper till att fortsätta en mening vid markören.
- **Anslut på varandra följande diktat** justerar inledande mellanslag och versaler baserat på föregående infogning i samma applikation.

## Transkriptionshistorik

Voice2Win lagrar en daglig historik på enheten. Du kan:

- Bläddra en annan dag och sök i dagens poster.
- Kopiera en post eller visa hela den sammanslagna texten.
- Spela upp inspelningen när motsvarande Waveform Audio File Format (WAV)-fil sparades.
- Transkribera om med den aktuella modellen och ersätt antingen posten eller skapa en ny.
- Ta bort enskilda poster.

Närliggande inspelningar kan visas som en sammanslagen grupp. Att spara WAV-inspelningar möjliggör uppspelning och omskrivning men använder mer diskutrymme. Om du tar bort WAV-filerna behålls texten samtidigt som uppspelning och omskrivning av dessa inspelningar tas bort permanent.

## Textinfogningslägen

Voice2Win stöder tre insättningsmetoder:

- **Urklipp** — snabbt och pålitligt för lång text och specialtecken. Voice2Win ersätter klippbordet tillfälligt och återställer normalt dess tidigare innehåll.
- **Unicode** — oberoende av tangentbordslayouten och standarden på macOS och Linux, men vissa Windows-program bearbetar inte simulerad Unicode på ett tillförlitligt sätt.
- **Skanna kod** — liknar fysisk tangentbordsinmatning och kan hjälpa svåra Windows-program, men det beror på den aktiva tangentbordslayouten.

Om tecken saknas, öka **Tangentbordssimuleringsfördröjning**. Fjärrskrivbordsapplikationer kan behöva skanningskoder, Unicode eller en alternativ genväg för klistra in i urklipp. Se [Felsökning](https://github.com/Appshines/Voice2Win/wiki/Svenska-Troubleshooting).

## Inspelningsindikator och ljudåterkoppling

Inspelningsindikatorn förblir synlig ovanför andra applikationer och kan använda olika visualiseringsstilar, färger, positioner och storlekar. Start- och stoppljud kan aktiveras separat för tal till text och röstkommando, med individuella inställningar för ljud, varaktighet och volym. Anpassade syntetiska ljudförinställningar stöds också.

För text som ska visas medan du talar, fortsätt med [Real-Time Transcription](https://github.com/Appshines/Voice2Win/wiki/Svenska-Real-Time-Transcription).


