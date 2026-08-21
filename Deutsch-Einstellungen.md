# Einstellungsreferenz

Öffne die Einstellungen mit der Zahnrad-Schaltfläche. **OK** prüft und speichert die Änderungen; **Abbrechen** verwirft die im Dialog vorgenommenen Änderungen. Einige Anpassungen laden Modelle oder Netzwerkdienste im Hintergrund neu.

## Audiotranskription

### Sprache und Einfügung

- **Transkriptionssprache** — hauptsächlich gesprochene Sprache und Ausgabesprache. Eine feste Auswahl ist normalerweise zuverlässiger als Automatisch.
- **Verzögerung der Tastatursimulation** — 0–50 Millisekunden zwischen simulierten Tastenereignissen. Erhöhe den Wert, wenn die Zielanwendung Zeichen verliert oder vertauscht.
- **Tastatursimulation** — Zwischenablage, Unicode oder Scancode. Zwischenablage ist unter Windows Standard, Unicode unter macOS und Linux.
- **Wartezeit vor dem Einfügen** — Verzögerung zur Stabilisierung der Zwischenablage von 0–2000 Millisekunden; Standard ist 40.
- **Tastenkombination zum Einfügen** — wählt die Einfügekombination. Alternativen können bei Remotedesktop- oder Terminalanwendungen helfen.
- **KI-Ausgabe sammeln und in einem Schritt einfügen** — verhindert eine teilweise Einfügung, solange der KI-Text noch eintrifft; standardmäßig deaktiviert.
- **Vorherige Zwischenablage wiederherstellen** — stellt die Zwischenablage nach dem Einfügen wieder her; standardmäßig aktiviert.
- **Wartezeit vor dem Wiederherstellen** — Standard sind 120 Millisekunden.
- **Zwischenablage für problematische Zielanwendungen verwenden** — bevorzugt bei bekannten schwierigen Zielprogrammen automatisch den robusten Zwischenablageweg; standardmäßig aktiviert.

### Diktatformatierung

- Gesprochene Satzzeichen umwandeln.
- Einen abschließenden Punkt entfernen.
- Den ersten Buchstaben kleinschreiben.
- Aufeinanderfolgende Diktate in derselben Anwendung verbinden.

### Aufnahme

- **Empfindlichkeit der Spracherkennung** — 0–100 Prozent; niedrigere Werte erkennen leisere Sprache. Standard sind 35 Prozent.
- **Aufnahmestart bereinigen** — ignoriert die ersten 0–500 Millisekunden, um Tasten- und Handhabungsgeräusche zu entfernen. Standard sind 250 Millisekunden.
- **Audioaufnahme automatisch normalisieren** — standardmäßig aktiviert, Zielpegel 85 Prozent.
- **Aufnahmen als WAV-Dateien speichern** — standardmäßig aktiviert und für Wiedergabe sowie erneute Transkription erforderlich.
- **Vorhandene WAV-Dateien löschen** — entfernt gespeichertes Audio, lässt aber den Transkriptionstext bestehen.
- **Eigene Fachbegriffe und Namen** — unterstützt Whisper bei ungewöhnlichen Schreibweisen, Namen und Fachbegriffen.

## Tastenkombination

- Aufnahmeverhalten „Gedrückt halten“, „Einrasten“ oder „Hybrid mit Doppeltippen“ auswählen.
- Globale Audioausgabe während einer gedrückten Tastenkombination stummschalten; standardmäßig aktiviert.
- Getrennte Tastenkombinationen für Sprache zu Text und Sprachbefehl festlegen.
- Start- und Stoppsignale für beide Tastenkombinationen unabhängig aktivieren.
- Ein integriertes oder eigenes Signal wählen und Dauer sowie Lautstärke einstellen.
- Doppelte globale Tastenkombinationen werden abgelehnt, damit keine zwei Aktionen miteinander konkurrieren.

## Allgemein

### Anzeige

- **Sprache** ändert die Sprache der Benutzeroberfläche.
- **Dunkles Design verwenden** wechselt zwischen heller und dunkler Darstellung.
- **Stil der Aufnahmeanzeige** — Einfacher Pegel, Welle, Wellenbalken, Wellenpegel oder Spektrum.
- **Farbschema** — Koralle, Ozean, Violett, Smaragd, Sonnenuntergang, Himmel, Rose, Minze, Bernstein oder Schiefer.
- **Position und Größe** — oben, mittig oder unten kombiniert mit klein, mittel oder groß.

### Programmverhalten

