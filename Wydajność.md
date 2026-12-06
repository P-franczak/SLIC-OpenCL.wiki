# Wydajność

## Metodologia

Aby wyniki były porównywalne:

1. **Te same dane:** obraz, liczba superpikseli, `compactness`, liczba iteracji.
2. **Bez walidacji i podglądu:** walidacja dodaje odczyty z GPU w każdej iteracji, a wyświetlanie okien nie jest częścią algorytmu.
3. **Rozgrzewka:** pierwsze uruchomienie obejmuje kompilację kerneli i inicjalizację sterownika. Pomijaj je albo raportuj osobno.
4. **Powtórzenia:** co najmniej 5 pomiarów; podawaj medianę (i ewentualnie min/max).
5. **Opis sprzętu:** CPU, GPU, wersja sterownika, wersja OpenCL, system.

## Co jest mierzone

| Czas | Zawiera |
| --- | --- |
| **kernele** | suma zdarzeń OpenCL dla każdego kernela, łącznie i na iterację |
| **transfery** | wysłanie obrazu i centrów, odczyt etykiet |
| **przygotowanie** | wykrycie GPU, kontekst, kompilacja, bufory (jednorazowe) |
| **spójność** | wymuszenie spójności na CPU |
| **potok** | całe przetwarzanie obrazu bez jednorazowego przygotowania |

Przy porównaniu CPU i GPU najuczciwiej zestawiać **czas potoku** (bez przygotowania), a przygotowanie podawać osobno.

## Środowisko testowe

<!-- TODO: uzupełnić. -->

| | |
| --- | --- |
| CPU | |
| GPU | |
| Sterownik / OpenCL | |
| System | |
| Kompilacja | Release |

## Wyniki

<!-- TODO: uzupełnić medianami z co najmniej 5 uruchomień. Testbench zautomatyzuje ten krok. -->

### Czas potoku [ms]

| Obraz (rozdzielczość) | Algorytm | CPU | GPU | Przyspieszenie |
| --- | --- | --- | --- | --- |
| rick_512x512.png (512×512) | SLIC original | | | |
| rick_512x512.png (512×512) | gSLICr | | | |
| test_image.tif (4576×3827) | SLIC original | | | |
| test_image.tif (4576×3827) | gSLICr | | | |

### Profil kerneli gSLICr [ms/iteracja]

| Kernel | `reference` | `parallel` |
| --- | --- | --- |
| clear_accumulators | | |
| assign_pixels | | |
| akumulacja | | |
| final_reduce | | |
| update_centers | | |

### Skalowanie

Warto zmierzyć zależność czasu od:

- **liczby superpikseli** (np. 100, 500, 1000, 5000, 10000): różnica między SLIC original a gSLICr powinna rosnąć z liczbą centrów,
- **rozdzielczości obrazu**: przy małych obrazach narzut transferów i uruchamiania kerneli może przeważyć zysk z GPU.

<!-- TODO: wykresy po zakończeniu testbencha. -->
