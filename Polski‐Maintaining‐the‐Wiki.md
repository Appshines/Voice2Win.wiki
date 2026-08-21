# Utrzymanie Wiki

Wiki GitHub to oddzielne repozytoria Git. Interfejs wiersza poleceń GitHub (`gh`) może uwierzytelniać Git, włączać lub otwierać wiki oraz zapewniać kontekst repozytorium, ale obecnie nie zawiera natywnego polecenia do tworzenia lub edytowania stron wiki.

## Konfiguracja jednorazowa

Zanim GitHub udostępni repozytorium wiki do klonowania, musi istnieć pierwsza strona. Ta Wiki jest już zainicjowana, więc opiekunowie mogą bezpośrednio korzystać z lokalnego przepływu pracy.

Uwierzytelnij i skonfiguruj obsługę poświadczeń Git:

```powershell
gh auth login
gh auth setup-git
```

Sklonuj repozytorium wiki:

```powershell
git clone https://github.com/Appshines/Voice2Win.wiki.git
Set-Location Voice2Win.wiki
```

## Edytuj i publikuj

Każdy plik Markdown to jedna strona. Nazwa pliku staje się adresem strony; na przykład `Getting-Started.md` jest publikowany jako `Getting-Started`. `_Sidebar.md` steruje bocznym paskiem nawigacji.

Po edycji:

```powershell
git add --all
git commit -m "Update Voice2Win user guide"
git push
```

Tylko zmiany przesłane do domyślnej gałęzi repozytorium wiki stają się widoczne dla czytelników.

## Przydatne polecenia CLI GitHuba

Otwórz wiki:

```powershell
gh browse --wiki --repo Appshines/Voice2Win
```

Sprawdź, czy funkcja jest włączona:

```powershell
gh repo view Appshines/Voice2Win --json hasWikiEnabled
```

Włącz, jeśli to konieczne:

```powershell
gh repo edit Appshines/Voice2Win --enable-wiki
```

## Konwencje dotyczące treści

- Grupuj strony według języka i zachowuj spójne etykiety w każdym języku.
- Staraj się, aby **Strona główna** była krótka i kieruj szczegółowe informacje do odpowiednich stron.
- Aktualizuj `_Sidebar.md` za każdym razem, gdy strona jest dodawana, usuwana lub zmieniana jest jej nazwa.
- Preferuj stabilne opisy zamiast zrzutów ekranu dotyczących konkretnej wersji lub dokładnych nazw plików do pobrania.
- Wyraźnie dokumentuj różnice między platformami.
- Wyjaśnij skrót, gdy pojawia się on na stronie po raz pierwszy.
- Nigdy nie publikuj tokenów parowania, haseł, prywatnych dzienników ani osobistych nagrań.
- Przetestuj każdy link wewnętrzny po zmianie nazwy strony.

Oficjalny przewodnik GitHuba: [Dodawanie lub edytowanie stron wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).

