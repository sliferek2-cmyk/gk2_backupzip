# gk2_backupzip

Samodzielny skrypt pełnego backupu Graveyard Keeper 2 przed aktualizacją GOG, przeznaczony dla Windows 10/11 z Windows PowerShell. Nie wymaga QuickSave, Water Fix, WinRAR ani 7-Zip.

## Uruchomienie

1. W katalogu gry, obok `GraveyardKeeper2.exe`, utwórz folder `mody`.
2. Pobierz [ZIP z repozytorium](https://github.com/sliferek2-cmyk/gk2_backupzip/archive/refs/heads/main.zip) i wypakuj cały folder do `mody`.
3. Zamknij grę i GOG Galaxy (także w zasobniku systemowym).
4. Uruchom `Backup_GK2_ZIP.cmd` dwuklikiem i potwierdź rozpoczęcie. Skrypt rozpozna katalog gry z własnego położenia, bez wyszukiwania bibliotek Steam i bez okna wyboru folderu.
5. Dopiero po komunikacie sukcesu uruchom aktualizację gry.

```text
Graveyard Keeper 2/
├── GraveyardKeeper2.exe
└── mody/
    └── gk2_backupzip-main/
        └── Backup_GK2_ZIP.cmd
```

Przy aktualizacji narzędzia wypakuj nowy ZIP do `mody` i uruchom nowy skrypt. Możesz także zachować plik CMD na pulpicie; wówczas skrypt użyje ścieżki `$game` ustawionej ręcznie. W razie potrzeby zmień w Notatniku `$backups` i `$version`. Katalog archiwów musi pozostać poza grą i folderem zapisów. Backup ZIP nie jest modem BepInEx — nie instaluje DLL.

Ścieżka awaryjna poza katalogiem gry: `D:\GOG Games\Graveyard Keeper 2`. Zapisy: `%USERPROFILE%\AppData\LocalLow\Lazy Bear Games\Graveyard Keeper 2`. Katalog backupów: `D:\GK2_Backups`.

## Działanie

- Kompresja bezpośrednio do ZIP (Optimal, obsługa ZIP64 przez .NET).
- `Game/` zawiera całą instalację wraz z modyfikacjami, `Saves/` zawiera lokalne zapisy i ustawienia.
- Porównanie rozmiarów i SHA-256 każdego pliku z archiwum oraz ponowna kontrola zmian źródeł.
- Oddzielna nazwa z datą i godziną; bez nadpisywania poprzednich kopii.
- Niekompletne archiwum `.partial` jest usuwane przy obsłużonym błędzie, o ile system pozwoli je usunąć.

## Ograniczenia i przywracanie

Etykieta `1.013.6` w nazwie nie jest automatycznie wykrywana. Zmień ją przed backupem innej wersji. Rzeczywista kompresja zależy od danych. Weryfikacja wydłuża operację. Przerwanie procesu lub awaria zasilania może pozostawić plik `.partial`; taki plik nie jest potwierdzoną kopią. Kopia na tym samym dysku nie chroni przed jego awarią. Skrypt nie był uruchamiany testowo w Windows w środowisku autora.

Przy przywracaniu wyłącz grę, GOG Galaxy i synchronizację chmury. Zachowaj osobną kopię bieżących zapisów oraz instalacji. Rozpakuj archiwum do nowego katalogu, sprawdź jego zawartość, a następnie przywróć `Game/` do folderu gry i `Saves/` do jej katalogu LocalLow. Nie mieszaj plików różnych wersji. Sprawdź uruchomienie i wczytanie gry przed usuwaniem kopii.

## Powiązane projekty

- [gk2_quicksave](https://github.com/sliferek2-cmyk/gk2_quicksave) — szybki zapis F5.
- [gk2_water_fix](https://github.com/sliferek2-cmyk/gk2_water_fix) — poprawka wody.

Repozytorium zawiera wyłącznie skrypt i dokumentację, nie pełne pliki gry, zapisy ani archiwa backupu.
