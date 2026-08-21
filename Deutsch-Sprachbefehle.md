# Sprachbefehle

Sprachbefehle ordnen einer oder mehreren gesprochenen Formulierungen eine Aktion zu. Aktiviere die globale Tastenkombination für Sprachbefehle, sprich eine konfigurierte Formulierung und lasse die Tasten los oder beende die Aufnahme. Wird die Formulierung erkannt, führt Voice2Win die zugewiesene Aktion aus.

## Unterstützte Aktionen

- Ein normales Programm starten.
- Ein Befehlszeilenprogramm mit optionalen Argumenten und Arbeitsverzeichnis ausführen.
- Einen npm-Befehl für ein Node.js-Projekt ausführen.
- Einen Ordner öffnen.
- Ein Dokument mit seiner Standardanwendung öffnen.
- Eine Webseite im Standardbrowser öffnen. Fehlt das Protokoll, ergänzt Voice2Win `https://`.
- Eine globale Tastenkombination senden.

## Befehl erstellen

Verwende **Befehl hinzufügen** auf der Registerkarte Sprachbefehl. Der Assistent besteht aus drei Schritten:

1. **Befehlstexte sprechen oder eingeben** — Füge die Hauptformulierung und mögliche Alternativen hinzu. Formulierungen können auch mit dem aktuellen Transkriptionsmodell aufgenommen werden.
2. **Befehlstyp auswählen** — Wähle die Aktion und lege fest, ob sie ohne das kleine Befehlsfenster still ausgeführt werden soll.
3. **Ziel konfigurieren** — Wähle Programm, Ordner, Dokument, Webseite oder Tastenkombination. Programmstarts können Parameter und ein Arbeitsverzeichnis enthalten.

Ein Befehl kann alternative Formulierungen und bekannte Fehlerkennungen enthalten. Realistische Varianten verbessern die Zuordnung, ohne eine einzige genaue Formulierung auswendig lernen zu müssen.

## Aktionen mit Tastenkombinationen

Alle Tasten können gleichzeitig oder nacheinander erfasst werden. Die schrittweise Erfassung ist hilfreich, wenn die vollständige Kombination sofort eine andere Anwendung auslöst oder den Fokus wechselt.

## Sicherheitsbestätigung

Befehle, die Programme starten oder Eingaben automatisieren, können vor der Ausführung eine Bestätigung verlangen. Verfügbar sind:

- Ein Dialog mit einer Bestätigungsschaltfläche.
- Eine zweite gesprochene Bestätigungsformulierung.

Mehrere erlaubte gesprochene Bestätigungen werden durch Kommas getrennt. Eine ausstehende Bestätigung verfällt, wenn sie nicht rechtzeitig abgeschlossen wird.

## Erkennungsergebnisse

- Ein erkannter Befehl wird vor oder während der Ausführung angezeigt, sofern die stille Ausführung nicht aktiviert ist.
- Kann eine Spracheingabe keinem Befehl zugeordnet werden, lässt sich die erkannte Formulierung als neuer Befehl oder als Variante eines vorhandenen Befehls übernehmen.
- Die Liste konfigurierter Befehle kann durchsucht werden; jeder Befehl lässt sich bearbeiten oder löschen.

## Aufnahmemodi und Tonsignale

Sprachbefehle verwenden das unter **Einstellungen → Tastenkombination** festgelegte Verhalten „Gedrückt halten“, „Einrasten“ oder „Hybrid mit Doppeltippen“. Start- und Stopptöne, Lautstärke, Dauer und Tastenkombination können separat eingestellt werden.

Während einer aktiven Gesprächsaufzeichnung sind die globalen Tastenkombinationen für Sprache zu Text und Sprachbefehl deaktiviert, damit keine konkurrierenden Mikrofonaufnahmen entstehen.

> Plattformhinweis: Sprachbefehle und Fernzugriffsfunktionen stehen in abgeschotteten macOS-Builds nicht zur Verfügung, wenn das Betriebssystem den erforderlichen Programmstart oder die globale Automatisierung verhindert.
