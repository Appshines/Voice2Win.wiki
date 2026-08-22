# Einstellungsreferenz

Öffnen Sie die **Einstellungen** über die Zahnrad-Schaltfläche. **OK** speichert die Änderungen, **Abbrechen** verwirft sie. Änderungen an Modellen, Laufzeiten, Speicherorten oder Netzwerkdiensten können beim Übernehmen kurz eine Komponente neu laden.

Diese Seite ist als Entscheidungshilfe gedacht, nicht nur als Liste der Bedienelemente. Die Standardwerte sind für die meisten lokalen Windows-Installationen ein guter Ausgangspunkt. Ändern Sie jeweils nur eine zusammengehörige Einstellung, testen Sie in dem Programm, in das Sie tatsächlich diktieren, und behalten Sie den vorherigen Wert, bis das Ergebnis eindeutig besser ist.

## Sinnvolle Ausgangskonfigurationen

| Ziel | Empfohlener Ausgangspunkt |
| --- | --- |
| Zuverlässiges Alltagsdiktat in normalen Desktop-Programmen | Feste Transkriptionssprache, Einfügung über **Zwischenablage**, Wiederherstellung der Zwischenablage aktiviert, Standardwartezeiten, Audionormalisierung aktiviert |
| Diktat in Terminal oder Remote Desktop | Zuerst **Unicode** versuchen, wenn die Zwischenablage nicht weitergeleitet wird. Andernfalls **Zwischenablage** beibehalten und die vom entfernten Ziel erwartete Einfüge-Tastenkombination wählen. **Scan Code** für Programme verwenden, die nur auf tastaturähnliche Eingaben zuverlässig reagieren. |
| Lange Dokumente | Feste Sprache, gesprochene Satzzeichen, fortlaufende Formatierung, Einrast- oder Hybridmodus für die Tastenkombination, gespeicherte WAV-Aufnahmen |
| Kurze Suchfelder, Chats und Befehle | Abschlusspunkt entfernen; optional ersten Buchstaben kleinschreiben; der Haltemodus verhindert, dass die Aufnahme versehentlich aktiv bleibt |
| Vertrauliche oder speichersparende Nutzung | WAV-Speicherung deaktivieren, Aufbewahrungszeit der Transkriptionen prüfen, bei Bedenken gegenüber Zwischenablage-Überwachern nicht über die Zwischenablage einfügen und keine entfernten Laufzeiten verwenden |
| Geringste gefühlte Verzögerung | Echtzeitvorschau deaktivieren, wenn sie nicht gebraucht wird, schnelles lokales Modell/Laufzeit verwenden, Einfügewartezeiten niedrig lassen und KI-Ausgabe nicht vor dem Einfügen sammeln |

## Audiotranskription

### Sprache und Fachbegriffe

- **Transkriptionssprache**: Wählen Sie die Sprache, die Sie meistens sprechen. Eine feste Sprache startet normalerweise schneller und ist besonders bei kurzen Diktaten, Namen und ähnlich klingenden Wörtern zuverlässiger als **Automatisch**. Verwenden Sie die automatische Erkennung nur, wenn Sie zwischen Aufnahmen wirklich die Sprache wechseln; bei einer kurzen Äußerung hat die Spracherkennung wenig Material und kann sich leichter irren.
- **Eigene Fachbegriffe und Namen**: Tragen Sie ungewöhnliche Namen, Produktbegriffe, Abkürzungen und die gewünschte Schreibweise ein, die Whisper bevorzugen soll. Halten Sie die Liste gezielt: Sie lenkt die Erkennung, ist aber keine garantierte Suchen-und-Ersetzen-Regel. Eine große Liste gewöhnlicher Wörter kann unerwünschte Bevorzugungen erzeugen. Diese Hilfestellung ist für Whisper vorgesehen; eine andere Transkriptions-Engine verwendet sie möglicherweise nicht auf dieselbe Weise.

### Methode der Texteinfügung

Die beste Methode hängt vom Zielprogramm ab. Testen Sie im schwierigsten Programm, das Sie verwenden, nicht nur in einem einfachen Texteditor.

