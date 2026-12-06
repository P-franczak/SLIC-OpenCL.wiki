# SLIC OpenCL — wiki

Projekt dzieli obraz na **superpiksele**, czyli zwarte obszary pikseli o podobnym kolorze. Korzysta z algorytmu SLIC w dwóch wariantach (**SLIC original** i **gSLICr**), każdy w wersji na **CPU** i na **GPU (OpenCL 1.2)**. Aplikacja graficzna pozwala ustawić parametry, oglądać kolejne iteracje i porównać wyniki CPU z GPU.

<!-- TODO: obraz wejściowy i wynik obok siebie (mała rozdzielczość). -->

## Od czego zacząć

| Chcę… | Strona |
| --- | --- |
| zbudować projekt | [[Instalacja]] |
| uruchomić aplikację i zrozumieć parametry | [[Aplikacja]] |
| zrozumieć, jak działa SLIC i czym różnią się warianty | [[Algorytm SLIC|Algorytm-SLIC]] |
| poznać kernele i organizację pamięci na GPU | [[Implementacja GPU|Implementacja-GPU]] |
| sprawdzić, czy CPU i GPU dają ten sam wynik | [[Weryfikacja]] |
| zobaczyć czasy i sposób pomiaru | [[Wydajność]] |
| wiedzieć, co jest jeszcze w planach | [[Ograniczenia i plany|Ograniczenia-i-plany]] |
| poznać historię projektu | [[Historia projektu|Historia-projektu]] |

## Najważniejsze założenia

- **Jedna logika, dwa urządzenia.** Ścieżka CPU jest implementacją referencyjną, a ścieżka GPU ma dawać zgodne etykiety.
- **Przenośność.** Tylko OpenCL C 1.2, bez rozszerzeń producentów i bez atomików globalnych.
- **Mierzalność.** Każdy etap ma osobny czas, a kernele są mierzone zdarzeniami profilującymi OpenCL.

