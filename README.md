# 🎲 Entscheidinator

[![Deploy GitHub Pages](https://github.com/DaWasteh/Entscheidinator/actions/workflows/pages.yml/badge.svg)](https://github.com/DaWasteh/Entscheidinator/actions/workflows/pages.yml)
![Version](https://img.shields.io/badge/version-v0.2-6c5ce7?style=flat-square)
![Single-File HTML](https://img.shields.io/badge/format-Single--File%20HTML-6c5ce7?style=flat-square)
![Languages](https://img.shields.io/badge/languages-12%20%2B%20Custom%20Packs-00d2d3?style=flat-square)
![Zero Dependencies](https://img.shields.io/badge/dependencies-0-2ed573?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-2ed573?style=flat-square)

> Ein lokaler, komplett offline-fähiger Zufalls-Entscheider als einzelne HTML-Datei — gebaut für Streams, OBS-Overlays, Spieleauswahl, Community-Ideen oder alltägliche Entscheidungen mit **2 bis beliebig vielen** Optionen.

🌐 **Direkt im Browser nutzen:** <https://dawasteh.github.io/Entscheidinator/>

---

## 🚀 Starten

### Online (GitHub Pages)
Einfach <https://dawasteh.github.io/Entscheidinator/> öffnen und loslegen — alles läuft lokal in deinem Browser.

### Offline / Lokal
1. [`index.html`](index.html) herunterladen (oder das Repository klonen).
2. `index.html` per Doppelklick im Browser öffnen.

Keine Installation, kein Build-Schritt, kein Server und keine externen Abhängigkeiten.

---

## ✨ Features

### 💡 Flexible Ideen-Verwaltung
- **2 bis ∞ Optionen:** Ideen einzeln per `Enter` eintragen oder beliebig viele Zeilen auf einmal über **„Mehrere einfügen“** anhängen bzw. ersetzen.
- **Direkt bearbeitbar & durchsuchbar:** Einträge inline umbenennen, einzeln aktivieren/deaktivieren, ab 8 Einträgen live filtern und versehentliche **Duplikate mit 1 Klick bereinigen** (inkl. *Rückgängig*).
- **Optionale Ticket-Gewichtung (`1×–99×`):** Standardmäßig gilt streng `1 / N` Gleichverteilung. Bei Bedarf lässt sich pro Idee ein Ticket-Gewicht aktivieren — Glücksrad-Segmente, Roulette und CSPRNG-Ziehung passen sich exakt proportional (`w / W`) an.
- **Sicher gegen Fehlklicks:** **„Alle löschen“** fragt per 2-Klick-Bestätigung nach und bietet zusätzlich einen **Rückgängig**-Button im Toast.
- **Große Listen bleiben flüssig:** Ab 200 Einträgen bleibt die Listenansicht automatisch kompakt (mit Option **„Alle anzeigen“**), während stets alle aktiven Ideen an der Ziehung teilnehmen.

### 🎯 Drei Darstellungsmodi & Tempo-Profile
| Modus | Beschreibung |
|---|---|
| 🎡 **Glücksrad** | Animiertes Canvas-Rad mit Zeiger-Feedback, adaptivem Textkontrast und optional proportionalen Gewichts-Segmenten; wechselt ab > 32 aktiven Ideen automatisch aufs Roulette-Band. |
| 🎰 **Roulette** | Horizontales Karten-Band — bleibt auch bei Hunderten oder Tausenden Optionen übersichtlich und flüssig. |
| ⚡ **Sofort** | Sofortige Ziehung ohne Wartezeit. |

- **Spannungs- / Tempo-Regler:** Wähle zwischen **🐇 Schnell (~1,7 s)**, **🎯 Normal (~4,3 s)** und **🔥 Drama (~7,8 s)** — laufende Animationen lassen sich zudem jederzeit per **⏭️ Überspringen** direkt auf das gezogene Ergebnis abkürzen.

### 📺 Gemacht für Streams & OBS
- **OBS / Stream-Modus (`F`):** Blendet die Sidebar aus und zentriert das Rad groß im Fokus.
- **Chroma-Key & Transparenz:** Umschaltbar zwischen **🌙 Dunkel**, **🟩 Greenscreen (`#00ff00`)**, **🟦 Bluescreen (`#0000ff`)** und **🏁 Transparent** (für OBS Browser Source) — ohne störende Glow-Ränder beim Keying, optional im **Kompakt-Modus** sowie als kopierbarer **OBS-Link** (`?stream=1&bg=green&compact=1`).
- **Ohne Zurücklegen & 👑 Last One Standing:** Gezogene Gewinner optional automatisch deaktivieren. Bleibt am Ende genau eine Option übrig, feiert die Bühne das **Last One Standing**-Finale inklusive 1-Klick-Neustart.
- **Listen teilen & Backup:** Aktuelle Liste per **🔗 Teilen** direkt als URL-Hash (`#share=...`) weitergeben (komplett ohne Server) sowie Listen & Presets als **JSON** oder **TXT** exportieren und wieder importieren.
- **Gespeicherte Listen (Presets) & Verlauf:** Häufig genutzte Listen lokal speichern (`Enter` im Namensfeld unterstützt) und die letzten bis zu 100 Entscheidungen (30 neueste sichtbar) mit Uhrzeit, Poolgröße und CSPRNG-Hex-Nachweis verfolgen.
- **Web-Audio-Sounds mit Lautstärke-Regler & Konfetti:** Synthetisierte Klick- und Gewinner-Sounds (stufenlos regelbar & stummschaltbar) sowie Konfetti-Effekt.

### 🌐 12 Sprachen + eigene Sprachpakete
- **12 eingebaute Sprachen:** Deutsch, English (UK), Nederlands, Svenska, Français, Español, Italiano, Polski, Ελληνικά, Русский, 日本語 und 简体中文 — live umschaltbar über das **🌐-Menü** oben rechts.
- **Eigene Sprachpakete (JSON):** Importiere eigene UTF-8-JSON-Sprachpakete (`schema_version: 1`) per Datei oder Copy-Paste, lade die Vorlage herunter oder exportiere die aktive Sprache als Basis. Fehlende Texte fallen automatisch auf Englisch (UK) zurück. Details zum Format findest du in [`docs/languages.md`](docs/languages.md).

---

## 🔐 Kryptografisch fairer Zufall

Statt `Math.random()` nutzt der Entscheidinator die **Web Crypto API** des Browsers:

1. **CSPRNG-Entropie:** Jede Ziehung holt frische 32-Bit-Zufallszahlen über `crypto.getRandomValues()` direkt aus dem Entropiepool des Betriebssystems.
2. **Kein Modulo-Bias (Rejection Sampling):** Werte oberhalb des größten Vielfachen von *N* (bzw. Gesamt-Tickets *W*) in `2³²` werden verworfen und neu gezogen. Dadurch hat jede Option exakt die Wahrscheinlichkeit `1 / N` (bzw. exakt `w / W` bei aktiver Gewichtung).
3. **Gewinner vor der Animation:** Das Ergebnis steht kryptografisch fest, bevor das Rad oder Band losläuft — die Animation (und auch **Überspringen**) landet garantiert exakt auf dem gezogenen Eintrag.
4. **Live überprüfbar:** Jedes Ergebnis zeigt den gezogenen 32-Bit-Hex-Wert (`CSPRNG 0x…`) und die Wahrscheinlichkeit. Über das grüne **CSPRNG-Badge** oben rechts lässt sich zudem jederzeit ein **Live-Fairness-Test mit 10.000 echten Ziehungen** (gleichverteilt oder gewichtet) ausführen.

---

## ⌨️ Tastenkürzel

| Taste | Aktion |
|---|---|
| `Leertaste` | Neue Entscheidung starten (oder laufende Animation überspringen) |
| `Enter` | Neue Idee hinzufügen / Liste im Presets-Feld speichern |
| `F` | Stream- / OBS-Modus ein- oder ausschalten |
| `Esc` | Geöffneten Dialog schließen oder Stream-Modus beenden |

---

## 🔒 Datenschutz & Technik

- **100 % lokal:** Alles steckt in einer einzigen Datei ([`index.html`](index.html)) — keine externen Skripte, Schriftarten-CDNs, Tracker oder Server-Anfragen.
- **Lokale Speicherung:** Aktuelle Ideen, gespeicherte Listen, Verlauf, Einstellungen und eigene Sprachpakete bleiben ausschließlich im `localStorage` deines Browsers (`entscheidinator_state_v1`).

---

## 📄 Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](LICENSE).
