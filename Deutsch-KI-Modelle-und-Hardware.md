# KI-Modelle und Hardware

Voice2Win trennt drei Arten von Modellaufgaben. Wer den Unterschied kennt, kann Einstellungen für Modelle der künstlichen Intelligenz (KI) und Hardware leichter auswählen.

| Aufgabe | Zweck | Technik |
| --- | --- | --- |
| Haupttranskription | Normales Diktat, Sprachbefehle, Block-Transkription und erneute Transkription | Whisper oder Parakeet |
| Stream-Transkription | Sehr frühe vorläufige Ergebnisse während der Aufnahme | Separates Sherpa-ONNX-Onlinemodell |
| KI-Verbesserung | Überarbeitet oder verändert Text | Integriertes Gemma-Modell, Ollama, LM Studio oder freigegebene Voice2Win-Instanz |

Parakeet ist ein Hauptmodell für die Transkription und kein Stream-Modell.

## Whisper oder Parakeet

### Whisper

OpenAI Whisper bietet sehr gute Offline-Erkennung in vielen Sprachen. Es benötigt mehr Ressourcen und ist normalerweise langsamer als Parakeet. Für große Modelle und die Echtzeit-Block-Transkription wird Grafikkartenbeschleunigung empfohlen.

### Parakeet

NVIDIA Parakeet V3 ist wesentlich effizienter und liefert auf dem Hauptprozessor gute Leistung. Es kann etwas mehr Fehler als Whisper erzeugen und unterstützt weniger Sprachen. Wähle Parakeet, wenn Geschwindigkeit und geringer Ressourcenverbrauch wichtiger als die größte mehrsprachige Abdeckung sind.

Die Einstellungen unter **KI-Modelle** zeigen nur Modelle der ausgewählten Engine. Mit **Modelle verwalten** lassen sich Dateien herunterladen oder entfernen. Im Hauptfenster wird anschließend unter Aktuelles Modell zwischen den heruntergeladenen Modellen gewählt.

## Zuweisung der Laufzeitumgebung

Die Tabelle **Hauptprozessor (CPU)/Grafikkarten (GPU) und KI-Modellzuweisung** weist Audiotranskription und KI-Verbesserung unabhängig voneinander zu.

- **Hauptprozessor (CPU)** ist am kompatibelsten, kann aber langsamer sein.
- **Grafikkarte (GPU)** beschleunigt unterstützte Aufgaben und zeigt eine Leistungswarnung an, wenn die Aufgabe voraussichtlich langsam läuft oder der Grafikspeicher nicht ausreicht.
- **Ollama oder LM Studio** können die KI-Verbesserung über einen lokalen Server bereitstellen. Trage Host und Port ein, durchsuche bei Bedarf das lokale IPv4-Netzwerk, aktualisiere die Modellliste und wähle ein gemeldetes Modell.
- Eine **freigegebene Voice2Win-Instanz** kann Audiotranskription, KI-Verbesserung oder beides von einem anderen Computer bereitstellen.

Nach einer Änderung der Laufzeitumgebung wird das betroffene Modell im Hintergrund neu geladen. Dies kann etwas dauern.

## Beschleunigung nach Plattform

- Whisper und die integrierte KI-Verbesserung verwenden unter Windows und Linux Vulkan-Grafikbeschleunigung; macOS nutzt seinen nativen Grafikpfad.
- Parakeet und die Stream-Transkription unter Windows verwenden DirectML zur Grafikkartenbeschleunigung.
- Der Hauptprozessor bleibt als Ausweichmöglichkeit verfügbar.

Voice2Win liefert bewusst keine CUDA-Laufzeit mit, da sie die Paketgröße stark erhöhen würde. Ein aktueller Grafiktreiber mit Vulkan- oder DirectML-Unterstützung ist wichtiger als eine separate CUDA-Installation.

## Speicher planen

Sprach- und KI-Modelle können gleichzeitig geladen sein. Ihr gemeinsamer Speicherbedarf ist entscheidend:

- Reicht der Grafikspeicher nicht aus, wähle kleinere oder stärker quantisierte Modelle.
- Weise eine Aufgabe dem Hauptprozessor und die andere der Grafikkarte zu.
- Vermeide Modelle, deren Warnung den verfügbaren Arbeits- oder Grafikspeicher überschreitet; starkes Auslagern kann den ganzen Computer ausbremsen.
- Verwende den alternativen Speicherort für KI-Modelle, wenn nicht der Arbeitsspeicher, sondern der Speicherplatz begrenzt ist.

## Externe KI-Server

Ollama verwendet standardmäßig Port `11434`, LM Studio Port `1234`. Voice2Win fragt die Modellliste des gewählten Servers ab und sendet Verbesserungs-Prompts ausschließlich an diesen konfigurierten Server. Verfügbarkeit, Datenschutz und Modellverhalten liegen in der Verantwortung dieser Serverinstallation.

## Voice2Win-Laufzeit freigeben

Ein Voice2Win-Computer kann seine geladenen Sprach- und KI-Modelle anderen Voice2Win-Instanzen bereitstellen:

1. Aktiviere unter **Einstellungen → KI-Modelle** die Freigabe der Laufzeitumgebung.
2. Wähle einen Port und optional ein Passwort.
3. Füge auf dem anderen Computer eine freigegebene Voice2Win-Instanz hinzu. Trage Computername oder IPv4-Adresse, Port und Passwort ein oder durchsuche das lokale Netzwerk.
4. Weise Audiotranskription und/oder KI-Verbesserung der entfernten Zeile zu.

Auf dem freigebenden Computer werden verbundene Clients und die letzte Verwendung angezeigt. Halte die Versionen gleich; unterschiedliche Versionen können Kompatibilitätsprobleme verursachen. Eine Instanz, die selbst eine freigegebene Laufzeit verwendet, kann diese nicht weiterfreigeben.

Diese Funktion sendet Aufgabendaten über die konfigurierte Netzwerkverbindung. Verwende ein vertrauenswürdiges Netzwerk und ein Passwort, wenn andere Personen den Port erreichen können.
