# Algorytm SLIC

SLIC (*Simple Linear Iterative Clustering*) to odmiana algorytmu k-średnich ograniczona przestrzennie. Każdy superpiksel ma **centrum** opisane pięcioma liczbami `[L, a, b, x, y]`: kolorem w przestrzeni CIELAB i położeniem.

## Kroki wspólne dla obu wariantów

```mermaid
flowchart LR
    A[Obraz BGR] --> B[Konwersja do CIELAB]
    B --> C[Siatka centrów]
    C --> D[Przypisanie pikseli]
    D --> E[Średnie klastrów]
    E --> F{Kolejna iteracja?}
    F -- tak --> D
    F -- nie --> G[Wymuszenie spójności]
    G --> H[Granice superpikseli]
```

### 1. Przestrzeń barw CIELAB

Obraz jest konwertowany do `float` w zakresie 0–1, a następnie do CIELAB (`cv::COLOR_BGR2Lab`). W CIELAB odległość euklidesowa lepiej odpowiada różnicy kolorów widzianej przez człowieka niż w RGB.

### 2. Siatka centrów

Dla obrazu `W × H` i żądanej liczby superpikseli `K` krok siatki wynosi:

```text
S = sqrt(W · H / K)
kolumny = round(W / S),  wiersze = round(H / S)
```

Centra leżą w środkach komórek siatki. Faktyczna liczba centrów to `kolumny × wiersze`, więc może się nieznacznie różnić od `K`.

### 3. Miara odległości

Piksel trafia do centrum o najmniejszej odległości:

```text
D² = (ΔL² + Δa² + Δb²) + (m / S)² · (Δx² + Δy²)
```

gdzie `m` to **compactness**. Pierwszy człon mierzy podobieństwo koloru, drugi bliskość. Dzielenie przez `S` sprawia, że `m` działa podobnie niezależnie od rozmiaru obrazu i liczby superpikseli.

### 4. Aktualizacja centrów

Nowe centrum to średnia `[L, a, b, x, y]` przypisanych pikseli. Klaster bez pikseli zachowuje poprzednie centrum.

### 5. Wymuszenie spójności

Po ostatniej iteracji superpiksel może składać się z kilku niepołączonych fragmentów. Krok wykonywany na CPU (wspólny dla obu ścieżek):

1. wyznacza 4-spójne składowe o tej samej etykiecie,
2. największa składowa każdej etykiety zachowuje etykietę,
3. pozostałe fragmenty przejmują etykietę sąsiada, z którym dzielą najdłuższą granicę (przy remisie większego sąsiada).

Kolejność jest deterministyczna, więc te same etykiety wejściowe dają zawsze ten sam wynik.

## SLIC original

Wariant zgodny z oryginalną publikacją (Achanta i in., 2012).

- **Okno poszukiwań:** piksel bierze pod uwagę centra, w których otoczeniu `2S × 2S` się znajduje. Okno jest liczone wokół **aktualnego** położenia centrum, więc zmienia się w kolejnych iteracjach.
- **Na GPU:** zbiór centrów-kandydatów dla piksela nie jest znany z góry, bo zależy od bieżących położeń centrów. Najprostsza poprawna implementacja sprawdza wszystkie centra dla każdego piksela, co kosztuje `O(piksele × centra)`.

## gSLICr

Wariant inspirowany biblioteką gSLICr (Ren, Prisacariu, Reid, 2015), zaprojektowany pod GPU.

- **Stałe sąsiedztwo:** piksel sprawdza tylko **9 centrów** z sąsiedztwa `3 × 3` swojej komórki siatki. Komórka piksela jest stała, więc lista kandydatów nie zależy od iteracji.
- **Stałe identyfikatory:** ID centrum to jego pozycja w siatce (wierszami). Położenie centrum się zmienia, ale ID i sąsiedztwo nie.
- **Koszt:** przypisanie kosztuje `O(9 · piksele)` niezależnie od liczby centrów.
- **Determinizm:** kandydaci są sprawdzani w stałej kolejności, a przy równych odległościach wygrywa pierwszy. CPU i GPU stosują tę samą regułę.

## Porównanie wariantów

| Cecha | SLIC original | gSLICr |
| --- | --- | --- |
| Kandydaci dla piksela | centra w oknie `2S × 2S` wokół bieżącej pozycji | 9 centrów z sąsiedztwa `3 × 3` stałej komórki |
| Zależność od iteracji | tak | nie |
| Koszt przypisania na GPU | rośnie z liczbą centrów | stały na piksel |
| Dopasowanie do GPU | słabsze | dobre: regularny dostęp do pamięci |
| Jakość | wzorcowa | bardzo zbliżona; różnice gdy centrum odsunie się daleko od swojej komórki |

## Literatura

- R. Achanta, A. Shaji, K. Smith, A. Lucchi, P. Fua, S. Süsstrunk, *SLIC Superpixels Compared to State-of-the-Art Superpixel Methods*, IEEE TPAMI 34(11), 2012.
- C. Y. Ren, V. A. Prisacariu, I. D. Reid, *gSLICr: SLIC superpixels at over 250Hz*, arXiv:1509.04232, 2015.
