# Implementacja GPU

Ścieżka GPU korzysta z **OpenCL C 1.2** bez rozszerzeń producentów i bez atomików globalnych. Ta strona opisuje przede wszystkim wariant **gSLICr**, którego struktura jest najbardziej rozbudowana.

## Przepływ danych

```mermaid
flowchart TD
    A[Wybór GPU] --> B[Kontekst, kolejka in-order z profilowaniem]
    B --> C[Kompilacja kerneli w czasie działania]
    C --> D[Alokacja buforów]
    D --> E[Wysłanie obrazu Lab i centrów początkowych]
    E --> F[Pętla iteracji na GPU]
    F --> G[Odczyt mapy etykiet]
    G --> H[Wymuszenie spójności na CPU]
    H --> I[Wizualizacja]
```

Obraz i centra są wysyłane **raz**. Przez wszystkie iteracje dane zostają na GPU. Na końcu odczytywana jest tylko mapa etykiet.

## Wybór urządzenia

- enumerowane są wszystkie platformy OpenCL, ale tylko urządzenia typu `CL_DEVICE_TYPE_GPU`,
- program nigdy nie przełącza się po cichu na CPU-OpenCL ani na inne GPU,
- `gpu` oznacza pierwsze znalezione GPU, `gpu:N` urządzenie o numerze `N`.

## Bufory

| Bufor | Układ | Rozmiar |
| --- | --- | --- |
| `lab` | `[L,a,b]` na piksel, wierszami | `3 · W · H` float |
| `centers[2]` | `[L,a,b,x,y]` na centrum | `2 × 5 · C` float |
| `labels` | ID centrum na piksel | `W · H` int |
| `sums`, `counts` | `[ΣL,Σa,Σb,Σx,Σy]` i licznik na centrum | `5 · C` float, `C` int |
| `partial_*` | sumy częściowe na parę (kafelek, slot) | `kafelki · sloty` |

Dwa bufory centrów działają naprzemiennie (*ping-pong*): aktualizacja czyta jeden, zapisuje drugi, potem host zamienia uchwyty. Dzięki temu nie ma wyścigów przy zapisie.

## Jedna iteracja

Kolejka jest **in-order**, więc kolejność wstawienia kerneli zapewnia synchronizację między etapami.

| # | Kernel | Mapowanie | Zadanie |
| --- | --- | --- | --- |
| 1 | `gslicr_clear_accumulators` | 1 work-item = 1 centrum | zeruje sumy i liczniki |
| 2 | `gslicr_assign_pixels` | 1 work-item = 1 piksel | wybiera najbliższe z 9 centrów-kandydatów |
| 3 | `gslicr_tiled_accumulate` lub `…_parallel` | work-group = kafelek | sumy częściowe na kafelek |
| 4 | `gslicr_reduce_tiles` | 1 work-item = 1 centrum | łączy sumy częściowe z kafelków |
| 5 | `gslicr_update_centers` | 1 work-item = 1 centrum | nowa średnia; pusty klaster zachowuje centrum |

## Akumulacja bez atomików

Naiwne sumowanie („każdy piksel dodaje się do swojego centrum”) wymaga atomików na `float`, których OpenCL 1.2 nie ma. Zamiast tego obraz jest dzielony na **kafelki**:

1. Kafelek obejmuje kilka komórek siatki, więc jego piksele mogą należeć tylko do ograniczonego zbioru centrów (komórki kafelka ± 1). Każde takie centrum dostaje w kafelku **slot**.
2. Kafelek liczy sumę częściową dla każdego slotu i zapisuje ją do własnego, rozłącznego rekordu.
3. `gslicr_reduce_tiles` dla każdego centrum odwiedza tylko kafelki, w których mogło ono wystąpić, i sumuje ich rekordy.

Każdy rekord ma jednego autora, więc atomiki nie są potrzebne. Liczba slotów na kafelek jest szacowana przez host z geometrii siatki; jeśli kafelek ma więcej kandydatów, kernel ustawia flagę błędu (`tile_status`).

### Rozmiar kafelka

Host próbuje kolejno `16×16`, `16×8`, `8×8`, `8×4`, `4×4` i wybiera pierwszy, który mieści się w limitach urządzenia: maksymalnym rozmiarze work-group, wymiarach work-item i pamięci lokalnej.

### Warianty akumulacji

| | `reference` (domyślny) | `parallel` (eksperymentalny) |
| --- | --- | --- |
| Work-group | 1 na kafelek | 1 na parę (kafelek, slot) |
| Pamięć lokalna | piksele kafelka (Lab + etykieta) | wkłady do jednego slotu |
| Sumowanie | wybrane work-itemy przeglądają piksele kafelka, każdy dla jednego slotu | wszystkie work-itemy jednocześnie + redukcja drzewiasta |
| Kompromis | mniej work-group, sekwencyjna pętla po pikselach | więcej równoległości, ale dane kafelka czytane wielokrotnie |

Szybszy wariant zależy od urządzenia i trzeba go zmierzyć (zob. [[Wydajność]]).

## SLIC original na GPU

W wariancie original lista kandydatów zależy od bieżących położeń centrów, więc nie da się jej z góry przypisać do kafelków. Kernel przypisania sprawdza wszystkie centra i liczy odległość tylko dla tych, w których oknie `2S × 2S` leży piksel. Akumulacja odbywa się per centrum w jego oknie. Jest to prostsze, ale koszt rośnie z liczbą centrów. Ta różnica jest głównym powodem powstania wariantu gSLICr.

## Profilowanie

Kolejka jest tworzona z `CL_QUEUE_PROFILING_ENABLE`. Czas kernela to różnica `CL_PROFILING_COMMAND_END − START`, sumowana po iteracjach. Osobno, zegarem hosta, mierzone są:

- wykrycie urządzenia, kontekst, kompilacja, alokacja buforów (jednorazowe),
- transfery host → GPU i GPU → host,
- wymuszenie spójności,
- cały potok przetwarzania obrazu.
