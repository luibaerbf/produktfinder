# Daten

Stand: 18.12.2026. Alle Dateien enthalten ausschließlich Informationen, die auch öffentlich im Shop oder im Google-Shopping-Feed sichtbar sind (Namen, Preise, Farben, Größen, GTIN, URLs, Lieferbarkeit „in stock/out of stock“). Keine Stückzahlen, Einkaufspreise oder internen Kennzahlen. Der Rohfeed selbst liegt nicht im Repository.

## produktdatenbank_angereichert (.xlsx / .json)

Maßgebliche Quelle für den Finder. Kopie des Google-Shopping-Feeds (61 Produkte: 47 Sportprodukte, 14 Merch-Artikel; 1086 Varianten), angereichert mit Angaben von den Produktseiten. Join über die PDP-URL.

- Sheet/Key `produkte`: eine Zeile je Produkt, u. a. Körperregion und Sportwelt (Feed), abgeleiteter Stützgrad, Preise, lieferbare Varianten, Claim, Einsatz/Beschwerden, Technologien, Größenbestimmung, Sportarten (PDP und Shop-Navigation), Medizinprodukt-Angabe, Krankenkasse, PDP-URL, Bild
- Sheet/Key `varianten`: eine Zeile je Variante mit Farbe, Größe, Verfügbarkeit, Preis, GTIN, MPN, URL, Bild

Die Verfügbarkeit ist eine Momentaufnahme vom 18.12.2026. Im Original-System aktualisiert sich der Bestand laufend (SAP über Middleware); für den Live-Betrieb muss der Finder den aktuellen Feed lesen.

Die JSON-Datei ist aus der xlsx erzeugt (ein Objekt je Zeile, Spaltennamen als Keys).

## bauerfeind-sports_sortiment (.xlsx / .json)

Auslesung von www.bauerfeind-sports.de, wie die Website Produkte zeigt und einordnet:

- Produkte (47) mit Wirkversprechen, Einsatz, Sportarten, Größen, Preisen, Artikelnummer
- Sportart-Matrix (11 Sportarten laut Shop-Navigation)
- Beschwerden laut Website (Ratgeberseiten, inkl. ob ein Arzt-Hinweis vorhanden ist)
- Website-Struktur, Merchandise, Hinweise und Lücken

Befunde: Keine Produktseite nennt Medizinprodukt, CE oder Zweckbestimmung; 9 Seiten sagen „nicht durch Krankenkassen erstattungsfähig“; nur 2 von 9 Ratgeberseiten haben einen Arzt-Hinweis. Die Sportart-Zuordnung im Shop ist breit, daher nutzt der Finder eine kuratierte Matrix.
