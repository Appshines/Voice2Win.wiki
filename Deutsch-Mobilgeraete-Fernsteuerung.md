# Mobilgeräte-Fernsteuerung

Die Registerkarte **Mobilgerät verbinden** erstellt eine browserbasierte Fernbedienung. Scanne den QR-Code mit einem Smartphone oder Tablet. Eine eigene Voice2Win-App für Mobilgeräte ist nicht erforderlich.

Die Fernbedienung kann:

- Sprache zu Text im Gedrückthalten- oder Einrastmodus auslösen.
- Sprachbefehle auslösen und die Liste der konfigurierten Befehle anzeigen.
- Das am Computer ausgewählte Mikrofon verwenden.
- Optional Audio auf dem Mobilgerät aufnehmen und es als aktives Voice2Win-Aufnahmegerät bereitstellen.

## Verbindungsarten

### Lokales Netzwerk

Smartphone und Computer müssen sich im selben lokalen Netzwerk befinden. Dieser Modus bietet eine geringe Verzögerung und hält die Verbindung innerhalb des eigenen Netzwerks.

1. Aktiviere **Fernverbindung erlauben**.
2. Wähle einen Netzwerkadapter aus oder lasse Voice2Win automatisch entscheiden.
3. Verwende unter Windows bei Aufforderung einmalig **Firewall-Ports öffnen** mit erhöhten Rechten.
4. Scanne den QR-Code oder öffne die angezeigte Adresse auf dem Mobilgerät.

Besitzt der Computer mehrere Netzwerkadapter, wähle den Adapter, der dasselbe lokale Netzwerk wie das Smartphone verwendet. **Diesen Netzwerkadapter dauerhaft verwenden** speichert die Auswahl.

### Internet über Tailscale Funnel

Dieser Modus veröffentlicht über Tailscale Funnel eine verschlüsselte HTTPS-Adresse, damit die Fernbedienung aus einem anderen Netzwerk erreichbar ist.

Voraussetzungen:

- Tailscale auf dem Voice2Win-Computer installieren.
- Bei einem kostenlosen Tailscale-Konto anmelden und die Verbindung herstellen.
- Funnel bei Aufforderung in der Tailscale-Verwaltungsseite freigeben.
- Warten, bis die öffentliche Adresse verfügbar ist; die erste Veröffentlichung kann mehrere Minuten dauern.

Der Zugriff wird durch den Sicherheitslink im QR-Code geschützt. Der Datenverkehr nutzt die Tailscale-Infrastruktur. Dieser Modus ist daher nicht ausschließlich lokal und setzt Vertrauen in Tailscale voraus.

## Linksicherheit

- **QR-Code und Link bei jedem Start neu erzeugen** erstellt für jeden Programmstart ein neues Zugriffstoken. Gespeicherte Links funktionieren nach einem Neustart nicht mehr.
- **Statischer QR-Code und Link** erlaubt ein Lesezeichen; jeder, der den vollständigen Link erhält, kann ihn jedoch bis zu einer Änderung der Sicherheitseinstellung wiederverwenden.

Behandle die vollständige Adresse wie ein Passwort und veröffentliche sie nicht.

## Mobilgerät im lokalen Netzwerk als Mikrofon verwenden

Webbrowser erlauben Mikrofonaufnahmen nur in einem sicheren Kontext. Für eine cloudfreie lokale Verbindung erstellt Voice2Win ein eigenes lokales Zertifikat einer Zertifizierungsstelle (CA) und ein HTTPS-Zertifikat.

1. Aktiviere die verschlüsselte lokale Verbindung.
2. Öffne oder scanne die separate Adresse zur Zertifikatsinstallation.
3. Installiere das erzeugte CA-Zertifikat auf dem Mobilgerät und markiere es ausdrücklich als vertrauenswürdig.
4. Scanne den eigentlichen Verbindungs-QR-Code erneut.
5. Erlaube den Mikrofonzugriff, wenn der Browser danach fragt.
6. Aktiviere **Audio über das Mobilgerät aufnehmen** und wähle das Mobilgerät in der Voice2Win-Liste **Aufnahmegerät** aus.

Nur ein Mobilgerät kann gleichzeitig Audio bereitstellen. Die Fernbedienung meldet, wenn ein anderes Gerät die Audioverbindung bereits verwendet.

Die Installation eines CA-Zertifikats erteilt dieser Zertifizierungsstelle Vertrauen auf dem Gerät. Installiere ausschließlich das vom eigenen Voice2Win-Computer erzeugte Zertifikat und entferne es, sobald die Funktion nicht mehr verwendet wird.

## Verbindungsprobleme beheben

1. Schließe die Fernbedienung und scanne den aktuellen QR-Code erneut.
2. Verwende **Verbindung neu aufbauen** im Hilfebereich.
3. Prüfe im lokalen Modus, ob beide Geräte dasselbe WLAN verwenden, und deaktiviere zum Test vorübergehend mobile Daten.
4. Aktualisiere die Liste der Netzwerkadapter und wähle den Adapter mit der aktiven lokalen Adresse des Computers.
5. Prüfe im Funnel-Modus Internetzugang auf beiden Geräten, Tailscale-Anmeldung, Funnel-Freigabe und die öffentliche [Tailscale-Statusseite](https://status.tailscale.com/).

Weitere Lösungen: [Problembehandlung](https://github.com/Appshines/Voice2Win/wiki/Deutsch-Problembehandlung).
