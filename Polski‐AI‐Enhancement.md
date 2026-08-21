# Ulepszenie AI

Udoskonalanie sztucznej inteligencji (AI) wykorzystuje model języka lokalnego do sprawdzania transkrybowanego tekstu. Może wygładzić frazowanie, usunąć rozpraszające powtórzenia, poprawić czytelność i postępować zgodnie z niestandardowymi instrukcjami. Wbudowane modele działają na Twoim komputerze; tekst nie jest wysyłany do usługi w chmurze.

## Włącz i wybierz model

Otwórz zakładkę **Wzmocnienie AI** i włącz ulepszenie AI. Wybierz model pasujący do dostępnej pamięci systemowej i graficznej, a następnie pobierz go. Voice2Win pokazuje, czy model jest dostępny lokalnie, ładuje się, jest aktywny lub znajduje się w stanie błędu.

Mniejsze i bardziej skwantowane modele ładują się szybciej i zużywają mniej pamięci. Większe modele i warianty o większej precyzji mogą dawać lepsze wyniki, ale wymagają więcej pamięci i trwają dłużej. Jeśli Voice2Win ostrzeże, że wybrane modele mowy i sztucznej inteligencji zbliżają się do pojemności pamięci graficznej lub ją przekraczają, wybierz mniejszy model lub przydziel jedno zadanie głównemu procesorowi.

## Domyślne ulepszenie

**Instrukcja standardowa (podpowiedź domyślna)** działa automatycznie po normalnym rozpoznawaniu mowy, jeśli jest włączona. Jego domyślnym zachowaniem jest sprawdzenie transkrypcji bez zmiany jej znaczenia i wyświetlenie tylko ostatecznego tekstu.

Jeśli instrukcja standardowa jest wyłączona, wstawiane jest normalne dyktando bez wzmocnienia AI.

## Niestandardowe instrukcje AI

Utwórz dodatkowe podpowiedzi dla specjalistycznych przepływów pracy. Każdy monit może mieć:

- Tytuł.
- Stan włączony lub wyłączony.
- Własny globalny skrót klawiaturowy.
- Tekst instrukcji przesłany wraz z transkrypcją.
- Możliwość skopiowania aktualnie wybranego tekstu do instrukcji.
- Oddzielny tekst instrukcji przed i po wybranej treści.

Naciśnięcie niestandardowego skrótu podpowiedzi rejestruje mowę jak zwykłe dyktando, a następnie stosuje ten konkretny monit zamiast domyślnego. Przykładami mogą tu być podsumowania, zmiana tonu, tłumaczenie lub formatowanie dyktowanej notatki.

## Przetwarzanie AI i zastępowanie

Ten przepływ pracy edytuje tekst bezpośrednio w innej aplikacji:

1. Wybierz tekst edytowalny w aplikacji docelowej.
2. Naciśnij skonfigurowany skrót **Przetwarzanie AI i zamień**.
3. Wypowiedz polecenie, np. „Przetłumacz na język angielski” lub „Popraw pisownię”.
4. Voice2Win kopiuje zaznaczenie, wysyła wybrany tekst i instrukcje mówione do skonfigurowanego środowiska wykonawczego AI i zastępuje wybór wynikiem.

Aplikacja docelowa musi obsługiwać normalne operacje kopiowania i wklejania. Nie przesuwaj zaznaczenia ani kursora podczas wykonywania operacji. Jeżeli nie można skopiować żadnego wyboru, instrukcja jest za krótka lub model nie zwraca żadnych danych wyjściowych, Voice2Win pozostawia oryginalny tekst bez zmian i wyświetla komunikat wskazujący.

## Parametry ulepszeń AI

Wartości domyślne odpowiadają większości użytkowników:

| Ustawienie | Domyślne | Efekt |
| --- | ---: | --- |
| Rozmiar kontekstu | 4096 | Ilość tekstu, który model może uwzględnić jednocześnie. Wyższe wartości wymagają więcej pamięci. |
| Maksymalna liczba żetonów | 512 | Maksymalna długość wyjściowa. Wyższe wartości pozwalają na dłuższe wyniki. |
| Temperatura | 0,2 | Niższe wartości są bardziej powściągliwe i spójne; wyższe wartości są bardziej kreatywne. |
| Minimalna długość transkrypcji | 20 znaków | Krótsze nagrania pomijają wzmocnienie AI. |
| Komunikat systemowy | Wbudowana rola i zasady | Wysyłane przed zwykłymi monitami o ulepszenia. Pusta wartość nie powoduje wyświetlenia monitu systemowego. |

Podpowiedź systemowa nie dotyczy szablonów AI Processing i Zamień, ponieważ zawierają one już kompletne instrukcje.

## Pamięć i czasy działania

Modele AI zwykle korzystają z obszaru przechowywania modeli. Możesz zdefiniować alternatywny folder modelu AI, najlepiej na innym dysku, i skopiować tam istniejące pobrane pliki.

AI Enhancement może działać na głównym procesorze, kompatybilnej karcie graficznej, Ollama, LM Studio lub współdzielonej instancji Voice2Win. Zobacz [Modele AI i sprzęt](https://github.com/Appshines/Voice2Win/wiki/Polski-AI-Models-and-Hardware).


