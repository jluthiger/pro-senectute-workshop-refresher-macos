# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a documentation-only repository for a Pro Senectute macOS refresher workshop for seniors. All content is in German (Swiss spelling: «ss» instead of «ß»). Source files are written in AsciiDoc (`.adoc`) and stored in `docs/`. The CI/CD pipeline converts them to HTML and deploys to GitHub Pages.

The sister repository `../windows-refresher-workshop` covers the same curriculum for Windows 11; keep both in sync where it makes sense.

## Build

The build is automated via GitHub Actions on push to `main`. To build locally:

```bash
mkdir -p build
find docs -name "*.adoc" -exec asciidoctor -D build {} \;
cp build/kursprogramm.html build/index.html
cp docs/*.pdf build
cp -r docs/beispieldateien build/beispieldateien
```

Requires `asciidoctor` (`brew install asciidoctor`).

Example files (`docs/beispieldateien/*.zip`) are generated with `python3 scripts/create_beispieldateien.py` (needs `python-docx`, `reportlab`, `requests`).

## Repository Structure

- `docs/kursprogramm.adoc` — main document, published as `index.html`
- `docs/uebung-modul-N.adoc` — exercise sheets (included in the Kursprogramm, also built standalone)
- `docs/voraussetzungen.adoc` — prerequisites page
- `docs/mein-setup.pdf` — setup template handout
- `docs/beispieldateien/` — ZIP files with exercise material
- `scripts/` — generator for the example files
- `photos/` — trainer notes and images (not part of the build)
- `.github/workflows/asciidoctor.yml` — builds and deploys to GitHub Pages on push to `main`

## Content Structure

Workshop spans 2 days (3 hours each, 09:00–12:00).

### Day 1 – Dateien und praktische macOS-Funktionen

- Modul 1: Finder und Ordnerstrukturen
- Modul 2: Zwischenablage (incl. history in Spotlight on macOS Tahoe) and Bildschirmfotos (Cmd+Shift+3/4/5)
- Modul 3: PDF (Drucken → Als PDF sichern, merge via Schnellaktionen) and ZIP

### Day 2 – Programme, iCloud, Fotos und KI

- Modul 4: Programme installieren (App Store, .dmg, delete via Programme folder)
- Modul 5: iCloud Drive (check, save, icloud.com); optional homework: share and co-edit with Pages
- Modul 6: Dateitypen und Fotos vom Smartphone (file extensions, «Öffnen mit», Digitale Bilder / iCloud-Fotos / AirDrop, rename, resize via «Bild konvertieren»)
- Modul 7: KI sicher nutzen (ChatGPT as example, Apple Intelligence, no personal data, placeholders, privacy settings, fact-checking)

## Kursprogramm as Self-Study and Print Document

`docs/kursprogramm.adoc` is the single document for class, self-study at home and printing (browser print, Cmd+P). It pulls in every exercise sheet via `include::uebung-modul-N.adoc[leveloffset=+3]`; the sheets are also built standalone. `<<<` page breaks separate days and modules for print. Keep the document header free of blank lines, otherwise `:icons:`, `:toc:` and `:numbered:` stop working.

Keyboard shortcuts use `kbd:[Cmd+C]` notation (`Cmd`, `Option`, `Ctrl`, `Shift`, `Return`, `Leertaste`); the key legend is in the Kursüberblick.

## License

CC0 1.0 Universal — content is dedicated to the public domain.