- **Zwischenablage**: Unter Windows die beste allgemeine Wahl und bei langen Texten, Sonderzeichen und komplexem Unicode meist am schnellsten. Voice2Win ersetzt die Zwischenablage vorübergehend, sendet den Einfügebefehl und kann den vorherigen Inhalt wiederherstellen. Zwischenablage-Manager oder andere Programme können den kurzzeitig enthaltenen Text sehen; in einer Remote-Sitzung kann die Weiterleitung der Zwischenablage abgeschaltet sein.
- **Unicode**: Unabhängig vom Tastaturlayout und eine gute erste Alternative für Remote-Sitzungen, Nicht-Windows-Systeme und Zeichen, die auf dem aktuellen Tastaturlayout nicht vorhanden sind. Manche Spiele, Terminals, ältere Programme und mit höheren Rechten laufende Fenster übernehmen simuliertes Unicode nicht zuverlässig.
- **Scan Code**: Verhält sich am ehesten wie eine physische Tastatur und kann bei älteren oder ungewöhnlichen Zielprogrammen helfen. Die Methode hängt vom aktiven Tastaturlayout ab; ein Zeichen ohne passende Taste kann fehlen oder falsch erscheinen. Bei langem Text ist sie normalerweise langsamer als ein einzelner Einfügevorgang über die Zwischenablage.
- **Verzögerung der Tastatursimulation (0–50 ms)**: Lassen Sie den Wert niedrig, solange Unicode oder Scan Code keine Zeichen verlieren oder vertauschen. Erhöhen Sie ihn in kleinen Schritten für langsame Programme, virtuelle Maschinen oder Remote Desktops. Die Einstellung verlangsamt nur die simulierten Tasten; sie verbessert nicht die Spracherkennung.
- **Zwischenablage für problematische Zielprogramme verwenden**: Lassen Sie dies bei Unicode oder Scan Code aktiviert, sofern die Zwischenablage nicht verboten ist. Voice2Win kann dann bei bekannten Programmen ausweichen, die simulierte Eingaben schlecht annehmen. Deaktivieren Sie es nur, wenn Datenschutz oder fehlende Zwischenablage-Weiterleitung gerade der Grund für die gewählte Tastatursimulation ist.

### Einzelheiten zur Zwischenablage

- **Wartezeit vor dem Einfügen (0–2000 ms, Standard 40 ms)**: Gibt der neuen Zwischenablage Zeit, verfügbar zu werden, bevor die Einfüge-Tastenkombination gesendet wird. Erhöhen Sie den Wert, wenn das Ziel gelegentlich den vorherigen Inhalt oder gar nichts einfügt, besonders bei einer Remote-Synchronisierung. Ein größerer Wert verzögert jede Einfügung entsprechend.
- **Einfüge-Tastenkombination**: Verwenden Sie **Strg+V** für normale Windows-Programme. Probieren Sie **Strg+Umschalt+V** oder **Umschalt+Einfg**, wenn ein Terminal, Remote Desktop oder KI-Werkzeug Strg+V nicht als reines Texteinfügen behandelt. Maßgeblich ist die Tastenkombination des endgültigen Ziels, nicht zwingend die des lokalen Remote-Desktop-Fensters.
- **Text bei KI-Aufbereitung sammeln und in einem Schritt einfügen**: Aktivieren Sie dies, wenn fortlaufend eintreffende KI-Ausgabe den Cursor verschiebt, Formatierung oder Autovervollständigung auslöst oder mehrere Rückgängig-Schritte erzeugt. Deaktivieren Sie es, wenn das frühestmögliche sichtbare Ergebnis wichtiger ist; beim Sammeln wird erst eingefügt, wenn die KI-Ausgabe vollständig ist.
- **Vorherigen Inhalt der Zwischenablage wiederherstellen**: Für normale Arbeit aktiviert lassen, damit Voice2Win zuvor kopierte Inhalte nicht zerstört. Nur deaktivieren, wenn das Diktat absichtlich in der Zwischenablage bleiben soll oder ein besonderes Ziel den Inhalt erst nach Abschluss des Einfügebefehls ausliest.
- **Wartezeit vor dem Wiederherstellen (0–2000 ms, Standard 120 ms)**: Erhöhen Sie den Wert, wenn das Ziel nichts oder nur einen Teil einfügt, weil der vorherige Zwischenablageinhalt zu früh zurückkommt. Verwenden Sie nur die tatsächlich nötige Dauer: Währenddessen steht der diktierte Text zwischenablagebewussten Programmen zur Verfügung.

### Diktatformatierung

Diese Optionen verändern den erkannten Text vor dem Einfügen. Sie helfen besonders, wenn Ihre Diktate einem gleichbleibenden Muster folgen.

