# Wiki pflegen

GitHub-Wikis sind getrennte Git-Repositorys. Die GitHub Command Line Interface (`gh`) kann Git authentifizieren, ein Wiki aktivieren oder öffnen und Repository-Informationen liefern. Einen eigenen integrierten Befehl zum Erstellen oder Bearbeiten von Wiki-Seiten enthält sie derzeit nicht.

## Einmalige Einrichtung

Die erste Seite muss vorhanden sein, bevor GitHub das Wiki-Repository zum Klonen bereitstellt. Dieses Wiki ist bereits initialisiert, daher können Verantwortliche direkt mit dem lokalen Ablauf beginnen.

Authentifizierung und Git-Anmeldeinformationen einrichten:

```powershell
gh auth login
gh auth setup-git
```

Wiki-Repository klonen:

```powershell
git clone https://github.com/Appshines/Voice2Win.wiki.git
Set-Location Voice2Win.wiki
```

## Bearbeiten und veröffentlichen

Jede Markdown-Datei entspricht einer Seite. Der Dateiname wird zur Seitenadresse; `Getting-Started.md` erscheint beispielsweise als `Getting-Started`. `_Sidebar.md` steuert die Navigationsleiste.

Nach der Bearbeitung:

```powershell
git add --all
git commit -m "Update Voice2Win user guide"
git push
```

Nur Änderungen, die in den Standardbranch des Wiki-Repositorys übertragen wurden, sind für Leser sichtbar.

## Nützliche GitHub-CLI-Befehle

Wiki öffnen:

```powershell
gh browse --wiki --repo Appshines/Voice2Win
```

Prüfen, ob die Funktion aktiviert ist:

```powershell
gh repo view Appshines/Voice2Win --json hasWikiEnabled
```

Bei Bedarf aktivieren:

```powershell
gh repo edit Appshines/Voice2Win --enable-wiki
```

## Inhaltsregeln

- Inhalte nach Sprache in der Sidebar gruppieren.
- Die Startseiten kurz halten und Einzelheiten auf eigene Themenseiten verteilen.
- `_Sidebar.md` aktualisieren, wenn eine Seite hinzugefügt, entfernt oder umbenannt wird.
- Stabile Beschreibungen gegenüber versionsabhängigen Screenshots und genauen Download-Dateinamen bevorzugen.
- Plattformunterschiede ausdrücklich erklären.
- Abkürzungen bei ihrer ersten Verwendung auf einer Seite ausschreiben.
- Niemals Kopplungstoken, Passwörter, private Protokolle oder persönliche Aufnahmen veröffentlichen.
- Nach einer Seitenumbenennung alle internen Links prüfen.

Offizielle GitHub-Anleitung: [Wiki-Seiten hinzufügen oder bearbeiten](https://docs.github.com/de/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).
