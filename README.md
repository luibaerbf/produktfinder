# Produktfinder bauerfeind-sports.de

Eigenständige Landingpage, die Sportlerinnen und Sportlern in drei bis vier Fragen die passende Bandage empfiehlt. Gestartet wird mit **Kniebandagen**; weitere Körperregionen folgen nach demselben Muster.

Kernideen:

- **Einstieg über den Anlass** („Was hast du vor?“) statt „Wo tut es weh?“. Zielgruppe ist der aktive Sportler, nicht der Patient.
- **Empfehlung aus einer festen, freigegebenen Regeltabelle**, nicht aus frei formulierender KI (HWG, MDR, AI Act; siehe Rechtsrahmen).
- **Eine URL für alle Kanäle:** SEO, SEA, KI-Suche (GEO), Social (Link in Bio, Reels, Ads) und Newsletter, mobile first, im Shop-Look.

Stand: 18.12.2026, Konzeptphase mit klickbarem Prototyp. Neu im Projekt? Lies [docs/projektverlauf.md](docs/projektverlauf.md) (Auftrag, Entscheidungen, Befunde) und [CLAUDE.md](CLAUDE.md) (Arbeitsregeln, auch für KI-Assistenten).

## Struktur

```
.
├── README.md
├── CLAUDE.md                              Arbeitsregeln und Kontext für KI-Assistenten und neue Mitarbeitende
├── index.html                             Übersichtsseite für GitHub Pages
├── docs/
│   ├── projektverlauf.md                  Auftrag, Entscheidungen, Befunde, offene Punkte (ersetzt den Chatverlauf)
│   ├── kniebandagen-vergleich.md          Vergleichstabelle der Kniebandagen (+ assets/)
│   ├── konzept-kniebandagen-finder.md     Konzept: Ziele, Fragenlogik, Regeltabelle, Seitenaufbau, SEO/SEA/GEO, Tracking
│   ├── zielgruppen-und-beschwerden.md     Recherche: Segmente, Anlässe, Beschwerden je Sportart, Evidenzlage
│   └── rechtsrahmen-ki-empfehlungen.md    Einordnung: Darf eine KI empfehlen? (MDR, HWG, AI Act, DSGVO)
├── landingpage/
│   ├── knie/
│   │   ├── index.html                     Prototyp der Landingpage (HTML/CSS/JS, keine Abhängigkeiten)
│   │   └── img.js                         Produktbilder als data-URI (window.IMG)
│   └── alle/                              Finder für alle Produkte (in Arbeit, eigener PR)
└── daten/
    ├── README.md                          Beschreibung der Datenfiles
    ├── produktdatenbank_angereichert.xlsx Feed + Website-Daten je Produkt und Variante
    ├── produktdatenbank_angereichert.json dieselben Daten als JSON (aus der xlsx erzeugt)
    ├── bauerfeind-sports_sortiment.xlsx   Website-Auslesung: Produkte, Sportart-Matrix, Beschwerden, Seitenstruktur
    └── bauerfeind-sports_sortiment.json   dieselbe Auslesung als JSON
```

## Vorschau über GitHub Pages

Einmalig einrichten: im Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**, Branch **main**, Ordner **/ (root)**, Speichern. Nach ein bis zwei Minuten ist die Vorschau erreichbar unter:

- Übersicht: https://luibaerbf.github.io/produktfinder/
- Knie-Finder: https://luibaerbf.github.io/produktfinder/landingpage/knie/

Hinweise:

- GitHub Pages für **private** Repositories braucht einen kostenpflichtigen GitHub-Plan (Pro, Team oder Enterprise). Im Free-Plan muss das Repo dafür öffentlich sein.
- Die Pages-Seite ist **öffentlich erreichbar**, auch wenn das Repo privat ist (nur GitHub Enterprise Cloud kann den Zugriff einschränken). Alle Vorschauseiten haben deshalb `noindex`, damit Suchmaschinen die Entwürfe nicht aufnehmen.
- Jeder Merge auf `main` aktualisiert die Vorschau automatisch.
- Die Datei `.nojekyll` sorgt dafür, dass GitHub die Dateien unverändert ausliefert.

## Prototyp lokal ansehen

`landingpage/knie/index.html` direkt im Browser öffnen, oder:

```bash
cd landingpage/knie && python3 -m http.server 8000
# http://localhost:8000
```

Online-Version (nur für Projektbeteiligte freigegeben): https://claude.ai/artifact/T29wLFW9BYsRdwkYZkFded

Aufbau des Codes in `index.html`:

