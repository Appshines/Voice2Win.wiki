# Underhålla Wiki

GitHub-wikis är separata Git-arkiv. GitHubs kommandoradsgränssnitt (`gh`) kan autentisera Git, aktivera eller öppna en wiki och tillhandahålla arkivkontext, men det innehåller för närvarande inte ett inbyggt kommando för att skapa eller redigera wikisidor.

## Engångsinställning

Den första sidan måste finnas innan GitHub exponerar wiki-förrådet för kloning. Denna Wiki är redan initierad, så underhållare kan använda det lokala arbetsflödet direkt.

Autentisera och konfigurera Git-autentiseringshantering:

```powershell
gh auth login
gh auth setup-git
```

Klona wiki-förrådet:

```powershell
git clone https://github.com/Appshines/Voice2Win.wiki.git
Set-Location Voice2Win.wiki
```

## Redigera och publicera

Varje Markdown-fil är en sida. Filnamnet blir sidans adress; till exempel publiceras `Getting-Started.md` som `Getting-Started`. `_Sidebar.md` styr sidofältet för navigering.

Efter redigering:

```powershell
git add --all
git commit -m "Update Voice2Win user guide"
git push
```

Endast ändringar som skickas till wiki-förvarets standardgren blir synliga för läsare.

## Användbara GitHub CLI-kommandon

Öppna wikin:

```powershell
gh browse --wiki --repo Appshines/Voice2Win
```

Kontrollera att funktionen är aktiverad:

```powershell
gh repo view Appshines/Voice2Win --json hasWikiEnabled
```

Aktivera det om det behövs:

```powershell
gh repo edit Appshines/Voice2Win --enable-wiki
```

## Innehållskonventioner

- Gruppera sidor efter språk och använd konsekventa etiketter inom varje språk.
- Håll **Hem** kort och dirigera detaljerad information till fokuserade sidor.
- Uppdatera `_Sidebar.md` när en sida läggs till, tas bort eller byter namn.
- Föredrar stabila beskrivningar framför versionsspecifika skärmdumpar eller exakta nedladdningsfilnamn.
- Dokumentera plattformsskillnader uttryckligen.
- Förklara en förkortning första gången den dyker upp på en sida.
- Publicera aldrig parningstokens, lösenord, privata loggar eller personliga inspelningar.
- Testa alla interna länkar efter att du har bytt namn på en sida.

GitHubs officiella guide: [Lägga till eller redigera wiki-sidor](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).

