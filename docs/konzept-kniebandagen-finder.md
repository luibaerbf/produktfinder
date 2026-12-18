# Kniebandagen-Finder: Konzept

> Stand: 18.12.2026 · Original (Claude Doc): https://claude.ai/artifact/XRRDcq6fKqY7oyX7VYdqXb · Diese Datei ist ein Export, Änderungen bitte hier im Repo pflegen.

## Kurz gesagt

- Der Finder ist eine eigene Landingpage (Arbeitstitel `/kniebandage-finder/`). Die erste Frage steht direkt im ersten Screen, auch auf dem Handy. Darunter folgen Inhalte, die für SEO, SEA und KI-Suche (GEO) arbeiten.
- Der Einstieg ist **„Was hast du vor?“** statt „Wo tut es weh?“. So verstehen Leute, dass eine Bandage nicht nur nach Verletzungen sinnvoll ist.
- 3 Fragen, bei Beschwerden 4. Das Ergebnis kommt aus einer festen, freigegebenen Regeltabelle, nicht aus frei formulierter KI.
- Jede Empfehlung sagt **welche** Bandage, **warum** sie passt und **wann** man sie in diesem Sport trägt, plus eine Alternative.
- Start mit den 6 Kniebandagen. Weitere Körperregionen kommen später als neue Fragen-Zweige dazu, die Seite bleibt gleich aufgebaut.

Klickbarer Prototyp:

