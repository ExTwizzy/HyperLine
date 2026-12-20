<div align="center">

<!-- Opcjonalnie: własne logo PNG z przezroczystym tłem -->
<!-- <img src="assets/logo.png" width="76" alt="HyperLine Logo"> -->

# HyperLine

**Minimalistyczny optymalizator Windows 10/11 w jednym pliku (CustomTkinter)**
<br>
<sub>Create by <b>EX$TONY</b> &nbsp;·&nbsp; v1.5</sub>

<br>

<!-- Wersje językowe (usuń zbędne, jeśli masz tylko PL/EN) -->
<a href="README.md"><img src="https://img.shields.io/badge/PL-0a0a0a?style=for-the-badge&logoColor=white" alt="PL"></a>
<a href="README.en.md"><img src="https://img.shields.io/badge/EN-27272a?style=for-the-badge&logoColor=white" alt="EN"></a>

<br><br>

<!-- Główny zrzut ekranu (wrzuć zaokrąglony PNG do folderu assets/) -->
<img src="assets/preview.png" alt="HyperLine UI Preview" width="840">

<br><br>

<!-- Dynamiczne statystyki (czarno-białe, for-the-badge) -->
<img src="https://img.shields.io/badge/RELEASE-v1.5-fafafa?style=for-the-badge&labelColor=0a0a0a" alt="Release">
<img src="https://img.shields.io/github/downloads/TWOJ_NICK/TWOJE_REPO/total?style=for-the-badge&label=DOWNLOADS&color=fafafa&labelColor=0a0a0a" alt="Downloads">
<img src="https://img.shields.io/github/stars/TWOJ_NICK/TWOJE_REPO?style=for-the-badge&label=STARS&color=fafafa&labelColor=0a0a0a" alt="Stars">
<img src="https://img.shields.io/github/forks/TWOJ_NICK/TWOJE_REPO?style=for-the-badge&label=FORKS&color=fafafa&labelColor=0a0a0a" alt="Forks">
<img src="https://img.shields.io/badge/PLATFORM-WINDOWS%2010%2F11-27272a?style=for-the-badge&labelColor=0a0a0a" alt="Platform">

<br><br>

<!-- Przycisk pobierania: zamień TWOJ_NICK i TWOJE_REPO na swoje dane (w całym pliku) -->
<a href="https://github.com/ExTwizzy/HyperLine/releases/tag/HyperLine">
  <img src="https://img.shields.io/badge/POBIERZ_TERAZ-fafafa?style=for-the-badge&label=%E2%AC%87&labelColor=0a0a0a" height="34" alt="Pobierz najnowszą wersję HyperLine">
</a>

</div>

---

### 🎬 Zobacz w akcji

<!-- W edytorze README przeciągnij tutaj plik HyperLine_demo.mp4 - GitHub sam wstawi adres filmu w osobnej linii. -->

---

### ✨ Co potrafi HyperLine?

Wszystkie ustawienia systemu, czyszczenie i instalator zamknięte w **jednym pliku Pythona** z ciemnym i jasnym motywem, regulowaną przezroczystością okna oraz wyborem języka (angielski / polski):

| Moduł | Funkcje |
| :--- | :--- |
| **Wydajność** | Czyszczenie (`%TEMP%`, Prefetch, WinSxS, cache miniatur i WU), `SFC` / `DISM` / `TRIM`, plan *Ultimate Performance*, MMCSS, Game DVR, usługi i sieć (DNS Cloudflare/Google, reset Winsock/TCP-IP). |
| **Prywatność** | Blokada telemetrii (Windows, Office, NVIDIA, Intel, Edge), blokada domen telemetrycznych w pliku `hosts`, wyłączanie Copilot, Recall, Cortana, widżetów i reklam, debloat aplikacji. |
| **System i personalizacja** | Suwaki szybkości myszy i klawiatury, kolory systemu, położenie paska zadań, klasyczne menu kontekstowe (Win11), widok Eksploratora, ikony pulpitu, *CompactOS*, MPO, HPET. |
| **Aplikacje** | Instalator przez `winget` (7-Zip, VS Code, Discord, Brave, OBS itd.), menedżer aplikacji Microsoft Store, deinstalator programów oraz lista sterowników i narzędzi (HWiNFO, CPU-Z, Autoruns, Rufus). |
| **Narzędzia i bezpieczeństwo** | Punkty przywracania systemu, kopia zapasowa rejestru (`.reg`), konsola z dziennikiem poleceń, wbudowany **autotest przełączników** oraz podgląd sprzętu i obciążenia CPU/RAM na żywo. |

---

### 🚀 Uruchomienie

> **Wymagania:** Python 3, Windows 10/11 *(na Linux/macOS aplikacja startuje w trybie demo — niczego nie zmienia)* oraz uprawnienia administratora do zmian w `HKLM` i usługach.

```bash
pip install customtkinter
python HyperLine_1_5.py
```

Język interfejsu zmienisz w **Ustawieniach** (domyślnie angielski); zmiana działa po ponownym uruchomieniu aplikacji.

---

### ⚠️ Uwaga

Program zmienia ustawienia systemu. Przed większymi zmianami utwórz punkt przywracania (zakładka *Narzędzia systemu*).
