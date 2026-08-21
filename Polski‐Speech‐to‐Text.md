# Mowa na tekst

Zamiana mowy na tekst to normalny proces dyktowania. Voice2Win nagrywa, gdy aktywny jest jego globalny skrót, lokalnie transkrybuje dźwięk, opcjonalnie poprawia wynik za pomocą lokalnej sztucznej inteligencji i wstawia ostateczny tekst do aplikacji, która była aktywna w momencie rozpoczęcia nagrywania.

## Tryby nagrywania

Tryb ten jest wspólny dla skrótów zamiany mowy na tekst i poleceń głosowych.

| Tryb | Jak to działa |
| --- | --- |
| Przytrzymaj | Przytrzymaj skrót podczas mówienia. Zwolnienie kończy nagrywanie i rozpoczyna transkrypcję. |
| Zatrzask | Naciśnij i zwolnij raz, aby rozpocząć, mówić, a następnie naciśnij i zwolnij ponownie, aby zatrzymać. |
| Hybrydowe podwójne dotknięcie | Przytrzymaj normalnie lub naciśnij krótko dwukrotnie skrót, aby przejść do trybu zatrzasku. Naciśnij jeszcze raz, aby zatrzymać zatrzymane nagrywanie. |

Tryb wybiera się w **Ustawienia → Kombinacja klawiszy**.

## Normalny przepływ pracy

1. Przejdź do aplikacji docelowej i umieść kursor.
2. Rozpocznij nagrywanie za pomocą skonfigurowanego skrótu.
3. Mów naturalnie. Wskaźnik nagrywania na ekranie potwierdza, że ​​Voice2Win słucha.
4. Zakończ nagrywanie. W zależności od ustawień wstępny tekst może być już widoczny.
5. Voice2Win transkrybuje, formatuje, opcjonalnie poprawia i wstawia wynik.

Naciśnij `Escape`, gdy transkrypcja lub operacja AI trwa niezwykle długo i widoczna jest wskazówka dotycząca anulowania.

## Wybór języka i terminy specjalistyczne

Wybierz język, którym głównie mówisz i w którym tekst ma być napisany. Jest to właściwy wybór, nawet jeśli dyktando zawiera popularne obce słowa. Automatyczne wykrywanie może być przydatne w przypadku często zmieniających się języków, ale stały język jest zwykle bardziej niezawodny.

Użyj **Niestandardowych terminów i nazw specjalistycznych** w **Ustawienia → Transkrypcja audio**, aby dodać nazwy, skróty, terminy dotyczące produktów lub nietypową pisownię. Te wpisy kierują rozpoznawaniem szeptów; nie są to automatyczne zamienniki tekstu.

## Formatowanie dyktowania

Ustawienia transkrypcji audio mogą przed wstawieniem zastosować następujące formatowanie:

- **Konwertuj znaki interpunkcyjne** konwertuje słowa takie jak „kropka”, „przecinek” i „nowa linia” na znaki interpunkcyjne. Polecenia niemieckie i angielskie są rozpoznawane jednocześnie.
- **Usuń kropkę na końcu tekstu** jest przydatne w przypadku pól wyszukiwania i krótkich pól formularzy.
- **Pierwsza litera z małej litery** pomaga kontynuować zdanie przy kursorze.
- **Połącz kolejne dyktanda** dostosowuje początkowe spacje i wielkie litery na podstawie poprzedniego wstawienia w tej samej aplikacji.

## Historia transkrypcji

Voice2Win przechowuje codzienną historię na urządzeniu. Możesz:

- Przeglądaj inny dzień i szukaj wpisów z tego dnia.
- Skopiuj wpis lub pokaż cały scalony tekst.
- Odtwórz nagranie po zapisaniu odpowiedniego pliku w formacie Waveform Audio File Format (WAV).
- Wykonaj ponowną transkrypcję przy użyciu bieżącego modelu i zastąp wpis lub utwórz nowy.
- Usuń pojedyncze wpisy.

Nagrania w pobliżu można wyświetlić jako połączoną grupę. Zapisywanie nagrań w formacie WAV umożliwia odtwarzanie i ponowną transkrypcję, ale wymaga więcej miejsca na dysku. Usunięcie plików WAV powoduje zachowanie tekstu i trwałe usunięcie odtwarzania i ponownej transkrypcji tych nagrań.

## Tryby wstawiania tekstu

Voice2Win obsługuje trzy metody wstawiania:

- **Schowek** — szybki i niezawodny w przypadku długiego tekstu i znaków specjalnych. Voice2Win tymczasowo zastępuje schowek i normalnie przywraca jego poprzednią zawartość.
- **Unicode** — niezależnie od układu klawiatury i ustawień domyślnych w systemach macOS i Linux, ale niektóre aplikacje Windows nie przetwarzają niezawodnie symulowanego Unicode.
- **Skanuj kod** — przypomina wprowadzanie danych z klawiatury fizycznej i może pomóc w trudnych aplikacjach systemu Windows, ale zależy to od aktywnego układu klawiatury.

Jeśli brakuje znaków, zwiększ **Opóźnienie symulacji klawiatury**. Aplikacje pulpitu zdalnego mogą wymagać kodów skanowania, Unicode lub alternatywnego skrótu do wklejania w schowku. Zobacz [Rozwiązywanie problemów] (https://github.com/Appshines/Voice2Win/wiki/Polski-Troubleshooting).

## Wskaźnik nagrywania i sygnał dźwiękowy

Wskaźnik nagrywania pozostaje widoczny nad innymi aplikacjami i może wykorzystywać różne style wizualizacji, kolory, pozycje i rozmiary. Dźwięki uruchamiania i zatrzymywania można włączyć oddzielnie dla funkcji zamiany mowy na tekst i poleceń głosowych, z indywidualnymi ustawieniami dźwięku, czasu trwania i głośności. Obsługiwane są również niestandardowe ustawienia dźwięku syntetycznego.

W przypadku tekstu, który powinien pojawić się podczas mówienia, przejdź do opcji [Transkrypcja w czasie rzeczywistym](https://github.com/Appshines/Voice2Win/wiki/Polski-Real-Time-Transcription).


