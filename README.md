# Your Handwriting as a Font (Enhanced Edition)

**[-> Anleitung in deutscher Sprache](#deine-handschrift-als-font-erweiterte-edition)**

Turn your real handwriting into a complete, installable OpenType font family (`TTF` + `OTF`) - working locally with Python or with **any AI coding agent** (Claude Code, OpenAI Codex, Gemini/Antigravity, ChatGPT, Claude.ai, etc.).

Print a 6-page template. Write naturally in one flow. Scan it at 300 dpi. Run `build_font.py` (yourself or via any AI agent). Get back a crisp, authentic font family of your own handwriting with **6 styles** (`Light`, `Regular`, `Bold` + real `Italic`s), up to **7 organically varied glyphs per character**, measured spacing from your real writing, full German/Swedish/French/Spanish support, and native **Microsoft Word / Windows** compatibility.

> **Credit & Origin:** This repository is an enhanced fork of [markusfreise/your-handwriting-as-a-font-with-claude](https://github.com/markusfreise/your-handwriting-as-a-font-with-claude) by **Markus Freise** (MIT License). The core flow-template concept, perspective registration, dynamic-programming line alignment, and Bézier tracing foundation come from Markus's original work - see [`LICENSE`](LICENSE).

---

## What's Improved Over the Original

| Area | Original Repo | This Enhanced Fork |
| :--- | :--- | :--- |
| **Microsoft Word & Windows** | `OS/2.ulCodePageRange1 = 0x0` and `DFLT`-only `GSUB`/`GPOS` caused Word on Windows to reject generated fonts for Latin text (falling back to Arial/Aptos) and skip `calt`/`kern`. | Sets `OS/2 v4` with `ulCodePageRange1 = 0x20000003` (Latin 1/2 + Mac), registers both `DFLT` and `latn` scripts in `GSUB`/`GPOS`, adds TrueType `gasp` smoothing and `PANOSE` handwriting metadata. |
| **Fine Pens & Diacritics** | `minarea = 40` and `contourArea < 30` dropped fine `i`/`j`/umlaut dots; `MORPH_OPEN(15, 1)` erased thin horizontal strokes (`0`, `O`, `D`, `E`, `F`, `T`); `body_top` shrank accented letters; OpenCV contact sheet showed `?` for Unicode labels. | Keeps small dots (`minarea = 10`, dot-safe erosion), strips only full-width printed guide lines, preserves base-letter height separately from floating diacritics, guards punctuation kerning, and renders full Unicode labels in `glyphs-check.png`. |
| **Printable Template** | 5 pages; missing brackets/symbols (`[ ] { } < > \ | _ ~ ^ ° § · •`); 4 long sentence & kerning lines cramped at the right margin (up to 89 chars/line). | **Relaxed 6-page template** (`handwriting_template_flow.pdf`, 39 lines, max ~68 chars/line) including `[ ] { } < > \ | _ ~ ^ ° § · •` plus bracket/bullet kerning. Keeps `template_flow_layout_v1.json` + `--synthesize-missing` for older 5-page scans. |
| **Font Family & Styles** | Single `Regular` style per run. | `--family-set` compiles a full RIBBI-linked **6-style family** (`Light`, `Light Italic`, `Regular`, `Italic`, `Bold`, `Bold Italic`) so `Ctrl+B` and `Ctrl+I` work natively in Word. |
| **Natural Variation (`calt`)** | Rigid 3-glyph `1-2-3-1-2-3` cycle per word on a flat baseline. | `--organic` expands every character to **7 prime-cycled variants** (3 authentic + 4 subtle organic siblings with micro-tilt, width/height & baseline breathing, smooth curve variation), adds **line-start lookahead** (varies column-0 word starts by the 2nd letter), **cross-space state carry-over**, and **double-letter protection** (`ee`, `ll`, `ss`, `tt`, `nn`, `mm`). |
| **Agent & CLI Flexibility** | Tailored to `claude.ai` with manual code edits for glyph fixes. | Works with **any AI agent** or standalone local Python; adds generic `--drop "Ê:2,ß:2"` and `--prefer "R:2,3,1"` CLI flags; hardens `.gitignore` so personal scans and fonts never leak into git. |

---

## Quick Start

### 1. Print (6 Pages, A4 Landscape)

Download [`handwriting_template_flow.pdf`](handwriting_template_flow.pdf) and print it at **100 %** (no "fit to page", no scaling) on plain white paper (100-120 g works best).

### 2. Write

Use a **black fineliner (0.5-1.0 mm)**. Each line shows in grey what to write. Write smoothly in one flow rather than stiffly letter by letter:

- Thick line = baseline; lowercase up to the x-line; capitals and digits up to the top line.
- Do not connect letters.
- Alphabet lines repeat three times - write them slightly differently each time for authentic alternates.
- Mistakes: strike through and carry on. Do not squeeze corrections in.
- Pages 3-6 are sentences and kerning pairs - write at your normal speed.

### 3. Scan

**300 dpi, greyscale, one file per page** (`page-1.png` ... `page-6.png`). A flatbed scanner or high-contrast scan app (Genius Scan, Adobe Scan) works great. All **four black corner squares** must be visible in every scan.

### 4. Build (Local Python or Any AI Agent)

**Option A - Run locally (no API key required):**

```bash
pip install -r requirements.txt

# 1) Standard single-style font (3 authentic variants per letter):
python3 build_font.py --scans scans/page-*.png --layout template_flow_layout.json \
    --family "My Hand" --out out/

# 2) Full 6-style organic family (Light/Regular/Bold + Italics, 7 variants/char):
python3 build_font.py --scans scans/page-*.png --layout template_flow_layout.json \
    --family "My Hand Organic" --family-set --organic --out out/

# 3) Backwards-compatible build from scans of the original 5-page v1 template:
python3 build_font.py --scans scans/page-*.png --layout template_flow_layout_v1.json \
    --family "My Hand Organic" --family-set --organic --synthesize-missing --out out/
```

**Useful tuning flags (no code edits needed):**
- `--weight 1.15` - adjust stroke thickness (`1.15` = 15 % bolder)
- `--drop "Ê:2,ß:2"` - drop damaged or awkward scan variants after inspecting `out/glyphs-check.png`
- `--prefer "R:2,3,1"` - choose which authentic variant becomes the default Slot 0

**Option B - Hand it to any AI agent (Claude Code, Codex, Gemini/Antigravity, ChatGPT, Claude.ai):**
Attach your 6 scans and paste the ready-made prompt from [`PROMPT.md`](PROMPT.md).

### 5. Install & Enable Natural Variation in Microsoft Word

- **TTF vs. OTF:** On Windows and in Microsoft Word, install **only the `.ttf` files** (never `.ttf` and `.otf` of the same family simultaneously). Keep `.otf` for Adobe/DTP apps.
- **Turn on `calt` in Word (off by default!):**
  1. Select your text (`Ctrl+A`) and pick your font.
  2. Press **`Ctrl+D`** (Font dialog) -> switch to the **Advanced** tab.
  3. Under **OpenType Features**, check **Use Contextual Alternates** (and enable **Kerning for fonts** from `8 pt` up).
  4. Click **OK** - repeated letters and word starts immediately switch across all 7 variants.

*(Note: Pure Python PDF libraries like ReportLab/WinAnsi ignore OpenType `calt`. To preserve `calt` in PDFs, export from Word, LibreOffice, or render via HTML/CSS with `font-feature-settings: "calt" 1` in Chromium/WeasyPrint.)*

### Regenerating Templates

`make_template.py` regenerates `handwriting_template_flow.pdf` and `template_flow_layout.json` (requires `reportlab` and DejaVu Sans). `make_template_cells.py` regenerates the optional single-cell fallback sheet.

---
---

# Deine Handschrift als Font (Erweiterte Edition)

Verwandle deine echte Handschrift in eine vollständige, installierbare OpenType-Schriftfamilie (`TTF` + `OTF`) - direkt lokal mit Python oder mit **jedem beliebigen KI-Coding-Agenten** (Claude Code, OpenAI Codex, Gemini/Antigravity, ChatGPT, Claude.ai usw.).

6-Seiten-Vorlage drucken. Flüssig vollschreiben. Mit 300 dpi scannen. `build_font.py` ausführen (selbst oder durch einen Agenten). Zurück kommt deine persönliche Handschrift als **6-Schnitt-Familie** (`Light`, `Regular`, `Bold` + echte Kursive) mit bis zu **7 organischen Varianten pro Zeichen**, gemessenen Abständen aus deinem echten Schriftbild, deutschen/schwedischen/französischen/spanischen Sonderzeichen und sauberer **Microsoft-Word- / Windows-Kompatibilität**.

> **Ursprung & Credit:** Dieses Repository ist ein erweiterter Fork von [markusfreise/your-handwriting-as-a-font-with-claude](https://github.com/markusfreise/your-handwriting-as-a-font-with-claude) von **Markus Freise** (MIT-Lizenz). Das Grundkonzept der Fließtext-Vorlage, die Passmarken-Entzerrung, die dynamische Zeilen-Zuordnung und das Bézier-Tracing stammen aus Markus' Originalprojekt - siehe [`LICENSE`](LICENSE).

---

## Was wir gegenüber dem Original verbessert haben

| Bereich | Original-Repo | Dieser erweiterte Fork |
| :--- | :--- | :--- |
| **Microsoft Word & Windows** | `OS/2.ulCodePageRange1 = 0x0` und `GSUB`/`GPOS` nur für `DFLT` führten dazu, dass Word unter Windows die Schrift für lateinischen Text ablehnte (Rückfall auf Arial/Aptos, leeres Schriftfeld) und `calt`/`kern` übersprang. | Setzt `OS/2 v4` mit `ulCodePageRange1 = 0x20000003` (Latin 1/2 + Mac), registriert `DFLT` und `latn` in `GSUB`/`GPOS`, ergänzt TrueType-`gasp`-Glättung und `PANOSE`-Handschrift-Kennung. |
| **Feine Stifte & Diakritika** | `minarea = 40` und `contourArea < 30` löschten feine `i`-/`j`-/Umlaut-Punkte; `MORPH_OPEN(15, 1)` radierte dünne waagerechte Striche (`0`, `O`, `D`, `E`, `F`, `T`) weg; `body_top` schrumpfte Umlaute; der Kontrollbogen zeigte `?` statt Umlauten. | Erhält feine Punkte (`minarea = 10`, punktsichere Erosion), entfernt nur volle gedruckte Grundlinien, trennt Grundkörper-Höhe sauber von schwebenden Punkten, schützt Satzzeichen-Kerning und zeigt echte Unicode-Labels in `glyphs-check.png`. |
| **Druckvorlage** | 5 Seiten; fehlende Klammern/Zeichen (`[ ] { } < > \ | _ ~ ^ ° § · •`); 4 lange Satz- und Kerning-Zeilen wurden am rechten Rand eng (bis 89 Zeichen/Zeile). | **Entspannte 6-Seiten-Vorlage** (`handwriting_template_flow.pdf`, 39 Zeilen, max. ~68 Zeichen/Zeile) inkl. `[ ] { } < > \ | _ ~ ^ ° § · •` und Klammer-/Bullet-Kerning. Behält `template_flow_layout_v1.json` + `--synthesize-missing` für ältere 5-Seiten-Scans. |
| **Schriftfamilie & Schnitte** | Nur ein einzelner `Regular`-Schnitt pro Lauf. | `--family-set` erzeugt eine voll RIBBI-verknüpfte **6-Schnitt-Familie** (`Light`, `Light Italic`, `Regular`, `Italic`, `Bold`, `Bold Italic`) - `Strg+B` und `Strg+I` funktionieren nativ in Word. |
| **Natürliche Varianz (`calt`)** | Starrer 3er-Takt (`1-2-3-1-2-3`) je Wort auf gerader Grundlinie. | `--organic` erweitert jedes Zeichen auf **7 primzahl-rotierte Varianten** (3 echte + 4 sanft variierte Geschwister mit Mikro-Neigung, Breite/Höhe, Grundlinien-Atmung und weicher Kurven-Variation), ergänzt **Zeilenanfangs-Lookahead** (Spalte 0 variiert nach dem 2. Buchstaben), **Zustands-Mitnahme über Leerzeichen** und **Doppelbuchstaben-Schutz** (`ee`, `ll`, `ss`, `tt`, `nn`, `mm`). |
| **Agenten- & CLI-Freiheit** | Auf `claude.ai` zugeschnitten; Ausreißer erforderten Code-Eingriffe. | Läuft mit **jedem KI-Agenten** oder direkt lokal per Python; ergänzt generische CLI-Flags `--drop "Ê:2,ß:2"` und `--prefer "R:2,3,1"`; härtet `.gitignore`, damit persönliche Scans und Schriften niemals im Git landen. |

---

## Kurzanleitung

### 1. Drucken (6 Seiten, A4 quer)

[`handwriting_template_flow.pdf`](handwriting_template_flow.pdf) herunterladen und bei **100 %** drucken (kein „An Seite anpassen") auf weißes Papier (100-120 g schlägt weniger durch).

### 2. Schreiben

**Schwarzer Fineliner (0,5-1,0 mm).** Über jeder Zeile steht in Grau, was hineingehört. Flüssig in einem Zug schreiben statt Buchstabe für Buchstabe:

- Dicke Linie = Grundlinie; Kleinbuchstaben bis zur x-Linie; Großbuchstaben und Ziffern bis zur oberen Linie.
- Buchstaben nicht verbinden.
- Alphabetzeilen kommen dreimal vor - jedes Mal ganz natürlich leicht anders schreiben.
- Fehler einfach durchstreichen und weiterschreiben.
- Seiten 3-6 enthalten Sätze und Buchstabenpaare - im normalen Tempo schreiben.

### 3. Scannen

**300 dpi, Graustufen, eine Datei pro Seite** (`page-1.png` ... `page-6.png`). Flachbettscanner oder kontraststarke Scan-App (Genius Scan, Adobe Scan). Alle **vier schwarzen Eckquadrate** müssen vollständig im Bild sein.

### 4. Bauen (lokal mit Python oder per KI-Agent)

**Weg A - Lokal ausführen (kein API-Key nötig):**

```bash
pip install -r requirements.txt

# 1) Klassische Schrift (3 echte Varianten pro Buchstabe):
python3 build_font.py --scans scans/page-*.png --layout template_flow_layout.json \
    --family "Meine Hand" --out out/

# 2) Komplette 6-Schnitt-Familie im 7-Varianten-Organic-Modus:
python3 build_font.py --scans scans/page-*.png --layout template_flow_layout.json \
    --family "Meine Hand Organic" --family-set --organic --out out/

# 3) Rückwärtskompatibel für Scans der alten 5-Seiten-Vorlage:
python3 build_font.py --scans scans/page-*.png --layout template_flow_layout_v1.json \
    --family "Meine Hand Organic" --family-set --organic --synthesize-missing --out out/
```

**Praktische CLI-Optionen (ohne Code anzufassen):**
- `--weight 1.15` - Strichstärke anpassen (`1.15` = 15 % kräftiger)
- `--drop "Ê:2,ß:2"` - einzelne Ausreißer-Varianten nach Blick auf `out/glyphs-check.png` entfernen
- `--prefer "R:2,3,1"` - bevorzugte Variante nach vorn auf Standard-Slot 0 legen

**Weg B - Mit jedem KI-Agenten (Claude Code, Codex, Gemini/Antigravity, ChatGPT, Claude.ai):**
Die 6 Scans bereitstellen und den fertigen Prompt aus [`PROMPT.md`](PROMPT.md) einfügen.

### 5. Installieren & in Microsoft Word aktivieren

- **TTF statt OTF unter Windows:** Installiere unter Windows und für Word **nur die `.ttf`-Dateien** (nie TTF und OTF derselben Schrift gleichzeitig). Den `OTF`-Ordner hebst du für Layout-/Adobe-Programme auf.
- **`calt` in Word einschalten (per Standard aus!):**
  1. Text markieren (`Strg+A`) und deine Schriftart wählen.
  2. **`Strg+D`** drücken -> Reiter **Erweitert** öffnen.
  3. Unter **OpenType-Features** den Haken bei **Kontextbedingte Alternativen verwenden** setzen (und darüber **Kerning für Schriftarten** ab `8 Pt.` aktivieren).
  4. **OK** - sofort wechseln alle 7 Varianten und Wortanfänge sichtbar durch.

*(Hinweis für PDFs: Einfache Python-PDF-Bibliotheken wie ReportLab mit WinAnsi ignorieren OpenType `calt`. Für echte Varianten im PDF einfach aus Word/LibreOffice exportieren oder per HTML/CSS mit `font-feature-settings: "calt" 1` über Chromium/WeasyPrint drucken.)*

---

Original concept by **Markus Freise** ([markusfreise/your-handwriting-as-a-font-with-claude](https://github.com/markusfreise/your-handwriting-as-a-font-with-claude)). Enhanced fork maintained under the MIT License (`LICENSE`).
