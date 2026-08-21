# Rozwiązywanie problemów

## Model nie zostanie pobrany

- Sprawdź dostęp do Internetu i dostępne miejsce na dysku.
- Pozostaw Voice2Win otwarty aż do zakończenia pobierania.
- Wybierz inny folder przechowywania modelu lub alternatywny folder modelu AI, gdy bieżący dysk jest pełny.
- Usuń niekompletny model w **Zarządzaj modelami** i spróbuj ponownie.

## Model nie zostanie załadowany lub komputer działa wolno

- Wybierz mniejszy lub silniej skwantowany model.
- Sprawdź łączne wymagania dotyczące pamięci dla rozpoznawania mowy i ulepszenia AI.
- Przypisz jedno obciążenie do głównego procesora, a drugie do karty graficznej.
- Zaktualizuj sterownik karty graficznej, aby był dostępny Vulkan lub DirectML.
- Jeśli został wybrany serwer zdalny, sprawdź jego adres, port, nazwę modelu i stan połączenia.

## Brakuje mikrofonu lub jest on cichy

- Potwierdź uprawnienia mikrofonu systemu operacyjnego dla Voice2Win.
- Wybierz ponownie żądane urządzenie nagrywające i mów, obserwując wskaźnik poziomu.
- Upewnij się, że mikrofon nie jest wyciszony w systemie operacyjnym lub na urządzeniu.
- Podłącz ponownie odłączony mikrofon uniwersalnej magistrali szeregowej (USB) i poczekaj na automatyczną ponowną inicjalizację.
- Jeśli nie ma lokalnego mikrofonu, użyj [Zdalnego sterowania urządzeniem mobilnym] (https://github.com/Appshines/Voice2Win/wiki/Polski-Mobile-Device-Remote-Control) lub [Klienta towarzyszącego] (https://github.com/Appshines/Voice2Win/wiki/Polski-Companion-Client).

## Tekst nie jest wstawiony

- Przed rozpoczęciem nagrywania umieść kursor w edytowalnym polu.
- W systemie Windows, jeśli aplikacja docelowa działa z podwyższonymi uprawnieniami, uruchom także Voice2Win z podwyższonymi uprawnieniami. Opcja automatycznego uruchamiania Harmonogramu zadań może to zrobić automatycznie.
- Najpierw spróbuj wstawić schowek, a następnie Unicode lub zeskanuj kod.
- Zwiększ **Opóźnienie symulacji klawiatury**, gdy brakuje znaków lub są one nieprawidłowo ustawione.
- W przypadku narzędzi zdalnego pulpitu i terminali wypróbuj inny skrót wklejania lub tryb skanowania kodu.
- Nie zmieniaj aktywnego okna ani pozycji kursora podczas wykonywania transkrypcji lub zastępowania AI.

## Wstawienie schowka powoduje zmianę lub utratę zawartości schowka

- Zachowaj włączoną opcję **Przywróć poprzedni schowek**.
- Zwiększ **Czas oczekiwania przed wstawieniem**, jeśli cel wklei starą treść.
- Zwiększ **Czas oczekiwania przed przywróceniem**, jeśli cel nie wklei niczego lub będzie niekompletny tekst.
- Inne aplikacje monitorujące schowek mogą zobaczyć zawartość tymczasową podczas wstawiania; użyj Unicode lub kodu skanującego, jeśli jest to niedopuszczalne.

## Rozpoznawanie wyświetla komunikat „Nie wykryto mowy”

- Mów bliżej mikrofonu i redukuj hałas w tle.
- Niższa **Czułość wykrywania mowy**, aby akceptowana była cichsza mowa.
- Zmniejsz **Wyczyść początek nagrywania**, jeśli w bardzo krótkich nagraniach brakuje pierwszego słowa.
- Wybierz właściwy, ustalony język transkrypcji.
- Dodaj ważne nazwy i terminy domenowe w sekcji **Niestandardowe terminy i nazwy specjalistyczne**.

## Skróty globalne nie działają

- Upewnij się, że skrót jest zdefiniowany i nie jest przypisany do innej akcji Voice2Win.
- Sprawdź, czy nagrywanie rozmów jest aktywne; tymczasowo wyłącza inne skróty.
- Niektórych kombinacji zarezerwowanych przez system nie można wiarygodnie przechwycić; wybierz inną kombinację.
- W systemie Linux użyj sesji X11. Sesje Pure Wayland mogą blokować globalny stan klucza i wstrzykiwanie tekstu.
— W wersji macOS w trybie piaskownicy ograniczenia systemu operacyjnego mogą ukrywać funkcje wymagające globalnej automatyzacji.

## Transkrypcja w czasie rzeczywistym jest niedostępna

- Transkrypcja blokowa wymaga, aby główne obciążenie audio korzystało z odpowiedniego przyspieszenia karty graficznej i wystarczającej ilości pamięci graficznej.
- Transkrypcja strumieniowa wymaga obsługiwanego języka i pobrania osobnego modelu.
- W systemie Windows do transkrypcji strumienia z karty graficznej musi być dostępny DirectML; wybierz główny procesor, jeśli tak nie jest.
- Użyj **Przywróć domyślne** po agresywnym dostrojeniu parametrów bloku.

## Przetwarzanie i zastępowanie sztucznej inteligencji (AI) nie działa

- Włącz ulepszenie AI i pobierz lub wybierz działający model.
- Wybierz tekst do edycji przed naciśnięciem skrótu zastępczego.
- Sprawdź, czy cel obsługuje zwykłe skróty kopiowania i wklejania.
- Zachowaj zaznaczenie i kursor bez zmian, aż do zakończenia wymiany.
- Ustaw instrukcję mówioną dłuższą niż skonfigurowana minimalna długość transkrypcji.

## Urządzenie mobilne nie może się połączyć

- Zeskanuj ponownie bieżący kod QR; obrotowe łącze zabezpieczające zmienia się po ponownym uruchomieniu.
- W trybie lokalnym umieść oba urządzenia w tej samej sieci Wi-Fi i tymczasowo wyłącz mobilną transmisję danych.
- Wybierz właściwą kartę sieciową i po wyświetleniu monitu otwórz port zapory.
- Aby korzystać z mikrofonu telefonu, zainstaluj wygenerowany certyfikat CA i zaufaj mu, otwórz ponownie bezpieczny adres i zezwól na dostęp do mikrofonu przeglądarki.
- W trybie Tailscale Lejek sprawdź instalację Tailscale, logowanie, zatwierdzenie Funnel i dostęp do Internetu na obu urządzeniach.
- Użyj opcji **Odbuduj połączenie** z panelu pomocy dotyczącego połączenia.

## Klient towarzyszący nie może się połączyć

- Upewnij się, że połączenia klienta są włączone na hoście.
- Skopiuj nowy adres połączenia chroniony tokenem.
- Sprawdź, czy wybrany adapter hosta i klient znajdują się w tej samej sieci.
- Zezwól skonfigurowanemu portowi na przechodzenie przez zaporę hosta.
- Włącz w kliencie przynajmniej transfer mikrofonu lub skrótu.

## Nadal utknąłeś?

Zbierz dokładny status lub tekst błędu, wersję Voice2Win, system operacyjny, wybrany model i odpowiednie przypisanie sprzętu, a następnie otwórz [Problem z GitHub] (https://github.com/Appshines/Voice2Win/issues). Nie dołączaj prywatnych nagrań, tokenów dostępu, haseł ani pełnych plików dziennika bez ich uprzedniego przejrzenia.


