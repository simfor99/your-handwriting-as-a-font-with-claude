# The Prompt / Der Prompt

Paste one of these into **any AI coding agent** with a Python sandbox or local shell (Claude Code, OpenAI Codex, Gemini/Antigravity, ChatGPT, Claude.ai, etc.) together with your 6 scanned pages (`page-1.png` ... `page-6.png`). Replace `<FONT NAME>` / `<SCHRIFTNAME>`.

Full instructions (print, write, scan, Word setup): [`README.md`](README.md).

---

## English

```
I'm turning my handwriting into a font family. Attached (or in scans/) are the 6 scans
of the filled-out flow template from:
https://github.com/simfor99/your-handwriting-as-a-font-with-claude
(300 dpi, greyscale, one image per page, in page order).

Please do this step by step in Python:

1. Fetch these two files from the repo (if not already cloned locally):
   https://raw.githubusercontent.com/simfor99/your-handwriting-as-a-font-with-claude/main/build_font.py
   https://raw.githubusercontent.com/simfor99/your-handwriting-as-a-font-with-claude/main/template_flow_layout.json
   (If I gave you 5 scans from the older v1 template instead, use
   template_flow_layout_v1.json and add --synthesize-missing.)
2. Install dependencies:
   numpy opencv-python-headless scipy scikit-image fonttools Pillow
3. Run a first check build:
   python3 build_font.py --scans <my scans in page order> \
       --layout template_flow_layout.json \
       --family "<FONT NAME> 1" \
       --out out/
4. Inspect out/glyphs-check.png and the specimen image visually, show them to me,
   and report any line that aligned fewer characters than expected.
5. If any glyph variant is broken, misassigned, or has scan dust, list it and ask me
   which ones to exclude via --drop (e.g. --drop "Ê:2,ß:2") or reorder via --prefer
   (e.g. --prefer "R:2,3,1") - never substitute silently.
6. Once I approve the glyphs, build the final 6-style organic family (Light, Regular,
   Bold + Italics, 7 prime-cycled variants per character, Windows/Word-compatible):
   python3 build_font.py --scans <my scans in page order> \
       --layout template_flow_layout.json \
       --family "<FONT NAME>" \
       --family-set --organic \
       --out out-final/
   (plus any approved --drop / --prefer flags).
7. Give me the TTF and OTF folders plus a specimen preview, and remind me to enable
   "Use Contextual Alternates" in Microsoft Word (Ctrl+D -> Advanced).

Rules:
- Never commit or upload my scans or generated font files to any git repository.
- Number test builds ("<FONT NAME> 1", "<FONT NAME> 2"); use the clean name only
  for the final build.
- Keep TTF and OTF metrics identical.
```

---

## Deutsch

```
Ich mache aus meiner Handschrift eine komplette Schriftfamilie. Angehängt (oder im
Ordner scans/) sind die 6 Scans der ausgefüllten Vorlage aus:
https://github.com/simfor99/your-handwriting-as-a-font-with-claude
(300 dpi, Graustufen, ein Bild pro Seite, in Seitenreihenfolge).

Bitte mach das Schritt für Schritt in Python:

1. Lade diese zwei Dateien aus dem Repo (falls noch nicht lokal geklont):
   https://raw.githubusercontent.com/simfor99/your-handwriting-as-a-font-with-claude/main/build_font.py
   https://raw.githubusercontent.com/simfor99/your-handwriting-as-a-font-with-claude/main/template_flow_layout.json
   (Falls ich 5 Scans der älteren v1-Vorlage geschickt habe, nutze stattdessen
   template_flow_layout_v1.json zusammen mit --synthesize-missing.)
2. Installiere:
   numpy opencv-python-headless scipy scikit-image fonttools Pillow
3. Starte einen ersten Prüf-Build:
   python3 build_font.py --scans <meine Scans in Seitenreihenfolge> \
       --layout template_flow_layout.json \
       --family "<SCHRIFTNAME> 1" \
       --out out/
4. Schau dir out/glyphs-check.png und das Schriftmuster visuell an, zeig sie mir
   und melde, falls eine Zeile weniger Zeichen zugeordnet hat als erwartet.
5. Wenn eine Glyphen-Variante kaputt, falsch zugeordnet oder verschmutzt ist:
   benenne sie und frag mich, welche wir per --drop (z. B. --drop "Ê:2,ß:2")
   ausschließen oder per --prefer (z. B. --prefer "R:2,3,1") umsortieren sollen -
   nie stillschweigend ersetzen.
6. Sobald ich die Glyphen freigebe, baue die finale 6-Schnitt-Familie im Organic-Modus
   (Light, Regular, Bold + Kursive, 7 Varianten pro Zeichen, Word-/Windows-kompatibel):
   python3 build_font.py --scans <meine Scans in Seitenreihenfolge> \
       --layout template_flow_layout.json \
       --family "<SCHRIFTNAME>" \
       --family-set --organic \
       --out out-final/
   (inkl. der abgestimmten --drop- / --prefer-Flags).
7. Gib mir die TTF- und OTF-Ordner samt Vorschau und erinnere mich daran, in
   Microsoft Word unter Strg+D -> Erweitert „Kontextbedingte Alternativen verwenden"
   einzuschalten.

Regeln:
- Meine Scans und erzeugten Schriftdateien niemals in ein Git-Repository committen
  oder hochladen.
- Testbuilds nummerieren („<SCHRIFTNAME> 1", „<SCHRIFTNAME> 2"); den sauberen Namen
  erst für den finalen Build nutzen.
- TTF und OTF immer mit identischen Metriken ausliefern.
```
