# Gesprächsaufzeichnung

Die Gesprächsaufzeichnung erfasst eine Unterhaltung mit mehreren Personen, transkribiert die Sprache und ordnet Beiträge den erkannten Sprechern zu. Zusätzlich zum normalen Transkriptionsmodell verwendet sie separate Modelle zur Sprechererkennung.

## Funktion vorbereiten

1. Öffne **Einstellungen → Gesprächsaufzeichnung**.
2. Wähle ein Modell zur Sprechererkennung.
3. Lade die benötigten Dateien über **Modelle verwalten** herunter.
4. Kehre zur Registerkarte Gesprächsaufzeichnung zurück und aktiviere die Aufnahme.

Die verfügbaren Modellfamilien unterscheiden sich bei Lizenz und Qualität:

- **Standard** verwendet Pyannote Segmentation 3.0 mit CAM++-Einbettungen. Es ist kompakt und nutzt freizügige MIT-/Apache-2.0-Lizenzen, die sich für kommerzielle Nutzung eignen.
- **Hohe Qualität** verwendet Reverb Diarization mit NVIDIA-TitaNet-Large-Einbettungen für eine stärkere Sprechertrennung. Die Modelllizenz erlaubt ausschließlich nicht kommerzielle Nutzung.

Prüfe vor einer beruflichen oder kommerziellen Aufzeichnung die Modelllizenz.

## Während eines Gesprächs

- **Pause in Sekunden für einen neuen Abschnitt** bestimmt, ab welcher Sprechpause ein neuer Gesprächsabschnitt beginnt.
- **Erwartete Sprecher** kann auf Automatisch bleiben oder auf eine bekannte Anzahl gesetzt werden.
- Laufende und abgeschlossene Abschnitte zeigen ihren aktuellen Zustand an.
- Erkannte Personen erhalten zunächst allgemeine Namen wie Sprecher 1 und können anschließend umbenannt werden.
- Abschnitte und Sprecher lassen sich umbenennen; ein Beitrag kann einem anderen Sprecher zugeordnet werden.

Globale Diktier- und Sprachbefehl-Tastenkombinationen sind während einer aktiven Gesprächsaufzeichnung deaktiviert.

## Empfindlichkeitseinstellungen

**Empfindlichkeit der Sprechertrennung** bestimmt, wie schnell ähnliche Stimmen getrennt werden:

- Eine niedrigere Empfindlichkeit führt eher ähnliche Stimmen zusammen.
- Eine höhere Empfindlichkeit trennt ähnliche Stimmen stärker, kann aber zusätzliche Sprecher erzeugen.

**Empfindlichkeit der Spracherkennung** bestimmt die Lautstärkeschwelle, ab der ein erkannter Block als Sprache gilt. Höhere Werte unterdrücken Klicks und Hintergrundgeräusche stärker; niedrigere Werte erkennen leisere Sprache.

## Mit dem Ergebnis arbeiten

- Einen einzelnen Beitrag kopieren.
- Einen Beitrag oder vollständigen Abschnitt löschen.
- Das gesamte Gespräch mit optionalen Zeitstempeln öffnen.
- Den vollständigen Gesprächsverlauf löschen, sobald er nicht mehr benötigt wird.

## Optionale Faktenprüfung

Die Faktenprüfung lässt das konfigurierte lokale KI-Modell überprüfbare Aussagen erkennen und mit Wikipedia-Belegen vergleichen. Bewertungen lauten Richtig, Teilweise richtig, Falsch oder Nicht überprüfbar und enthalten einen Vertrauenswert sowie Quellenlinks.

Datenschutzgrenze: Der Gesprächstext wird von der konfigurierten KI-Laufzeit verarbeitet. Bei einem integrierten Modell bleibt er lokal. Nur kurze Suchbegriffe für die Enzyklopädie, nicht das vollständige Gespräch, werden an Wikipedia gesendet. Die Faktenprüfung erfordert eine konfigurierte KI-Verbesserung.

Die Sprechererkennung arbeitet probabilistisch. Sprecherzuordnungen und Ergebnisse der Faktenprüfung sind Hilfsmittel und keine verbindlichen Aufzeichnungen.
