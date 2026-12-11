# 🎲 Entscheidinator

[![Deploy GitHub Pages](https://github.com/DaWasteh/Entscheidinator/actions/workflows/pages.yml/badge.svg)](https://github.com/DaWasteh/Entscheidinator/actions/workflows/pages.yml)
![Single-File HTML](https://img.shields.io/badge/format-Single--File%20HTML-6c5ce7?style=flat-square)
![Zero Dependencies](https://img.shields.io/badge/dependencies-0-00d2d3?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-2ed573?style=flat-square)

> Ein lokaler, komplett offline-fähiger Zufalls-Entscheider als einzelne HTML-Datei — gebaut für Streams, Spieleauswahl, Community-Ideen oder alltägliche Entscheidungen mit **2 bis beliebig vielen** Optionen.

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
- **Direkt bearbeitbar:** Einträge lassen sich inline umbenennen, einzeln aktivieren/deaktivieren oder entfernen.
- **Große Listen bleiben flüssig:** Ab 200 Einträgen wird die Listenansicht automatisch schlank gehalten (mit Option **„Alle anzeigen“**), während stets alle aktiven Ideen an der Ziehung teilnehmen.
- **Schnellstart:** Ein Klick auf **„Beispiel-Stream-Ideen laden“** füllt das Rad direkt zum Ausprobieren.

### 🎯 Drei Darstellungsmodi
| Modus | Beschreibung |
|---|---|
| 🎡 **Glücksrad** | Animiertes Canvas-Glücksrad mit Zeiger-Feedback; wechselt ab mehr als 32 aktiven Ideen automatisch auf das Roulette-Band. |
| 🎰 **Roulette** | Horizontales Karten-Band — bleibt auch bei Hunderten oder Tausenden Optionen übersichtlich und flüssig. |
| ⚡ **Sofort** | Sofortige Ziehung ohne Wartezeit. |

### 🎬 Gemacht für Streams & Runden
- **Ohne Zurücklegen:** Optional werden gezogene Gewinner automatisch deaktiviert (oder gezielt über **„Gewinner rausnehmen“** im Ergebnisbanner). Mit **„👁️ Alle aktiv“** ist der komplette Pool sofort wieder startklar.
- **Gespeicherte Listen (Presets):** Häufig genutzte Themen- oder Spielelisten lokal benennen, speichern und mit einem Klick laden.
- **Entscheidungs-Verlauf:** Protokolliert bis zu 100 Entscheidungen (die 30 neuesten direkt sichtbar) mit Uhrzeit, Poolgröße und CSPRNG-Hex-Nachweis.
- **Synthetisierte Sounds & Konfetti:** Klick- und Gewinner-Sounds werden live per Web Audio API erzeugt (jederzeit stummschaltbar), begleitet von einem Konfetti-Effekt.
- **1-Klick-Aktionen:** Gewinner kopieren, sofort nochmal drehen oder die Liste per CSPRNG mischen.

---

## 🔐 Kryptografisch fairer Zufall

Statt `Math.random()` nutzt der Entscheidinator die **Web Crypto API** des Browsers:

1. **CSPRNG-Entropie:** Jede Ziehung holt frische 32-Bit-Zufallszahlen über `crypto.getRandomValues()` direkt aus dem Entropiepool des Betriebssystems.
2. **Kein Modulo-Bias (Rejection Sampling):** Werte oberhalb des größten Vielfachen von *N* in `2³²` werden verworfen und neu gezogen. Dadurch hat jede der *N* aktiven Optionen exakt die Wahrscheinlichkeit `1 / N`.
3. **Gewinner vor der Animation:** Das Ergebnis steht kryptografisch fest, bevor das Rad oder Band losläuft — die Animation landet garantiert exakt auf dem gezogenen Eintrag.
4. **Live überprüfbar:** Jedes Ergebnis zeigt den gezogenen 32-Bit-Hex-Wert (`CSPRNG 0x…`) und die Wahrscheinlichkeit. Über das grüne **CSPRNG-Badge** oben rechts lässt sich zudem jederzeit ein **Live-Fairness-Test mit 10.000 echten Ziehungen** ausführen.

---

## ⌨️ Tastenkürzel

| Taste | Aktion |
|---|---|
| `Leertaste` | Neue Entscheidung starten (außerhalb von Eingabefeldern/Buttons) |
| `Enter` | Neue Idee im Eingabefeld hinzufügen |
| `Esc` | Zufalls- & Fairness-Dialog schließen |

---

## 🔒 Datenschutz & Technik

- **100 % lokal:** Alles steckt in einer einzigen Datei ([`index.html`](index.html)) — keine externen Skripte, Schriftarten-CDNs, Tracker oder Server-Anfragen.
- **Lokale Speicherung:** Aktuelle Ideen, gespeicherte Listen, Verlauf und Einstellungen werden ausschließlich im `localStorage` deines Browsers abgelegt.

---

## 📄 Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](LICENSE).
