# 🌐 Sprachpakete / Language Packs

Der **Entscheidinator** bringt ab `v0.2` **12 vollständig validierte, eingebaute Sprachpakete** direkt in der einzelnen HTML-Datei mit und erlaubt zusätzlich den Import eigener Sprachpakete im UTF-8-JSON-Format.

## Eingebaute Sprachen

| ID | Sprache | Locale |
|---|---|---|
| `de-DE` | Deutsch | `de-DE` |
| `en-GB` | English (UK) *(Fallback)* | `en-GB` |
| `nl-NL` | Nederlands | `nl-NL` |
| `sv-SE` | Svenska | `sv-SE` |
| `fr-FR` | Français | `fr-FR` |
| `es-ES` | Español | `es-ES` |
| `it-IT` | Italiano | `it-IT` |
| `pl-PL` | Polski | `pl-PL` |
| `el-GR` | Ελληνικά | `el-GR` |
| `ru-RU` | Русский | `ru-RU` |
| `ja-JP` | 日本語 | `ja-JP` |
| `zh-CN` | 简体中文 | `zh-CN` |

Beim ersten Start erkennt der Entscheidinator die Browser-Sprache automatisch. Ein Wechsel über das **🌐-Menü** oben rechts wirkt sofort live — inklusive Datums-/Zahlenformatierung, Beispiel-Ideen und aller Dialoge.

---

## Eigene Sprachpakete erstellen & importieren

Über **🌐 → Eigene Sprachpakete** kannst du:

1. **📥 Vorlage laden:** Lädt `custom-language-template.json` mit allen englischen Ausgangstexten herunter.
2. **📤 Aktive exportieren:** Exportiert die aktuell gewählte Sprache als bearbeitbares JSON (ideal, um z. B. aus Deutsch einen Dialekt wie Bairisch abzuleiten).
3. **📂 JSON-Paket importieren** oder **📋 JSON einfügen:** Validiert und speichert dein Paket lokal im Browser (`localStorage`) und aktiviert es direkt.

### Schema (`schema_version: 1`)

```json
{
  "schema_version": 1,
  "id": "bar-DE",
  "name": "Bairisch",
  "locale": "de-DE",
  "strings": {
    "subtitle": "2 bis ∞ Ideen · Echda Zuafoi",
    "modeWheel": "Glücksradl",
    "decideBtnIdle": "Jetz entscheid ma!",
    "ideasTitle": "Deine Schmankerl"
  }
}
```

### Validierungsregeln

- **Format:** UTF-8 JSON, maximal **2 MiB**, maximal **2.000** Einträge in `strings`.
- **`schema_version`:** muss `1` sein.
- **`id`:** 1–64 Zeichen (`A–Z`, `a–z`, `0–9`, `.`, `_`, `-`, beginnend mit Buchstabe oder Ziffer). Kollidiert eine ID mit einer eingebauten Sprache, wird automatisch `-custom` angehängt.
- **`name`:** Nicht-leerer Anzeigename (bis 80 Zeichen), der im Sprach-Menü angezeigt wird.
- **`locale`:** BCP-47-Locale-Tag für Zahlen- und Uhrzeitformatierung (z. B. `de-DE`, `en-GB`, `ja-JP`).
- **`strings`:** Schlüssel-Wert-Objekt mit den übersetzten UI-Texten.
- **Teilpakete erlaubt:** Fehlende Schlüssel fallen automatisch auf **English (UK)** (`en-GB`) zurück, sodass ältere oder partielle Pakete jederzeit nutzbar bleiben. Platzhalter wie `{count}`, `{name}`, `{pct}` sollten in übersetzten Texten erhalten bleiben.
