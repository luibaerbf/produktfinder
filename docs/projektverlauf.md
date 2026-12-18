# Projektverlauf und Anforderungen

Dieses Dokument hält fest, was im Projekt-Chat besprochen und entschieden wurde, damit die Arbeit ohne den Chatverlauf weitergehen kann (auch mit einer anderen KI oder einem anderen Team). Stand: 18.12.2026.

## Auftrag (Anforderungen des Auftraggebers, sinngemäß)

1. **Produktfinder als Landingpage** für www.bauerfeind-sports.de, über alle Produkte dort. Maximale Usability, zielgruppengerecht.
2. **Kernbotschaft:** Nicht nur Verletzte brauchen Bandagen im Sport, und nicht nur ältere Menschen brauchen Kompression. Häufige Kundenfrage: *Wann brauche ich in welchem Sport welche Bandage?*
3. **Leitfragen zu Beginn:** Wer ist die Zielgruppe? Welche Beschwerden gibt es? Welche Produkte gibt es? Darf eine KI Empfehlungen aussprechen, oder müssen wir die Logik selbst bauen?
4. **Produktdatenbank:** Liegt beim Auftraggeber lokal (OneDrive, Ordner `produktfinder/datenbank/`) als CSV und TSV. Es ist eine Kopie eines serverbasierten Spreadsheets. Bestands-Kette: SAP → Middleware (ca. alle 15 min) → Shop; das Spreadsheet aktualisiert die Bestände alle 30 min (schneller nimmt Google keine Bestandsdaten an). Die laufende Spiegelung ist ein **späteres Thema**; vorerst gilt: alle Produkte in der Kopie sind verfügbar. Infos zu Indikation, Benefits und Technik stehen auf den Produktseiten (PDP) im Shop.
5. **Gestaltung:** Eigenständige LP, relevant für **SEO, SEA und GEO** (KI-Suche), verlinkbar aus **Social Media** (organisch, Link in Bio, Ads) und **Newsletter**. Nutzer sollen verstehen, dass sie nicht nur bei Verletzungen eine Bandage brauchen, und welche Bandage sie wann in welchem Sport brauchen. Sauberes UX passend zum bestehenden Shop, **mobile first**. Start mit Kniebandagen erlaubt; eine Vergleichstabelle der Kniebandagen liegt vor ([kniebandagen-vergleich.md](kniebandagen-vergleich.md)).
6. **Erweiterung (18.12.2026):** Schritt für Schritt alle weiteren Produkte ergänzen: übrige Bandagen, alle Kompressionssocken und Compression Wear. **Werbemittel/Merchandise weglassen.**
7. **Repository und Übergabe:** Alles in diesem Repo ablegen, damit andere weiterarbeiten können; Vorschau über **GitHub Pages**; das Projekt muss ohne den Claude-Projekt-Chat funktionieren.

## Arbeitsschritte und Ergebnisse

| Schritt | Ergebnis | Ablage |
| --- | --- | --- |
| Zielgruppe und Beschwerden je Sportart | 4 Segmente, 6 Kaufanlässe, Beschwerdemuster je Sportart, Evidenzlage | [zielgruppen-und-beschwerden.md](zielgruppen-und-beschwerden.md) |
| Darf KI empfehlen? | Hybrid: KI nur für Intent-Erkennung, Empfehlung aus freigegebener Regelbasis | [rechtsrahmen-ki-empfehlungen.md](rechtsrahmen-ki-empfehlungen.md) |
| Website-Sortiment erfassen | 47 Sportprodukte + 14 Merch, Sportart-Matrix (11 Sportarten), Beschwerden laut Ratgebern | [../daten/bauerfeind-sports_sortiment.xlsx](../daten/) |
| Produktdatenbank auslesen und anreichern | 61 Produkte, 1086 Varianten, ergänzt um PDP-Infos | [../daten/produktdatenbank_angereichert.xlsx](../daten/) |
| Finder-LP Knie: Konzept und Prototyp | 3–4 Fragen, Regeltabelle, Seitenaufbau, SEO/SEA/GEO, Tracking | [konzept-kniebandagen-finder.md](konzept-kniebandagen-finder.md), [../landingpage/knie/](../landingpage/knie/) |
| Erweiterung auf alle Produkte | in Arbeit (eigener Branch/PR), Ziel `landingpage/alle/` | — |

