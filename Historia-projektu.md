# Historia projektu

Krótki opis, jak projekt doszedł do obecnej postaci.

1. **Pierwsza wersja (listopad 2026).** Klasyczny SLIC na CPU i jego przeniesienie na GPU. Kernel przypisania sprawdzał dla każdego piksela wszystkie centra, a akumulacja odbywała się per centrum w jego oknie. Działało poprawnie, ale koszt rósł z liczbą superpikseli.
2. **gSLICr.** Dodany wariant ze stałym sąsiedztwem `3 × 3` i stałymi ID centrów, który lepiej pasuje do GPU. Akumulację przebudowano na sumy częściowe w kafelkach, bez atomików.
3. **Porządkowanie.** Wspólny kod (siatka, spójność, wizualizacja) wydzielony do osobnego modułu; dodane warianty akumulacji `reference` i `parallel`, walidacja i szczegółowe profilowanie.
4. **Aplikacja graficzna.** Oba algorytmy (SLIC original i gSLICr) dostępne w jednym interfejsie, z podglądem iteracji i porównaniem CPU/GPU.