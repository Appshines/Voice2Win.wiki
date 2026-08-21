# Ustawienia — odniesienie

Otwórz Ustawienia za pomocą przycisku koła zębatego. **OK** zatwierdza i zapisuje zmiany; **Anuluj** odrzuca zmiany dokonane w oknie dialogowym. Niektóre zmiany powodują ponowne załadowanie modeli lub ponowne uruchomienie usług sieciowych w tle.

## Transkrypcja audio

### Język i wstawianie

- **Język transkrypcji** — główny język mówiony i wyjściowy. Stały wybór jest zwykle bardziej niezawodny niż Automatyczny.
- **Opóźnienie symulacji klawiatury** — 0–50 milisekund pomiędzy symulowanymi kluczowymi zdarzeniami; zwiększ go, gdy aplikacja docelowa utraci znaki lub zmieni ich kolejność.
- **Symulacja klawiatury** — Schowek, Unicode lub kod skanowania. Schowek jest domyślnym ustawieniem systemu Windows; Unicode jest domyślnym ustawieniem w macOS i Linux.
- **Czas oczekiwania przed wstawieniem** — opóźnienie stabilizacji schowka, 0–2000 milisekund; domyślnie 40.
- **Kombinacja klawiszy wklejenia** — wybiera skrót wklejania. Alternatywy mogą pomóc w aplikacjach zdalnego pulpitu lub terminali.
- **Zbieraj dane wyjściowe AI i wstaw je w jednym kroku** — zapobiega częściowemu wstawieniu, gdy tekst AI wciąż napływa; domyślnie wyłączone.
- **Przywróć poprzedni schowek** — przywraca schowek po wklejeniu; domyślnie włączone.
- **Czas oczekiwania przed przywróceniem** — domyślnie 120 milisekund.
- **Użyj schowka w przypadku problematycznych aplikacji docelowych** — automatycznie preferuje solidną ścieżkę schowka dla znanych trudnych celów; domyślnie włączone.

### Formatowanie dyktowania

- Konwersja mówionej interpunkcji.
- Usuń jedną końcową kropkę.
- Małą pierwszą literę.
- Połącz kolejne nagrania w tej samej aplikacji.

### Nagrywanie

- **Czułość wykrywania mowy** — 0–100 procent; niższe wartości wykrywają cichszą mowę. Domyślne 35 procent.
- **Rozpoczęcie nagrywania czyszczenia** — ignoruje pierwsze 0–500 milisekund w celu usunięcia szumów klawiszy i obsługi. Domyślnie 250 milisekund.
- **Automatyczna normalizacja nagrywania dźwięku** — domyślnie włączona, poziom docelowy 85 procent.
- **Zapisz nagrania jako pliki w formacie Waveform Audio File Format (WAV)** — domyślnie włączone; wymagane do odtwarzania i ponownej transkrypcji.
- **Usuń istniejące pliki WAV** — usuwa zapisany dźwięk, ale zachowuje tekst transkrypcji.
- **Niestandardowe terminy i nazwy specjalistyczne** — prowadzi Whisper do nietypowych pisowni, nazw i terminów domenowych.

## Kombinacja klawiszy

- Wybierz zachowanie nagrywania przytrzymania, zatrzasku lub hybrydowego dwukrotnego dotknięcia.
- Wycisz globalne wyjście audio po naciśnięciu skrótu; domyślnie włączone.
- Zdefiniuj osobne skróty zamiany mowy na tekst i poleceń głosowych.
- Włącz sygnały startu i stopu niezależnie dla każdego skrótu.
- Wybierz sygnał wbudowany lub niestandardowy oraz dostosuj czas trwania i głośność.
- Zduplikowane skróty globalne są odrzucane, więc dwie akcje nie mogą konkurować.

## Generał

### Wyświetlacz

- **Język** zmienia język interfejsu użytkownika.
- **Użyj ciemnego motywu** przełącza pomiędzy jasnym i ciemnym wyglądem.
- **Styl wskaźnika nagrywania** — prosty poziom, fala, słupki fali, poziom fali lub widmo.
- **Schemat kolorów** — koral, ocean, fiolet, szmaragd, zachód słońca, niebo, róża, mięta, bursztyn lub łupek.
- **Pozycja i rozmiar** — góra, środek lub dół w połączeniu z małym, średnim lub dużym.

### Zachowanie aplikacji

