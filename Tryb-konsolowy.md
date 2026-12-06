# Tryb konsolowy

Poza aplikacją projekt ma tryb konsolowy. Przydaje się do powtarzalnych pomiarów i diagnostyki. Obsługuje wariant **gSLICr**.

## Składnia

```text
SLIC_OpenCL <obraz> [superpiksele] [compactness] [iteracje]
            [--mode cpu|gpu|both] [--device gpu|gpu:N]
            [--accumulation reference|parallel]
            [--validate] [--no-display]
SLIC_OpenCL --list-devices
```

| Argument | Domyślnie | Opis |
| --- | --- | --- |
| `obraz` | — | ścieżka do obrazu |
| `superpiksele` | 1000 | żądana liczba superpikseli |
| `compactness` | 10 | waga odległości przestrzennej |
| `iteracje` | 10 | liczba iteracji |
| `--mode` | `gpu` | `cpu`, `gpu` lub `both` (oba z porównaniem) |
| `--device` | `gpu` | pierwsze GPU albo `gpu:N` z listy `--list-devices` |
| `--accumulation` | `reference` | wariant akumulacji na GPU (zob. [[Implementacja GPU|Implementacja-GPU]]) |
| `--validate` | wył. | kontrola liczników i etykiet po każdej iteracji |
| `--no-display` | wył. | bez okien podglądu (np. do skryptów) |

## Przykłady

```powershell
# porównanie CPU i GPU z pełną walidacją
.\build\Release\SLIC_OpenCL.exe images/rick_512x512.png 1000 10 10 --mode both --validate

# pomiar GPU bez okien
.\build\Release\SLIC_OpenCL.exe images/test_image.tif 1000 10 10 --mode gpu --no-display

# eksperymentalny wariant akumulacji
.\build\Release\SLIC_OpenCL.exe images/test_image.tif 1000 10 10 --mode gpu --accumulation parallel
```

## Wyniki

- `results/gslicr_cpu_boundaries.png`: granice z CPU (1 piksel szerokości),
- `results/gslicr_gpu_boundaries.png`: granice z GPU,
- na konsoli: czasy etapów, profil kerneli i (przy `both`) zgodność etykiet.
