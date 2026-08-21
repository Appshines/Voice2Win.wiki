# Klient towarzyszący

> **Podgląd programisty:** Połączenia klienta są wyświetlane tylko w trybie programisty Voice2Win. Obecną implementacją towarzyszącą jest klient Windows.

Klient towarzyszący pozwala innemu komputerowi w tej samej sieci lokalnej udostępnić skróty klawiaturowe i mikrofonowe hostowi Voice2Win. Różni się od pilota w przeglądarce telefonu: jest samodzielną aplikacją komputerową przeznaczoną na drugi komputer.

Nie ma przekaźnika chmurowego. Oba komputery muszą znajdować się w tej samej sieci lokalnej.

## Skonfiguruj hosta Voice2Win

1. Włącz tryb programisty, aby **Ustawienia → Połączenia klienta** były widoczne.
2. Włącz opcję **Zezwalaj na połączenia klientów**.
3. Wybierz kartę sieciową docierającą do komputera klienckiego.
4. Wybierz port nasłuchiwania.
5. Skopiuj wygenerowany adres URL połączenia chronionego tokenem.

Host uruchamia tę usługę na dedykowanym porcie innym niż serwer zdalnego sterowania telefonem. Połączeni klienci pojawią się na liście statusów wraz z dostępnymi możliwościami.

## Skonfiguruj komputer kliencki

1. Uruchom klienta Voice2Win.
2. Wklej adres URL połączenia `v2wclient://...` z hosta.
3. Włącz co najmniej **Przenieś mikrofon** lub **Wyślij skróty klawiaturowe do komputera hosta**.
4. Aby przenieść mikrofon, wybierz mikrofon lokalny i potwierdź działanie na mierniku poziomu mikrofonu.
5. Wybierz **Połącz**.

Po podłączeniu klient może poczekać, aż host wybierze swój mikrofon. Na hoście wybierz wpis nazwany na cześć zdalnego komputera i mikrofonu z listy **Urządzenie rejestrujące**.

## Ustawienia klienta

- **Połącz automatycznie** ponownie łączy się z zapisanym adresem przy uruchomieniu.
- **Start zminimalizowany** sprawia, że ​​klient nie przeszkadza po uruchomieniu.
- **Przenieś mikrofon** przesyła strumieniowo wybrany mikrofon do hosta.
- **Wyślij skróty klawiaturowe do komputera hosta** umożliwia lokalne przekazywanie skrótów.
- **Odśwież urządzenia** ponownie ładuje listę lokalnych mikrofonów.

Ostatni adres, mikrofon, opcje uruchamiania, możliwości, skróty, anonsowane działania hosta i pozycja okna są przechowywane lokalnie na kliencie.

## Przekaż lokalne skróty klawiaturowe

Host ogłasza dostępne działania po połączeniu. Mogą obejmować zamianę mowy na tekst, polecenia głosowe i włączone niestandardowe podpowiedzi AI.

1. Włącz przekazywanie skrótów.
2. Wybierz akcję hosta.
3. Wybierz **Nagraj skrót klawiaturowy** i naciśnij żądaną kombinację lokalną.
4. Powtórz dla dodatkowych działań. Usuń wpis za pomocą przycisku usuwania.

Skrót klienta nie musi odpowiadać skrótowi skonfigurowanemu na hoście. Naciśnięcie go uruchamia wybraną akcję hosta w trybie nagrywania skonfigurowanym na hoście.

## Bezpieczeństwo i ograniczenia

- Adres parowania zawiera token dostępu; udostępniaj go tylko zamierzonemu komputerowi klienckiemu.
- Dźwięk i działania są przesyłane przez sieć lokalną. Skorzystaj z zaufanej sieci.
- Host przesyła strumieniowo dźwięk tylko z klienta aktualnie wybranego jako urządzenie nagrywające.
- Jeśli adres hosta ulegnie zmianie, wygeneruj lub skopiuj bieżący adres połączenia i połącz się ponownie.
— Dla klienta towarzyszącego obecnie zaimplementowano tylko przechwytywanie mikrofonu i wyliczanie urządzeń specyficzne dla systemu Windows.


