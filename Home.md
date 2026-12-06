# SLIC OpenCL — wiki

Projekt dzieli obraz na **superpiksele**, czyli zwarte obszary pikseli o podobnym kolorze. Korzysta z algorytmu SLIC w dwóch wariantach (**SLIC original** i **gSLICr**), każdy w wersji na **CPU** i na **GPU (OpenCL 1.2)**. Aplikacja graficzna pozwala ustawić parametry, oglądać kolejne iteracje i porównać wyniki CPU z GPU.

<img width="1447" height="963" alt="945712461_1781970109555438_5159320788225407647_n" src="https://github.com/user-attachments/assets/48245727-43ee-471c-9303-ee7fd923e7ab" />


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