- **Gesprochene Satzzeichen**: Für längere Texte aktivieren, wenn Ausdrücke wie „Komma“ oder „Fragezeichen“ in Satzzeichen umgewandelt werden sollen. Deaktiviert lassen, wenn diese Wörter wörtlicher Inhalt sein können oder Sie die automatische Zeichensetzung des Transkriptionsmodells bevorzugen.
- **Abschlusspunkt entfernen**: Sinnvoll für Suchfelder, Chatnachrichten, Formularfelder, Dateinamen und Sprachbefehle, in denen ein automatisch ergänzter Punkt stört. Für vollständige Sätze in Dokumenten und E-Mails deaktiviert lassen.
- **Ersten Buchstaben kleinschreiben**: Sinnvoll, wenn das Diktat meistens mitten in einen vorhandenen Satz eingefügt wird. Für neue Sätze, Überschriften, Namen und eigenständige Nachrichten deaktiviert lassen.
- **Aufeinanderfolgende Diktate im selben Programm verbinden**: Aktivieren, wenn Sie aus mehreren Aufnahmen einen Absatz zusammensetzen; Voice2Win kann Abstände und Satzkontext fortführen. Deaktivieren, wenn aufeinanderfolgende Aufnahmen meist in verschiedene Felder gehören oder Sie den Cursor dazwischen häufig von Hand bewegen.

### Spracherkennung und Aufnahme

- **Empfindlichkeit der Spracherkennung (0–100, Standard 35%)**: Niedrigere Werte akzeptieren leiseres Sprechen, können aber Atmen, Klicks oder Hintergrundgeräusche als Sprache behandeln. Höhere Werte filtern Geräusche stärker, können jedoch eine leise Stimme oder Wortenden verwerfen. Beginnen Sie beim Standardwert und ändern Sie ihn in kleinen Schritten, während Sie den Eingangspegel beobachten; das Mikrofon näher zu platzieren ist oft besser als ein Extremwert.
- **Aufnahmeanfang bereinigen (0–500 ms, Standard 250 ms)**: Unterdrückt Tastenklick, Griffgeräusch und Stille am Anfang. Erhöhen, wenn Aufnahmen mit einem Klick beginnen; verringern, wenn die erste Silbe abgeschnitten wird oder Sie direkt nach dem Tastendruck sehr kurze Wörter diktieren.
- **Aufnahme normalisieren (standardmäßig an, Ziel 85%)**: Für gewöhnliche Mikrofone und wechselnden Sprechabstand empfohlen, weil das Modell einen gleichmäßigeren Pegel erhält. Bei bereits normalisierten Studio- oder virtuellen Eingängen deaktivieren oder wenn die Normalisierung konstantes Hintergrundrauschen deutlich anhebt. Der Zielwert ist kein Mikrofonverstärker und kann übersteuertes Audio nicht reparieren.
- **WAV-Aufnahmen speichern (standardmäßig an)**: Aktiviert lassen, wenn Wiedergabe, erneute Transkription, Qualitätsvergleich oder Fehleranalyse wichtig sind. Deaktivieren, wenn Speicherbedarf oder Vertraulichkeit wichtiger sind. Audio benötigt üblicherweise deutlich mehr Speicher als Text.
- **Gespeicherte WAV-Aufnahmen löschen**: Entfernt das Audio, lässt aber den Transkriptionstext bestehen. Erst verwenden, wenn Wiedergabe und erneute Transkription nicht mehr benötigt werden; der Originalton lässt sich nach dem Löschen nicht wiederherstellen.

## Tastenkombination

### Aufnahmemodus

- **Halten**: Es wird nur aufgenommen, solange die Tastenkombination gehalten wird. Am besten für kurze, häufige Diktate und am sichersten, wenn eine versehentliche Hintergrundaufnahme vermieden werden muss.
- **Einrasten**: Einmal drücken zum Starten und erneut zum Stoppen. Am besten für längere Passagen, Barrierefreiheit oder freies Sprechen, erfordert aber eine bewusste Stopp-Aktion.
- **Hybrid / Doppeltipp**: Für kurze Aufnahmen halten oder doppelt tippen, um einzurasten. Der flexible Standard für gemischte Arbeit. Verwenden Sie stattdessen Halten, wenn versehentliche Doppeltipps die Aufnahme manchmal aktiv lassen.

### Auswahl der Kürzel und Rückmeldungen

