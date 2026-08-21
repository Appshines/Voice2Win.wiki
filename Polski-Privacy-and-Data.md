# Prywatność i dane

Voice2Win został zaprojektowany w oparciu o przetwarzanie lokalne. Normalne nagrania mikrofonowe, rozpoznawanie mowy, historia transkrypcji i wbudowane ulepszenia sztucznej inteligencji (AI) działają na Twoim własnym komputerze.

## Co domyślnie pozostaje lokalne

- Dźwięk z mikrofonu.
- Rozpoznawanie mowy z pobranymi modelami Whisper, Parakeet i strumieniowymi.
- Wbudowane modele i podpowiedzi udoskonalenia AI.
- Tekst transkrypcji, opcjonalne nagrania, ustawienia i dzienniki w formacie Waveform Audio File Format (WAV).
- Zdalne połączenie mobilne w sieci lokalnej, gdy wybrany jest tryb sieci lokalnej.

Do normalnego użytku lokalnego nie jest wymagane logowanie. Pobieranie modeli i aktualizacje aplikacji wymagają dostępu do Internetu.

## Funkcje umożliwiające komunikację poza komputerem

| Funkcja | Ścieżka danych |
| --- | --- |
| Sprawdzenie pobrania i aktualizacji modelu | Łączy się z odpowiednim źródłem pobierania lub aktualizacji. |
| Pilot mobilny w trybie sieci lokalnej | Dźwięk i polecenia pozostaną w wybranej sieci lokalnej. |
| Pilot mobilny z lejkiem Tailscale | Ruch wykorzystuje szyfrowaną trasę internetową udostępnianą przez Tailscale. |
| Sprawdzanie faktów w rozmowie | Lokalna sztuczna inteligencja przetwarza tekst rozmowy; do Wikipedii wysyłane są krótkie hasła wyszukiwane w encyklopedii, ale nie cała rozmowa. |
| Ollama lub LM Studio | Monity o ulepszenia są wysyłane na skonfigurowany adres serwera. |
| Wspólne środowisko wykonawcze Voice2Win | Dane dotyczące obciążenia transkrypcją i/lub ulepszaniem dźwięku są wysyłane do skonfigurowanego komputera Voice2Win. |
| Klient towarzyszący | Dźwięk z mikrofonu i akcje skrótów przesyłane są przez tę samą sieć lokalną do hosta komputera stacjonarnego. |

Jeśli serwer AI lub współdzielone środowisko wykonawcze znajduje się na innym komputerze, „lokalna sztuczna inteligencja” oznacza lokalną w skonfigurowanym środowisku sieciowym, niekoniecznie na komputerze, na którym dyktujesz.

## Domyślna lokalizacja danych

W systemie Windows domyślny katalog główny danych aplikacji to:

```text
%LOCALAPPDATA%\Appshines\Voice2Win
```

Ten katalog główny zawiera ustawienia i pliki pomocnicze. Domyślne transkrypcje to folder `Transcriptions`. Magazyn modelu również domyślnie znajduje się w obszarze danych aplikacji, chyba że zostanie wybrana inna lokalizacja.

Klient towarzyszący przechowuje swoje niezależne ustawienia w systemie Windows pod:

```text
%LOCALAPPDATA%\Appshines\Voice2Win.Client\clientsettings.json
```

## Przenoszenie lub oddzielanie danych

W **Ustawienia → Ogólne → Miejsca przechowywania** możesz:

- Wybierz dedykowany folder transkrypcji.
- Wybierz dedykowany folder modelu głównego.
- Wybierz alternatywny folder specjalnie dla modeli AI Enhancement.
- Przenieś wszystkie dane aplikacji do folderu poniżej profilu użytkownika, na przykład `.appshines\Voice2Win`.

Przeniesienie katalogu głównego danych aplikacji wymaga ponownego uruchomienia. Przenoszenie jest wykonywane na początku podczas uruchamiania, więc procesy robocze modelu i pliki dziennika nie przechowują otwartych danych. Jeżeli nie można przenieść poszczególnych elementów, Voice2Win zgłasza je i podejmuje próbę później.

## Przechowywanie historii

- Zapisywanie nagrań WAV umożliwia odtwarzanie i ponowną transkrypcję, ale zwiększa wykorzystanie pamięci.
- **Usuń istniejące pliki WAV** usuwa dźwięk i zachowuje tekst.
- **Usuń stare transkrypcje** automatycznie usuwa wpisy starsze niż skonfigurowana liczba dni.
- Poszczególne wpisy historii i fragmenty rozmów można usunąć z odpowiednich widoków.

Usunięcie może być trwałe. Jeśli historia jest ważna, przed usunięciem dźwięku lub przeniesieniem danych wykonaj kopię zapasową.

## Wskazówki dotyczące bezpieczeństwa sieci

- Wyłączaj usługi urządzeń mobilnych i klientów towarzyszących, gdy nie są używane.
- Traktuj adresy parowania i kody QR jako tajemnice, ponieważ zawierają tokeny dostępu.
- Preferuj zaufaną sieć lokalną; użyj opcjonalnego hasła do współdzielonego dostępu do środowiska wykonawczego.
- Zainstaluj tylko certyfikat mobilnego urzędu certyfikacji wygenerowany przez Twój komputer i usuń go, gdy nie będzie już potrzebny.
- Zachowaj zgodność wersji Voice2Win na komputerach z współdzielonym środowiskiem wykonawczym.