- **Automatischer Start** — plattformspezifisch. Windows bietet Deaktiviert, einen verzögerten Explorer-/Registrierungsstart, die Aufgabenplanung oder bei paketierten Apps die Anmeldeeinstellung. Linux verwendet den XDG-Autostartstandard von freedesktop.org; macOS ein Anmeldeobjekt.
- **Immer mit erhöhten Rechten starten** — Windows-Aufgabenplanungsoption zum Einfügen in Anwendungen, die ebenfalls mit erhöhten Rechten laufen.
- **Hinweisdialog zum Erlauben der Texteingabe beim automatischen Start anzeigen** — unterstützt den Umgang mit Windows-Sicherheitsverhalten.
- **Startbildschirm während des Modellladens anzeigen** — zeigt beim automatischen Start den Fortschritt an.
- **Ton abspielen, sobald das Modell geladen ist** — standardmäßig aktiviert; Klang, Dauer und Lautstärke sind wählbar.
- **Programm beim Schließen minimieren** — standardmäßig aktiviert.
- **Automatisch nach Aktualisierungen suchen** — standardmäßig aktiviert.

Unter Linux zeigt der Status **Globale Tastenkombinationen und Texteinfügung**, ob die aktuelle X11- oder Wayland-Sitzung Eingabeautomatisierung unterstützt.

### Speicherorte

- **Transkriptionen speichern in** — täglicher Textverlauf und optionale WAV-Aufnahmen.
- **Alte Transkriptionen löschen/Maximales Alter in Tagen** — entfernt automatisch ältere Verläufe; standardmäßig deaktiviert.
- **Modelle speichern in** — Speicherort für Haupt- und Stream-Modelle.
- **Alle Anwendungsdaten unter meinem Benutzerordner erstellen oder verschieben** — verlegt Einstellungen, Protokolle, Modelle und Verlauf unter einen ausgewählten benutzereigenen Stammordner. Der Umzug erfolgt beim Neustart.

## Echtzeit-Transkription

- Vorläufigen Text während der Aufnahme aktivieren oder deaktivieren.
- Block-Transkription oder Stream-Transkription wählen.
- Die Texthöhe auf 10–90 Prozent der Bildschirmhöhe begrenzen; Standard sind 50 Prozent.
- Fenster, Intervall, Überlappung, Stabilität, Stille und Satzkorrektur für den Blockmodus einstellen.
- Laufzeitumgebung, schnelles oder genaues Modell, Satzfenster und zwischengespeicherte Stream-Modelle konfigurieren.

Auswirkungen und Standardwerte werden unter [Echtzeit-Transkription](https://github.com/Appshines/Voice2Win/wiki/Deutsch-Echtzeit-Transkription) ausführlich erklärt.

## KI-Modelle

- Whisper oder Parakeet und ein heruntergeladenes Modell auswählen.
- Downloads für beide Transkriptionsengines verwalten.
- Audiotranskription und KI-Verbesserung dem Hauptprozessor, einer Grafikkarte, einem KI-Server oder einem anderen Voice2Win-Computer zuweisen.
- Ollama- und LM-Studio-Profile hinzufügen und Server im lokalen IPv4-Netzwerk suchen.
- Die lokale Laufzeit über einen Port und ein optionales Passwort für andere Voice2Win-Instanzen freigeben.
- KI-Kontextgröße, maximale Tokens, Temperatur, minimale Transkriptionslänge, System-Prompt und alternativen Modellspeicher einstellen.

Siehe [KI-Modelle und Hardware](https://github.com/Appshines/Voice2Win/wiki/Deutsch-KI-Modelle-und-Hardware) und [KI-Verbesserung](https://github.com/Appshines/Voice2Win/wiki/Deutsch-KI-Verbesserung).

## Gesprächsaufzeichnung

- Modell zur Sprechererkennung auswählen und verwalten.
- Empfindlichkeit der Sprechertrennung von Niedrig bis Sehr hoch einstellen.
- Empfindlichkeit der Spracherkennung zwischen 0 und 100 Prozent einstellen.

## Client-Verbindungen

Diese Registerkarte ist nur im Entwicklermodus sichtbar. Sie steuert den getrennten Server im selben Netzwerk, den der Windows-Begleit-Client verwendet:

- Client-Verbindungen erlauben.
- Port und Netzwerkadapter auswählen.
- Die tokengeschützte Verbindungsadresse kopieren.
- Verbundene Clients und ihre verfügbaren Funktionen für Mikrofon, Tastenkombinationen oder beides prüfen.

Siehe [Begleit-Client](https://github.com/Appshines/Voice2Win/wiki/Deutsch-Begleit-Client).