- Vergeben Sie getrennte Kürzel für **Sprache zu Text** und **Sprachbefehl**. Bevorzugen Sie Kombinationen, die nicht bereits vom Betriebssystem, Tastaturtreiber, Remote Desktop oder Zielprogramm verwendet werden. Doppelte Voice2Win-Kürzel werden abgelehnt.
- Unter Windows kann Voice2Win normalerweise nicht in ein Programm mit höheren Rechten einfügen. Starten Sie Voice2Win nur dann erhöht, wenn Diktate in Administratorprogrammen wirklich nötig sind; erhöhte globale Eingaberechte vergrößern die Auswirkung von Programm- oder Konfigurationsfehlern.
- **Globale Audioausgabe stummschalten, solange die Tastenkombination gedrückt ist** hilft bei Lautsprechern, damit Systemton nicht zurück ins Mikrofon gelangt. Bei Kopfhörern oder wenn Sie eine Besprechung beziehungsweise Medien während der Aufnahme hören müssen, deaktivieren.
- Getrennte **Start- und Stoppsignale** verdeutlichen den Zustand von Einrast- und Hybridmodus, wenn die Anzeige nicht sichtbar ist. Bei Lautsprechern kurz und leise halten, damit das Mikrofon sie nicht aufnimmt. Dauer und Lautstärke für Barrierefreiheit erhöhen, nicht zur Behebung einer unzuverlässigen Kürzelerkennung.

## Allgemein

### Anzeige

- **Oberflächensprache** ändert Menüs und Beschriftungen, nicht die Transkriptionssprache.
- **Dunkles Design** ist eine visuelle Vorliebe und beeinflusst Erkennung oder Leistung nicht.
- **Anzeigestil**: Eine einfache Pegelanzeige lenkt am wenigsten ab; Wellenform oder Balken erleichtern das Erkennen der Sprachaktivität; Spektrumsdarstellungen zeigen mehr Einzelheiten, wirken aber unruhiger. Wählen Sie, was die Mikrofonaktivität bestätigt, ohne das Zielprogramm zu verdecken.
- **Farbschema, Position und Größe**: Verwenden Sie ein kontrastreiches Schema und eine Position außerhalb von Werkzeugleisten, Untertiteln und Textcursor. Eine größere Anzeige hilft bei Barrierefreiheit und Echtzeittext; eine kleine genügt, wenn nur der Aufnahmezustand wichtig ist.

### Programmverhalten

- **Autostart deaktiviert** passt bei gelegentlicher Nutzung. **Registrierungs-Autostart** ist unter Windows die normale Wahl nach der Anmeldung. **Aufgabenplanung** ist sinnvoll, wenn Startreihenfolge oder erhöhte Ausführung nötig sind. Unter Linux wird der benutzerbezogene Desktop-Autostart verwendet.
- **Mit Aufgabenplanung erhöht ausführen** sollte ausgeschaltet bleiben, solange Sie nicht in Administratorprogramme diktieren müssen. Erhöhung ist keine Leistungsoption, sondern verändert die Sicherheitsgrenze des globalen Tastaturzugriffs.
- **Autostart-Bestätigungsdialog anzeigen** hilft beim Prüfen einer neuen automatischen Startkonfiguration oder auf gemeinsam verwendeten Computern. Nur deaktivieren, wenn der Start vertrauenswürdig und unbeaufsichtigt erfolgen soll.
- **Startbildschirm anzeigen** ist hilfreich, wenn Modell- oder Laufzeitinitialisierung merklich dauert. Für einen unauffälligen Start im Infobereich deaktivieren.
- **Bereitschaftston** bestätigt besonders bei minimiertem Start, dass Initialisierung und Modellvorbereitung abgeschlossen sind. In stiller Umgebung deaktivieren; Dauer und Lautstärke nur so hoch wählen, dass das Signal sicher erkennbar ist.
- **Beim Schließen minimieren (standardmäßig an)** hält globale Tastenkombinationen verfügbar, nachdem das Hauptfenster geschlossen wurde. Deaktivieren, wenn die Schließen-Schaltfläche das Programm beenden soll.
- **Automatisch nach Updates suchen (standardmäßig an)** ist wegen Fehlerkorrekturen, Modell-/Laufzeitkompatibilität und Sicherheitsupdates empfohlen. Nur bei bewusst verwalteten oder vollständig offline betriebenen Installationen deaktivieren und stattdessen manuell prüfen.
- **Wöchentlichen Informationsdialog deaktivieren** blendet den wiederkehrenden Hinweis aus, wenn Sie ihn nicht mehr benötigen; Funktions- und Fehlermeldungen bleiben erhalten.
- **Status der Linux-Eingabeautomatisierung** ist eine Diagnoseanzeige. X11-kompatible Eingabeautomatisierung wird unterstützt; eine reine Wayland-Sitzung kann globale Tastenkombinationen und Texteinfügung einschränken. Falls nicht verfügbar, eine X11-Sitzung oder den vom Desktop angebotenen Kompatibilitätsmodus verwenden.