[Kniebandagen-Finder](https://claude.ai/artifact/T29wLFW9BYsRdwkYZkFded?live=1) · Code: [../landingpage/knie/](../landingpage/knie/)

## Ziele

- **Aufklären:** Vorbeugen, Stabilitätsgefühl, Wiedereinstieg und Leistung als Gründe für eine Bandage zeigen, nicht nur Verletzungen.
- **Auswahl leicht machen:** Aus 6 ähnlichen Kniebandagen in unter 60 Sekunden die richtige finden, je Sportart.
- **Traffic-Ziel für alle Kanäle:** Eine URL für organische Suche, Google Ads, KI-Antworten, Instagram/TikTok (Link in Bio, Stories, Ads) und Newsletter.
- **Verkaufen:** Direkt auf die Produktseite mit Größenauswahl führen, messbar je Kanal.

## Was der Finder braucht

| Bereich | Anforderung | Warum |
| --- | --- | --- |
| Fragen | Eine Frage pro Screen, große Kacheln (min. 44 px), Fortschrittsbalken, Zurück-Knopf | Daumenbedienung, kein Abbruch durch zu viel auf einmal |
| Fragen | Keine Freitext-Felder, keine Pflicht-Anmeldung | Schnell, und keine Gesundheitsdaten im Freitext (DSGVO Art. 9) |
| Ergebnis | Produktbild, Preis, Farben, 2–3 Gründe passend zu den Antworten, „Wann tragen?“, Alternative | Vertrauen und Kaufentscheidung auf einem Screen |
| Ergebnis | CTA „Zum Produkt und zur Größe“ führt auf die PDP, Sportart und Anlass im UTM-Content | Messbarkeit pro Antwortpfad |
| Ergebnis | Warnzeichen-Pfad (akut nach Sturz, Schwellung) und Alltags-/Arthrose-Pfad mit Arzt-Hinweis bzw. GenuTrain im Sanitätshaus | Rechtlich sauber, glaubwürdig |
| Deep Links | Sportart vorbelegen per URL, z. B. `?sport=basketball` | Ads, Reels und Newsletter je Sport ohne doppelte Frage |
| Teilen | „Link für Basketball kopieren“ im Ergebnis | Weitergabe im Team, in WhatsApp-Gruppen |
| Look | Shop-Design: Navy #02263D, Lime #B9FD33 für CTAs, Pill-Buttons, BF-Headline-Schrift, Inter/Pangea für Text | Fühlt sich an wie der Shop, nicht wie ein Fremd-Tool |
| Technik | Inhalte serverseitig im HTML, Finder als leichtes Script, Ladezeit unter 2 s mobil | SEO und In-App-Browser von Instagram/TikTok |
| Daten | Produkte, Preise, Farben, URLs aus der Produktdatenbank, Empfehlungslogik als gepflegte Tabelle | Neue Produkte ohne Entwickler einpflegen |

## Fragen und Logik

1. **Was hast du vor?** Vorbeugen · Sicheres Gefühl · Beschwerden beim Sport · Wiedereinstieg · Leicht und frei
2. **Welchen Sport machst du?** Laufen, Trailrunning, Wandern/Bergsport, Basketball, Volleyball, Handball, Fußball, Tennis/Padel, Ski/Snowboard, Fitness/Kraft, Radsport, Anderer Sport
3. **Wie viel Support willst du spüren?** Leicht und kaum spürbar · Spürbar stabil · Gezielt unter der Kniescheibe · Weiß ich nicht
4. **Nur bei Beschwerden: Wo und wann spürst du es?** Vorne unter der Kniescheibe · Rund ums Knie oder innen · Beim Bergabgehen · Auch im Alltag/Arthrose bekannt · Plötzlich nach Sturz oder Verdrehen

Die Sportart-Zuordnung im Shop ist sehr breit. Für den Finder ist sie bewusst kuratiert, in 4 Gruppen:

| Sportgruppe | Leicht | Spürbar stabil | Gezielt | Weiß ich nicht |
| --- | --- | --- | --- | --- |
| Laufen, Fitness, Radsport, Andere | Sports Compression Knee Support | Sports Knee Support | Sports Knee Strap | Vorbeugen/Leicht und frei: Compression, sonst Knee Support |
| Basketball, Volleyball, Handball, Fußball, Tennis/Padel | Sports Compression Knee Support | Sports Knee Support | Sports Knee Strap | Leicht und frei: Compression, sonst Knee Support |
| Ski/Snowboard | Sports Compression Knee Support | Sports Knee Support | Sports Knee Strap | wie oben |
| Wandern, Trailrunning | Outdoor Compression Knee Support | Outdoor Knee Support | Sports Knee Strap | Vorbeugen/Leicht und frei: Outdoor Compression, sonst Outdoor Knee Support |

Bei **Beschwerden** entscheidet Frage 4:

| Antwort | Empfehlung | Alternative |
| --- | --- | --- |
| Vorne unter der Kniescheibe | Sports Knee Strap (Patellasehne) | Knee Support bzw. Outdoor Knee Support |
| Rund ums Knie oder innen | Sports Knee Support (Outdoor: Outdoor Knee Support; „leicht“: Compression) | die jeweils andere Stufe |
| Beim Bergabgehen | Outdoor Knee Support („leicht“: Outdoor Compression) | die jeweils andere |
| Auch im Alltag, Arthrose, Instabilität | GenuTrain im Sanitätshaus, mit Arzt-Hinweis | Sports Knee Support für den Sport |
| Plötzlich nach Sturz/Verdrehen | Zuerst ärztlich abklären, Produkt nur „für später“ | — |

Beim **Wiedereinstieg** kommt immer der Hinweis „erst nach ärztlicher Freigabe“. Für Basketball zeigt das Ergebnis in Phase 2 zusätzlich die NBA-Varianten als Design-Option.

## Seitenaufbau von oben nach unten

1. **Header** im Shop-Look, mit Link zum Shop.
2. **Hero mit Finder:** H1 „Welche Kniebandage passt zu deinem Sport?“, eine Zeile Nutzen, Frage 1 direkt daneben (Desktop) bzw. darunter (Mobile). Auf Mobile ist Frage 1 ohne Scrollen sichtbar.
3. **Nicht nur bei Verletzungen:** die 5 Anlässe in je einem Satz.
4. **Welche Kniebandage für welchen Sport?** Je Sportart eine Karte mit H3 „Kniebandage Basketball“, Empfehlung und Alternative, Knopf „Finder für Basketball starten“.
5. **Alle Kniebandagen im Vergleich:** Wischbare Karten mit Support-Stufe, Wirkung, Merkmalen, Einsatz (aus der bestehenden Vergleichstabelle).
6. **FAQ** mit FAQPage-Schema.
7. **Footer** mit Hinweis „keine ärztliche Beratung“.
8. Mobile: **Sticky-Button** „Finder starten“, sobald der Finder aus dem Bild scrollt.

## SEO, SEA und GEO

**SEO**

- Ziel-Keywords: „kniebandage sport“, „welche kniebandage“, „kniebandage basketball / laufen / fußball / wandern / volleyball“, „kniebandage vorbeugend“.
- Ein H1, je Sportart ein H3 mit Keyword, Vergleich als echte HTML-Inhalte, nicht nur im Script.
- Strukturierte Daten: FAQPage, ItemList mit den Produkten, BreadcrumbList.
- Interne Links von `/knie/`, den Sportart-Seiten und den Ratgebern (Knieschmerzen beim Laufen, Basketball, Fußball, Wandern) auf den Finder, und vom Finder zurück.
- Klare Abgrenzung zu `/knie/`: Kategorie = Produkte, Finder = Beratung. So kannibalisieren sie sich nicht.

**SEA**

- Eine Anzeigengruppe je Sportart, Ziel-URL mit vorbelegtem Sport (`?sport=fussball`). Der Finder überspringt dann Frage 2.
- H1 und Unterzeile können per Parameter den Sport nennen („…für Fußball?“), das hilft dem Qualitätsfaktor.
- Sitelinks auf die Vergleichs- und FAQ-Abschnitte.

**GEO (KI-Suche wie ChatGPT, Perplexity, Google AI Overviews)**

- Kurze, zitierfähige Antwortsätze je Sportart: „Für Basketball passt der Sports Knee Support, wer es leichter mag, nimmt den Sports Compression Knee Support.“
- Vergleich als HTML-Tabelle mit eindeutigen Begriffen, FAQ mit vollständigen Antworten, Stand-Datum sichtbar.
- Keine Inhalte nur hinter Klicks verstecken: Die Logik steckt auch im Text der Sportart-Karten.

## Social, Link in Bio und Newsletter

- **Link in Bio:** auf die LP ohne Parameter, Hook: „Welche Kniebandage passt zu deinem Sport? 3 Fragen.“
- **Story-Link-Sticker und Reels je Sport:** Deep Link mit `?sport=…`. Beispiele: „3 Gründe für eine Kniebandage, ohne verletzt zu sein“, „Basketball-Knie: Sleeve oder Bandage?“.
- **Paid Social:** gleiche Deep Links, Creatives je Anlass (Vorbeugen, Comeback).
- **Newsletter:** ein Modul „Finde deine Kniebandage“ mit 3 Sport-Kacheln als Deep Links.
- **UTM-Schema:** `utm_source=instagram&utm_medium=social&utm_campaign=kniefinder&utm_content=reel-basketball`. Der Finder hängt beim Klick auf die PDP `utm_content=<anlass>-<sport>` an.
- In-App-Browser von Instagram/TikTok: keine Popups, kein Cookie-Layer über Frage 1, schnelle Ladezeit.

## Tracking und KPIs

- Events: `finder_start`, `finder_answer` (Schritt, Wert), `finder_result` (Produkt), `finder_cta` (Produkt, Haupt- oder Alternative), `finder_restart`, `finder_share`.
- KPIs: Startquote (Besuche → Frage 1 beantwortet), Abschlussquote (→ Ergebnis), Klickrate auf PDP, Conversion Rate und Warenkorbwert gegenüber `/knie/`, Abbruch je Frage.
- Erste A/B-Tests: Frage 3 weglassen vs. behalten, Hero-Text „nicht nur nach Verletzungen“ vs. sportbezogen.

## Recht und Wording

- Alle Ergebnistexte aus einer freigegebenen Textbibliothek, keine frei generierten KI-Aussagen (HWG, MDR). Siehe [rechtsrahmen-ki-empfehlungen.md](rechtsrahmen-ki-empfehlungen.md).
- Wirkaussagen so wie auf den Produktseiten („stabilisiert“, „entlastet“, „Gefühl von Stabilität“). Keine Heilversprechen. Für das Knie ist die Studienlage eher schwach, also vorsichtig formulieren.
- Arzt-Hinweis bei Beschwerden im Alltag, bei akuten Verletzungen und beim Wiedereinstieg.
- Solange der Finder nur Regeln nutzt, ist kein KI-Hinweis nach AI Act Art. 50 nötig. Sobald eine KI-Freitexteingabe dazukommt, schon.

## Offene Punkte

- Finale URL und Umsetzung im Shop-CMS (Shopware-Erlebniswelt oder eigenes Template).
- Freigabe der Ergebnistexte durch Produktmanagement und Regulatory.
- Sportart-Zuordnung mit Produktmanagement abstimmen (Vorschlag oben).
- Ziel für GenuTrain: Sanitätshaus-Finder oder bauerfeind.de-Seite.
- Größenberatung im Ergebnis (Messpunkte je Produkt liegen in der Produktdatenbank).
- Ausbau auf Sprunggelenk, Ellenbogen, Achillessehne, Socken und Sleeves mit demselben Muster.
