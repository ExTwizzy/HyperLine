<div align="center">

# ⚡ HyperLine

**Optymalizator, czyścik i narzędzie prywatności dla Windows — w jednym pliku.**

![Wersja](https://img.shields.io/badge/wersja-1.4-white?style=for-the-badge&labelColor=222224)
![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Platforma](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=for-the-badge&logo=windows11&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-CustomTkinter-2B2B2E?style=for-the-badge)

*Create by **EX$TONY***

</div>

---

## 📖 Czym jest HyperLine?

HyperLine to aplikacja z nowoczesnym, ciemnym interfejsem (z możliwością przełączenia na jasny), która zbiera w jednym miejscu **160 przełączników i akcji** do optymalizacji Windowsa: czyszczenie systemu, wydajność, prywatność, telemetrię, usługi, sieć, personalizację oraz usuwanie zbędnych aplikacji. Do tego dochodzi instalator programów (winget), menedżer aplikacji Microsoft, odinstalowywanie programów, informacje o sprzęcie i narzędzia systemowe.

Cały program to **jeden plik `.py`** — bez instalatora, bez dodatkowych zasobów (logo jest osadzone w kodzie).

> Projekt rozwijał się od wersji **1.0 (jako WinForge)** do **1.4 (HyperLine)**. Poniżej znajdziesz dokładną historię zmian.

<!-- 📸 Tu wstaw zrzuty ekranu, np.:
<p align="center"><img src="screenshots/przeglad.png" width="800"></p>
-->

---

## ✨ Najważniejsze funkcje

| | |
|---|---|
| 🧹 **Czyszczenie** | pliki tymczasowe, Prefetch, cache Windows Update, kosz, miniatury, logi, WinSxS, SFC, DISM, optymalizacja dysku |
| 🚀 **Wydajność** | plan *Ultimate Performance*, hibernacja, efekty wizualne, tryb gry, Game DVR, MMCSS, indeksowanie, SysMain |
| 🔒 **Prywatność** | telemetria, Cortana, Copilot, Recall, historia aktywności, ID reklamowe, lokalizacja, Bing w Start |
| 📡 **Telemetria** | 20 przełączników, w tym blokada domen szpiegowskich Microsoft w pliku `hosts` |
| 🌐 **Sieć** | czyszczenie DNS, reset Winsock / TCP/IP, DNS Cloudflare / Google, autotuning TCP, ECN, rezerwacja QoS |
| 🎨 **Personalizacja** | motyw paska zadań i aplikacji, przezroczystość, kompaktowy Eksplorator, układy przyciągania okien |
| ⚙️ **Usługi** | 33 grupy usług Windows włączane/wyłączane jednym kliknięciem |
| 🛠️ **System** | HPET, MPO, IPv6/Teredo, Defender, zapora, rezerwowane miejsce, aktualizacje, plan zasilania |
| 🗑️ **Debloat** | Xbox, Clipchamp, Teams, Skype, OneDrive, Pogoda, Wiadomości, Solitaire i inne |
| 📦 **Instalator (winget)** | 34 popularne programy instalowane z jednej listy |
| 🪟 **Aplikacje Microsoft** | 59 aplikacji — instalacja i odinstalowanie |
| 💽 **Sterowniki i narzędzia** | 19 sprawdzonych narzędzi (NVIDIA App, AMD Adrenalin, Autoruns, Rufus, HWiNFO, OCCT…) |
| 🖥️ **Informacje o systemie** | sprzęt i obciążenie CPU/RAM na żywo |
| 🧰 **Narzędzia systemu** | punkty przywracania, kopia rejestru, CompactOS, czyszczenie pamięci |

---

## 🧭 Zakładki (v1.4)

```
Przegląd
├─ Czyszczenie · Wydajność · Prywatność · Telemetria · Sieć
├─ Tweaki · Personalizacja · Usługi · System · Debloat
├─ Aplikacje Microsoft · Instalator (winget) · Odinstaluj
├─ Sterowniki i narzędzia
├─ Informacje o systemie · Narzędzia systemu
└─ Konsola · Ustawienia
```

Skróty: **Ctrl + 1…9** przełączają kolejne zakładki.

### Liczba przełączników w kategoriach

| Kategoria | v1.0 | v1.4 |
|---|:---:|:---:|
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

---

## 🛡️ Bezpieczeństwo

- Każdy przełącznik ma **poziom ryzyka** (niskie / średnie / wysokie). Przy średnim i wysokim program prosi o potwierdzenie.
- Przełączniki działają na zasadzie **włącz / wyłącz** — stan jest odczytywany z systemu, więc zmiany można cofnąć.
- **Autotest** (`Ustawienia → Sprawdź działanie przełączników`) włącza i wyłącza każdy bezpieczny przełącznik, sprawdza, czy zmiana faktycznie zaszła w systemie, i przywraca Twój poprzedni stan. Wyniki trafiają do Konsoli.
- **Punkt przywracania** i **kopia zapasowa rejestru** (HKCU, HKLM\SOFTWARE, HKLM\SYSTEM → pliki `.reg` w Dokumentach) dostępne z poziomu zakładki *Narzędzia systemu*.
- Na systemach innych niż Windows program startuje w **trybie demo** i niczego nie zmienia.

> ⚠️ **Używasz na własną odpowiedzialność.** Przed większymi zmianami utwórz punkt przywracania i kopię rejestru. Opcje oznaczone jako „wysokie” (np. Defender, zapora, UAC, usługi aktualizacji) mogą wpłynąć na bezpieczeństwo systemu.

---

## 🚀 Instalacja i uruchomienie

```bash
pip install customtkinter
python HyperLine.py
```

- Wymagany **Python 3.9+** i **Windows 10 / 11**.
- Większość zmian wymaga **uprawnień administratora** — na ekranie *Przegląd* jest przycisk „Uruchom jako administrator”.
- Ustawienia aplikacji zapisują się w `~/.hyperline/settings.json`, a pobrane ikony w `~/.hyperline/icons`.

---

## 📜 Historia wersji

### v1.4 — szkło, ikony i dopracowanie okna
- Nowa, **jaśniejsza paleta ciemnego motywu** (grafitowe tło, oddzielny kolor kart i list, ciemniejsze menu boczne).
- Tło okna rysowane jako **efekt szkła (Acrylic)** — logo ekranu ładowania jest osadzone w pliku, a Pillow usuwa jego ciemne tło, żeby znak i napis ładnie wyglądały na rozmytym tle.
- **Domyślna przezroczystość okna 95%**.
- **Przebudowane ikony aplikacji**: program skanuje źródła ikon zainstalowanych programów, ładuje je z plików lokalnych, a gdy ich brak — pobiera favicon oficjalnej strony.
- Okno startuje niewidoczne i pojawia się dopiero po ułożeniu całego interfejsu (brak migotania przy starcie).
- Usunięty własny pasek tytułu z v1.3 (ręczne przeciąganie i zmiana rozmiaru okna) — mniej kodu i stabilniejsze zachowanie okna.

### v1.3 — okno w stylu szkła
- Okno **bez systemowej ramki** z własnym paskiem tytułu (kolorowe przyciski zamknij / minimalizuj / maksymalizuj).
- Własne **przeciąganie i zmiana rozmiaru** okna, przywracanie rozmiaru przy przeciąganiu zmaksymalizowanego okna.
- **Rozmycie tła Acrylic** (`enable_blur` / `apply_acrylic`) oraz **zaokrąglone rogi** okna.
- Wymuszony **przycisk na pasku zadań** mimo okna bez ramki.
- **Prawdziwe ikony** wyciągane z plików `.exe` / `.ico` / `.dll` (np. z `DisplayIcon` w rejestrze) dla zainstalowanych programów.

### v1.2 — nazwa HyperLine, logotypy i pewność działania
- **Zmiana nazwy: WinForge → HyperLine** (folder danych `~/.hyperline`).
- **Logotypy aplikacji** (`IconStore`): ikony z Appx, favicony oficjalnych stron zapisywane w cache oraz plakietki z inicjałami jako zapas.
- **Autotest przełączników** i przycisk **„Odśwież stany z systemu”**.
- Po zmianach program **rozgłasza powiadomienie o zmianie ustawień** i w razie potrzeby **restartuje Eksplorator**, żeby tweaki działały od razu.
- Wydzielone, niezawodne **tworzenie punktu przywracania** (włącza ochronę dysku i znosi limit „1 punkt na 24 h”).
- Presety efektów wizualnych (wydajność / domyślne).
- Ustawienie **przezroczystości okna**.

### v1.1 — wielka rozbudowa
- **+94 nowe przełączniki** i **4 nowe kategorie**: Telemetria, Personalizacja, Usługi, System.
- **Blokada domen szpiegowskich** Microsoft przez plik `hosts` (z możliwością odblokowania).
- **Aplikacje Microsoft** — instalacja i odinstalowanie 59 aplikacji (także przez winget / Sklep).
- **Odinstalowywanie programów** z wyszukiwarką.
- **Sterowniki i narzędzia** — lista 19 pozycji z linkami lub instalacją przez winget.
- **Informacje o systemie** — płyta, BIOS, CPU, GPU (z VRAM), dyski, audio, sieć oraz **pomiar CPU i RAM na żywo**.
- **Narzędzia systemu**: punkt przywracania, włączanie/wyłączanie przywracania, czyszczenie pamięci, **CompactOS**, **kopia zapasowa rejestru**.
- Ustawienia Eksploratora: **pozycja paska zadań**, elementy nawigacji (Galeria / Strona główna).
- **Animacje** przejść i uruchamiania z opcją wyłączenia.

### v1.0 — start projektu (WinForge)
- Podstawa programu: **66 przełączników** w 6 kategoriach (Czyszczenie, Wydajność, Prywatność, Sieć, Tweaki, Debloat).
- Instalator **34 programów** przez winget.
- Ekran **Przegląd** ze stanem uprawnień i aktywnych ustawień.
- **Konsola** z logiem wszystkich operacji.
- Ekran ładowania, jasny / ciemny motyw, przezroczystość okna.
- Okna potwierdzeń dla ryzykownych operacji, automatyczne podniesienie uprawnień.
- Tryb demo poza Windowsem.

---

## 🧱 Technologie

- **Python** + **CustomTkinter** (interfejs)
- **Pillow** (obsługa ikon i logo — instalowany razem z CustomTkinter)
- Rejestr Windows (`winreg`), PowerShell, `powercfg`, `bcdedit`, `winget`, WinAPI przez `ctypes`

---

## 🤝 Współpraca

Znalazłeś błąd albo masz pomysł na nowy tweak? Otwórz **Issue** lub wyślij **Pull Request**. Przy zgłoszeniu błędu podaj wersję Windowsa, wersję HyperLine i fragment logu z zakładki *Konsola*.

---

<div align="center">

**HyperLine** · Create by **EX$TONY**

</div>
