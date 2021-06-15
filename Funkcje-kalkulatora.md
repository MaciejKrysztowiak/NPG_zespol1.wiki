# Idea podziału
Uznaliśmy, że podzielenie pracy na mniejsze etapy pomoże w osiągnięciu pełnej funkcjonalności kalkulatora szybciej.
W ten sposób ustanowiliśmy kolejne cele strategiczne, których wykonanie przybliży nas do osiągnięcia naszego ostatecznego celu, którym jest w pełni działający kalkulator.

# Cele do osiągnięcia
Poniżej wymienione zostały nasze cele, które będą kamieniami milowymi znaczącymi nasz postęp. Wszystkie działania przedstawione są dla macierzy o wymiarze 2x2. 

## Funkcja podstawowa

### 1. Działania: dodawanie, odejmowanie, mnożenie, odwracanie, potęgowanie
Są to podstawowe funkcje, których implementacja jest konieczna dla prawidłowego spełniania elementarnych zadań kalkulatora, którymi jest wykonywanie obliczeń.

Zaplanowano, że do dnia 25.03.2021 zostaną stowrzone prototypy funkcji podstawowych w języku C++ i zajmie się tym Maciej Krzsztowiak. Po ich wstępnym sprawdzeniu i przetestowaniu przez zespół backendu, zostaną poprawione ewentualne błędy i zostanie dokonana konwersja na język Python przez Dariusza Królickiego do dnia 12.04.2021.

## Funkcje pamięci

### 2. Pamięć ostatnich 10 operacji
Jest to funkcja pozwalająca na stworzenie bazy danych zawierającej wykonane już obliczenia. 
### 3. Odwołanie się do zapamiętanego zadania
Funkcja ta wykorzystuje bazę danych wykonaną poprzednio. Celem jej jest ułatwienie obliczeń, gdy potrzebne okaże się wykonanie jakiegoś działania jeszcze raz (na przykład aby sprawdzić poprawność działania kalkulatora). 
### 4. Czyszczenie pamięci
Funkcja ta pozwala na wyczyszczenia pamięci kalkulatora. Może się okazać przydatna, gdy zajdzie potrzeba usunięcia z pamięci przeprowadzonych wcześniej obliczeń

Postanowiono, że funkcjami pamięci zajmie się Dariusz Królicki i Karol Leżuch do dnia 28.05.2021.
## Funkcje dodatkowe

### 5. Wczytanie macierzy z pliku
Jest to funkcja bardzo poręczna, gdyż pozwala na pominięcie etapu żmudnego przepisywania macierzy, w którym to możliwe jest popełnienie błędu. Zatem usuwamy dzięki temu ewentualne nieprzyjemne konsekwencje błędu ludzkiego
### 6. Propozycja zespołu: obliczanie wyznacznika
Funkcja ta pozwala na wykonanie dodatkowej operacji obliczenia wyznacznika. Jest ona o tyle różna od tej z punktu 1, że wymaga tylko jednej macierzy wejściowej.

Stworzenie tych funkcji będzie zadaniem Macieja Krysztowiaka do dnia 28.05.2021

Dodatkowo zaplanowano sprawdzanie działania programu po poszczególnych etapach. 