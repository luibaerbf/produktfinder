# Hinweise für KI-Assistenten und neue Mitarbeitende

Lies zuerst [README.md](README.md) und [docs/projektverlauf.md](docs/projektverlauf.md). Dort stehen Auftrag, Entscheidungen, Befunde und offene Punkte. Dieses Repo ist die einzige verbindliche Quelle; ein früherer Chatverlauf wird nicht benötigt.

## Projekt in einem Absatz

Produktfinder-Landingpage für www.bauerfeind-sports.de (Bauerfeind AG). Sportler beantworten 3–4 Fragen (Anlass → Sportart → [Körperregion] → Support-Stufe → bei Beschwerden: wo?) und bekommen eine passende Bandage, Socke oder Compression Wear mit Begründung, „Wann tragen?“ und Alternative. Mobile first, im Shop-Look, SEO/SEA/GEO-tauglich, verlinkbar aus Social und Newsletter. Merchandise ist ausgeschlossen.

## Regeln für die Arbeit

- **Sprache:** Deutsch, in Doku, Code-Kommentaren und UI-Texten. Du-Ansprache in der LP.
- **Keine frei generierten Gesundheitsaussagen.** Empfehlungen und Texte kommen aus der Regeltabelle; Wirkaussagen nur so, wie sie auf den Produktseiten stehen. Keine Heilversprechen, keine Diagnosen. Bei akuten Beschwerden auf Arzt verweisen. Hintergrund: [docs/rechtsrahmen-ki-empfehlungen.md](docs/rechtsrahmen-ki-empfehlungen.md).
- **Keine Freitext-Eingaben** für Beschwerden ohne Datenschutz-Klärung (DSGVO Art. 9).
- **Daten:** Nur öffentlich sichtbare Shop-/Feed-Daten committen. Keine Stückzahlen, Einkaufspreise, internen Kennzahlen oder Rohfeeds.
- **Design-Tokens:** Navy `#02263D`, Lime `#B9FD33` (CTA, Text navy), Text `#2B3136`, Pill-Buttons, min. 44 px Touch-Ziele. Schrift: Wix Madefor Display (Überschriften, 800, normale Groß-/Kleinschreibung) und Wix Madefor Text (Fließtext) von Google Fonts, auf Wunsch des Nutzers statt Ersatzschriften für BFHeadline/Pangea. Logo: Original-SVG vom Shop (`https://www.bauerfeind-sports.de/media/dd/e9/ec/1669820072/logo.svg`, weiß, auf Navy).
- **Prototypen** sind reines HTML/CSS/JS ohne Build-Schritt und ohne externe Abhängigkeiten außer Google Fonts. Relative Pfade verwenden, damit GitHub Pages funktioniert.
- **Vorschauseiten** tragen `<meta name="robots" content="noindex,nofollow">`, solange Texte nicht freigegeben sind.
- **Änderungen per Pull Request** auf `main`, ein Thema pro Branch.

## Wo was liegt

| Pfad | Inhalt |
| --- | --- |
| `index.html` | Übersichtsseite für GitHub Pages (Links zu allen Prototypen) |
| `landingpage/knie/` | Prototyp v1: Kniebandagen-Finder |
| `landingpage/alle/` | Finder für alle Produkte (in Arbeit) |
| `docs/` | Konzept, Recherche, Rechtsrahmen, Vergleichstabelle, Projektverlauf |
| `daten/` | Produktdaten (xlsx/json), siehe `daten/README.md` |

## Wenn du ein neues Produkt oder eine Region ergänzt

1. Produkt in `daten/produktdatenbank_angereichert.*` nachschlagen (Körperregion, Sportwelt, Claim, Einsatz, Größen, URL).
2. Regel in der Empfehlungstabelle ergänzen (Konzept-Doc und Code gemeinsam ändern).
3. Texte als Entwurf kennzeichnen, bis Produktmanagement und Regulatory freigegeben haben.
4. Offene Punkte in `docs/projektverlauf.md` und README nachziehen.
