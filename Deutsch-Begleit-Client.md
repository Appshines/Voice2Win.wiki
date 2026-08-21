# Begleit-Client

> **Entwicklervorschau:** Client-Verbindungen werden nur im Voice2Win-Entwicklermodus angezeigt. Der aktuelle Begleit-Client ist für Windows umgesetzt.

Der Begleit-Client stellt dem Voice2Win-Desktop-Host Mikrofon und Tastenkombinationen eines zweiten Computers im selben lokalen Netzwerk zur Verfügung. Er unterscheidet sich von der browserbasierten Smartphone-Fernsteuerung: Es handelt sich um eine eigenständige Desktop-Anwendung für einen zweiten Computer.

Es gibt keine Cloud-Weiterleitung. Beide Computer müssen sich im selben lokalen Netzwerk befinden.

## Voice2Win-Host konfigurieren

1. Aktiviere den Entwicklermodus, damit **Einstellungen → Client-Verbindungen** sichtbar ist.
2. Aktiviere **Client-Verbindungen erlauben**.
3. Wähle den Netzwerkadapter aus, über den der Client-Computer erreichbar ist.
4. Wähle den Port.
5. Kopiere die erzeugte tokengeschützte Verbindungsadresse.

Der Host betreibt diesen Dienst auf einem eigenen Port, getrennt vom Server der Smartphone-Fernsteuerung. Verbundene Clients erscheinen mit ihren verfügbaren Funktionen in der Statusliste.

## Client-Computer konfigurieren

1. Starte Voice2Win Client.
2. Füge die `v2wclient://...`-Verbindungsadresse des Hosts ein.
3. Aktiviere mindestens **Mikrofon übertragen** oder **Tastenkombinationen an Host-Computer senden**.
4. Wähle für die Mikrofonübertragung das lokale Mikrofon und prüfe den Ausschlag der Pegelanzeige.
5. Wähle **Verbinden**.

Nach der Verbindung wartet der Client darauf, dass der Host sein Mikrofon auswählt. Wähle auf dem Host unter **Aufnahmegerät** den Eintrag mit dem Namen des entfernten Computers und Mikrofons.

## Client-Einstellungen

- **Automatisch verbinden** stellt beim Start eine Verbindung mit der gespeicherten Adresse her.
- **Minimiert starten** hält den Client nach dem Start im Hintergrund.
- **Mikrofon übertragen** streamt das ausgewählte Mikrofon zum Host.
- **Tastenkombinationen an Host-Computer senden** aktiviert die lokale Weiterleitung von Tastenkombinationen.
- **Geräte aktualisieren** liest die lokale Mikrofonliste neu ein.

Die letzte Adresse, das Mikrofon, Startoptionen, Funktionen, Tastenkombinationen, vom Host angebotene Aktionen und die Fensterposition werden lokal auf dem Client gespeichert.

## Lokale Tastenkombinationen weiterleiten

Der Host übermittelt nach der Verbindung die verfügbaren Aktionen. Dazu können Sprache zu Text, Sprachbefehl und aktivierte eigene KI-Prompts gehören.

1. Aktiviere die Weiterleitung von Tastenkombinationen.
2. Wähle eine Host-Aktion aus.
3. Wähle **Tastenkombination aufnehmen** und drücke die gewünschte lokale Kombination.
4. Wiederhole den Vorgang für weitere Aktionen. Mit der Löschschaltfläche wird ein Eintrag entfernt.

Die Tastenkombination des Clients muss nicht mit der Konfiguration des Hosts übereinstimmen. Beim Drücken wird die ausgewählte Host-Aktion im auf dem Host eingestellten Aufnahmemodus ausgelöst.

## Sicherheit und Einschränkungen

- Die Kopplungsadresse enthält ein Zugriffstoken und darf nur an den vorgesehenen Client-Computer weitergegeben werden.
- Audio und Aktionen werden im lokalen Netzwerk übertragen. Verwende ein vertrauenswürdiges Netzwerk.
- Der Host streamt ausschließlich Audio von dem Client, der aktuell als Aufnahmegerät gewählt ist.
- Ändert sich die Hostadresse, kopiere eine aktuelle Verbindungsadresse und stelle die Verbindung erneut her.
- Für den Begleit-Client sind Mikrofonaufnahme und Geräteerkennung derzeit nur unter Windows implementiert.
