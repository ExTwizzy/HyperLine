<div align="center">

<!-- Opcjonalnie: własne logo PNG z przezroczystym tłem -->
<!-- <img src="assets/logo.png" width="76" alt="HyperLine Logo"> -->

# HyperLine

**Minimalistyczny optymalizator, czyścik i narzędzie prywatności dla Windows 10/11 w jednym pliku EXE**
<br>
<sub>Create by <b>EX$TONY</b> &nbsp;·&nbsp; v1.5</sub>

<br>

<!-- Wersje językowe -->
<a href="README.md"><img src="https://img.shields.io/badge/PL-0a0a0a?style=for-the-badge&logoColor=white" alt="PL"></a>
<a href="README.en.md"><img src="https://img.shields.io/badge/EN-27272a?style=for-the-badge&logoColor=white" alt="EN"></a>

<br><br>

<!-- Główny zrzut ekranu (wrzuć zaokrąglony PNG do folderu assets/) -->
<img src="assets/<img width="1093" height="755" alt="image" src="https://github.com/user-attachments/assets/3769705c-2e75-41b9-9bb2-c3b98625aeaf" />
" alt="HyperLine UI Preview" width="840">

<br><br>

<!-- Dynamiczne statystyki (czarno-białe, for-the-badge) -->
<img src="https://img.shields.io/badge/RELEASE-v1.5-fafafa?style=for-the-badge&labelColor=0a0a0a" alt="Release">
<img src="https://img.shields.io/github/downloads/ExTwizzy/HyperLine/total?style=for-the-badge&label=DOWNLOADS&color=fafafa&labelColor=0a0a0a" alt="Downloads">
<img src="https://img.shields.io/github/stars/ExTwizzy/HyperLine?style=for-the-badge&label=STARS&color=fafafa&labelColor=0a0a0a" alt="Stars">
<img src="https://img.shields.io/github/forks/ExTwizzy/HyperLine?style=for-the-badge&label=FORKS&color=fafafa&labelColor=0a0a0a" alt="Forks">
<img src="https://img.shields.io/badge/PLATFORM-WINDOWS%2010%2F11-27272a?style=for-the-badge&labelColor=0a0a0a" alt="Platform">

<br><br>

<!-- Przycisk pobierania -->
<a href="https://github.com/ExTwizzy/HyperLine/releases/tag/HyperLine">
  <img src="https://img.shields.io/badge/%E2%AC%87%20%20POBIERZ%20TERAZ-fafafa?style=for-the-badge&color=fafafa&labelColor=0a0a0a" height="34" alt="Pobierz teraz">
</a>

</div>

---

### 📖 Czym jest HyperLine?

HyperLine to aplikacja skupiająca **160 przełączników i akcji** do optymalizacji systemu Windows w jednym miejscu: czyszczenie, wydajność, prywatność, telemetria, usługi, sieć, personalizacja oraz usuwanie zbędnych aplikacji. Dodatkowo oferuje instalator programów (`winget`), menedżer aplikacji Microsoft, deinstalator, informacje o sprzęcie oraz narzędzia systemowe.

Cały program to **jeden plik `.exe`** — bez instalatora i dodatkowych plików (logo jest wbudowane w aplikację). Interfejs dostępny jest w języku **polskim** oraz **angielskim** z ciemnym i jasnym motywem oraz efektem szkła (Acrylic).

> Projekt rozwinął się z wersji **1.0 (pod nazwą WinForge)** do **1.5 (HyperLine)**.

---

### ✨ Co potrafi HyperLine?

| Moduł | Funkcje |
| :--- | :--- |
| **Czyszczenie** | Pliki `%TEMP%`, Prefetch, cache Windows Update, Kosz, cache miniatur, logi, WinSxS, `SFC`, `DISM`, optymalizacja dysku (`TRIM` / defrag). |
| **Wydajność** | Plan zasilania *Ultimate Performance*, hibernacja, efekty wizualne, Tryb gry, Game DVR, MMCSS, indeksowanie, SysMain. |
| **Prywatność** | Telemetria, Cortana, Copilot, Recall, historia aktywności, ID reklamowe, lokalizacja, Bing w menu Start, widżety. |
| **Telemetria** | 20 przełączników, w tym blokada domen szpiegowskich Microsoft w pliku `hosts`, telemetria NVIDIA, Intel, Office i Edge. |
| **Sieć** | Czyszczenie DNS, reset Winsock / TCP/IP, DNS Cloudflare / Google / DHCP, TCP autotuning, ECN, rezerwacja QoS. |
| **Personalizacja** | Motyw paska zadań i aplikacji, przezroczystość, kompaktowy Eksplorator, układy przyciągania okien, kolory systemu, suwaki myszy i klawiatury. |
| **Usługi** | 33 grupy usług Windows przełączane jednym kliknięciem. |
| **System** | HPET, MPO, IPv6/Teredo, Defender, zapora sieciowa, zarezerwowane miejsce, aktualizacje, plan zasilania, CompactOS. |
| **Debloat** | Xbox, Clipchamp, Teams, Skype, OneDrive, Pogoda, Wiadomości, Pasjans i inne aplikacje UWP. |
| **Instalator (`winget`)** | 34 popularne programy (7-Zip, VS Code, Discord, Brave, OBS itp.) instalowane z jednej listy. |
| **Aplikacje Microsoft** | 59 aplikacji — instalacja i odinstalowanie (także przez `winget` / Store). |
| **Sterowniki i narzędzia** | 19 zaufanych narzędzi (NVIDIA App, AMD Adrenalin, Autoruns, Rufus, HWiNFO, OCCT…). |
| **Informacje o systemie** | Szczegóły sprzętu (CPU, GPU z VRAM, dyski, płyta, BIOS, sieć) i obciążenie CPU/RAM na żywo. |
| **Narzędzia systemu** | Punkty przywracania, kopia zapasowa rejestru (`.reg`), CompactOS, czyszczenie pamięci i ikon. |