## Wichtige Befunde

- **Zielgruppe ist der aktive Sportler, nicht der Patient.** Segmente: junge Wettkampfsportler (14–25), ambitionierte Freizeitsportler (25–45), aktive Best Ager (45+), Wiedereinsteiger.
- **Sechs Anlässe:** Wiedereinstieg, Vorbeugen, Stabilitätsgefühl, Beschwerden beim Sport, Performance, Regeneration. Der Finder startet deshalb mit „Was hast du vor?“.
- **Evidenz:** Gut belegt ist nur die Sprunggelenkbandage gegen erneutes Umknicken (RR ca. 0,37). Knie bei Läuferknie und Kompression zur Regeneration: schwache Studienlage, Wortwahl entsprechend vorsichtig.
- **Produktseiten:** Keine PDP nennt Medizinprodukt, CE oder Zweckbestimmung; 9 PDPs sagen „nicht durch Krankenkassen erstattungsfähig“; mehrere versprechen Schmerzreduktion. Nur 2 von 9 Ratgeberseiten haben einen Arzt-Hinweis.
- **Sportart-Zuordnung im Shop ist breit und inkonsistent** (z. B. Golf → Achilles Support). Der Finder nutzt eine kuratierte Matrix.
- **Schulter:** häufig bei Schwimmen, Volleyball, CrossFit, aber keine Schulterbandage im Sports-Sortiment.
- **Datenbank:** Google-Shopping-Feed-Format. Keine Stückzahlen, nur `in stock`/`out of stock` (68 Varianten ausverkauft, v. a. Tights/Shirts). Nützliche Felder: `custom_label_0` = Körperregion, `custom_label_1` = Sportwelt (run/outdoor/ski/nba), `product_highlight` = Benefits.
- **Technik:** Die Shop-Domain ist aus Claudes Cloud-Umgebung per curl gesperrt; Seiten wurden über Browser/WebFetch gelesen.

## Entscheidungen

- Finder ist **regelbasiert**: Empfehlung und Texte kommen aus einer festen, freigegebenen Tabelle, keine frei formulierende KI.
- Keine Freitext-Felder im Finder (Gesundheitsdaten nach DSGVO Art. 9 vermeiden).
- Einstieg über den Anlass, dann Sportart, dann Support-Stufe; bei Beschwerden zusätzlich der Ort.
- Bei akuten Verletzungen zuerst Arzt; bei Alltag/Arthrose GenuTrain im Sanitätshaus; beim Wiedereinstieg Hinweis „nach ärztlicher Freigabe“.
- Shop-Look: Navy `#02263D`, Lime `#B9FD33` für CTAs (Text navy), Pill-Buttons, Text `#2B3136`.
- Merchandise ist nicht Teil des Finders.

## Offene Punkte

- Freigabe der Ergebnistexte durch Produktmanagement und Regulatory/Legal.
- Sportart-Gruppen (kuratierte Matrix) durch Produktmanagement bestätigen.
- Erster Release: nur Fragebogen (Option A) oder direkt Hybrid mit KI-Intent-Erkennung (Option C).
- Bestandssync für den Live-Betrieb (SAP → Middleware 15 min → Spreadsheet 30 min) später klären.
- Schulterbandage fehlt im Sports-Shop.
- Finale URL und CMS-Umsetzung (Shopware), Tracking, Größenberatung, Shop-Schriften.

## Quellen außerhalb des Repos

- Original-Produktdatenbank: beim Auftraggeber in OneDrive, `Desktop/produktfinder/datenbank/` („🇩🇪 Feeds - Google Shopping“ als .csv/.tsv). Nicht im Repo, da Rohfeed.
- Auswertung inkl. Build-Skript: `Desktop/produktfinder/auswertung/` (build.py, pdp_daten.json, CSVs).
- Original-Docs und Prototyp als Claude-Artifacts (nur für den Auftraggeber sichtbar): Links jeweils oben in den Dateien unter `docs/`.
