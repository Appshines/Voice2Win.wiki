# Komma igång

## Installation

### Windows

Installera Voice2Win från [Microsoft Store](https://apps.microsoft.com/). Store-versionen tar emot uppdateringar genom den vanliga Microsoft Store-uppdateringsmekanismen.

### macOS

Ladda ner den senaste Apple Silicon-diskavbildningen från [GitHub Releases](https://github.com/Appshines/Voice2Win/releases). Filnamnet följer mönstret `Voice2Win_macOS_x.y.z_arm64.dmg`.

### Linux

Ladda ner paketet som matchar din distribution från [GitHub Releases](https://github.com/Appshines/Voice2Win/releases):

| Paket | Använd den för |
| --- | --- |
| AppImage | De flesta distributioner; ingen installation krävs |
| `.deb` | Debian, Ubuntu och Linux Mint |
| `.rpm` | Fedora och openSUSE |
| `.tar.gz` | Generiskt arkiv för andra distributioner |

För AppImage, gör filen körbar innan du startar den:

```bash
chmod +x Voice2Win_Linux_*.AppImage
./Voice2Win_Linux_*.AppImage
```

Linux fungerar bäst i en X11-skrivbordssession. I en ren Wayland-session kanske inte globala kortkommandon och automatisk textinfogning är tillgängliga. PulseAudio eller PipeWire med `pipewire-pulse` krävs för mikrofoningång.

## Första installationsguiden

Installationsguiden förbereder applikationen i några guidade steg:

1. **Välj mikrofon** — tala normalt och titta på nivåmätarna. Voice2Win föreslår mikrofonen med den starkaste detekterade signalen, men du kan välja en annan enhet.
2. **Välj transkriptionsspråk** — välj det språk du huvudsakligen talar och vill ha som utdata. Vanliga främmande ord hanteras vanligtvis automatiskt. Automatisk språkdetektering är tillgänglig, men ett fast språk ger normalt mer förutsägbara resultat.
3. **Välj när text visas** — välj realtidstranskription för tidigare preliminär text, eller transkription efter inspelning för det mest enkla och exakta arbetsflödet.
4. **Välj ljudåterkoppling** — bestäm om annat ljud ska stängas av medan en genväg hålls nere och om start- och stoppsignaler ska spelas.
5. **Granska hårdvara** — guiden visar huvudprocessorn, minnet, grafikkorten och grafikminnet som den upptäckte.
6. **Automatiskt modellval** — Voice2Win väljer lämpliga modeller för hårdvaran och valda alternativ, laddar ner dem och aktiverar dem.

Modeller kan vara stora. Håll ansökan öppen tills varje förberedelsesteg rapporterar att den är klar. Modellnedladdningar kräver internetåtkomst; senare taligenkänning och lokal AI-bearbetning gör det inte.

## Ditt första diktat

1. Öppna målapplikationen och placera textmarkören där diktatet ska visas.
2. Håll ned den konfigurerade kortkommandot för tal till text.
3. Tala tydligt med normal volym.
4. Släpp genvägen. Voice2Win transkriberar inspelningen och infogar resultatet vid den sparade markörpositionen.

Om du valde spärrläge, tryck kort på och släpp genvägen för att starta inspelningen, tryck sedan på den igen för att stoppa. Se [Tal till text](https://github.com/Appshines/Voice2Win/wiki/Svenska-Speech-to-Text) för alla inspelningslägen.

## Huvudfönstret i en blick

- **Inspelningsenhet** väljer en lokal mikrofon, en ansluten mobil enhet eller en ansluten medföljande klient.
- **Nuvarande modell** väljer den nedladdade modellen för den aktiva transkriptionsmotorn.
- **Transcription Language** styr det huvudsakliga talade och utgående språket.
- Flikarna öppnar Tal till text, Konversationsinspelning, Röstkommando, AI Enhancement och Connect Mobile Device.
- Trollstavsknappen startar installationsguiden igen.
- Kugghjulsknappen öppnar Inställningar.

## Rekommenderade initiala val

- Behåll standardvalet för automatisk modell om du inte redan känner till minnet och hastighetsavvägningarna.
- Välj ett fast transkriptionsspråk.
- Börja med standardgenvägsläget för håll för att spela in.
- Håll ljudnormalisering och rensning av startbrus aktiverade.
- Fortsätt att infoga urklipp på Windows om inte ett målprogram har ett specifikt problem med det.

Nästa: [Tal till text](https://github.com/Appshines/Voice2Win/wiki/Svenska-Speech-to-Text).