---

### 🧭 Zakładki (v1.5)

```text
Przegląd
├─ Optymalizacja: Wydajność · Prywatność · System
├─ Aplikacje: Aplikacje Microsoft · Instalator (winget) · Odinstaluj · Sterowniki i narzędzia
└─ System: Informacje o systemie · Narzędzia systemu · Konsola · Ustawienia
```

Skróty klawiszowe: **Ctrl + 1…9** przełączają kolejne zakładki.

<details>
<summary><b>📊 Liczba przełączników w kategoriach (v1.0 → v1.5)</b></summary>
<br>

| Kategoria | v1.0 | v1.5 |
| :--- | :---: | :---: |
| Czyszczenie | 11 | 11 |
| Wydajność | 10 | 10 |
| Prywatność | 13 | 13 |
| Sieć | 9 | 9 |
| Tweaki | 15 | 15 |
| Debloat | 8 | 8 |
| **Telemetria** | – | **20** |
| **Personalizacja** | – | **20** |
| **Usługi** | – | **33** |
| **System** | – | **21** |
| **Razem** | **66** | **160** |

</details>

---

### 🚀 Uruchomienie

> **Wymagania:** Windows 10 lub Windows 11 oraz uprawnienia administratora (do zmian w `HKLM` i usługach).

1. Pobierz najnowszy plik **`HyperLine.exe`** z zakładki [Releases](https://github.com/TWOJ_NICK/TWOJE_REPO/releases/latest).
2. Uruchom plik `.exe` — aplikacja automatycznie poprosi o uprawnienia administratora.
3. *(Opcjonalnie)* Nie wymaga instalacji Pythona ani dodatkowych bibliotek.

---

### 🛡️ Bezpieczeństwo

- Każdy przełącznik ma **poziom ryzyka** (`NISKIE` / `ŚREDNIE` / `WYSOKIE`). Dla średniego i wysokiego program prosi o potwierdzenie.
- Przełączniki działają w trybie **wł. / wył.**, a ich stan jest odczytywany bezpośrednio z systemu — zmiany można cofnąć.
- **Autotest** (`Ustawienia → Sprawdź działanie przełączników`) kolejno włącza i wyłącza bezpieczne przełączniki, weryfikuje realną zmianę w systemie i przywraca poprzedni stan. Wyniki trafiają do *Konsoli*.
- **Punkt przywracania** i **kopia zapasowa rejestru** (`HKCU`, `HKLM\SOFTWARE`, `HKLM\SYSTEM` → pliki `.reg` w folderze *Dokumenty*) są dostępne w zakładce *Narzędzia systemu*.

> ⚠️ **Używasz na własne ryzyko.** Przed większymi zmianami utwórz punkt przywracania i kopię zapasową rejestru. Opcje oznaczone jako „WYSOKIE” (np. Defender, zapora, UAC, usługi aktualizacji) mogą wpływać na bezpieczeństwo systemu.

---

### 📜 Changelog

#### v1.5: dwa języki, odświeżona nawigacja i poprawki
- Dodano **wybór języka interfejsu (Polski / English)** w *Ustawieniach* (zapisywany między uruchomieniami, z opcją szybkiego restartu).
- Uporządkowano menu boczne: kategorie optymalizacji zostały zgrupowane w **3 przejrzyste zakładki** (*Wydajność*, *Prywatność*, *System*).
- Dodano **nową ikonę aplikacji / paska zadań** generowaną z wbudowanego logo (gwiazda HyperLine).
- Wprowadzono **wykrywanie wersji i edycji Windows** (automatyczne ukrywanie opcji niedostępnych w danym buildzie, np. Recall czy klasycznego menu kontekstowego).
- Ulepszono **mechanizm `winget`** (automatyczne wykrywanie i próba naprawy w razie braku w PATH).
- Dodano przycisk resetu do wartości domyślnych przy suwakach myszy i klawiatury.
- Oficjalne wydanie dystrybuowane jako **samodzielny plik `.exe`**.

#### v1.4: szkło, ikony i dopracowanie okna
- Nowa, **jaśniejsza paleta ciemnego motywu** (grafitowe tło, osobny kolor kart i list, ciemniejsze menu boczne).
- Tło okna rysowane z **efektem szkła (Acrylic)**. Logo ekranu ładowania osadzone w pliku, a Pillow usuwa jego ciemne tło.
- **Domyślna przezroczystość okna: 95%**.
- **Przebudowane ikony aplikacji**: skanowanie źródeł ikon zainstalowanych programów z plików lokalnych, a przy braku — pobieranie faviconu oficjalnej strony.
- Okno startuje niewidoczne i pojawia się dopiero po ułożeniu całego interfejsu (brak migotania).
- Usunięto niestandardowy pasek tytułu z v1.3 na rzecz stabilniejszego zachowania okna.

#### v1.3: okno w stylu glass
- **Okno bez ramki** z własnym paskiem tytułu (kolorowe przyciski zamknięcia / minimalizacji / maksymalizacji).
- Własne **przeciąganie i zmiana rozmiaru**, z przywracaniem poprzedniego rozmiaru po przeciągnięciu zmaksymalizowanego okna.
- **Rozmycie tła Acrylic** (`enable_blur` / `apply_acrylic`) i **zaokrąglone rogi okna**.
- Wymuszony **przycisk na pasku zadań** mimo okna bez ramki.
- **Prawdziwe ikony** wyciągane z plików `.exe` / `.ico` / `.dll` (np. z `DisplayIcon` w rejestrze).

#### v1.2: nazwa HyperLine, loga i niezawodność
- **Zmiana nazwy: WinForge → HyperLine** (folder danych `~/.hyperline`).
- **Loga aplikacji** (`IconStore`): ikony AppX, lokalnie zapisywane favicony oficjalnych stron oraz plakietki z inicjałami jako fallback.
- **Autotest przełączników** oraz przycisk **„Odśwież stany z systemu”**.
- Po zmianach program **wysyła powiadomienie o zmianie ustawień** i w razie potrzeby **restartuje Eksploratora**.
- Ulepszone **tworzenie punktu przywracania** (włącza ochronę dysku i znosi limit „1 punkt na 24 h”).
- Presety efektów wizualnych (wydajność / domyślne) oraz ustawienie **przezroczystości okna**.

#### v1.1: duża rozbudowa
- **+94 nowe przełączniki** i **4 nowe kategorie**: Telemetria, Personalizacja, Usługi, System.
- **Blokada domen szpiegowskich Microsoft** przez plik `hosts` (z opcją odblokowania).
- **Aplikacje Microsoft**: instalacja i odinstalowanie 59 aplikacji (także przez `winget` / Store).
- **Deinstalator programów** z wyszukiwarką.
- **Sterowniki i narzędzia**: lista 19 pozycji z linkami lub instalacją przez `winget`.
- **Informacje o systemie**: płyta główna, BIOS, CPU, GPU (z VRAM), dyski, audio, sieć oraz **monitoring CPU i RAM na żywo**.
- **Narzędzia systemu**: punkt przywracania, włączanie/wyłączanie przywracania, czyszczenie pamięci, **CompactOS**, **kopia zapasowa rejestru**.
- Ustawienia Eksploratora: **położenie paska zadań**, elementy panelu nawigacji (Galeria / Strona główna).
- **Animacje** przejść i uruchamiania z opcją ich wyłączenia.

#### v1.0: start projektu (WinForge)
- Trzon programu: **66 przełączników** w 6 kategoriach (Czyszczenie, Wydajność, Prywatność, Sieć, Tweaki, Debloat).
- Instalator **34 programów** przez `winget`.
- Ekran **Przeglądu** ze statusem uprawnień i aktywnymi ustawieniami.
- **Konsola** z dziennikiem operacji.
- Ekran ładowania (splash screen), motyw jasny / ciemny, przezroczystość okna.
- Okna potwierdzenia dla ryzykownych operacji, automatyczne podnoszenie uprawnień.
- Tryb demo poza systemem Windows.

---

### 🤝 Współpraca

Znalazłeś błąd lub masz pomysł na nowy tweak? Otwórz **Issue** albo wyślij **Pull Request**. Przy zgłaszaniu błędu podaj wersję Windows, wersję HyperLine oraz fragment logu z zakładki *Konsola*.

---

<div align="center">

**HyperLine** · Create by **EX$TONY**

</div>
