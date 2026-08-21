# Röstkommandon

Röstkommandon mappar en eller flera talade fraser till en handling. Aktivera den globala genvägen för röstkommando, säg en konfigurerad fras och släpp eller stoppa inspelningen. Om frasen känns igen, utför Voice2Win den tilldelade åtgärden.

## Åtgärder som stöds

- Starta ett vanligt program.
- Kör ett kommandoradsprogram med valfria argument och arbetskatalog.
- Kör ett npm-kommando för ett Node.js-projekt.
- Öppna en mapp.
- Öppna ett dokument med dess standardapplikation.
- Öppna en webbplats i standardwebbläsaren. Om inget schema anges lägger Voice2Win till `https://`.
- Skicka en global kortkommando.

## Skapa ett kommando

Använd **Lägg till kommando** på fliken Röstkommando. Guiden har tre steg:

1. **Säg upp eller skriv kommandotexter** — lägg till huvudfrasen och eventuella alternativ. Du kan också spela in fraser med den aktuella transkriptionsmodellen.
2. **Välj kommandotyp** — välj åtgärden och om den ska köras tyst utan det lilla kommandofönstret.
3. **Konfigurera målet** — välj programmet, mappen, dokumentet, webbplatsen eller kortkommandot. Programåtgärder kan inkludera startparametrar och en arbetskatalog.

Ett kommando kan innehålla alternativa ordalydelser och kända felaktigheter. Genom att lägga till realistiska varianter förbättras matchningen utan att tvinga dig att komma ihåg en exakt fras.

## Åtgärder för tangentbordsgenvägar

Du kan fånga alla nycklar på en gång eller ange dem sekventiellt. Sekventiell inspelning är användbar när du trycker på hela kombinationen omedelbart utlöser ett annat program eller stjäl fokus.

## Säkerhetsbekräftelse

Kommandon som startar program eller automatiserar inmatning kan kräva bekräftelse innan de körs. Välj ett av dessa lägen:

- Visa en dialogruta med en bekräftelseknapp.
- Kräv en andra talad bekräftelsefras.

Flera tillåtna talade bekräftelser kan separeras med kommatecken. En väntande bekräftelse upphör att gälla om den inte slutförs.

## Igenkänningsresultat

- Ett igenkänt kommando visas före eller medan åtgärden körs om inte tyst körning är aktiverad.
- Om tal inte kan tilldelas ett kommando, kan du lägga till den igenkända frasen som ett nytt kommando eller utöka ett befintligt kommandos fraslista.
- Den konfigurerade kommandolistan kan sökas och varje kommando kan redigeras eller raderas.

## Inspelningslägen och ljud

Röstkommando använder samma håll, spärr eller hybrid dubbeltryckbeteende som konfigurerats under **Inställningar → Tangentkombination**. Den har sina egna start- och stoppljud, volym, varaktighet och genväg.

Medan konversationsinspelning är aktiv är globala genvägar för tal till text och röstkommando inaktiverade för att förhindra konkurrerande mikrofonsessioner.

> Plattformsnotering: Röstkommandon och fjärråtkomstfunktioner är inte tillgängliga i sandlådebyggda macOS-versioner där operativsystemet inte tillåter den nödvändiga processstarten eller global automatisering.