### Speicherorte und Aufbewahrung

- **Speicherort der Transkriptionen**: Wählen Sie einen zuverlässigen lokalen Ordner. Für vertrauliche Diktate einen verschlüsselten Speicherort verwenden und sicherstellen, dass Sicherungs- oder Synchronisierungssoftware nicht mit noch beschriebenen Dateien kollidiert. Ein langsames oder zeitweise nicht erreichbares Netzlaufwerk kann Verlaufsvorgänge verzögern.
- **Alte Transkriptionen löschen / maximales Alter**: Automatische Aufbewahrung aktivieren, wenn Datenschutzrichtlinie oder Speicherverbrauch wichtig sind. Wählen Sie eine Dauer, die Ihr realistisches Zeitfenster für Korrektur und erneute Transkription noch abdeckt. WAV-Dateien sind normalerweise der größte Teil des Verlaufs.
- **Modellspeicherort**: Bevorzugen Sie eine schnelle lokale SSD mit genügend freiem Platz. Wechsel- und Netzlaufwerke machen das Laden unzuverlässiger; ein getrenntes Laufwerk lässt Modelle scheinbar verschwinden.
- **Benutzerdefinierten Datenstamm verwenden / alle Programmdaten verschieben**: Sinnvoll für portable Installationen, kontrollierte Sicherungen oder um große Datenmengen vom Systemlaufwerk fernzuhalten. Ordner mit passenden Berechtigungen und genügend Platz wählen und bei Aufforderung neu starten. Dadurch werden lokale Daten verschoben; sie werden weder automatisch verschlüsselt noch hochgeladen.

## Echtzeit-Transkription

Die Echtzeit-Transkription ist eine Vorschau während des Sprechens. Maßgeblich bleibt die normale abschließende Transkription. Lassen Sie den Echtzeitmodus aus, wenn die Vorschau keinen Nutzen bringt: Das minimiert die Rechenlast und vermeidet, dass sich vorläufige Wörter auf dem Bildschirm ändern.

### Modus wählen

- **Block** lässt das Hauptmodell Whisper wiederholt über überlappende Audioabschnitte laufen. Wählen Sie diesen Modus, wenn die Vorschau dem späteren Whisper-Ergebnis ähneln soll und eine unterstützte Grafikkarte mit genügend Speicher vorhanden ist. Der Modus besitzt mehr Kontext, erzeugt aber erhebliche wiederholte GPU-Arbeit.
- **Stream** verwendet ein eigenes Sherpa-ONNX-Streamingmodell. Wählen Sie ihn für die früheste fortlaufende Rückmeldung oder wenn Block nicht verfügbar ist. Die Vorschau kann gröber sein und unterstützt nur die in den Einstellungen aufgeführten Sprachen; die normale abschließende Transkription darf weiterhin abweichen.
- **Maximale Anzeigehöhe** begrenzt den Bildschirmanteil der Vorschau. Für lange barrierefreie Texte erhöhen; verringern, wenn die Anzeige das Zielprogramm verdeckt. Die Erkennungsqualität ändert sich dadurch nicht.

### Block-Parameter

Die Standardwerte sind aufeinander abgestimmt. Stellen Sie sie vor einer Fehlersuche wieder her und ändern Sie jeweils nur einen Parameter.

