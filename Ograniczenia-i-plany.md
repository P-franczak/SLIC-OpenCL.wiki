# Ograniczenia i plany

## Znane ograniczenia

- **Brak potwierdzenia na wszystkich platformach.** Poprawność i wydajność na GPU AMD, NVIDIA i Intel wymagają osobnych testów; zweryfikowane konfiguracje są wymienione na stronie [[Wydajność]].
- **Wymuszenie spójności na CPU.** Krok jest wspólny dla obu ścieżek, ale wymaga odczytu etykiet z GPU i działa sekwencyjnie.
- **Konwersja do CIELAB na CPU.** Wykonywana przez OpenCV przed wysłaniem danych na GPU.
- **Kernele kompilowane w czasie działania.** Katalog `kernels/` musi być dostępny dla programu.
- **Wariant `parallel`** jest eksperymentalny i nie zawsze szybszy od `reference`.


## Możliwe rozszerzenia

- konwersja BGR → CIELAB jako kernel OpenCL,
- wymuszenie spójności na GPU,
- testy na kilku GPU różnych producentów.
