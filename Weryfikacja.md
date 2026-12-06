# Weryfikacja

Ścieżka CPU jest **referencją**. Ścieżka GPU jest poprawna, jeśli daje zgodną mapę etykiet dla tego samego obrazu i parametrów.

## Kontrole w trakcie iteracji

W trybie walidacji (`--validate`) po każdej iteracji sprawdzane jest, czy:

| Kontrola | Oczekiwany wynik |
| --- | --- |
| suma liczników klastrów | równa liczbie pikseli |
| histogram etykiet | zgodny z licznikami klastrów |
| nieprawidłowe ID | 0 |
| piksele bez przypisania | 0 |
| puste klastry | zgłaszane informacyjnie (dopuszczalne) |

Walidacja odczytuje dane z GPU w każdej iteracji, więc **zaburza pomiary czasu**. Pomiary wydajności wykonuj bez niej.

## Metryki zgodności CPU i GPU

Porównanie wykonywane jest dwa razy: **przed** i **po** wymuszeniu spójności.

| Metryka | Co mierzy |
| --- | --- |
| **bezpośrednia** | procent pikseli z identyczną etykietą. Ma sens, bo w gSLICr ID centrów są stałe. |
| **bijektywna** | procent pikseli zgodnych po najlepszym dopasowaniu etykiet **jeden do jednego** (algorytm węgierski na macierzy nakładania). Odporna na przenumerowanie etykiet. |
| **wiele do jednego** | dla każdej etykiety GPU wybierana jest najbardziej pokrywająca się etykieta CPU. Metryka łagodniejsza, zachowana dla porównania z wcześniejszymi wynikami. |

Zgodność bezpośrednia i bijektywna bliska 100% oznacza, że obie ścieżki realizują ten sam algorytm. Drobne różnice mogą wynikać z kolejności sumowania liczb zmiennoprzecinkowych (CPU sumuje sekwencyjnie, GPU w kafelkach), co przy remisach odległości może zmienić przypisanie pojedynczych pikseli.

## Wyniki

<!-- TODO: uzupełnić tabelę własnymi pomiarami. -->

| Obraz | Algorytm | Superpiksele / m / iteracje | GPU | Zgodność bezpośrednia | Bijektywna | Po spójności |
| --- | --- | --- | --- | --- | --- | --- |
| rick_512x512.png | gSLICr | 1000 / 10 / 10 | | | | |
| test_image.tif | gSLICr | 1000 / 10 / 10 | | | | |
| rick_512x512.png | SLIC original | 1000 / 10 / 10 | | | | |