| Konstante | Inhalt |
| --- | --- |
| `P` | Produkte (Name, Preis, Farben, Support-Stufe, Wirkung, Merkmale, Einsatz, PDP-URL) |
| `OCC`, `SP`, `SUP`, `WO` | Antwortoptionen der Fragen 1–4 (Anlass, Sport inkl. Sportgruppe, Support-Stufe, Beschwerde-Ort) |
| `rec()` | Empfehlungslogik (Regeltabelle aus dem Konzept) inkl. Alternative, Arzt- und Sanitätshaus-Hinweisen |
| `WHEN` | „Wann tragen?“-Texte je Sportgruppe |
| `SMAP`, `SDESC` | Sportart-Karten (SEO-Inhalt unterhalb des Finders) |
| `U` | UTM-Parameter für Links zur Produktseite |

Produktdaten und Texte sind im Prototyp noch fest im Code. Für die Umsetzung sollen sie aus der Produktdatenbank bzw. einer gepflegten Regel-/Texttabelle kommen.

Design-Tokens (Shop): Navy `#02263D`, Lime-CTA `#B9FD33` (Text navy), Text `#2B3136`, Pill-Buttons. Schrift im Prototyp: Wix Madefor Display (Überschriften) und Wix Madefor Text (Fließtext); Logo als Original-SVG vom Shop.

## Fragenlogik in Kürze

1. **Was hast du vor?** Vorbeugen · Sicheres Gefühl · Beschwerden beim Sport · Wiedereinstieg · Leicht und frei
2. **Welchen Sport machst du?** 12 Sportarten in 4 kuratierten Gruppen
3. **Wie viel Support willst du spüren?** Leicht · Spürbar stabil · Gezielt unter der Kniescheibe · Weiß ich nicht
4. **Nur bei Beschwerden: Wo und wann?** Bei „akut nach Sturz“ zuerst Arzt, bei Alltag/Arthrose GenuTrain im Sanitätshaus

Details und vollständige Regeltabelle: [docs/konzept-kniebandagen-finder.md](docs/konzept-kniebandagen-finder.md).

## Offene Punkte

**Entscheidungen und Freigaben**

- [ ] Freigabe der Ergebnistexte durch Produktmanagement und Regulatory Affairs
- [ ] Sportart-Zuordnung (kuratierte Matrix) mit Produktmanagement abstimmen
- [ ] Erster Release: nur Fragebogen (Option A) oder direkt Hybrid mit KI-Intent-Erkennung (Option C)
- [ ] Zweckbestimmung des Finders schriftlich festlegen, MDSW-Einordnung bestätigen (Regulatory)
- [ ] Ziel für GenuTrain-Hinweis: Sanitätshaus-Finder oder bauerfeind.de-Seite (im Prototyp: Startseite bauerfeind.de)

**Umsetzung**

- [ ] Finale URL und Umsetzung im Shop-CMS (Shopware-Erlebniswelt oder eigenes Template)
- [ ] Inhalte serverseitig ins HTML rendern (SEO), Finder als leichtes Script
- [ ] Produktdaten und Regeln aus Datenbank/Tabelle statt fest im Code; Bilder vom Shop-CDN statt data-URI
- [ ] Deep Links: Konzept sieht `?sport=basketball` vor, Prototyp nutzt `#sport-basketball`; vereinheitlichen
- [ ] Tracking-Events (`finder_start`, `finder_answer`, `finder_result`, `finder_cta`, `finder_restart`, `finder_share`) sind im Prototyp noch nicht eingebaut
- [ ] Shop-Schriften (BFHeadline, Pangea) statt Ersatzschriften einbinden
- [ ] Größenberatung im Ergebnis (Messpunkte liegen in der Produktdatenbank)
- [ ] Bestandssync für den Live-Betrieb (SAP → Middleware ca. 15 min → Spreadsheet 30 min → Finder)

**Inhalt und Sortiment**

- [ ] Ausbau auf alle Bandagen, Kompressionssocken/Sleeves und Compression Wear, ohne Merchandise (in Arbeit unter `landingpage/alle/`)
- [ ] Schulter: in Schwimmen, Volleyball, CrossFit häufig, aber keine Schulterbandage im Sports-Sortiment
- [ ] Produktseiten nennen weder Medizinprodukt-Status noch Zweckbestimmung; Wirkversprechen teils heikel (siehe Rechtsrahmen)

## Herkunft der Inhalte

Die Dokumente in `docs/` sind Markdown-Exporte der Claude Docs vom 18.12.2026 (Links jeweils oben im Dokument). Ab jetzt gilt die Fassung im Repository; Änderungen bitte per Pull Request.
