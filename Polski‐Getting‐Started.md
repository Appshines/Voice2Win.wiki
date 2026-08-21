# Pierwsze kroki

## Instalacja

### Okna

Zainstaluj Voice2Win ze sklepu [Microsoft Store] (https://apps.microsoft.com/). Wersja Store otrzymuje aktualizacje poprzez normalny mechanizm aktualizacji Microsoft Store.

### macOS

Pobierz najnowszy obraz dysku Apple Silicon z [Wersje GitHub](https://github.com/Appshines/Voice2Win/releases). Nazwa pliku jest zgodna ze wzorcem `Voice2Win_macOS_x.y.z_arm64.dmg`.

### Linuksa

Pobierz pakiet pasujący do Twojej dystrybucji z [Wersje GitHub](https://github.com/Appshines/Voice2Win/releases):

| Pakiet | Użyj go do |
| --- | --- |
| Obraz aplikacji | Większość dystrybucji; nie wymaga instalacji |
| `.deb` | Debian, Ubuntu i Linux Mint |
| `.rpm` | Fedora i openSUSE |
| `.tar.gz` | Ogólne archiwum dla innych dystrybucji |

W przypadku AppImage należy uczynić plik wykonywalnym przed jego uruchomieniem:

```bash
chmod +x Voice2Win_Linux_*.AppImage
./Voice2Win_Linux_*.AppImage
```

Linux działa najlepiej w sesji pulpitu X11. W czystej sesji Wayland globalne skróty klawiaturowe i automatyczne wstawianie tekstu mogą nie być dostępne. Do wejścia mikrofonowego wymagany jest PulseAudio lub PipeWire z `pipewire-pulse`.

## Kreator konfiguracji pierwszego uruchomienia

Kreator konfiguracji przygotowuje aplikację w kilku krokach:

1. **Wybierz Mikrofon** — mów normalnie i obserwuj wskaźniki poziomu. Voice2Win proponuje mikrofon z najsilniejszym wykrytym sygnałem, ale możesz wybrać inne urządzenie.
2. **Wybierz język transkrypcji** — wybierz język, którym głównie mówisz i który chcesz jako wynik. Popularne obce słowa są zwykle obsługiwane automatycznie. Dostępne jest automatyczne wykrywanie języka, ale stały język zwykle daje bardziej przewidywalne wyniki.
3. **Wybierz, kiedy tekst ma się pojawiać** — wybierz transkrypcję w czasie rzeczywistym dla wcześniejszego tekstu wstępnego lub transkrypcję po nagraniu, aby uzyskać najprostszy i dokładny przebieg pracy.
4. **Wybierz sygnał dźwiękowy** — zdecyduj, czy inne dźwięki mają być wyciszone podczas przytrzymywania skrótu oraz czy mają być odtwarzane sygnały startu i zatrzymania.
5. **Przejrzyj sprzęt** — kreator pokazuje wykryty główny procesor, pamięć, karty graficzne i pamięć graficzną.
6. **Automatyczny wybór modelu** — Voice2Win wybiera odpowiednie modele pod kątem sprzętu i wybranych opcji, pobiera je i aktywuje.

Modele mogą być duże. Pozostaw aplikację otwartą do czasu, aż każdy etap przygotowawczy poinformuje o jej zakończeniu. Pobieranie modeli wymaga dostępu do Internetu; późniejsze rozpoznawanie mowy i lokalne przetwarzanie AI nie.

## Twoje pierwsze dyktando

1. Otwórz aplikację docelową i umieść kursor tekstowy w miejscu, w którym powinno pojawić się dyktando.
2. Przytrzymaj skonfigurowany skrót klawiaturowy zamiany mowy na tekst.
3. Mów wyraźnie i z normalną głośnością.
4. Zwolnij skrót. Voice2Win transkrybuje nagranie i wstawia wynik w zapisanej pozycji kursora.

Jeśli wybrałeś tryb zatrzaskowy, naciśnij krótko i zwolnij skrót, aby rozpocząć nagrywanie, a następnie naciśnij go ponownie, aby zatrzymać. Zobacz [Mowa na tekst](https://github.com/Appshines/Voice2Win/wiki/Polski-Speech-to-Text) dla wszystkich trybów nagrywania.

## Okno główne w skrócie

- **Urządzenie nagrywające** wybiera mikrofon lokalny, podłączone urządzenie mobilne lub podłączonego klienta towarzyszącego.
- **Bieżący model** wybiera pobrany model dla aktywnego silnika transkrypcji.
- **Język transkrypcji** steruje głównym językiem mówionym i językiem wyjściowym.
- Zakładki otwierają funkcję Mowa na tekst, Nagrywanie rozmów, Polecenia głosowe, Ulepszanie AI i Połącz urządzenie mobilne.
- Przycisk różdżki ponownie uruchamia kreatora konfiguracji.
- Przycisk koła zębatego otwiera Ustawienia.

## Zalecane wybory początkowe

- Zachowaj domyślny automatyczny wybór modelu, chyba że znasz już kompromisy w zakresie pamięci i szybkości.
- Wybierz stały język transkrypcji.
- Zacznij od domyślnego trybu skrótu wstrzymanego do nagrania.
- Włącz normalizację dźwięku i usuwanie szumów początkowych.
- Zachowaj wstawianie schowka w systemie Windows, chyba że aplikacja docelowa ma z tym konkretny problem.

Dalej: [Mowa na tekst](https://github.com/Appshines/Voice2Win/wiki/Polski-Speech-to-Text).


