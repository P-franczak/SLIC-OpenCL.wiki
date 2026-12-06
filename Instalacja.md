# Instalacja

## Wymagania

| Składnik | Wersja | Uwagi |
| --- | --- | --- |
| Kompilator C++ | C++17 | MSVC 2019+ (Windows), GCC 9+ / Clang 10+ (Linux) |
| CMake | ≥ 3.20 | |
| OpenCV | 4.x | wczytywanie obrazów, konwersja BGR → CIELAB, wizualizacja |
| OpenCL | nagłówki + ICD loader | np. OpenCL SDK od Khronos, CUDA Toolkit, AMD/Intel SDK |
| Sterownik GPU | z obsługą OpenCL 1.2 | program wybiera wyłącznie urządzenia typu GPU |



## Budowanie — Windows

```powershell
cmake -S . -B build
cmake --build build --config Release
```

Jeśli CMake nie znajduje OpenCV, wskaż katalog z `OpenCVConfig.cmake`:

```powershell
cmake -S . -B build -DOpenCV_DIR="C:/opencv/build"
```

Przed uruchomieniem katalog `bin` OpenCV (z plikami `opencv_world*.dll`) musi być w `PATH` albo obok pliku `.exe`.

## Budowanie — Linux

```bash
sudo apt install build-essential cmake libopencv-dev ocl-icd-opencl-dev opencl-headers clinfo
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

`clinfo` pokazuje, czy system widzi platformę OpenCL i GPU.

## Sprawdzenie GPU

```powershell
.\build\Release\SLIC_OpenCL.exe --list-devices
```

Lista zawiera platformę, nazwę urządzenia, wersję OpenCL, pamięć globalną i lokalną oraz limity work-group. Numer z listy służy do wyboru urządzenia (`gpu:N`).

## Pliki kerneli

Kernele (`kernels/*.cl`) są kompilowane **w czasie działania programu**. Program trzeba uruchamiać z katalogu projektu albo skopiować katalog `kernels/` obok pliku wykonywalnego.

## Typowe problemy

| Objaw | Przyczyna i rozwiązanie |
| --- | --- |
| `Could NOT find OpenCL` | Brak SDK/nagłówków OpenCL. Zainstaluj SDK lub ustaw `OpenCL_INCLUDE_DIR` i `OpenCL_LIBRARY`. |
| Brak urządzeń GPU na liście | Brak sterownika z ICD OpenCL. Zaktualizuj sterownik GPU; sprawdź `clinfo`. |
| Błąd wczytania kernela | Program uruchomiony z innego katalogu niż katalog projektu. |
| Brak `opencv_world*.dll` | Dodaj katalog `bin` OpenCV do `PATH`. |
| Błąd kompilacji kernela | Sterownik zgłasza log kompilacji; sprawdź, czy urządzenie obsługuje OpenCL C 1.2. |
