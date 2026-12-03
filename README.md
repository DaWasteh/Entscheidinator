# Entscheidinator (v0.1)

Ein lokaler, komplett offline-fähiger Zufalls-Entscheider als einzelne HTML-Datei — ideal für Stream-Ideen, Spieleauswahl oder sonstige Entscheidungen ab **2 bis unendlich vielen** Optionen.

## Starten

Einfach [index.html](index.html) per Doppelklick im Browser öffnen. Keine Installation, kein Server, keine externen Abhängigkeiten.

## Features

- **2 bis unendlich viele Ideen:** Einzeln per `Enter` hinzufügen oder beliebig viele Zeilen auf einmal über **„Mehrere einfügen“** importieren.
- **Kryptografisch fairer Zufall (CSPRNG + Rejection Sampling):**
  - Verwendet `crypto.getRandomValues()` aus der Web Crypto API (Entropie direkt vom Betriebssystem) statt `Math.random()`.
  - Eliminierung von Modulo-Bias durch Rejection Sampling — jede der *N* aktiven Optionen hat exakt die Wahrscheinlichkeit `1 / N`.
  - Der Gewinner wird **vor** der Animation bestimmt; Glücksrad und Roulette landen exakt auf diesem Ergebnis.
  - Eingebauter **Fairness-Test (10.000 Live-Ziehungen)** über das grüne CSPRNG-Badge oben rechts.
- **3 Darstellungsmodi:**
  - **Glücksrad** (wechselt bei > 32 aktiven Ideen automatisch auf das Roulette-Band)
  - **Roulette-Band** (skaliert problemlos auch auf hunderte oder tausende Optionen)
  - **Sofort-Modus** (sofortige Entscheidung ohne Wartezeit)
- **Stream-freundlich:**
  - **Ohne Zurücklegen** (zieht Gewinner optional automatisch aus dem Pool)
  - **Gespeicherte Listen** & **Entscheidungs-Verlauf** lokal im Browser (`localStorage`)
  - **Soundeffekte** (per Web Audio API synthetisiert, umschaltbar) & Konfetti-Effekt
  - Tastenkürzel: `Leertaste` zum Entscheiden, `Enter` zum Hinzufügen
