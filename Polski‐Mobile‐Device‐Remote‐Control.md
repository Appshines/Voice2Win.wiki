# Zdalne sterowanie urządzeniem mobilnym

Karta **Podłącz urządzenie mobilne** umożliwia utworzenie pilota zdalnego sterowania opartego na przeglądarce. Zeskanuj kod szybkiej odpowiedzi (QR) telefonem lub tabletem. Nie jest wymagana aplikacja mobilna Voice2Win.

Strona zdalna może:

- Uruchom funkcję zamiany mowy na tekst w trybie wstrzymania lub zatrzasku.
- Uruchom polecenie głosowe i wyświetl skonfigurowaną listę poleceń.
- Użyj mikrofonu wybranego w komputerze.
- Opcjonalnie przechwytuj dźwięk z urządzenia mobilnego i oferuj go jako aktywne źródło nagrywania Voice2Win.

## Typy połączeń

### Sieć lokalna

Telefon i komputer muszą znajdować się w tej samej sieci lokalnej. Ten tryb zapewnia niskie opóźnienia i utrzymuje połączenie w sieci.

1. Włącz **Zezwól na połączenie zdalne**.
2. Wybierz kartę sieciową lub pozwól Voice2Win wybrać automatycznie.
3. Jeśli w systemie Windows pojawi się monit, użyj raz opcji **Otwórz porty zapory** z podwyższonymi uprawnieniami.
4. Zeskanuj kod QR lub otwórz wyświetlony adres na urządzeniu mobilnym.

Jeśli komputer ma kilka kart sieciowych, wybierz tę, która obsługuje tę samą sieć lokalną co telefon. **Używaj tej karty sieciowej na stałe** zachowuje ten wybór.

### Internet z lejkiem Tailscale

W tym trybie publikowany jest zaszyfrowany adres protokołu HTTPS (Hypertext Transfer Protocol) za pośrednictwem lejka Tailscale, dzięki czemu do zdalnej strony można uzyskać dostęp z innej sieci.

Wymagania:

- Zainstaluj Tailscale na komputerze Voice2Win.
- Zaloguj się na darmowe konto Tailscale i podłącz je.
- Na żądanie zatwierdź lejek na stronie administracyjnej Tailscale.
- Poczekaj, aż adres publiczny stanie się dostępny; pierwsza publikacja może zająć kilka minut.

Dostęp jest chroniony łączem zabezpieczającym osadzonym w kodzie QR. Ruch korzysta z infrastruktury Tailscale, więc ten tryb nie jest wyłącznie lokalny i wymaga zaufania Tailscale.

## Bezpieczeństwo łącza

- **Regeneruj kod QR i link przy każdym uruchomieniu** daje każdemu uruchomieniu nowy token dostępu. Zapisane linki przestają działać po ponownym uruchomieniu.
- **Statyczny kod QR i łącze** umożliwiają dodanie zakładki do zdalnej strony, ale każdy, kto uzyska łącze, będzie mógł z niego ponownie skorzystać do czasu zmiany ustawień zabezpieczeń.

Traktuj pełny adres jak hasło. Nie publikuj ani nie udostępniaj go publicznie.

## Użyj mikrofonu mobilnego w sieci lokalnej

Przeglądarki internetowe umożliwiają przechwytywanie mikrofonu tylko w bezpiecznym kontekście. Aby uzyskać połączenie lokalne wolne od chmury, Voice2Win tworzy własny certyfikat lokalnego urzędu certyfikacji (CA) i certyfikat HTTPS.

1. Włącz szyfrowane połączenie lokalne.
2. Otwórz lub zeskanuj oddzielny adres instalacji certyfikatu.
3. Zainstaluj wygenerowany certyfikat CA na telefonie i wyraźnie oznacz go jako zaufany.
4. Zeskanuj ponownie kod QR głównego połączenia.
5. Zezwól na dostęp do mikrofonu, gdy przeglądarka o to poprosi.
6. Włącz opcję **Przechwytuj dźwięk przez urządzenie mobilne** i wybierz urządzenie mobilne z listy urządzeń nagrywających Voice2Win.

Tylko jedno urządzenie mobilne może odtwarzać dźwięk w danym momencie. Strona zdalna zgłasza, kiedy inne urządzenie ma już połączenie audio.

Zainstalowanie certyfikatu urzędu certyfikacji zapewnia temu urzędowi certyfikacji zaufanie do urządzenia. Zainstaluj tylko certyfikat wygenerowany przez Twój własny komputer Voice2Win i usuń go, gdy nie będziesz już korzystać z tej funkcji.

## Rozwiązywanie problemów z połączeniem

1. Zamknij stronę zdalną i ponownie zeskanuj bieżący kod QR.
2. Użyj opcji **Odbuduj połączenie** w panelu pomocy.
3. W trybie lokalnym sprawdź, czy oba urządzenia korzystają z tej samej sieci Wi-Fi i tymczasowo wyłącz mobilną transmisję danych na potrzeby testu.
4. Odśwież listę kart sieciowych i wypróbuj kartę z aktywnym adresem lokalnym komputera.
5. W trybie Lejka sprawdź dostęp do Internetu na obu urządzeniach, logowanie w Tailscale, zatwierdzenie Lejka i publiczną [stronę stanu Tailscale](https://status.tailscale.com/).

Bardziej ogólne poprawki: [Rozwiązywanie problemów](https://github.com/Appshines/Voice2Win/wiki/Polski-Troubleshooting).