- **Fenstergröße (Standard 10 s)**: Erhöhen, wenn Satzkontext fehlt oder längere Formulierungen zwischen Schnappschüssen stark wechseln. Größere Fenster dauern länger und benötigen mehr Rechenleistung/Speicher. Für schnellere einzelne Aktualisierungen auf leistungsfähiger Hardware verkleinern und dafür weniger Kontext akzeptieren.
- **Sprung-Intervall (Standard 3 s)**: Für häufigere Vorschauaktualisierung verringern; bei zu hoher GPU-Last erhöhen. Ein kleinerer Sprung startet mehr Transkriptionsläufe und macht den einzelnen Lauf nicht schneller.
- **Overlap / Kontext (Standard 20 s)**: Erhöhen, wenn Wörter an Blockgrenzen doppelt vorkommen, fehlen oder schlecht zusammengeführt werden. Zur Reduzierung wiederholter Arbeit verringern. Zu wenig Überlappung entfernt die Information, die zum Abgleich benachbarter Schnappschüsse nötig ist.
- **Vorhaltezeit (Standard 6 s)**: Erhöhen, wenn Wörter zu früh festgeschrieben werden und späterer Kontext sie noch korrigiert hätte. Verringern, wenn stabiler Text zu spät erscheint, und dafür mehr Änderungen akzeptieren.
- **Zeitgrenze bei Stille (Standard 1000 ms)**: Verringern, wenn Text nach einer Pause schnell feststehen soll. Erhöhen, wenn natürliche Denkpausen Gedanken zu früh trennen oder abschließen.
- **Zusätzliche Satzgrenzen-Prüfungen (Standard 2)**: Nur erhöhen, wenn Satzübergänge wiederholt falsch sind und GPU-Reserve besteht. Jede zusätzliche verschobene Transkription kostet Zeit. Bei 0 entfallen die Zusatzläufe; die zentrale Grenzenprüfung bleibt aktiv.
- **Verschiebefaktor (Standard 20%)**: Bestimmt, wie weit zusätzliche Prüffenster relativ zur Fenstergröße verschoben werden. Erhöhen, wenn eine breitere Umgebung um die Grenze hilft; verringern, wenn naher Kontext genügt. Wirkt nur zusammen mit zusätzlichen Prüfungen.

### Stream-Parameter und zwischengespeicherte Modelle

- **Laufzeit**: **CPU** bietet die größte Kompatibilität. **DirectML** kann auf unterstützten Windows-GPUs die Verzögerung senken, belegt aber GPU-Ressourcen, die auch das Hauptmodell benötigen kann.
- **Modellvariante**: **Schnell** für geringe Verzögerung und niedrigere Last wählen. **Genau** verwenden, wenn die Qualität der Vorschau wichtiger als ihre Geschwindigkeit ist.
- **Fenster für Satzverfeinerung (1–8, Standard 2)**: 1 schließt Sätze am schnellsten ab. Größere Werte behalten mehr Satzkontext für die Nachbearbeitung, verzögern jedoch das Festschreiben und benötigen mehr Arbeit. Der Standardwert ist ein praxistauglicher Mittelweg.
- **Zwischengespeicherte Modelle**: Das Löschen eines ungenutzten Modells gibt Speicherplatz frei. Wird diese Kombination aus Sprache, Laufzeit und Modell später wieder gewählt, muss sie erneut heruntergeladen werden, bevor die Vorschau bereit ist.

