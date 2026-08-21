# KI-Verbesserung

Die Verbesserung durch künstliche Intelligenz (KI) überarbeitet transkribierten Text mit einem lokalen Sprachmodell. Sie kann Formulierungen glätten, störende Wiederholungen entfernen, die Lesbarkeit verbessern und eigene Anweisungen befolgen. Die integrierten Modelle laufen auf dem eigenen Computer; der Text wird nicht an einen Cloud-Dienst gesendet.

## Aktivieren und Modell auswählen

Öffne die Registerkarte **KI-Verbesserung** und aktiviere die Funktion. Wähle ein Modell, das zum verfügbaren Arbeitsspeicher und Grafikspeicher passt, und lade es herunter. Voice2Win zeigt an, ob das Modell lokal verfügbar, im Ladevorgang, aktiv oder in einem Fehlerzustand ist.

Kleinere und stärker quantisierte Modelle laden schneller und benötigen weniger Speicher. Größere Modelle und Varianten mit höherer Genauigkeit können bessere Ergebnisse erzeugen, brauchen aber mehr Speicher und Zeit. Warnt Voice2Win davor, dass Sprach- und KI-Modell den Grafikspeicher nahezu oder vollständig auslasten, wähle ein kleineres Modell oder weise eine der Aufgaben dem Hauptprozessor zu.

## Standardverbesserung

Die **Standardanweisung (Standard-Prompt)** wird nach der normalen Spracherkennung automatisch ausgeführt, wenn sie aktiviert ist. Standardmäßig überarbeitet sie die Transkription, ohne deren Bedeutung zu verändern, und gibt ausschließlich den fertigen Text aus.

Ist die Standardanweisung deaktiviert, wird ein normales Diktat ohne KI-Verbesserung eingefügt.

## Eigene KI-Anweisungen

Für besondere Arbeitsabläufe können zusätzliche Prompts erstellt werden. Jeder Prompt besitzt:

- Einen Titel.
- Einen aktivierten oder deaktivierten Zustand.
- Eine eigene globale Tastenkombination.
- Den Anweisungstext für die Transkription.
- Eine Option, den aktuell markierten Text in die Anweisung zu übernehmen.
- Getrennte Anweisungstexte vor und nach dem markierten Inhalt.

Beim Drücken der Tastenkombination eines eigenen Prompts wird Sprache wie bei einem normalen Diktat aufgenommen. Anschließend verwendet Voice2Win diesen Prompt anstelle der Standardanweisung. Beispiele sind Zusammenfassen, Ändern des Schreibstils, Übersetzen oder Formatieren einer diktierten Notiz.

## KI-Verarbeitung und Ersetzen

Dieser Ablauf bearbeitet Text direkt in einer anderen Anwendung:

1. Markiere bearbeitbaren Text in der Zielanwendung.
2. Drücke die konfigurierte Tastenkombination für **KI-Verarbeitung und Ersetzen**.
3. Sprich eine Anweisung wie „Ins Englische übersetzen“ oder „Rechtschreibung korrigieren“.
4. Voice2Win kopiert die Auswahl, sendet den markierten Text und die gesprochene Anweisung an die konfigurierte KI-Laufzeit und ersetzt die Auswahl durch das Ergebnis.

Die Zielanwendung muss normale Kopier- und Einfügevorgänge unterstützen. Verändere Auswahl und Cursor nicht, solange der Vorgang läuft. Kann keine Auswahl kopiert werden, ist die Anweisung zu kurz oder liefert das Modell keine Ausgabe, bleibt der ursprüngliche Text unverändert und Voice2Win zeigt eine Meldung an.

## Parameter der KI-Verbesserung

Die Standardwerte eignen sich für die meisten Anwender:

| Einstellung | Standard | Wirkung |
| --- | ---: | --- |
| Kontextgröße | 4096 | Textmenge, die das Modell gleichzeitig berücksichtigen kann. Höhere Werte benötigen mehr Speicher. |
| Maximale Tokens | 512 | Maximale Ausgabelänge. Höhere Werte erlauben längere Ergebnisse. |
| Temperatur | 0,2 | Niedrigere Werte liefern zurückhaltendere und gleichmäßigere Ergebnisse; höhere Werte sind kreativer. |
| Minimale Transkriptionslänge | 20 Zeichen | Kürzere Aufnahmen überspringen die KI-Verbesserung. |
| System-Prompt | Integrierte Rolle und Regeln | Wird vor normalen Verbesserungs-Prompts gesendet. Bei leerem Wert wird kein System-Prompt gesendet. |

Der System-Prompt gilt nicht für Vorlagen von KI-Verarbeitung und Ersetzen, da diese bereits ihre vollständige Anweisung enthalten.

## Speicherorte und Laufzeitumgebungen

KI-Modelle verwenden normalerweise den allgemeinen Modellspeicher. Es kann ein alternativer Ordner für KI-Modelle festgelegt und vorhandene Downloads dorthin kopiert werden, vorzugsweise auf ein anderes Laufwerk.

Die KI-Verbesserung kann auf dem Hauptprozessor, einer kompatiblen Grafikkarte, Ollama, LM Studio oder einer freigegebenen Voice2Win-Instanz laufen. Siehe [KI-Modelle und Hardware](https://github.com/Appshines/Voice2Win/wiki/Deutsch-KI-Modelle-und-Hardware).
