# Polecenia głosowe

Polecenia głosowe przypisują jedną lub więcej wypowiadanych fraz do czynności. Aktywuj globalny skrót poleceń głosowych, wypowiedz skonfigurowaną frazę i zwolnij lub zatrzymaj nagrywanie. Jeżeli fraza zostanie rozpoznana, Voice2Win wykona przypisaną akcję.

## Obsługiwane akcje

- Uruchom normalny program.
- Uruchom program wiersza poleceń z opcjonalnymi argumentami i katalogiem roboczym.
- Uruchom polecenie npm dla projektu Node.js.
- Otwórz folder.
- Otwórz dokument z domyślną aplikacją.
- Otwórz stronę internetową w domyślnej przeglądarce. Jeżeli nie wprowadzono żadnego schematu, Voice2Win dodaje `https://`.
- Wyślij globalny skrót klawiaturowy.

## Utwórz polecenie

Użyj opcji **Dodaj polecenie** na karcie Polecenie głosowe. Kreator składa się z trzech kroków:

1. **Wypowiedz lub wpisz tekst polecenia** — dodaj frazę główną i ewentualne alternatywy. Możesz także nagrywać frazy z bieżącym modelem transkrypcji.
2. **Wybierz typ polecenia** — wybierz akcję i czy ma ona działać dyskretnie, bez małego okna poleceń.
3. **Skonfiguruj cel** — wybierz program, folder, dokument, stronę internetową lub skrót klawiaturowy. Działania programu mogą obejmować parametry uruchamiania i katalog roboczy.

Polecenie może zawierać alternatywne sformułowania i znane błędne rozpoznania. Dodanie realistycznych wariantów poprawia dopasowanie, nie zmuszając Cię do zapamiętywania jednej dokładnej frazy.

## Akcje skrótów klawiaturowych

Możesz przechwycić wszystkie klucze na raz lub wprowadzić je sekwencyjnie. Przechwytywanie sekwencyjne jest przydatne, gdy naciśnięcie całej kombinacji natychmiast uruchamia inną aplikację lub kradnie fokus.

## Potwierdzenie bezpieczeństwa

Polecenia uruchamiające programy lub automatyzujące wprowadzanie danych mogą wymagać potwierdzenia przed wykonaniem. Wybierz jeden z tych trybów:

- Pokaż okno dialogowe z przyciskiem potwierdzenia.
- Wymagaj drugiej wypowiedzianej frazy potwierdzającej.

Wiele dozwolonych potwierdzeń głosowych można oddzielić przecinkami. Oczekujące potwierdzenie wygasa, jeśli nie zostanie zakończone.

## Wyniki uznania

- Rozpoznane polecenie jest wyświetlane przed lub w trakcie wykonywania akcji, chyba że włączono ciche wykonywanie.
- Jeśli do polecenia nie można przypisać mowy, możesz dodać rozpoznaną frazę jako nowe polecenie lub rozszerzyć listę fraz istniejącego polecenia.
- Listę skonfigurowanych poleceń można przeszukiwać, a każde polecenie można edytować lub usunąć.

## Tryby nagrywania i dźwięki

Polecenie głosowe korzysta z tego samego zachowania przy podwójnym dotknięciu, przytrzymania, zatrzasku lub hybrydowego, skonfigurowanego w **Ustawienia → Kombinacja klawiszy**. Ma własne dźwięki uruchamiania i zatrzymywania, głośność, czas trwania i skrót.

Gdy włączone jest nagrywanie konwersacji, globalne skróty zamiany mowy na tekst i poleceń głosowych są wyłączone, aby zapobiec konkurującym sesjom mikrofonu.

> Uwaga dotycząca platformy: Polecenia głosowe i funkcje dostępu zdalnego są niedostępne w kompilacjach systemu MacOS w trybie piaskownicy, w których system operacyjny nie pozwala na wymagane uruchomienie procesów lub globalną automatyzację.