Siehe [Echtzeit-Transkription](https://github.com/Appshines/Voice2Win/wiki/Deutsch-Echtzeit-Transkription) für den vollständigen Ablauf und die Voraussetzungen.

## KI-Modelle

### Transkriptions-Engine und Modell

- **Whisper** ist die allgemeine Wahl für breite Sprachunterstützung und bewährte Modellvarianten. **Parakeet** kann attraktiv sein, wenn die unterstützten Sprachen und vorhandene Hardware zum Einsatz passen. Entscheiden Sie anhand eigener Aufnahmen; Sterne und Geschwindigkeitsschätzungen sind eine Orientierung, ersetzen aber keinen Test mit Ihrem Mikrofon, Ihrer Sprache und Ihrem Wortschatz.
- Größere oder hochwertigere Modelle benötigen üblicherweise mehr Speicher und Zeit, können aber schwieriges Audio besser erkennen. Beginnen Sie mit dem kleinsten Modell, das zuverlässig genau genug ist. Ein Modell, das Speicherdruck oder lange Warteschlangen verursacht, kann unpraktischer sein als ein etwas kleineres, das immer stabil fertig wird.
- Die Modellverwaltung lädt lokale Modelldateien herunter und löscht sie. Entfernen Sie kein Modell, das eine ausgewählte Engine oder ein Offline-Arbeitsablauf weiterhin benötigt.

### Laufzeitzuordnung

- Ordnen Sie **Audiotranskription** und **KI-Aufbereitung** unabhängig zu. Für wiederholte lokale Arbeit ist eine GPU meistens am besten; CPU ist die kompatible Ausweichlösung, kann aber deutlich langsamer sein. Eine Verteilung beider Aufgaben auf verschiedene Geräte kann Konkurrenz um GPU-Speicher vermeiden.
- Für **Ollama** oder **LM Studio** Servertyp, Adresse, Port und geladenes Modell auswählen. Netzwerksuche nur in einem vertrauenswürdigen Netzwerk verwenden und prüfen, ob das gewählte Modell auf dem Server tatsächlich verfügbar ist.
- Ein **entfernter KI-Server** oder ein anderer Voice2Win-Computer kann einen schwächeren Rechner entlasten, erzeugt aber Netzwerklatenz und überträgt je nach Aufgabe Audio oder Text an dieses System. Nur vertrauenswürdige Hosts und Netze verwenden.
- **Lokale Laufzeit freigeben** nur, wenn eine andere vertrauenswürdige Voice2Win-Installation sie braucht. Kennwort verwenden, den Port in der Firewall nur im vorgesehenen Netzwerkprofil zulassen und die Freigabe danach wieder abschalten. Verbundene Clients und Versionswarnungen helfen, unerwartete oder inkompatible Verbindungen zu erkennen.

### Parameter der KI-Aufbereitung

- **Kontextgröße (Standard 4096)**: Für langen markierten Text, lange Anweisungen oder Umformungen mit mehr Umgebung erhöhen. Mehr Kontext benötigt zusätzlichen Speicher und kann langsamer sein. Kurze Korrekturen werden dadurch nicht automatisch besser.
- **Maximale Tokenzahl (Standard 512)**: Erhöhen, wenn lange Überarbeitungen abgeschnitten werden. Verringern, um Antwortzeit und unerwartet lange Ausgaben zu begrenzen. Normale Diktatkorrektur benötigt selten einen sehr großen Wert.
- **Temperatur (Standard 0,2)**: Niedrige Werte sind wiederholbarer und eignen sich für Korrektur, Formatierung und Bedeutungserhalt. Nur für bewusst kreative Umformulierungen erhöhen; hohe Werte können Wortlaut oder Aussagen freier verändern.
- **Mindestlänge der Transkription für KI-Aufbereitung (Standard 20 Zeichen)**: Verringern, wenn auch sehr kurze Ausdrücke verarbeitet werden sollen. Erhöhen, um Modellstart/Verzögerung und überraschende Änderungen bei winzigen Eingaben wie „ja“ oder einem Namen zu vermeiden.
- **Systemanweisung**: Das ist die dauerhafte Anweisung für die normale KI-Aufbereitung. Gewünschte Sprache, Erhaltung von Sinn und Ton sowie die Ausgabe ausschließlich des fertigen Texts festlegen. Änderungen an unkritischem Text testen: Eine zu weit gefasste Anweisung kann das Diktat beantworten, übersetzen oder Erläuterungen hinzufügen, statt es zu korrigieren.
- **Alternativer Speicherort für KI-Modelle**: Eine schnelle lokale Festplatte mit genug Platz verwenden. Das Kopieren vorhandener Modelle vermeidet einen erneuten Download; allein das Wechseln des Ordners macht ein fehlendes oder inkompatibles Modell nicht nutzbar.

Siehe [KI-Modelle und Hardware](https://github.com/Appshines/Voice2Win/wiki/Deutsch-KI-Modelle-und-Hardware) und [KI-Verbesserung](https://github.com/Appshines/Voice2Win/wiki/Deutsch-KI-Verbesserung).

## Gesprächsaufzeichnung

- **Qualität des Sprechererkennungsmodells**: Das hochwertigere Modell bevorzugen, wenn ähnlich klingende Stimmen zuverlässig getrennt werden müssen und genügend Speicher/Leistung vorhanden ist. Für lange Sitzungen auf begrenzter Hardware ein leichteres Modell verwenden. Heruntergeladene Modelle werden sofort auswählbar.
- **Empfindlichkeit der Sprechertrennung**: Mit **Standard** beginnen. Erhöhen, wenn zwei verschiedene, ähnlich klingende Stimmen wiederholt zusammengefasst werden; dafür kann eine einzelne Person bei wechselnder Stimme, Entfernung oder Mikrofonrichtung als zusätzliche Sprecher erscheinen. Verringern, wenn eine Person wiederholt in mehrere Sprecher aufgeteilt wird; dafür können tatsächlich ähnliche Stimmen zusammenfallen.
- **Empfindlichkeit der Spracherkennung**: Erhöhen, wenn Klicks, Raumgeräusch oder stille Blöcke transkribiert werden. Verringern, wenn leise Sprecher fehlen. Diese Schranke entscheidet, ob ein Block überhaupt transkribiert wird; ein zu aggressiv verworfener Block kann nicht durch ein genaueres Transkriptionsmodell gerettet werden.
- **Abschlusspause (Standard 10 s, auf der Seite Gesprächsaufzeichnung)**: Kürzer wählen, wenn Abschnitte nach dem Sprechende schnell geschlossen werden sollen. Länger für bedächtige Gespräche mit ausgedehnten Denkpausen; Ergebnisse erscheinen später, Beiträge werden aber seltener geteilt.
- **Erwartete Sprecher (standardmäßig Automatisch, auf der Seite Gesprächsaufzeichnung)**: **Automatisch** beibehalten, wenn Personen hinzukommen oder gehen können. Bei einer festen Besprechung die bekannte Anzahl setzen, wenn die automatische Gruppierung eine falsche Zahl erzeugt. Eine falsche feste Zahl kann unpassende Stimmen zusammenzwingen oder eine Stimme aufteilen, um die Vorgabe zu erfüllen.

Sprechertrennung ist probabilistisch. Mikrofonabstand, gleichzeitiges Sprechen, Echo und wechselndes Hintergrundgeräusch spielen eine Rolle; manuelle Sprecherkorrekturen können weiterhin nötig sein. Siehe [Gesprächsaufzeichnung](https://github.com/Appshines/Voice2Win/wiki/Deutsch-Gespraechsaufzeichnung).

## Client-Verbindungen

Dieser nur im Entwicklermodus sichtbare Bereich konfiguriert den separaten Desktop-Begleitclient, der ein Mikrofon von einem anderen Computer im selben lokalen Netzwerk überträgt.

- Dienst nur aktivieren, solange Client-Mikrofone gebraucht werden. Den Netzwerkadapter wählen, der vom Client erreichbar ist; VPN- und virtuelle Adapter erzeugen häufig eine Kopplungsadresse, die der andere Computer nicht erreicht.
- Den Standardport beibehalten, sofern kein anderer Dienst ihn verwendet. Wenn der Client nicht verbindet, zuerst Adapter, lokale Firewall und dass beide Systeme im selben vertrauenswürdigen Netzwerk sind prüfen, bevor zufällige Ports ausprobiert werden.
- Kopplungs-URL beziehungsweise Token wie ein Geheimnis behandeln. Wer den Dienst erreichen kann und einen gültigen Token besitzt, kann eine Verbindung versuchen. Nach Änderungen an Adapter, Adresse, Port oder Token die URL neu erzeugen beziehungsweise verteilen.
- Der Status zeigt verfügbare Clients und deren Fähigkeiten. Audio wird von dem Client übertragen, der als Aufnahmegerät ausgewählt ist; bloßes Verbinden lässt nicht alle Mikrofone gleichzeitig aufnehmen.
- Es gibt keine Cloud-Weiterleitung. Das verbessert den Datenschutz, bedeutet aber auch, dass Routing, Firewall, Energiesparmodus und WLAN-Qualität Verfügbarkeit und Verzögerung direkt beeinflussen.

Siehe [Begleit-Client](https://github.com/Appshines/Voice2Win/wiki/Deutsch-Begleit-Client).

## Sinnvolle Reihenfolge bei Problemen

1. Das Problem in genau einem Zielprogramm nachstellen und KI-Aufbereitung sowie Echtzeitvorschau vorübergehend deaktivieren.
2. Bei falschen Wörtern zuerst Mikrofonpegel/Rauschen verbessern, eine feste Sprache wählen und ein anderes Transkriptionsmodell testen, bevor Einstellungen der Texteinfügung geändert werden.
3. Ist der Text richtig erkannt, aber falsch eingefügt, zuerst die Einfügemethode, dann die Einfüge-Tastenkombination ändern und erst danach nur die betreffende Wartezeit erhöhen.
4. Fehlt leise Sprache, die Erkennungsempfindlichkeit leicht verringern; werden Geräusche als Sprache behandelt, leicht erhöhen.
5. Bei hoher Auslastung zuerst den Echtzeitmodus deaktivieren oder sein Sprung-Intervall erhöhen, bevor die Qualität der abschließenden Transkription reduziert wird.
6. Standardwerte des betroffenen Bereichs wiederherstellen, wenn mehrere Änderungen das Ergebnis nicht mehr eindeutig erklärbar machen.
