# Aplikacja

Aplikacja graficzna to główny sposób pracy z projektem. Pozwala wczytać obraz, ustawić parametry, uruchomić wybrany algorytm na CPU lub GPU i obejrzeć wynik.

<!-- TODO: zrzut ekranu głównego okna. -->

## Uruchomienie

<!-- TODO: uzupełnić polecenie uruchomienia. Uruchamianie z ikony jest w przygotowaniu. -->

Obecnie aplikację uruchamia się z terminala, z katalogu projektu (kernele OpenCL są wczytywane z katalogu `kernels/`).

## Przebieg pracy

1. **Wczytaj obraz** (PNG, JPG, TIFF i inne formaty obsługiwane przez OpenCV).
2. **Wybierz algorytm:** SLIC original albo gSLICr.
3. **Ustaw parametry** (opis niżej).
4. **Wybierz urządzenie:** CPU albo GPU.
5. **Uruchom** i obejrzyj granice superpikseli na obrazie.
6. **Przejdź przez iteracje**, aby zobaczyć, jak centra i granice zmieniają się od początkowej siatki do wyniku końcowego.

## Parametry

| Parametr | Znaczenie | Wpływ |
| --- | --- | --- |
| **Superpiksele** | żądana liczba superpikseli `K` | Większe `K` daje mniejsze obszary. Faktyczna liczba może się nieco różnić, bo centra tworzą prostokątną siatkę, a łączenie spójności usuwa drobne fragmenty. |
| **Compactness** | waga odległości przestrzennej `m` | Małe wartości (np. 1–5) dają obszary dokładnie przylegające do krawędzi, ale nieregularne. Duże (np. 20–40) dają obszary zbliżone do kwadratów. Typowa wartość to 10. |
| **Iteracje** | liczba powtórzeń przypisania i aktualizacji centrów | SLIC zbiega zwykle po około 10 iteracjach; dalsze iteracje zmieniają wynik niewiele. |

## Podgląd iteracji

Dla każdej iteracji aplikacja pokazuje stan segmentacji. Pozwala to zobaczyć, że:

- iteracja 1 jest bliska regularnej siatce,
- w kolejnych iteracjach granice „przyklejają się” do krawędzi obiektów,
- ostatnie iteracje wprowadzają już niewielkie zmiany.

Wynik końcowy przechodzi jeszcze przez **wymuszenie spójności**, które scala odłączone fragmenty z sąsiednimi superpikselami (zob. [[Algorytm SLIC|Algorytm-SLIC]]).

## Porównanie CPU i GPU

Osobna zakładka uruchamia ten sam algorytm na CPU i GPU dla tego samego obrazu i parametrów, a następnie porównuje:

- **wynik wizualny** obu ścieżek,
- **zgodność etykiet** (procent pikseli z tą samą etykietą; opis metryk na stronie [[Weryfikacja]]),
- **czasy** wykonania.

## W przygotowaniu

| Funkcja | Opis |
| --- | --- |
| **Testbench** | Seria uruchomień dla wielu obrazów i parametrów, z powtórzeniami i zbiorczą tabelą czasów. |
| **Uruchamianie z ikony** | Start aplikacji bez terminala (skrót / plik wykonywalny z zasobami obok). |
| **Eksport wyników** | Zapis obrazu z granicami, mapy etykiet i raportu czasów do plików. |

Do czasu eksportu wyniki pomiarów można uzyskać w [[trybie konsolowym|Tryb-konsolowy]].
