# Begeleidende klant

> **Ontwikkelaarsvoorbeeld:** Clientverbindingen worden alleen weergegeven in de Voice2Win-ontwikkelaarsmodus. De huidige begeleidende implementatie is een Windows-client.

De begeleidende client laat een andere computer op hetzelfde lokale netwerk de microfoon- en toetsenbordsnelkoppelingen leveren aan een Voice2Win-desktophost. Het verschilt van de afstandsbediening van de telefoonbrowser: het is een zelfstandige desktopapplicatie bedoeld voor een tweede computer.

Er is geen cloudrelais. Beide computers moeten zich op hetzelfde lokale netwerk bevinden.

## Configureer de Voice2Win-host

1. Schakel de ontwikkelaarsmodus in zodat **Instellingen → Clientverbindingen** zichtbaar is.
2. Schakel **Clientverbindingen toestaan** in.
3. Kies de netwerkadapter die de clientcomputer bereikt.
4. Kies de luisterpoort.
5. Kopieer de gegenereerde, met tokens beveiligde verbindings-URL.

De host voert deze service uit op een speciale poort die gescheiden is van de afstandsbedieningsserver van de telefoon. Verbonden clients verschijnen in de statuslijst met hun beschikbare mogelijkheden.

## Configureer de clientcomputer

1. Start Voice2Win-client.
2. Plak de `v2wclient://...`-verbindings-URL van de host.
3. Schakel minimaal **Microfoon overbrengen** of **Sneltoetsen naar hostcomputer verzenden** in.
4. Voor microfoonoverdracht selecteert u de lokale microfoon en bevestigt u de activiteit op de microfoonniveaumeter.
5. Selecteer **Verbinden**.

Wanneer verbonden, kan de client wachten tot de host zijn microfoon selecteert. Kies op de host het item met de naam van de externe computer en microfoon in de lijst **Opnameapparaat**.

## Klantinstellingen

- **Automatisch verbinden** maakt bij het opstarten opnieuw verbinding met het opgeslagen adres.
- **Start geminimaliseerd** houdt de client na de lancering uit de weg.
- **Overdrachtsmicrofoon** streamt de geselecteerde microfoon naar de host.
- **Stuur sneltoetsen naar de hostcomputer** maakt het doorsturen van lokale snelkoppelingen mogelijk.
- **Apparaten vernieuwen** laadt de lokale microfoonlijst opnieuw.

Het laatste adres, de microfoon, opstartopties, mogelijkheden, snelkoppelingen, geadverteerde hostacties en vensterpositie worden lokaal op de client opgeslagen.

## Lokale sneltoetsen doorsturen

De host adverteert beschikbare acties na verbinding. Ze kunnen spraak-naar-tekst, spraakopdrachten en ingeschakelde aangepaste AI-prompts omvatten.

1. Schakel het doorsturen van snelkoppelingen in.
2. Selecteer een hostactie.
3. Kies **Sneltoets voor opnemen** en druk op de gewenste lokale combinatie.
4. Herhaal dit voor aanvullende acties. Verwijder een item met de verwijderknop.

De snelkoppeling van de client hoeft niet overeen te komen met de snelkoppeling die op de host is geconfigureerd. Als u hierop drukt, wordt de geselecteerde hostactie geactiveerd in de opnamemodus die op de host is geconfigureerd.

## Beveiliging en beperkingen

- Het koppelingsadres bevat een toegangstoken; deel het alleen met de beoogde clientcomputer.
- Audio en acties worden via het lokale netwerk verzonden. Gebruik een vertrouwd netwerk.
- De host streamt alleen audio van de client die momenteel is geselecteerd als opnameapparaat.
- Als het hostadres verandert, genereer of kopieer dan een huidig ​​verbindingsadres en maak opnieuw verbinding.
- Momenteel zijn alleen Windows-specifieke microfoonopname en apparaatopsomming geïmplementeerd voor de begeleidende client.