- **Automatyczny start** — zależny od platformy. Oferty systemu Windows są wyłączone, opóźnione uruchomienie Eksploratora/rejestru, Harmonogram zadań lub ustawienie logowania do aplikacji w pakiecie. Linux korzysta ze standardu autostartu freedesktop.org XDG; macOS używa elementu logowania.
- **Zawsze zaczynaj od podwyższonych uprawnień** — Opcja Harmonogramu zadań systemu Windows umożliwiająca wstawianie tekstu do aplikacji, które również działają z podwyższonymi uprawnieniami.
- **Pokaż okno dialogowe powiadomień, aby umożliwić wprowadzanie tekstu przy automatycznym uruchomieniu** — pomaga w zachowaniu zabezpieczeń systemu Windows.
- **Pokaż ekran powitalny podczas ładowania modelu** — pokazuje postęp uruchamiania podczas automatycznego uruchamiania.
- **Odtwórz dźwięk po załadowaniu modelu** — domyślnie włączone; wybierz dźwięk, czas trwania i głośność.
- **Minimalizuj program przy zamykaniu** — domyślnie włączone.
- **Automatyczne sprawdzanie dostępności aktualizacji** — domyślnie włączone.

W systemie Linux status **Globalne skróty klawiaturowe i wstawianie tekstu** informuje, czy bieżąca sesja X11 lub Wayland obsługuje automatyzację wprowadzania.

### Miejsca przechowywania

- **Zapisz transkrypcje w** — tekst dzienny i opcjonalna historia WAV.
- **Usuń stare transkrypcje / Maksymalny wiek w dniach** — automatycznie usuwa historię starszą niż skonfigurowany wiek; domyślnie wyłączone.
- **Zapisz modele w** — główna transkrypcja i przechowywanie modeli strumieniowych.
- **Utwórz lub przenieś wszystkie dane aplikacji do mojego folderu użytkownika** — przenosi ustawienia, dzienniki, modele i historię do wybranego katalogu głównego należącego do użytkownika. Ruch następuje podczas ponownego uruchomienia.

## Transkrypcja w czasie rzeczywistym

- Włącz lub wyłącz wstępny tekst podczas nagrywania.
- Wybierz transkrypcję blokową lub transkrypcję strumieniową.
- Ogranicz wysokość wyświetlania tekstu do 10–90 procent wysokości ekranu; domyślnie 50 procent.
- Skonfiguruj okno blokowe, przeskok, nakładanie się, stabilność, ciszę i wartości naprawy zdań.
- Skonfiguruj środowisko wykonawcze strumienia, model szybki lub dokładny, okno doprecyzowywania zdań i modele strumieni w pamięci podręcznej.

Zobacz [Transkrypcja w czasie rzeczywistym] (https://github.com/Appshines/Voice2Win/wiki/Polski-Real-Time-Transcription), aby uzyskać szczegółowe informacje na temat efektów i ustawień domyślnych.

## Modele AI

- Wybierz Whisper lub Parakeet i pobrany model.
- Zarządzaj plikami do pobrania dla każdego silnika transkrypcji.
- Przypisz transkrypcję audio i ulepszenie AI do głównego procesora, karty graficznej, serwera AI lub innego komputera Voice2Win.
- Dodaj profile Ollama i LM Studio i odkryj serwery w lokalnej sieci IPv4.
- Udostępnij lokalne środowisko wykonawcze innym instancjom Voice2Win przy użyciu portu i opcjonalnego hasła.
- Skonfiguruj rozmiar kontekstu AI, maksymalne tokeny, temperaturę, minimalną długość transkrypcji, monit systemowy i alternatywne przechowywanie modelu.

Zobacz [Modele i sprzęt AI] (https://github.com/Appshines/Voice2Win/wiki/Polski-AI-Models-and-Hardware) i [Ulepszenia AI] (https://github.com/Appshines/Voice2Win/wiki/Polski-AI-Enhancement).

## Nagrywanie rozmów

- Wybierz model rozpoznawania mówcy i zarządzaj nim.
- Ustaw czułość separacji głośników od Niska do Bardzo wysoka.
- Ustaw czułość wykrywania mowy w zakresie 0–100 procent.

## Połączenia klientów

Ta zakładka jest widoczna tylko w trybie programisty. Kontroluje oddzielny serwer w tej samej sieci używany przez klienta towarzyszącego Windows:

- Zezwalaj na połączenia klientów.
- Wybierz port i kartę sieciową.
- Skopiuj adres połączenia chroniony tokenem.
- Sprawdź podłączonych klientów i czy każdy oferuje mikrofon, skróty klawiaturowe, czy jedno i drugie.

Zobacz [Klient towarzyszący] (https://github.com/Appshines/Voice2Win/wiki/Polski-Companion-Client).


