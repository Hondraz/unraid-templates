<p align="center">
  <img src="https://raw.githubusercontent.com/Hondraz/VERSE-TRADE/main/verse-orbit.svg" alt="Hondraz Unraid templates" width="100%">
</p>

<h1 align="center">🖥️ Hondraz Unraid Templates</h1>

<p align="center">
  <strong>EN:</strong> One template repository for all my self-hosted apps on Unraid.<br>
  <strong>CZ:</strong> Jeden repozitář šablon pro všechny moje self-hosted aplikace na Unraidu.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Unraid-F15A2C.svg?logo=unraid&logoColor=white" alt="Unraid">
  <img src="https://img.shields.io/badge/Docker-2496ED.svg?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GHCR-images-blue.svg?logo=github&logoColor=white" alt="GHCR">
  <img src="https://img.shields.io/badge/UI-EN%20%2F%20CZ-red.svg" alt="UI: English / Czech">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT License">
</p>

<p align="center">
  <a href="#-english">🇬🇧 English</a> ·
  <a href="#-česky">🇨🇿 Česky</a> ·
  <a href="#-apps--aplikace">📦 Apps / Aplikace</a> ·
  <a href="#-install--instalace">🚀 Install / Instalace</a>
</p>

---

## 📦 Apps / Aplikace

| App | EN | CZ | Links |
| --- | --- | --- | --- |
| 🚀 **VERSE-TRADE** | Self-hosted Star Citizen trading command center — cargo routes from UEX data, missions, capital, warehouses, Market Watch and Datarunner reports. | Vlastní obchodní centrum pro Star Citizen — trasy z UEX dat, mise, kapitál, sklady, Market Watch a Datarunner reporty. | [GitHub](https://github.com/Hondraz/VERSE-TRADE) · [Template](templates/verse-trade.xml) |
| 🎁 **OpenAdvent** | Small self-hosted advent calendar — one surprise door per day with a letter, hiding-place clue, voucher, riddle or photo/video link. | Malý self-hosted adventní kalendář — každý den jedno překvapení s dopisem, nápovědou ke schovce, poukazem, hádankou nebo odkazem na fotku/video. | [GitHub](https://github.com/Hondraz/OpenAdvent) · [Template](templates/openadvent.xml) |

| 🚓 **Dispečink PČR MSK** | Full police dispatch game for the Moravian-Silesian Region — patrols, checks, searches, multiplayer districts, 3D map. Play at dispecink.hondrazlab.fun. | Plná hra dispečinku Policie ČR pro Moravskoslezský kraj — hlídky, lustrace, pátrání, multiplayer podle okresů, 3D mapa. Hraj na dispecink.hondrazlab.fun. | [GitHub](https://github.com/Hondraz/Dispecinksim) · [Play](https://dispecink.hondrazlab.fun) · [Template](templates/dispecinksim.xml) |

| 🚗 **VINCheck** | Check a car by VIN, ORV or TP, or photograph the plate/document. Plain-language result with inspection, owners and warnings. Live at vin.hondrazlab.fun. | Prověř auto podle VIN, ORV nebo TP, nebo vyfoť štítek či doklad. Výsledek v lidské řeči se STK, vlastníky a varováními. Živě na vin.hondrazlab.fun. | [GitHub](https://github.com/Hondraz/VINCheck) · [Live](https://vin.hondrazlab.fun) · [Template](templates/vincheck.xml) |

---

## 🇬🇧 English

This repository contains Unraid Docker templates for my open source apps.
Add it once and all apps appear in **Apps** on your Unraid server, with
updates delivered through GHCR container images the usual Unraid way.

All apps are self-hosted, single-owner, and available in English and Czech.
Your data stays in the appdata folder on your server — back it up regularly.

## 🇨🇿 Česky

Tento repozitář obsahuje Unraid Docker šablony pro moje open source aplikace.
Přidáte ho jednou a všechny aplikace se objeví v **Apps** na vašem Unraid
serveru, aktualizace chodí přes GHCR image obvyklým unraidovským způsobem.

Všechny aplikace jsou self-hosted, pro jednoho vlastníka a v angličtině i češtině.
Data zůstávají v appdata složce na vašem serveru — pravidelně ji zálohujte.

---

## 🚀 Install / Instalace

### 🇬🇧 English

1. In Unraid, open **Apps → Settings → Template repositories**.
2. Add this repository:

   ```text
   https://github.com/Hondraz/unraid-templates
   ```

3. Save the settings, return to **Apps** and search for **VERSE-TRADE**,
   **OpenAdvent**, **Dispecinksim** or **VINCheck**.
4. Click **Install**, check the port and appdata path, then **Apply**.
5. Open the WebUI and finish first-time setup with the one-time token
   from `setup-token.txt` in the appdata folder.

Updates appear in the Docker tab whenever a new image is published.

### 🇨🇿 Česky

1. V Unraidu otevřete **Apps → Settings → Template repositories**.
2. Přidejte tento repozitář:

   ```text
   https://github.com/Hondraz/unraid-templates
   ```

3. Uložte nastavení, vraťte se do **Apps** a vyhledejte **VERSE-TRADE**,
   **OpenAdvent**, **Dispecinksim** nebo **VINCheck**.
4. Klikněte na **Install**, zkontrolujte port a appdata cestu a dejte **Apply**.
5. Otevřete WebUI a první nastavení dokončete jednorázovým tokenem
   ze souboru `setup-token.txt` v appdata složce.

Aktualizace se objeví v záložce Docker pokaždé, když vyjde nový image.

---

<p align="center">
  <em>Building, hosting, learning. / Stavím, provozuju, učím se.</em>
</p>
